# Flows

> Un flow enchaîne des étapes : appeler un service, interroger une base, lancer un traitement dans un conteneur, décider selon un résultat. Il part d’un déclencheur, et chaque étape lit ce que les précédentes ont produit.

*Un déclencheur lance le flow. Chaque étape lit l’entrée et les sorties de celles qui la précèdent.*

- Déclencheur — à la main, webhook, application, horaire
- Entrée — {{ input.dossier }}
- Étape — connecteur, fonction
- Si — deux branches
- Résultat — sortie des dernières étapes

## Construire un flow

Dans l’écran Flows, « Nouveau flow » ouvre l’éditeur. Tu glisses des étapes sur le graphe et tu les relies. Un clic sur une étape ouvre ses réglages. Le flow est enregistré dans `poad/flows/<nom>.json`, qui se range dans git.

| Étape | Ce qu’elle fait |
| --- | --- |
| Déclencheur | Le point de départ. Un flow peut en avoir plusieurs. |
| Connecteur | Un traitement prêt à l’emploi, exécuté dans son propre conteneur : requête HTTP, PostgreSQL, analyse d’un média, image libre. |
| Connexion | Une action d’un service branché dans l’écran Services externes : créer une tâche Todoist, une page Notion, lister des enregistrements Airtable, générer un texte par une IA… |
| Fonction | Appelle une fonction du projet. |
| Si, Aiguillage | Choisit une branche selon une valeur. |
| Pour chaque | Répète des étapes pour chaque élément d’une liste. |
| Définir, Fusion | Prépare des valeurs, réunit des branches. |

- Dans la recherche d’étape, **Entrée** pose la première étape proposée.
- Renommer une étape met à jour les expressions qui la lisent (`{{ steps.<nom>… }}`).
- Le modèle « À chaque nouvelle ligne ou modification » part d’un déclencheur Écriture en base.

## Six façons de lancer un flow

| Déclencheur | Qui lance | Comment |
| --- | --- | --- |
| Manuel | Toi | Bouton « Exécuter », ou `poad flow run <nom>`. |
| Webhook | Un autre système | Un appel `POST` à l’adresse du flow, avec son jeton. |
| Application | Un utilisateur | `poad.flows.run()` depuis client-js. |
| Planification | L’horloge | Certains jours à heures fixes, ou à intervalle régulier. |
| Envoi d’un fichier | Le Stockage | Un fichier écrit dans un bucket du projet (et, au choix, sous un préfixe). |
| Écriture en base | Une ligne insérée ou modifiée | Dans une table du projet ; l’utilisateur de la requête qui l’a écrite suit le flow. |

Un flow qui se déclenche seul a un interrupteur « Activé ». Désactivé, il ne part plus par webhook, application ou planification, mais reste lançable à la main. L’interrupteur s’écrit dans le fichier du flow, `"enabled": false` dans `poad/flows/<nom>.json` : la console et le MCP l’y mettent, `poad pull` le rapatrie, et un déploiement l’applique. Sans la clé, un nouveau flow est activé.

## Les entrées du flow

L’entrée est ce que le flow reçoit au lancement. Elle se lit de la même façon quel que soit le déclencheur : le corps d’un webhook, l’objet passé par une application et le formulaire de « Exécuter » arrivent tous dans `{{ input }}`.

Déclare les entrées dans l’éditeur, bouton « Entrées ». Chacune a un nom, un type, peut être obligatoire et avoir une valeur par défaut.

```json
"inputs": [
  { "name": "dossier", "type": "number", "required": true },
  { "name": "urgent",  "type": "boolean", "default": false }
]
```

- Une entrée obligatoire absente, ou d’un autre type, fait refuser le lancement tout de suite.
- « Exécuter » affiche un champ par entrée au lieu d’un texte JSON.
- Une étape qui lit une entrée non déclarée est signalée pendant que tu écris.

> **Un flow planifié se lance sans personne**
> Personne ne fournit d’entrée à une planification : chaque entrée obligatoire doit alors avoir une valeur par défaut.

