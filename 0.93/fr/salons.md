# Salons

> Un petit serveur qui tient une partie, une discussion ou une séance d’IA, sans code (room.toml) ou en code : un processus par salon, des versions sans coupure, une garde CPU.

*Le joueur demande l’entrée ; poad vérifie ses droits puis le relie directement au processus de son salon.*

- Ton application — poad.rooms.join
- /rooms/v1 — jeton et droits du salon
- Le salon — un processus workerd par salon ouvert
- Les autres joueurs — même salon

Un **salon** est un petit serveur de ton projet qui tient un moment partagé : une partie, une discussion, une séance d’IA. Les joueurs s’y connectent en WebSocket ; le salon reçoit leurs messages, garde l’état qui fait foi et leur envoie ce qu’ils doivent voir. Là où le [temps réel](https://docs.poad.io/0.93/fr/temps-reel/) relaie des messages entre navigateurs, le salon **décide** : il valide une entrée, fait avancer une partie, compte les points. Il s’écrit **sans code**, dans un fichier `room.toml`, ou en code.

Chaque salon ouvert tourne dans **son propre processus** workerd (le moteur de Cloudflare Workers), séparé de celui des [fonctions](https://docs.poad.io/0.93/fr/fonctions/) : une boucle qui tourne mal dans un salon ne gèle ni les autres salons ni tes fonctions.

> **Tu viens de Cloudflare ?**
> Un salon est un Durable Object : même classe, même API d’hibernation (`this.ctx.acceptWebSocket`, `webSocketMessage`, `webSocketClose`), même `this.ctx.storage`. Un salon ouvert est une instance, nommée par l’identifiant de l’adresse.

## Sans code : room.toml

Un salon sans code est un seul fichier, `poad/rooms/<nom>/room.toml` : un **état** partagé, des **événements** et, pour chacun, une liste d’**actions**. Ce sont les actions des pages de tes [applications](https://docs.poad.io/0.93/fr/applications/), dans le même format, avec les mêmes formules `{{ }}` ; poad les fait tourner avec le même moteur. Exemple complet : un morpion à deux.

```toml
create = "anon"       # qui ouvre une partie
join = "anon"         # qui la rejoint
max_players = 2
empty_timeout = 10    # secondes sans joueur avant l'arrêt

# L'état partagé : les champs d'un store Local
[[state]]
field = "grille"
type = "json"
default = ["", "", "", "", "", "", "", "", ""]

[[state]]
field = "tour"
type = "enum"
options = [{ value = "X", label = "X" }, { value = "O", label = "O" }]
default = "X"

[[state]]
field = "statut"
type = "enum"
options = [{ value = "attente", label = "En attente" }, { value = "en_cours", label = "En cours" }, { value = "fini", label = "Finie" }]
default = "attente"

[[state]]
field = "joueur_x"
type = "text"

[[state]]
field = "joueur_o"
type = "text"

[[state]]
field = "gagnant"
type = "text"

[[state]]
field = "jouees"
type = "json"
default = []

[[state]]
field = "coups"
type = "integer"
default = 0

# Les parties finies, gardées dans une table (le RLS s'applique)
[stores.parties]
source = "table"
table = "parties"

[on]
# Arrivée : le premier joue X, le second O, puis la partie commence
join = [
  { if = "= not state.joueur_x", then = [
    { store = "state", method = "setField", field = "joueur_x", value = "{{ player.ref }}" },
  ], else = [
    { store = "state", method = "set", values = { joueur_o = "{{ player.ref }}", statut = "en_cours" } },
  ] },
  { room = "send", to = "all", type = "etat", data = "{{ state.current }}" },
]
# Départ : la partie s'arrête, l'autre joueur est prévenu
leave = [
  { store = "state", method = "setField", field = "statut", value = "fini" },
  { room = "send", to = "others", type = "parti", data = "{{ player.ref }}" },
]
# Arrêt : la partie est écrite dans la table si on a joué
stop = [
  { if = "= state.coups > 0", then = [
    { store = "parties", method = "insert", args = [{ salon = "{{ room.id }}", gagnant = "{{ state.gagnant }}", coups = "{{ state.coups }}" }] },
    { store = "parties", method = "save" },
  ] },
]

# Message « jouer » { "type": "jouer", "data": { "case": 0..8 } }
[[on.message]]
type = "jouer"
actions = [
  { if = "= state.statut != 'en_cours'", then = [{ ui = "cancelOperation", message = "La partie n'a pas commencé ou elle est finie." }] },
  { if = "= player.ref != if(state.tour = 'X', state.joueur_x, state.joueur_o)", then = [{ ui = "cancelOperation", message = "Ce n'est pas votre tour." }] },
  { if = "= contains(state.jouees, message.data.case)", then = [{ ui = "cancelOperation", message = "Cette case est déjà prise." }] },
  { store = "state", method = "setField", field = "grille.{{ message.data.case }}", value = "{{ state.tour }}" },
  { store = "state", method = "set", values = { jouees = { op = "append", value = "{{ message.data.case }}" }, coups = { op = "inc" }, tour = "{{ = if(state.tour = 'X', 'O', 'X') }}" } },
  { call = "morpion.gagnant", args = { grille = "{{ state.grille }}" }, result = "state.gagnant" },
  { when = "{{ state.gagnant }}", store = "state", method = "setField", field = "statut", value = "fini" },
  { room = "send", to = "all", type = "etat", data = "{{ state.current }}" },
]

# Message « abandon » : la partie s'arrête
[[on.message]]
type = "abandon"
actions = [{ room = "stop" }]
```

```typescript
// poad/functions/_callable/morpion.ts : le gagnant d’une grille
import { callable, t } from '@poadio/functions';

const LIGNES = [[0, 1, 2], [3, 4, 5], [6, 7, 8], [0, 3, 6], [1, 4, 7], [2, 5, 8], [0, 4, 8], [2, 4, 6]];

export const gagnant = callable({
  args: t.object({ grille: t.array(t.string()) }),
  roles: ['anon', 'authenticated'],
  async handler({ grille }) {
    for (const [a, b, c] of LIGNES) if (grille[a] && grille[a] === grille[b] && grille[a] === grille[c]) return grille[a];
    return grille.every(Boolean) ? 'nul' : '';
  },
});
```

| Clé | Ce que c’est |
| --- | --- |
| `create`, `join`, `max_players` | qui ouvre, qui rejoint, combien de joueurs (voir plus bas) |
| `empty_timeout` | secondes sans joueur avant l’arrêt, que le salon ait démarré seul ou par Démarrer ; `0` : jamais tout seul (seulement Arrêter) |
| `auto_start` | `true` (défaut) : la première arrivée ouvre la partie ; `false` : seul Démarrer l’ouvre, une arrivée avant est refusée (« Cette partie n’a pas encore commencé… ») |
| `sync_state`, `sync_rate` | l’état part tout seul aux joueurs (défaut `true`), `sync_rate` envois par seconde au plus (défaut 20) ; voir « L’état synchronisé » |
| `[[state]]` | l’état partagé : les champs d’un store Local (`field`, `type`, `default`, `options`). Il disparaît à l’arrêt : écris dans une table ce qui doit rester |
| `[stores.<nom>]` | une table du projet (`source = "table"`) : lire, créer, modifier, supprimer, avec le **jeton du salon**, sous ses règles d’accès (RLS) |
| `[timers.<nom>]` | une minuterie : `interval` (ms), `enabled` |
| `[on]` `start`, `join`, `leave`, `stop` | démarrage, arrivée d’un joueur, départ, arrêt |
| `[[on.message]]` | un message `{ "type", "data" }` reçu, par `type` (`"*"` : les autres) |
| `[[on.timer]]` | une minuterie qui sonne |

| Action | Effet |
| --- | --- |
| `{ room = "send", to, type, data }` | envoyer à `"all"`, `"others"`, `"player"` (le joueur de l’événement) ou à un joueur par sa référence |
| `{ ui = "cancelOperation", message }` | refuser le message, ou l’arrivée **avant** que le joueur entre ; le joueur reçoit `{ "poad": "refused", "message" }` (arrivée : `{ "poad": "refused", "event": "join", "code", "message" }`, puis le salon ferme la connexion) |
| `{ ui = "timer", timer, command }` | programmer une minuterie (start, stop…) |
| `{ room = "stop" }` | arrêter le salon |
| les actions des pages | écrire l’état (`store = "state"`), une table, appeler une fonction, un appelable, un flow, Si / Sinon… |

Dans les formules : `state` (l’état), `player` (le joueur de l’événement : `ref`, `key`, `user_id`, `role`), `players` (les présents), `message` (`type`, `data`), `timer`, `room` (`name`, `id`). Un `room.toml` faux est refusé à l’enregistrement, avec le chemin de chaque erreur ; l’assistant le vérifie avant d’écrire (`room_validate`, schéma `room_schema`). Un message illisible ou d’un type inconnu revient au joueur en `{ "poad": "error" }`.

### L’arrivée : refusée avant d’entrer

L’événement `join` passe **avant** que le joueur entre. S’il le refuse (« Refuser »), le joueur n’entre jamais : il reçoit `room_join_refused` avec ton message (dans client-js : `ready` rejetée, `on('error')`), il n’est pas compté, les autres ne le voient pas, l’état revient tel qu’avant et ce que l’arrivée a envoyé ne part pas. Une écriture en table déjà faite, elle, reste : refuse d’abord. Admis, le joueur reçoit l’état complet, puis ce que son arrivée a envoyé.

### L’état synchronisé

Par défaut (`sync_state = true`), l’état part tout seul, sans action Envoyer : **complet** à l’arrivée, puis, après chaque événement qui le change, ses **différences** : les champs de premier niveau changés (un champ retiré vaut `null`). Au plus `sync_rate` envois par seconde (20 par défaut) : les changements entre deux envois partent ensemble. `v` croît d’un à chaque envoi. Envoyer reste pour les événements ponctuels (« c’est votre tour », un son…). Dans l’application (client-js 0.11.2) : `salon.on('state', (etat) => …)` à chaque envoi, `salon.state()` pour le dernier état reçu.

```json
{ "poad": "state", "v": 0, "full": { "grille": ["", "", "", "", "", "", "", "", ""], "tour": "X", "statut": "attente", … } }
{ "poad": "state", "v": 1, "patch": { "statut": "en_cours", "joueur_o": "4n920eeo" } }
```

### Écrire en base : le jeton du salon

Un salon écrit avec **son propre jeton** : rôle `authenticated`, avec `room` (son nom) et `room_id`, signé par poad avec la clé du projet, renouvelé tout seul, jamais `service_role`. Tes règles d’accès (RLS) s’appliquent donc toujours, et une politique peut viser un salon par son nom : `(select auth.jwt() ->> 'room')`. Dans la console, l’éditeur de politiques propose le modèle **Écrit par un salon** ; l’assistant le fait avec `db_manage_policy` et `room`.

```sql
create policy "parties: écrit par le salon morpion" on public.parties
  for insert to authenticated
  with check ((select auth.jwt() ->> 'room') = 'morpion');
```

Pour la tester, `act_as_role` de [poad test](https://docs.poad.io/0.93/fr/tests/) prend les revendications d’un salon comme celles de tout jeton. Un refus du RLS pendant une action de salon s’écrit au puits (`room_action`, `result=refused`, `error_code=42501`), jamais la ligne refusée.

```sql
-- poad/tests/parties_salon.sql (poad test)
select act_as_role('authenticated', '{"room":"morpion","room_id":"t1"}');
select lives_ok($$insert into public.parties (salon, coups) values ('t1', 3)$$, 'le salon morpion écrit');

select act_as_anon();
select throws_ok($$insert into public.parties (salon, coups) values ('t2', 3)$$, '42501', null, 'la clé anon ne peut pas');
```

## Démarrer, arrêter

Un salon **démarre** à la première arrivée, ou quand on le démarre ; il **s’arrête** quand il est vide depuis `empty_timeout`, par l’action Arrêter le salon, ou quand on l’arrête. À l’arrêt, l’événement `stop` passe, puis chaque joueur est déconnecté avec « La partie est terminée. ». Démarrer et Arrêter demandent le droit `create`. Avec `auto_start = false`, seul Démarrer ouvre une partie. Avec `empty_timeout = 0`, le salon ne s’arrête jamais tout seul.

```typescript
// Depuis une fonction ou un appelable (et donc un flow, étape « call »)
await poad.fetch('/rooms/v1/morpion/partie-42/start', { method: 'POST' }); // { started: true, created: true }
await poad.fetch('/rooms/v1/morpion/partie-42/stop', { method: 'POST' });  // { stopped: true }
```

## Actions · Code

Quand le sans-code ne suffit plus, l’onglet **Code** (assistant : `room_to_code`, retour par `room_to_actions`) écrit un `index.ts` équivalent et lisible, commenté dans ta langue ; `room.toml` ne garde que ses règles, `sync_state` et `sync_rate` compris. C’est à sens unique : on ne revient pas du code au sans-code. Le code garde les formules et leur moteur (`roomValue`, `roomTest` de `@poadio/functions`). La classe écrite étend `PoadRoom` (plus bas) : l’arrivée devient `onAdmit`, chaque méthode d’un store de table (lire, créer, modifier, supprimer, enregistrer) devient `stores.<nom>.<méthode>(…)`, sous le jeton du salon.

## En code

Un salon en code est un dossier de `poad/rooms` : `poad/rooms/<nom>/index.ts` exporte par défaut une classe. Il est construit dès que tu enregistres, comme une fonction ; il se versionne avec le reste du projet dans git et part avec `poad deploy`. Nous te conseillons d’étendre **`PoadRoom`** de `@poadio/functions` : un événement à la fois dans l’ordre d’arrivée, `onAdmit(player)` avant l’admission (`return this.refuse(motif)`), `onMessage(player, { type, data }, ws)`, `syncState()` pour l’état synchronisé (envoyé selon `sync_state` et `sync_rate` de `room.toml`, la même règle que sans code), `startTimer` / `stopTimer` / `onTimer`, `roomStores` et `roomClient` sous le jeton du salon. Un `DurableObject` brut reste possible pour les cas extrêmes (ton propre protocole de trames, des dizaines d’états par seconde : l’exemple suivant et les exemples « jeu » et « discussion » plus bas), sans ces garanties ; poad appelle alors, si elles existent : `onStart()`, `onJoin(player, ws)`, `onLeave(player)`, `onStop(reason)`.

```typescript
// poad/rooms/morpion/index.ts (extrait de l’onglet Code)
import { PoadRoom, roomSave, roomSend, roomStores, type RoomPlayer } from '@poadio/functions';

const state = { joueur_x: null as string | null, joueur_o: null as string | null, coups: 0 };
let stores: Record<string, any>;

export default class Room extends PoadRoom {
  constructor(ctx: any, env: Record<string, string>) {
    super(ctx, env);
    stores ??= roomStores(env, { parties: { source: 'table', table: 'parties' } });
  }

  // l'état part tout seul aux joueurs
  protected syncState() {
    return state;
  }

  // avant l'admission : refuser, il n'entre jamais
  async onAdmit(player: RoomPlayer) {
    if (state.joueur_o) return this.refuse('La partie est complète.');
    if (!state.joueur_x) state.joueur_x = player.ref;
    else state.joueur_o = player.ref;
  }

  // un événement à la fois, dans l'ordre d'arrivée
  async onMessage(player: RoomPlayer, message: { type: string; data: any }, ws: WebSocket) {
    if (message.type !== 'jouer') return super.onMessage(player, message, ws);
    state.coups++;
    roomSend('all', 'coup', message.data, player);
  }

  async onStop() {
    stores.parties.insert({ salon: 'morpion', coups: state.coups });
    await roomSave(stores.parties); // sous le jeton du salon : le RLS s'applique
  }
}
```

```typescript
// poad/rooms/pong/index.ts
import { DurableObject } from 'cloudflare:workers';

export default class Pong extends DurableObject {
  async fetch(request: Request): Promise<Response> {
    const { 0: client, 1: server } = new WebSocketPair();
    this.ctx.acceptWebSocket(server);
    console.log('joueur arrivé, rôle', request.headers.get('x-poad-role'));
    return new Response(null, { status: 101, webSocket: client });
  }

  async webSocketMessage(ws: WebSocket, message: string | ArrayBuffer) {
    // renvoyé à tous les joueurs du salon
    for (const s of this.ctx.getWebSockets()) s.send(message);
  }

  async webSocketClose(ws: WebSocket, code: number) {
    console.log('joueur parti', code);
  }
}
```

| Dans le salon | Ce que c’est |
| --- | --- |
| `this.ctx.acceptWebSocket(server)` | accepte un joueur ; poad le voit (présence, compteurs). Accepte toujours ainsi, jamais par `server.accept()` |
| `webSocketMessage(ws, message)` | un message d’un joueur |
| `webSocketClose(ws, code)` | un joueur est parti |
| `this.ctx.getWebSockets()` | les joueurs présents |
| `this.ctx.storage` | l’état gardé (SQLite) : il survit à la fermeture du salon et revient à sa réouverture |
| `x-poad-role`, `x-poad-user` | en-têtes de la requête d’entrée : rôle du jeton (`anon`, `authenticated`…) et identifiant de l’utilisateur, posés par poad, jamais par le client |
| `console.log` | part au [puits de journaux](https://docs.poad.io/0.93/fr/journaux/), avec le salon, la partie et la requête du joueur |
| `env` | les variables du projet, `POAD_URL`, `POAD_ANON_KEY`, `POAD_ROOM_NAME` |

Une exception d’un gestionnaire est écrite au puits (`event=room_error`) sans arrêter la partie.

## Qui ouvre, qui rejoint

`room.toml`, à côté du code, dit qui peut **ouvrir** un salon (le premier joueur d’un identifiant encore fermé) et qui peut le **rejoindre**. Le jeton est vérifié par poad, avec les mêmes clés que le reste du projet ; un refus est lisible.

```toml
# poad/rooms/pong/room.toml (facultatif : ces valeurs sont les défauts)
create = "authenticated"   # qui ouvre un salon : anon, authenticated, service_role ou une liste de rôles
join = "anon"              # qui rejoint un salon ouvert
max_players = 100          # au-delà : room_full
```

| Valeur | Qui |
| --- | --- |
| `"anon"` | toute personne qui a la clé du projet |
| `"authenticated"` | un utilisateur connecté |
| `"service_role"` | le serveur seulement |
| `["admin", "arbitre"]` | ces rôles (et service_role) |

## Rejoindre un salon

Côté application, `poad.rooms.join(nom, id)` de `@poadio/client-js` ouvre la connexion, ajoute le jeton de la session (ou la clé) et se reconnecte seul. L’identifiant (`partie-42`) est choisi par l’application : 1 à 64 caractères parmi lettres, chiffres, `_` et `-`.

```typescript
import { createClient } from '@poadio/client-js';

const poad = createClient(POAD_URL, ANON_KEY);

// «le salon « pong » numéro « partie-42 » : ouvert s'il ne l'est pas (droit create), rejoint sinon (droit join)|room "pong" number "partie-42": opened if it is not (create right), joined otherwise (join right)»
const salon = poad.rooms.join('pong', 'partie-42', { presence: { key: user.id }, params: { niveau: 'facile' } });

salon.on('message', (m) => jouer(m));                          // ce que le code du salon envoie
salon.on('presence', { event: 'join' }, ({ key }) => arrive(key));
salon.on('presence', { event: 'leave' }, ({ key }) => part(key));
salon.on('error', (e) => montrer(e.message));                   // e.code : room_full, room_cpu_exceeded…

salon.send({ t: 'raquette', y: 120 });   // objet envoyé en JSON ; une chaîne ou un ArrayBuffer tels quels
salon.track({ nom: 'Alice' });              // ce que les autres voient de toi
salon.leave();
```

La **présence** a la même forme que celle du [temps réel](https://docs.poad.io/0.93/fr/temps-reel/) : chaque joueur accepté est présent (`ref`, `key`, `user_id`, `meta`) ; `track` change ce que les autres voient de lui, `presenceState()` donne les présents par clé. Ces échanges sont faits par poad : ils n’arrivent jamais au code du salon.

| Code | Quand |
| --- | --- |
| `room_not_found` | aucun salon de ce nom dans `poad/rooms` |
| `room_create_forbidden` | le salon est fermé et ce rôle ne peut pas l’ouvrir (`create`) |
| `room_join_forbidden` | le salon est ouvert et ce rôle ne peut pas le rejoindre (`join`) |
| `room_full` | `max_players` atteint |
| `room_join_refused` | l’événement Arrivée du salon a refusé le joueur ; le message est le vôtre |
| `room_message_refused` | un message refusé par « Refuser » ; le motif est le vôtre, le joueur reste dans le salon |
| `room_rate_limited` | trop d’arrivées refusées depuis ta connexion en peu de temps (10 sur 10 s) : réessaie dans quelques secondes ; la partie des autres n’est pas dérangée |
| `room_busy` | trop de joueurs essaient d’entrer en même temps (plus de 256 en attente) : réessaie dans quelques secondes |
| `room_not_started` | `auto_start = false` et la partie n’a pas été démarrée |
| `room_cpu_exceeded` | le salon a gardé le processeur trop longtemps : il a été arrêté (voir la garde CPU) |
| `rooms_limit` | trop de salons ouverts sur ce projet |
| `token_other_branch` | le jeton vient d’une autre branche et le renouvellement de la session a échoué : `room.ready` est rejetée |

Un joueur dont le jeton vient d’une autre branche reçoit `401 { error: { code: "token_other_branch" } }`. `poad.rooms.join` renouvelle alors la session une fois, puis se reconnecte tout seul. Si le renouvellement échoue, `room.ready` est rejetée avec ce code.

## Dans une page : le store Salon

Une page dessinée dans poad lit un salon par un **store de source Salon** — le même store que pour une table, pas une notion à part. Sa fiche est l’**état partagé** du salon, à jour à chaque changement ; un texte lié à `{{ partie.tour }}` suit la partie sans rien écrire. Le salon reste maître de son état : la page lui envoie des messages, il décide.

```json
{
  "source": "room",
  "room": "morpion",
  "key": "{{ route.params.id }}",
  "fields": [
    {
      "field": "grille",
      "type": "json"
    },
    {
      "field": "tour",
      "type": "text"
    },
    {
      "field": "statut",
      "type": "text"
    }
  ]
}
```

**Partie** (`key`) : l’identifiant de la partie, souvent `{{ route.params.id }}` (page `/morpion/:id`). Quand l’adresse change, le store quitte la partie et rejoint la nouvelle. Les **champs** sont repris des `[[state]]` de `room.toml` quand tu choisis le salon. **Enregistrer** (facultatif, `write.message`) : « Enregistrer » envoie les champs modifiés dans un message de ce type ; sans lui, la fiche est en lecture seule.

```javascript
{ "store": "partie", "method": "send", "type": "jouer", "data": { "case": 4 } }

// en code, dans une fonction de la page
await stores.partie.send('jouer', { case: 4 });
```

| Événement du store | Quand | Ce qu’il reçoit |
| --- | --- | --- |
| Joueur arrivé (`playerJoin`) | un joueur entre | `event.player`, `event.players` |
| Joueur parti (`playerLeave`) | un joueur sort | `event.player`, `event.players` |
| Message reçu (`message`, ou `message:etat` pour un type) | le salon envoie un message | `event.type`, `event.data` |
| Message refusé (`refused`) | le salon refuse un envoi (« Refuser ») | `event.message` : le motif du salon |
| Liaison perdue · rétablie | coupure du réseau, puis retour | — |

Journaux : `poad logs app room=morpion` montre ce que vivent les pages (`app_room_joined`, `app_room_refused`, `app_room_lost`…) avec le store, le salon et la partie ; jamais l’état ni le contenu d’un message. Assistant (MCP) : `front_get_catalog section=realtime` décrit le store Salon avec un compteur partagé complet.

## Versions : jamais de coupure

Un salon ouvert garde **la version de son code** jusqu’à sa fermeture ; un salon ouvert après un enregistrement ou un déploiement prend la nouvelle. Une partie en cours n’est ni coupée ni dédoublée : il n’y a jamais deux processus pour le même salon. La console montre la version de chaque salon ouvert.

## Garde CPU, fermeture et limites

- **Garde CPU** : poad écoute le battement de chaque salon. Un salon qui ne répond plus depuis `POAD_FUNCTIONS_ROOMS_CPU_MS` (1 500 ms par défaut), une boucle sans fin par exemple, est arrêté seul : ses joueurs reçoivent `room_cpu_exceeded` avec un message lisible, une ligne part au puits, les autres salons et les fonctions continuent.
- **Fermeture** : sans joueur depuis 30 s, le processus d’un salon s’arrête ; ce qui est dans `this.ctx.storage` reste et revient à la réouverture du même identifiant.
- **Limites** : salons ouverts à la fois par projet, 50 en local et 20 sur poad.io en offre gratuite (`POAD_FUNCTIONS_ROOMS_MAX`) ; au-delà, un nouveau salon est refusé au joueur avec `room_limit_reached` (une partie déjà ouverte se rejoint toujours, un salon vide se ferme après 30 s) ; 4 Ko par état de présence (`track`).

## Exemple : un jeu

Le serveur fait foi : les joueurs n’envoient que des **intentions**, le salon les applique à chaque tick (30 par seconde) et envoie l’état à tous. Le client lisse les positions entre deux états avec `createInterpolator`.

```typescript
// poad/rooms/points/index.ts : chaque joueur est un point sur une grille de 64 × 64
import { DurableObject } from 'cloudflare:workers';

const TAILLE = 64;
type Joueur = { id: number; x: number; y: number; seq: number; dx: number; dy: number };

export default class Points extends DurableObject {
  joueurs = new Map<WebSocket, Joueur>();
  prochain = 1;
  tick = 0;
  minuteur: ReturnType<typeof setInterval> | null = null;

  async fetch(request: Request): Promise<Response> {
    const { 0: client, 1: server } = new WebSocketPair();
    this.ctx.acceptWebSocket(server); // poad voit le joueur : présence, compteurs
    const j: Joueur = { id: this.prochain++, x: Math.floor(Math.random() * TAILLE), y: Math.floor(Math.random() * TAILLE), seq: 0, dx: 0, dy: 0 };
    this.joueurs.set(server, j);
    server.send(JSON.stringify({ t: 'bonjour', id: j.id, taille: TAILLE }));
    // 30 états par seconde, tant qu'il y a des joueurs
    this.minuteur ??= setInterval(() => this.pas(), 1000 / 30);
    return new Response(null, { status: 101, webSocket: client });
  }

  pas() {
    this.tick++;
    const etat: number[] = [];
    for (const j of this.joueurs.values()) {
      // le serveur décide : une entrée par joueur et par tick, bornée à la grille
      j.x = Math.min(TAILLE - 1, Math.max(0, j.x + j.dx));
      j.y = Math.min(TAILLE - 1, Math.max(0, j.y + j.dy));
      j.dx = j.dy = 0;
      etat.push(j.id, j.x, j.y, j.seq);
    }
    const message = JSON.stringify({ t: 'etat', tick: this.tick, p: etat });
    for (const ws of this.joueurs.keys()) ws.send(message);
  }

  async webSocketMessage(ws: WebSocket, brut: string | ArrayBuffer) {
    const j = this.joueurs.get(ws);
    if (!j || typeof brut !== 'string' || brut.length > 200) return;
    const m = JSON.parse(brut);
    // une intention, jamais une position : { t: 'in', seq, dx, dy } avec dx, dy ∈ {-1, 0, 1}
    if (m.t === 'in' && m.seq > j.seq && [-1, 0, 1].includes(m.dx) && [-1, 0, 1].includes(m.dy)) {
      j.seq = m.seq;
      j.dx = m.dx;
      j.dy = m.dy;
    }
  }

  async webSocketClose(ws: WebSocket) {
    this.joueurs.delete(ws);
    if (!this.joueurs.size && this.minuteur) {
      clearInterval(this.minuteur);
      this.minuteur = null;
      console.log(`partie terminée après ${this.tick} ticks`);
    }
  }
}
```

```toml
# poad/rooms/points/room.toml
create = "anon"     # toute personne qui a la clé du projet ouvre une partie
join = "anon"
max_players = 8
```

```typescript
import { createClient, createInterpolator } from '@poadio/client-js';

const poad = createClient(POAD_URL, ANON_KEY);
const salon = poad.rooms.join('points', 'partie-42');

// positions lissées entre deux états du serveur (30 par seconde)
const lisse = createInterpolator<Record<string, { x: number; y: number }>>({ delayMs: 100 });
let seq = 0;

salon.on('message', (m) => {
  if (m.t !== 'etat') return;
  const joueurs: Record<string, { x: number; y: number }> = {};
  for (let i = 0; i < m.p.length; i += 4) joueurs[m.p[i]] = { x: m.p[i + 1], y: m.p[i + 2] };
  lisse.push(joueurs);
});

addEventListener('keydown', (e) => {
  const d = { ArrowLeft: [-1, 0], ArrowRight: [1, 0], ArrowUp: [0, -1], ArrowDown: [0, 1] }[e.key];
  if (d) salon.send({ t: 'in', seq: ++seq, dx: d[0], dy: d[1] });
});

const dessiner = () => {
  for (const [id, p] of Object.entries(lisse.at() ?? {})) tracer(id, p.x, p.y);
  requestAnimationFrame(dessiner);
};
dessiner();
```

`createInterpolator({ delayMs })` garde les derniers états reçus et rend, à chaque image (`at()`), l’état interpolé `delayMs` ms dans le passé : le mouvement reste fluide même si un état arrive en retard.

## Exemple : une discussion

Les messages sont gardés dans `this.ctx.storage` (les 50 derniers, renvoyés à chaque entrée) ; « qui écrit » passe par la présence, sans rien garder.

```typescript
// poad/rooms/discussion/index.ts : messages d'une salle de discussion, gardés (50 derniers)
import { DurableObject } from 'cloudflare:workers';

type Message = { de: string | null; texte: string; a: string };

export default class Discussion extends DurableObject {
  async fetch(request: Request): Promise<Response> {
    const { 0: client, 1: server } = new WebSocketPair();
    // x-poad-user : l'utilisateur connecté, posé par poad (jamais par le client)
    this.ctx.acceptWebSocket(server, [request.headers.get('x-poad-user') ?? 'anonyme']);
    const historique = (await this.ctx.storage.get<Message[]>('historique')) ?? [];
    server.send(JSON.stringify({ t: 'historique', messages: historique }));
    return new Response(null, { status: 101, webSocket: client });
  }

  async webSocketMessage(ws: WebSocket, brut: string | ArrayBuffer) {
    const m = JSON.parse(String(brut));
    if (m.t !== 'message' || typeof m.texte !== 'string' || !m.texte.trim()) return;
    const message: Message = { de: this.ctx.getTags(ws)[0] ?? null, texte: m.texte.slice(0, 2000), a: new Date().toISOString() };
    const historique = [...((await this.ctx.storage.get<Message[]>('historique')) ?? []), message].slice(-50);
    await this.ctx.storage.put('historique', historique);
    for (const s of this.ctx.getWebSockets()) s.send(JSON.stringify({ t: 'message', message }));
  }
}
```

```toml
# poad/rooms/discussion/room.toml
create = "authenticated"   # seul un utilisateur connecté ouvre une salle
join = "authenticated"
max_players = 50
```

```typescript
const salle = poad.rooms.join('discussion', 'equipe-produit', { presence: { key: user.id } });

salle.on('message', (m) => {
  if (m.t === 'historique') afficher(m.messages);
  if (m.t === 'message') ajouter(m.message);
});

// «« qui écrit » : un état de présence, vu de tous, jamais gardé|"who is typing": a presence state, seen by all, never kept»
salle.on('presence', { event: 'sync' }, () => {
  const ecrivent = Object.values(salle.presenceState()).flat().filter((p) => p.ecrit);
  montrerQuiEcrit(ecrivent.map((p) => p.nom));
});

champ.addEventListener('input', () => salle.track({ nom: user.nom, ecrit: champ.value.length > 0 }));
envoyer.addEventListener('click', () => {
  salle.send({ t: 'message', texte: champ.value });
  champ.value = '';
  salle.track({ nom: user.nom, ecrit: false });
});
```

## Voir, comprendre

Console : **Automatisation › Salons** (juste après Canaux) : **Nouveau salon** crée un salon sans code (un champ d’état, un événement) et ouvre sa fiche ; un gabarit (compteur partagé…) ou un salon en code (classe PoadRoom) restent possibles. L’écran liste les **Salons** (mode, état, droits ; un clic ouvre la fiche, **Supprimer** efface le dossier et termine ses parties ouvertes) et les **Parties ouvertes** : joueurs, messages par seconde, processeur, mémoire, version, journaux ; une partie peut y être fermée. La fiche d’un salon sans code se remplit par onglets — Règles, État partagé, Événements, Minuteries, Tables — et montre room.toml en lecture (Fichier) ; les onglets **Actions · Code** en font un index.ts, et on revient aux actions tant que le code n’a pas changé (le salon reste sinon en code, sans rien perdre). Un salon, c’est un serveur de partie : il tient l’état, applique les règles et décide ; pour la simple diffusion et la présence entre clients, sans serveur, vois [Automatisation › Canaux](https://docs.poad.io/0.93/fr/temps-reel/).

Journaux : tout part au puits, sous le service `rooms` : ouverture, entrée et sortie des joueurs, fermeture, refus, erreurs, garde CPU et le `console.log` du salon. Un salon sans code écrit une ligne par événement et par action (`room_event`, `action`, résultat, durée). Jamais de jeton ni de contenu de message.

```bash
poad logs rooms                          # tous les salons
poad logs rooms room=pong                # un type de salon
poad logs rooms room_id=partie-42        # une partie
poad logs rooms room_event=message       # les messages traités (sans code)
poad logs rooms event=room_cpu_exceeded  # les salons arrêtés par la garde CPU
poad logs rooms -f                       # en direct
```

Assistant (MCP) : `rooms_list` (salons déclarés et ouverts), `room_status`, `room_create` (un nouveau salon, sans code ou depuis un gabarit de poadio/templates comme le compteur partagé), `room_validate` et `room_schema` (vérifier un `room.toml`), `room_start` et `room_stop`, `room_to_code`, `room_read_file` et `room_write_file`, `room_delete` (supprime le salon ; ses parties ouvertes se terminent), `room_close`, `room_logs`.

## Mesures

Banc de référence (engine 0.93.130, un Mac M-series sous Docker Desktop) : le salon de jeu de l’exemple, 4 joueurs par salon, 30 états par seconde vers chacun, 20 s.

**100 salons × 4 joueurs** : 400 connexions sur 400, aucune perdue ; aller-retour médian 19 ms, p99 35 à 44 ms selon le passage ; un salon de jeu ouvre en ~20 ms.

**200 salons × 4 joueurs** : 800 connexions sur 800, p99 63 ms. Une boucle sans fin dans un salon : arrêté seul après 1,5 s, les autres salons et les fonctions n’ont pas ralenti.
