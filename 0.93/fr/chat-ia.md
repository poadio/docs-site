# Chat IA

> Une conversation avec l’IA dans une application : service IA du projet sans clé dans le navigateur, fonction ou store, historique, événements.

Le composant **Chat IA** pose une conversation dans une page : les réponses arrivent au fil de l’eau, en Markdown, avec les blocs de code colorés et leur bouton Copier. Il se trouve dans la palette du designer, groupe Données.

- Réponse au fil de l’eau, bouton **Arrêter**.
- **Suggestions** de départ, montrées tant que le fil est vide ; un clic envoie la question.
- Sous chaque réponse : **Copier**, **Régénérer**, pouce haut ou bas (événement **Avis donné**).
- **Entrée** envoie, **Maj + Entrée** va à la ligne.
- États vide, chargement et erreur ; une erreur dit au client ce qui se passe, en le vouvoyant, avec sa référence.
- Accessible : le fil est annoncé aux lecteurs d’écran au fur et à mesure.

## D’où viennent les réponses

| Réponses | Ce qui répond | Réglages |
| --- | --- | --- |
| Service IA | le service IA du projet (Claude, GPT, Mistral, Gemini), avec la clé rangée dans les connexions du projet | Fournisseur, Modèle, Consigne, Température, Longueur maxi, Accès |
| Appelable | une [fonction appelable](https://docs.poad.io/0.93/fr/fonctions/) : elle reçoit `{ messages }` et rend le texte | Appelable (`espace.nom`) |
| Fonction | une [fonction du projet](https://docs.poad.io/0.93/fr/fonctions/) appelée en POST `{ messages }` ; elle rend un flux (SSE ou texte) ou un JSON `{ content }` | Fonction (son nom) |
| Store | le store lié : la question y est ajoutée, la réponse arrive quand une ligne « assistant » y apparaît (écrite par un flow, un trigger ou une fonction) | Champs ajoutés |

Appelable et Fonction sont appelées avec la session de l’utilisateur : les règles RLS de la base s’appliquent comme pour n’importe quel appel de l’application.

```ts
// poad/functions/support-answer/index.ts : source « Fonction »
export default async (req: Request) => {
  const { messages } = await req.json();
  const last = messages.at(-1)?.content ?? '';
  // … chercher la réponse (base, recherche vectorielle, service ai…)
  return Response.json({ content: `Vous avez demandé : ${last}` });
};
```

## Service IA : la clé reste sur le serveur

Avec **Service IA**, le navigateur n’envoie que la conversation. Le serveur de l’application relit le composant dans la version publiée et prend la consigne, le fournisseur, le modèle, la température et la longueur maxi là, jamais dans la requête : un visiteur ne peut ni changer la consigne ni choisir un modèle plus cher. Fournisseur et modèle vides : ceux du projet (Réglages › IA).

Dans la consigne, `{{ front.name }}` et `{{ page.title }}` sont remplacés par le serveur.

```text
event: text_delta
data: {"text":"Bonjour, "}

event: text_delta
data: {"text":"votre commande est partie hier."}

event: done
data: {}
```

| Accès | Qui peut poser une question |
| --- | --- |
| Membres (défaut) | les utilisateurs connectés seulement : le crédit IA du projet est protégé |
| Tous | aussi les visiteurs anonymes |

- **Débit** : 20 questions par minute et par utilisateur (par adresse pour un anonyme) ; au-delà, le composant demande de patienter.
- **Taille** : 40 messages envoyés au plus (réglage **Historique envoyé**), 8 000 caractères par message.
- **Budget** : le plafond du mois du service IA s’applique ; atteint, le composant dit que l’assistant est indisponible.
- Dans le designer et la Lecture du brouillon, c’est le brouillon qui répond, même avec l’accès Membres.

> Sans clé de fournisseur dans le projet, le composant affiche « L’assistant est indisponible pour le moment » : ajoute la clé dans Automatisation › Services externes, ou choisis un autre fournisseur.

## Historique dans un store

Lié à un store (une table `messages`), le composant y écrit chaque question et chaque réponse complète, et relit le fil à l’ouverture. Les rôles de la liaison : **Description** pour le texte, **Groupe** pour `user` / `assistant`, **Début** pour la date, **Clé** pour l’identifiant. **Champs ajoutés** complète chaque ligne écrite (`conversation={{ query.c }}`).

## Pièces jointes et entrée vocale

- **Pièces jointes** : un bouton Joindre envoie les fichiers au [Stockage](https://docs.poad.io/0.93/fr/stockage/) du projet (Seau et Dossier, par défaut `chat/{{ user.id }}/`), sous la session de l’utilisateur ; le message les cite.
- **Entrée vocale** : un micro dans la saisie remplit la question par la dictée (composant Microphone de @poadio/ui, quand il est installé).

## Événements

| Événement | Quand | Variables |
| --- | --- | --- |
| Message envoyé | une question part | `event.message` (`id`, `role`, `content`, `attachments`) |
| Réponse reçue | une réponse est complète | `event.message`, `event.regenerate`, `event.durationMs` |
| Avis donné | pouce haut ou bas | `event.value` (`up`, `down` ou vide), `event.message` |
| Erreur | la réponse ou une pièce jointe échoue | `event.kind`, `event.code`, `event.message`, `event.requestId` |

En code : `ui.assistant.send("Où est ma commande ?")`, `stop()`, `regenerate()`, `clear()`. Voir [Événements des applications](https://docs.poad.io/0.93/fr/evenements-applications/).

## Exemple : assistant de support

Un assistant qui répond aux clients connectés, propose trois questions de départ et garde chaque conversation dans la table `messages`. Il est aussi dans le catalogue du designer (exemples du Chat IA).

1. La table, et sa règle : chaque utilisateur ne voit et n’écrit que ses propres messages.

```sql
-- poad/migrations/<horodatage>_messages.sql
create table public.messages (
  id uuid primary key default gen_random_uuid(),
  conversation uuid not null default gen_random_uuid(),
  role text not null check (role in ('user', 'assistant')),
  content text not null,
  created_at timestamptz not null default now(),
  user_id uuid not null default auth.uid() references auth.users (id) on delete cascade
);
create index messages_user_conversation on public.messages (user_id, conversation, created_at);

alter table public.messages enable row level security;

-- Chaque utilisateur ne voit et n'écrit que ses propres messages
create policy messages_select_own on public.messages
  for select to authenticated using (user_id = auth.uid());
create policy messages_insert_own on public.messages
  for insert to authenticated with check (user_id = auth.uid());
create policy messages_delete_own on public.messages
  for delete to authenticated using (user_id = auth.uid());
```

2. Un store `messages` sur cette table dans la page, puis le composant :

```json
{
  "type": "ai-chat",
  "name": "assistant",
  "props": {
    "title": "Assistant de support",
    "assistantName": "Support",
    "source": "ai",
    "access": "members",
    "system": "Tu es l’assistant du support de {{ front.name }}. Vouvoie le client, réponds en quelques phrases claires, en Markdown. Si tu ne sais pas, propose de parler à un humain.",
    "suggestions": ["Suivre ma commande", "Changer mon adresse", "Parler à un humain"],
    "emptyTitle": "Bonjour, que puis-je pour vous ?",
    "clearable": true
  },
  "data": {
    "store": "messages",
    "fields": [
      { "field": "content", "roles": ["description"] },
      { "field": "role", "roles": ["group"] },
      { "field": "created_at", "roles": ["start"] },
      { "field": "id", "roles": ["key"] }
    ]
  },
  "events": {
    "feedback": [{ "ui": "toast", "severity": "info", "summary": "Merci pour votre avis" }]
  }
}
```

3. Publie l’application : la première question d’un client connecté part au service IA avec la consigne de la version publiée.

## Journaux

Chaque question laisse une ligne `app_ai_chat` dans le [puits de logs](https://docs.poad.io/0.93/fr/journaux/) : application, page, composant, rôle, utilisateur, fournisseur, modèle, nombre de messages, statut, durée. Jamais le texte d’un message, la consigne, une clé ni un jeton.

```sh
poad logs app event=app_ai_chat
poad logs app event=app_ai_chat outcome=error
poad logs ai source=front
```
