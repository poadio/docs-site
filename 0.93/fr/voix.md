# Micro et transcription

> Enregistrer la voix dans une application, la ranger dans le Stockage, la transcrire avec l’IA du projet et répondre : un assistant vocal.

*Le son est enregistré dans la page, rangé dans le Stockage, puis transcrit côté serveur.*

- Micro — MediaRecorder, niveau, silence
- Stockage — seau/chemin, session du visiteur
- Fonction appelable — ctx.ai.transcribe
- Texte — puis ctx.ai.ask…

Le composant **Micro** enregistre la voix dans une application : un bouton Enregistrer / Arrêter (ou « Maintenir pour parler »), le niveau sonore en direct, le temps sur une durée maximale, l’arrêt seul sur silence. Le fichier part dans le [Stockage](https://docs.poad.io/0.93/fr/stockage/) du projet ; une [fonction appelable](https://docs.poad.io/0.93/fr/fonctions/) le transcrit avec `ai.transcribe`, puis peut répondre avec `ai.ask` : c’est la base d’un assistant vocal.

## Poser un micro

- Palette › Formulaires › **Micro**. Lié à un champ texte, il y écrit la valeur de la prise.
- **Seau du stockage** et **Chemin** : le fichier y est envoyé sous la session du visiteur (les politiques du seau s’appliquent) ; la valeur devient `seau/objet`. Sans seau, le son est gardé en `data:audio` dans le champ : à réserver aux messages courts.
- **Mode** : Bascule (un appui démarre, un autre arrête) ou Maintenir pour parler (souris, doigt, barre d’espace).
- **Durée max.** (60 s par défaut, 600 au plus), **Arrêt sur silence** (durée et seuil), **Choix du micro**, **Niveau sonore** (barres, onde), **Écouter la prise**.
- **Format** : celui du navigateur (Chrome : WebM, Firefox : Ogg, Safari : MP4) ou WAV 16 kHz, converti dans la page.

| Événement | Quand | Variables |
| --- | --- | --- |
| Enregistrement démarré (`start`) | le micro est ouvert | `event.deviceId` |
| Enregistrement terminé (`recorded`) | à l’arrêt | `event.duration`, `event.type`, `event.size`, `event.file` |
| Fichier envoyé (`upload`) | avec un seau | `event.path` (seau/objet), `event.bucket` |
| Changement (`change`) | la valeur change | `event.value` |
| Texte reconnu (`transcript`) | transcription ou dictée | `event.text`, `event.source` (server, browser) |
| Erreur (`error`) | refus, absence, échec | `event.code` |

Dans les textes et les actions : `{{ micro.value }}`, `{{ micro.transcript }}`, `{{ micro.duration }}`, `{{ micro.recording }}`. Un bouton ailleurs dans la page peut le piloter : « Commander un composant » › micro › Démarrer, Arrêter ou Effacer.

## Autorisations et refus

Le navigateur demande l’accès au micro au premier enregistrement. Chaque refus est dit clairement sous le bouton, et passe à l’événement Erreur :

| Code | Cause |
| --- | --- |
| `insecure` | page en http : le micro exige https (ou localhost) |
| `denied` | autorisation refusée (réglages du site dans le navigateur) |
| `no_device` | aucun micro branché |
| `in_use` | micro occupé par une autre application |
| `unsupported` | navigateur sans MediaRecorder |
| `empty` | prise trop courte |
| `upload`, `transcribe` | envoi ou transcription impossible (« Réessayer » relance sans réenregistrer) |

## Transcrire

La transcription se fait côté serveur : l’IA du projet dépense son crédit, elle n’est donc jamais appelée depuis le navigateur. Une **fonction appelable** (`serviceRole: true`) reçoit le chemin du son et appelle `ctx.ai.transcribe` ; elle lit le fichier avec les droits du visiteur. Fournisseurs : OpenAI (`gpt-4o-mini-transcribe`), Mistral (`voxtral-mini-latest`), Gemini ; la clé est celle du projet (écran IA).

```
// poad/functions/_callable/assistant.ts — deux fonctions appelables
import { callable, t } from '@poadio/functions';

// Le son du micro (dans le Stockage) → le texte
export const transcrire = callable({
  args: t.object({ bucket: t.string(), path: t.string(), language: t.string().optional() }),
  serviceRole: true,                       // l'IA dépense le crédit du projet : jamais depuis le navigateur
  rate: '20/min',
  async handler({ bucket, path, language }, { ai }) {
    const r = await ai.transcribe({ bucket, path }, { language });   // lu avec les droits de l'appelant
    return { text: r.text };
  },
});

// La question → la réponse
export const repondre = callable({
  args: t.object({ question: t.string() }),
  serviceRole: true,
  rate: '20/min',
  async handler({ question }, { ai }) {
    const r = await ai.ask(question, { system: 'Réponds en deux phrases.' });
    return r.text;
  },
});
```

Deux façons de la brancher : la propriété **Transcrire avec** du micro (le texte s’affiche sous le bouton, événement Texte reconnu), ou l’action **Transcrire un fichier audio** du designer (Que faire ? › Serveur), qui garde le texte où on veut.

## Exemple : assistant vocal

Un store Local `assistant` (champs `question` et `reponse`), un micro, deux textes liés. Sur « Fichier envoyé », deux étapes :

```
// Micro « micro » : seau « voix », chemin « assistant/{{ user.id }}/ », mode Maintenir pour parler
// Événement « Fichier envoyé » (upload) :
[
  { "ui": "transcribe", "audio": "{{ event.path }}", "callable": "assistant.transcrire",
    "language": "fr", "result": "assistant.question" },
  { "call": "assistant.repondre", "args": { "question": "{{ assistant.question }}" },
    "result": "assistant.reponse" }
]
```

Le même exemple est prêt dans le catalogue du designer (Micro › exemples) et dans l’outil MCP des composants.

## Dictée du navigateur

> **Dépend du navigateur.** L’option **Dictée du navigateur** montre le texte en direct pendant qu’on parle, par la reconnaissance vocale du navigateur : Chrome, Edge et Safari la proposent, pas Firefox. L’audio part alors chez l’éditeur du navigateur, pas chez ton fournisseur d’IA. Le texte est marqué « Dictée du navigateur ». Sans elle, le micro marche partout ; seule cette option manque.

## Dans ton code

Le composant existe dans les quatre bibliothèques (`@poadio/ui-vue`, `ui-react`, `ui-angular`, `ui-elements`), sans dépendance : MediaRecorder et Web Audio du navigateur. `upload` et `transcribe` sont des fonctions que tu donnes :

```
<script setup lang="ts">
import { ref } from 'vue';
import { PoadMicrophone } from '@poadio/ui-vue';
import { poad } from './poad';

const son = ref<string | null>(null);
const texte = ref('');
// Envoi au Stockage du projet : la valeur devient le chemin
const envoyer = async (file: Blob) => {
  const path = `notes/${crypto.randomUUID()}.webm`;
  await poad.storage.from('voix').upload(path, file);
  return `voix/${path}`;
};
// Transcription : une fonction appelable du projet, jamais l'IA depuis le navigateur
const transcrire = async ({ value }: { value: string | null }) => {
  const [bucket, ...rest] = (value ?? '').split('/');
  return poad.call('assistant.transcrire', { bucket, path: rest.join('/'), language: 'fr' });
};
</script>

<template>
  <PoadMicrophone v-model="son" mode="hold" silence-stop :max-duration="30"
    :upload="envoyer" :transcribe="transcrire" @transcript="(t) => (texte = t.text)" />
</template>
```

## Journaux

Tout arrive dans le puits du projet, sans jamais le son, le texte ni le chemin : `poad logs ai event=ai_transcribe` (fournisseur, modèle, durée, nombre de caractères), `poad logs app` pour `app_microphone_upload`, `app_microphone_transcribe`, `app_microphone_error` et `app_transcribe`.