## Lire une valeur dans une étape

Dans les réglages d’une étape, ce qui est entre doubles accolades est remplacé au moment de l’exécution : un chemin lit une valeur, tout le reste est une formule. C’est **la même syntaxe que dans les applications** ([Textes et formules](https://docs.poad.io/0.93/fr/textes-et-formules/)) : même grammaire, mêmes fonctions, mêmes filtres, mêmes messages.

| Expression | Ce qu’elle lit |
| --- | --- |
| `{{ input.dossier }}` | Une entrée du flow. |
| `{{ steps.infos.duree }}` | La sortie d’une étape précédente, par son nom. |
| `{{ upper(input.nom) }}`, `{{ steps.compter.count * 2 }}` | Une formule, `=` facultatif : tout ce qui n’est pas un simple chemin. `{{ = … }}` reste accepté. |
| `= concat('lot-', input.dossier)` | Toute la valeur en formule, dans un champ **valeur** (valeur d’un « Définir », entrée d’une fonction, arguments, condition) : elle garde son type (nombre, liste, objet). Dans un champ **texte** (sujet et corps d’un e-mail, paramètres d’une action, paramètre texte d’un connecteur), un `=` au début reste du texte : le calcul s’y écrit `{{ … }}`, comme dans une page. |
| `{{ steps.relances.items.0.sujet }}` | Un élément d’une liste, par son rang (à partir de 0) ; s’écrit aussi `{{ steps.relances.items[0].sujet }}`. |
| `{{ item }}`, `{{ index }}` | Dans une boucle « Pour chaque » : l’élément du tour, et son rang à partir de 0. |
| `{{ vars.API_URL }}` | Une variable du projet. |
| `{{ trigger.caller.id }}` | Le contexte du déclenchement : qui a lancé, quand, avec quels en-têtes. |
| `{{ execution.id }}` | L’identifiant de l’exécution en cours. |
| `{{ project.url }}` | L’adresse du projet, vue de l’étape. |

> **Un index de liste : `.0` ou `[0]`**
> Dans un chemin, les deux écritures sont équivalentes : `{{ steps.f.relances.0.sujet }}` lit la même valeur que `{{ steps.f.relances[0].sujet }}`. Dans une formule, seul `[0]` est accepté, comme dans les applications ; l’erreur propose alors la bonne écriture.

> **Une erreur propose la correction**
> Une écriture JavaScript est refusée avec la bonne forme : `{{ a && b }}` → « écrire : {{ a and b }} », `{{ nom.toUpperCase() }}` → `{{ upper(nom) }}`, une fonction ou une racine mal tapée → la plus proche (`{{ step.a }}` → `{{ steps.a }}`). Le bouton **Corriger** du panneau Logique l’applique.

> **Une valeur introuvable arrête l’étape**
> Si une expression ne trouve rien, l’étape échoue avec la liste de ce qui manque. Une étape ne lit que les étapes placées avant elle dans le graphe.

## Le contexte du déclenchement

Ce qui entoure le lancement n’est pas une entrée. Il se lit à part, par `{{ trigger }}` : une application ne peut donc pas se faire passer pour quelqu’un d’autre en envoyant un faux champ.

| Déclencheur | Ce que contient trigger |
| --- | --- |
| Tous | `trigger.kind` : manual, webhook, client, cron ou storage. |
| Application | `trigger.caller.id`, `.email`, `.role`, `.roles`, lus dans le jeton vérifié. |
| Webhook | `trigger.headers`, `trigger.query`, `trigger.body`, `trigger.method`. |
| Planification | `trigger.scheduled_at` : l’heure prévue. |
| Envoi d’un fichier | `trigger.bucket`, `trigger.event` (`storage.object.created` ou `.updated`), `trigger.record.name`, `.owner`, `.size`, `.mimetype`. Jamais le contenu. |

## Lire un fichier déposé dans le Stockage

Un utilisateur dépose un fichier dans un bucket du projet ; un flow le lit. Le déclencheur « Envoi d’un fichier » lance le flow à chaque objet écrit dans le bucket choisi, et les étapes « Lire une source » (`source-read`) et « GDAL » (`gdal`) lisent l’objet par leur paramètre `object`.

```json
"steps": [
  { "id": "s1", "name": "envoi", "type": "trigger",
    "trigger": { "kind": "storage", "bucket": "depots", "prefix": "releves/" } },
  { "id": "s2", "name": "lire", "type": "connector", "connector": "source-read@1.3.3",
    "params": { "object": "depots/{{ trigger.record.name }}", "format": "csv" } }
]
```

- Le bucket s’écrit tel quel dans le flow : c’est l’autorisation que tu donnes à l’étape. Un bucket calculé (`{{ … }}/a.csv`) ou un bucket interne de poad est refusé.
- Le chemin peut être calculé (`{{ trigger.record.name }}`, `{{ input.path }}`). Il est vérifié à l’exécution : ni `..`, ni `.`, ni segment vide, ni caractère de contrôle.
- L’étape lit cet objet, et lui seul, pendant qu’elle tourne, avec son propre jeton. Le service flows le lit pour elle, en flux, sans limite de taille.
- Le journal `poad logs flows bucket=depots` montre le bucket, le chemin et la taille lus, jamais le contenu ni une adresse signée.

> **Attention aux boucles**
> Un flow qui écrit dans le bucket qu’il regarde se relance lui-même. Regarde un préfixe (`releves/`) et écris ailleurs. Au-delà de 120 lancements par minute (réglable), les envois sont écartés et notés dans le journal.

Une étape « Fonction » peut aussi rendre un fichier, lu par les étapes suivantes comme celui d’un conteneur (`input: "<étape>/<nom>"`) :

```typescript
import { flowStep } from '@poadio/functions';

export default {
  async fetch(request, env) {
    await flowStep(request, env)?.putFile('resultat.csv', 'code;valeur\n1;2,5\n');
    return Response.json({ ok: true });
  },
};
```

## Recevoir un webhook

Chaque flow a sa propre adresse et son propre jeton. Le jeton est généré dans l’éditeur et affiché une seule fois : copie-le à ce moment-là. Seule son empreinte est gardée.

```bash
curl -X POST 'http://localhost:8000/flows/v1/hooks/traiter-dossier' \
  -H 'Authorization: Bearer <jeton>' \
  -H 'Content-Type: application/json' \
  -d '{"dossier": 12}'
```

La réponse donne tout de suite l’identifiant de l’exécution, sans attendre sa fin.

> **Le débit est limité**
> Un webhook accepte 120 appels par minute, et le lancement depuis une application 60 par utilisateur (20 par adresse pour un flow ouvert à tous). Au-delà, l’appel est refusé avec le code `rate_limited` et le délai à attendre. Chaque déclencheur peut fixer son propre débit dans ses réglages.

## Lancer depuis une application

C’est le flow qui dit qui a le droit de le lancer, par son déclencheur « Application » : tout utilisateur connecté, certains rôles, ou tout le monde. Sans ce déclencheur, l’appel est refusé.

```typescript
const { data, error } = await poad.flows.run('traiter-dossier', { dossier: 12 });
if (error) console.log(error.code);            // not_allowed, invalid_input…

const { data: etat } = await poad.flows.wait(data.run_id);
etat.status;                                   // completed, failed, cancelled
```

Un utilisateur ne relit que l’état de ses propres exécutions, jamais leurs entrées ni leurs sorties. Dans ce statut, une valeur secrète est remplacée par `•••`. Un appel dont le jeton vient d’une autre branche reçoit `401 { error: { code: "token_other_branch" } }` (voir [Sessions et branches](https://docs.poad.io/0.93/fr/authentification/)).

> **Pour une règle plus fine, passe par une fonction**
> Une fonction du projet vérifie ce qu’elle veut (le propriétaire d’une ligne, un quota), puis lance le flow avec `poadAdmin(env).flows.run(nom, entrée, { caller: caller(request) })`.

## Passer des fichiers d’une étape à l’autre

Chaque étape en conteneur tourne seule, dans un conteneur neuf. Pour transmettre un fichier, elle l’écrit dans son dossier de sortie. À la fin du conteneur, les fichiers sont mis à l’abri, et les étapes placées après elle les retrouvent dans leur dossier d’entrée, rangés sous le nom de l’étape qui les a produits.

| Dossier | Rôle | Variable |
| --- | --- | --- |
| `/files/out/` | Ce que l’étape laisse aux suivantes | `POAD_FILES_OUT` |
| `/files/in/<étape>/` | Ce qu’ont laissé les étapes précédentes, en lecture seule | `POAD_FILES_IN` |

```bash
# Étape « telecharger »
curl -sS -o "$POAD_FILES_OUT/video.mp4" "$URL"

# Une étape placée après elle
ffprobe "$POAD_FILES_IN/telecharger/video.mp4"
```

- Les fichiers d’une étape se voient et se téléchargent dans l’écran Flows, sur l’étape d’une exécution.
- Une étape qui échoue ne transmet rien.
- Les noms sont simples : lettres, chiffres, `.`, `_` et `-`, sans sous-dossier.

> **Des fichiers de taille raisonnable**
> Un fichier fait 50 Mo au plus avec les réglages par défaut du stockage, et une étape en transmet 50 au plus. Pour un gros volume, fais écrire l’étape directement dans un bucket du projet et transmets son chemin.

## Agir dans un service : l’étape « Connexion »

Chaque service a son composant dans la palette, comme les nœuds de n8n : Todoist, Notion, Airtable, Google Sheets, OpenAI… rangés en Applications et IA, et HTTP dans Internet. Le composant Todoist ne propose que les connexions Todoist et les actions Todoist ; « Nouvelle connexion Todoist » la crée sur place. Un formulaire demande les paramètres de l’action ; chaque champ accepte une expression : `{{ trigger.record.titre }}`, `{{ steps.page.url }}`.

> **Le compte de l’utilisateur qui déclenche**
> Pour un service personnel (Todoist, Google Sheets, Notion), la connexion agit par défaut avec le compte de l’utilisateur qui déclenche : celui de l’application, celui qui a écrit la ligne (déclencheur « Écriture en base »), ou le propriétaire du fichier envoyé. Chaque utilisateur branche son compte depuis l’application, avec `poad.connections.connect()`. Une planification ou un webhook n’a pas d’utilisateur : choisis alors une connexion réglée sur « Compte du projet ».

| Service | Actions |
| --- | --- |
| Todoist | Créer une tâche, terminer une tâche, lister les tâches d’un filtre. |
| Notion | Créer une page dans une base, modifier une page, interroger une base. |
| Airtable | Créer, modifier, lister des enregistrements. |
| NocoDB | Créer, lister des lignes. |
| Google Sheets | Ajouter une ligne, lire une plage. |
| OpenAI, Anthropic, Mistral, Gemini | Générer un texte, avec le modèle par défaut du type. |
| Calendly | Lister les rendez-vous. |
| Toute connexion HTTP | Appel libre : méthode, chemin, paramètres et corps JSON. |

La sortie de l’étape est un objet (les champs utiles et `data`, la réponse entière) ou, pour une liste, `items` avec `count`, `pages` et `truncated` : toutes les pages sont lues, 10 au plus. « Tester l’action » l’exécute une fois, pour de vrai, avec les valeurs écrites dans le formulaire.

> **Erreurs claires**
> Une connexion dont le service refuse l’authentification demande d’être réautorisée (écran Services externes). Un service saturé (429) est rappelé après une attente bornée. Une connexion par utilisateur agit au nom de l’utilisateur du déclencheur « Application » ; sans lui, l’étape est refusée.

Dans les journaux, `poad logs flows action=create_task` ou `connection=mon-todoist` montre chaque appel : connexion, type, action, statut HTTP, durée et taille. Jamais un paramètre, un corps ni un secret.

## Mots de passe et clés

Une étape qui appelle un service extérieur désigne une connexion de l’écran Services externes, par son nom : `"connection": "mon-airtable"` pour l’étape « Requête HTTP ». L’adresse devient un chemin (`/v0/…`), la sortie de l’engine ajoute le secret et ne l’envoie qu’aux hôtes déclarés par le type de la connexion. La valeur n’apparaît ni dans le fichier du flow, ni dans une expression, ni dans les journaux.

Un connecteur qui attend un identifiant typé (un mot de passe de base, un serveur SFTP) garde sa clé `credential:`, toujours acceptée : elle désigne une connexion de ce type par son nom.

Ce qui n’est pas secret et change d’un environnement à l’autre va dans les variables : `{{ vars.API_URL }}`. La clé d’un service sans connecteur au catalogue va dans une variable Secret, lue de la même façon (`{{ vars.MA_CLE }}`), jamais affichée.

Un jeton de flow est une variable secrète comme une autre. Sa valeur n’apparaît jamais dans l’historique des exécutions : elle y est remplacée par `•••`, comme dans `poad logs`. Écrire un secret en clair dans une étape est refusé ; **Ranger** crée la variable et met `{{ vars.NOM }}` à sa place. Un flow lancé juste après la création d’une variable la trouve.

## Répéter des étapes : « Pour chaque »

L’étape « Pour chaque » (palette Logique, type `loop`) parcourt une liste : la sortie d’une étape précédente ou une expression. Les étapes branchées sur sa sortie « chaque » tournent une fois par élément ; elles lisent l’élément par `{{ item }}` et son rang par `{{ index }}` (à partir de 0). Le flow continue depuis sa sortie « fin », une fois tous les éléments traités.

```json
"steps": [
  { "id": "s1", "name": "depart", "type": "trigger", "trigger": { "kind": "manual" } },
  { "id": "s2", "name": "tickets", "type": "connector", "connector": "postgres@1.0.1",
    "params": { "sql": "select id, sujet from tickets where relance_due" } },
  { "id": "s3", "name": "pour_chaque", "type": "loop",
    "params": { "items": "{{ steps.tickets.rows }}", "concurrency": 2, "onItemError": "continue" } },
  { "id": "s4", "name": "relancer", "type": "function", "function": "relancer",
    "params": { "id": "{{ item.id }}", "rang": "{{ index }}" } },
  { "id": "s5", "name": "bilan", "type": "set",
    "params": { "values": { "traites": "{{ = len(steps.pour_chaque) }}" } } }
],
"edges": [
  { "from": "s1", "to": "s2" },
  { "from": "s2", "to": "s3" },
  { "from": "s3", "port": "each", "to": "s4" },
  { "from": "s3", "port": "done", "to": "s5" }
]
```

| Réglage | Effet |
| --- | --- |
| Liste (`items`) | Une expression qui rend une liste, comme `{{ steps.tickets.rows }}`, ou une liste écrite. |
| En parallèle (`concurrency`) | Éléments traités en même temps : 1 par défaut, 10 au plus. |
| Par lot (`batchSize`) | Au-delà de 1, `{{ item }}` est une liste de ce nombre d’éléments : 100 au plus. |
| Si un élément échoue (`onItemError`) | `stop` (par défaut) : la boucle échoue au premier élément en échec. `continue` : l’élément reçoit `{ "error": { "step", "message", "code" } }` dans les résultats, et la boucle continue. |
| Délai maximal (`timeoutSeconds`) | Une heure par défaut : au-delà, plus aucun tour ne part et la boucle échoue. |

La sortie de la boucle est la liste des résultats, dans l’ordre des éléments : la sortie de la dernière étape du tour, ou `{ "<nom>": sortie }` si plusieurs étapes terminent le tour. Une étape du corps garde, dans l’historique, la liste de ses sorties, élément par élément.

> **Les limites d’une boucle**
> 1 000 éléments au plus (filtre ou pagine avant). Dans le corps : la logique, les fonctions, les appelables, les e-mails, les actions de connexion et l’étape PostgreSQL sur la base du projet ; pas d’autre étape en conteneur, pas de boucle dans une boucle, pas d’écriture dans le Stockage. Seule la sortie « chaque » mène au corps, et le corps ne mène nulle part ailleurs. Un engine redémarré pendant une boucle la reprend depuis le premier élément : préfère des étapes qui supportent d’être rejouées.

Dans les journaux, chaque tour a sa ligne avec `flow`, `run_id`, `step` et `index` (le rang de l’élément, aussi nommé `iteration`) : `poad logs flows flow=relances step=pour_chaque`, et un seul tour avec `index=2` (engine 0.93.124, CLI 2.81.77). Un élément en échec ajoute `body_step`, l’étape du corps qui a échoué. Jamais la valeur des éléments ni un secret.

## Suivre une exécution

L’écran Flows garde l’historique. En choisissant une exécution, le graphe se colore étape par étape, et chaque étape montre ce qu’elle a reçu, ce qu’elle a rendu et la sortie de son conteneur.

« Annuler » arrête l’exécution tout de suite : l’étape en cours passe en échec, son conteneur est stoppé, et les étapes suivantes ne partent pas.

```bash
poad flow run traiter-dossier input=entree.json
poad logs flows flow=traiter-dossier since=15m
```

| Réglage d’une étape | Effet |
| --- | --- |
| Nouvelles tentatives | Nombre d’essais après un échec, et délai entre deux. |
| Délai maximal | Au-delà, l’étape échoue. |
| En cas d’échec | Arrêter le flow, ou continuer quand même. |

> **Une source qui ne s’arrête jamais**
> Un fil GTFS-RT toutes les 30 s ou un WebSocket ne passe pas par un flow : c’est un [flux temps réel](https://docs.poad.io/0.93/fr/flux-temps-reel/), qui reste connecté et écrit dans une table à chaque message.

## Tester un brouillon

Dans l’éditeur, « Tester » lance le brouillon tel qu’il est affiché, sans l’enregistrer : aucun fichier écrit, aucune version créée. L’historique marque l’exécution « brouillon », et la version d’où partait le brouillon reste dans son infobulle. La sortie du test s’affiche en haut des réglages de l’étape. « Enregistrer » reste le seul geste qui crée une version. Par l’API : `POST /flows/v1/flows/<nom>/run` avec `{ "definition": … }` ; par le MCP : `flow_start` avec `definition`.

Les clés d’un objet écrit dans le flow (les valeurs d’un « Définir », par exemple) gardent l’ordre dans lequel tu les as saisies : l’éditeur et le MCP relisent le fichier `poad/flows/<nom>.json` tel qu’il est écrit.

## L’assistant IA dans l’éditeur

En plein écran, la barre de la console disparaît : l’éditeur a son propre bouton **Assistant**, au bout de sa barre, après « Enregistrer ». `⌘ J` (Mac) ou `Ctrl+J` l’ouvre et le ferme. Le panneau s’ouvre à droite et pousse le graphe : rien n’est caché.

La puce **Flow · <nom>** rappelle de quoi il parle : il reçoit le flow ouvert (étapes, liens, problèmes signalés, étape choisie, exécution affichée) et lit le reste du projet par le MCP, en lecture seule (flows, exécutions, connecteurs, journaux).

- Il ne change rien tout seul : un ajout ou une correction arrive en **proposition**, avec « Appliquer », « Voir sur le graphe » et « Ignorer ».
- « Appliquer » pose le changement dans le **brouillon**, comme une modification à la main : « Annuler » (ou ⌘ Z) le retire, « Tester » l’essaie, « Enregistrer » crée la version.
- Suggestions de départ : ajouter une étape, expliquer une erreur d’exécution, vérifier le flow.

Chaque ouverture et fermeture du panneau écrit une ligne au puits, avec l’écran, le flow et la façon (bouton, raccourci), jamais le texte écrit :

```bash
poad logs meta grep=assistant since=1h      # assistant ouvert (flows, docked)…
```

## Dans la console

- Automatisation › Flows
- Automatisation › Services externes
- Livraison › Journaux
