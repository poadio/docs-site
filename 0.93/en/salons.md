# Rooms

> A small server that holds a game, a chat or an AI session, without code (room.toml) or in code: one process per room, versions without a cut, a CPU guard.

*The player asks to enter; poad checks the rights, then links it directly to the process of its room.*

- Your application — poad.rooms.join
- /rooms/v1 — token and room rights
- The room — one workerd process per open room
- The other players — same room

A **room** is a small server of your project that holds a shared moment: a game, a chat, an AI session. Players connect to it over WebSocket; the room receives their messages, keeps the state that counts and sends them what they must see. Where [realtime](https://docs.poad.io/0.93/en/temps-reel/) relays messages between browsers, the room **decides**: it validates an input, moves a game forward, keeps the score. It is written **without code**, in a `room.toml` file, or in code.

Each open room runs in **its own** workerd process (the Cloudflare Workers engine), separate from the one of the [functions](https://docs.poad.io/0.93/en/fonctions/): a loop gone wrong in a room freezes neither the other rooms nor your functions.

> **Coming from Cloudflare?**
> A room is a Durable Object: same class, same hibernation API (`this.ctx.acceptWebSocket`, `webSocketMessage`, `webSocketClose`), same `this.ctx.storage`. An open room is an instance, named by the id of the address.

## No code: room.toml

A no-code room is a single file, `poad/rooms/<name>/room.toml`: a shared **state**, **events** and, for each one, a list of **actions**. They are the actions of the pages of your [applications](https://docs.poad.io/0.93/en/applications/), in the same format, with the same `{{ }}` formulas; poad runs them with the same engine. A complete example: tic-tac-toe for two.

```toml
create = "anon"       # who opens a game
join = "anon"         # who joins it
max_players = 2
empty_timeout = 10    # seconds without a player before the stop

# The shared state: the fields of a Local store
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
options = [{ value = "attente", label = "Waiting" }, { value = "en_cours", label = "Playing" }, { value = "fini", label = "Over" }]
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

# Finished games, kept in a table (RLS applies)
[stores.parties]
source = "table"
table = "parties"

[on]
# Join: the first plays X, the second O, then the game starts
join = [
  { if = "= not state.joueur_x", then = [
    { store = "state", method = "setField", field = "joueur_x", value = "{{ player.ref }}" },
  ], else = [
    { store = "state", method = "set", values = { joueur_o = "{{ player.ref }}", statut = "en_cours" } },
  ] },
  { room = "send", to = "all", type = "etat", data = "{{ state.current }}" },
]
# Leave: the game ends, the other player is told
leave = [
  { store = "state", method = "setField", field = "statut", value = "fini" },
  { room = "send", to = "others", type = "parti", data = "{{ player.ref }}" },
]
# Stop: the game is written to the table if anyone played
stop = [
  { if = "= state.coups > 0", then = [
    { store = "parties", method = "insert", args = [{ salon = "{{ room.id }}", gagnant = "{{ state.gagnant }}", coups = "{{ state.coups }}" }] },
    { store = "parties", method = "save" },
  ] },
]

# Message "jouer" { "type": "jouer", "data": { "case": 0..8 } }
[[on.message]]
type = "jouer"
actions = [
  { if = "= state.statut != 'en_cours'", then = [{ ui = "cancelOperation", message = "The game has not started or it is over." }] },
  { if = "= player.ref != if(state.tour = 'X', state.joueur_x, state.joueur_o)", then = [{ ui = "cancelOperation", message = "It is not your turn." }] },
  { if = "= contains(state.jouees, message.data.case)", then = [{ ui = "cancelOperation", message = "This square is taken." }] },
  { store = "state", method = "setField", field = "grille.{{ message.data.case }}", value = "{{ state.tour }}" },
  { store = "state", method = "set", values = { jouees = { op = "append", value = "{{ message.data.case }}" }, coups = { op = "inc" }, tour = "{{ = if(state.tour = 'X', 'O', 'X') }}" } },
  { call = "morpion.gagnant", args = { grille = "{{ state.grille }}" }, result = "state.gagnant" },
  { when = "{{ state.gagnant }}", store = "state", method = "setField", field = "statut", value = "fini" },
  { room = "send", to = "all", type = "etat", data = "{{ state.current }}" },
]

# Message "abandon": the game stops
[[on.message]]
type = "abandon"
actions = [{ room = "stop" }]
```

```typescript
// poad/functions/_callable/morpion.ts: the winner of a grid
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

| Key | What it is |
| --- | --- |
| `create`, `join`, `max_players` | who opens, who joins, how many players (see below) |
| `empty_timeout` | seconds without players before the room stops, whether it started by itself or with Start; `0`: never by itself (only Stop) |
| `auto_start` | `true` (default): the first join opens the game; `false`: only Start opens it, a join before is refused ("This game has not started yet…") |
| `sync_state`, `sync_rate` | the state reaches the players by itself (default `true`), at most `sync_rate` frames a second (default 20); see "The synchronized state" |
| `[[state]]` | the shared state: the fields of a Local store (`field`, `type`, `default`, `options`). It is gone at the stop: write what must last to a table |
| `[stores.<name>]` | a table of the project (`source = "table"`): read, create, edit, delete, with the **token of the room**, under its access rules (RLS) |
| `[timers.<name>]` | a timer: `interval` (ms), `enabled` |
| `[on]` `start`, `join`, `leave`, `stop` | start, a player joins, leaves, stop |
| `[[on.message]]` | a message `{ "type", "data" }` received, by `type` (`"*"`: the others) |
| `[[on.timer]]` | a timer that rings |

| Action | Effect |
| --- | --- |
| `{ room = "send", to, type, data }` | send to `"all"`, `"others"`, `"player"` (the player of the event) or to a player by reference |
| `{ ui = "cancelOperation", message }` | refuse the message, or the join **before** the player gets in; the player receives `{ "poad": "refused", "message" }` (join: `{ "poad": "refused", "event": "join", "code", "message" }`, then the room closes the connection) |
| `{ ui = "timer", timer, command }` | schedule a timer (start, stop…) |
| `{ room = "stop" }` | stop the room |
| the actions of pages | write the state (`store = "state"`), a table, call a function, a callable, a flow, If / Else… |

In formulas: `state` (the state), `player` (the player of the event: `ref`, `key`, `user_id`, `role`), `players` (those present), `message` (`type`, `data`), `timer`, `room` (`name`, `id`). A wrong `room.toml` is refused when saved, with the path of each error; the assistant checks it before writing (`room_validate`, schema `room_schema`). An unreadable message, or one of an unknown type, comes back to the player as `{ "poad": "error" }`.

### Joining: refused before getting in

The `join` event runs **before** the player gets in. If it refuses (« Refuse »), the player never gets in: they get `room_join_refused` with your message (in client-js: `ready` rejected, `on('error')`), they are not counted, the others do not see them, the state goes back to what it was and what the join sent does not go out. A table write already done stays: refuse first. Once admitted, the player gets the whole state, then what their join sent.

### The synchronized state

By default (`sync_state = true`), the state goes out by itself, without a Send action: **whole** on arrival, then, after each event that changes it, its **differences**: the top-level fields that changed (a removed field is `null`). At most `sync_rate` frames a second (20 by default): the changes between two frames go together. `v` grows by one at each frame. Send stays for one-off events ("your turn", a sound…). In the application (client-js 0.11.2): `salon.on('state', (state) => …)` at each frame, `salon.state()` for the last state received.

```json
{ "poad": "state", "v": 0, "full": { "grille": ["", "", "", "", "", "", "", "", ""], "tour": "X", "statut": "attente", … } }
{ "poad": "state", "v": 1, "patch": { "statut": "en_cours", "joueur_o": "4n920eeo" } }
```

### Writing to the database: the token of the room

A room writes with **its own token**: role `authenticated`, with `room` (its name) and `room_id`, signed by poad with the project key, renewed by itself, never `service_role`. Your access rules (RLS) therefore always apply, and a policy can target a room by its name: `(select auth.jwt() ->> 'room')`. In the console, the policy editor offers the template **Written by a room**; the assistant does it with `db_manage_policy` and `room`.

```sql
create policy "parties: written by the room morpion" on public.parties
  for insert to authenticated
  with check ((select auth.jwt() ->> 'room') = 'morpion');
```

To test it, `act_as_role` of [poad test](https://docs.poad.io/0.93/en/tests/) takes the claims of a room like those of any token. An RLS refusal during a room action is written to the sink (`room_action`, `result=refused`, `error_code=42501`), never the refused row.

```sql
-- poad/tests/parties_room.sql (poad test)
select act_as_role('authenticated', '{"room":"morpion","room_id":"t1"}');
select lives_ok($$insert into public.parties (salon, coups) values ('t1', 3)$$, 'the room morpion writes');

select act_as_anon();
select throws_ok($$insert into public.parties (salon, coups) values ('t2', 3)$$, '42501', null, 'the anon key cannot');
```

## Start, stop

A room **starts** at the first join, or when it is started; it **stops** when it has been empty for `empty_timeout`, with the Stop the room action, or when it is stopped. At the stop, the `stop` event runs, then each player is disconnected with “The game is over.”. Start and Stop need the `create` right. With `auto_start = false`, only Start opens a game. With `empty_timeout = 0`, the room never stops by itself.

```typescript
// From a function or a callable (and so from a flow, "call" step)
await poad.fetch('/rooms/v1/morpion/partie-42/start', { method: 'POST' }); // { started: true, created: true }
await poad.fetch('/rooms/v1/morpion/partie-42/stop', { method: 'POST' });  // { stopped: true }
```

## Actions · Code

When no code is no longer enough, the **Code** tab (assistant: `room_to_code`, back with `room_to_actions`) writes an equivalent, readable `index.ts`, commented in your language; `room.toml` keeps only its rules, `sync_state` and `sync_rate` included. It is one way: there is no going back from code to no code. The code keeps the formulas and their engine (`roomValue`, `roomTest` of `@poadio/functions`). The class it writes extends `PoadRoom` (below): the join becomes `onAdmit`, each method of a table store (read, create, edit, delete, save) becomes `stores.<name>.<method>(…)`, under the token of the room.

## In code

A room in code is a folder of `poad/rooms`: `poad/rooms/<name>/index.ts` exports a class by default. It is built as soon as you save, like a function; it is versioned with the rest of the project in git and goes out with `poad deploy`. We advise extending **`PoadRoom`** of `@poadio/functions`: one event at a time in order, `onAdmit(player)` before admission (`return this.refuse(reason)`), `onMessage(player, { type, data }, ws)`, `syncState()` for the synchronized state (sent according to `sync_state` and `sync_rate` of `room.toml`, the same rule as without code), `startTimer` / `stopTimer` / `onTimer`, `roomStores` and `roomClient` under the token of the room. A raw `DurableObject` is still possible for extreme cases (your own frame protocol, dozens of states per second: the next example and the « game » and « chat » examples below), without these guarantees; poad then calls, when they exist: `onStart()`, `onJoin(player, ws)`, `onLeave(player)`, `onStop(reason)`.

```typescript
// poad/rooms/morpion/index.ts (excerpt from the Code tab)
import { PoadRoom, roomSave, roomSend, roomStores, type RoomPlayer } from '@poadio/functions';

const state = { joueur_x: null as string | null, joueur_o: null as string | null, coups: 0 };
let stores: Record<string, any>;

export default class Room extends PoadRoom {
  constructor(ctx: any, env: Record<string, string>) {
    super(ctx, env);
    stores ??= roomStores(env, { parties: { source: 'table', table: 'parties' } });
  }

  // the state reaches the players by itself
  protected syncState() {
    return state;
  }

  // before admission: refuse, they never get in
  async onAdmit(player: RoomPlayer) {
    if (state.joueur_o) return this.refuse('La partie est complète.');
    if (!state.joueur_x) state.joueur_x = player.ref;
    else state.joueur_o = player.ref;
  }

  // one event at a time, in order
  async onMessage(player: RoomPlayer, message: { type: string; data: any }, ws: WebSocket) {
    if (message.type !== 'jouer') return super.onMessage(player, message, ws);
    state.coups++;
    roomSend('all', 'coup', message.data, player);
  }

  async onStop() {
    stores.parties.insert({ salon: 'morpion', coups: state.coups });
    await roomSave(stores.parties); // under the token of the room: RLS applies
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
    console.log('player joined, role', request.headers.get('x-poad-role'));
    return new Response(null, { status: 101, webSocket: client });
  }

  async webSocketMessage(ws: WebSocket, message: string | ArrayBuffer) {
    // sent back to every player of the room
    for (const s of this.ctx.getWebSockets()) s.send(message);
  }

  async webSocketClose(ws: WebSocket, code: number) {
    console.log('player left', code);
  }
}
```

| In the room | What it is |
| --- | --- |
| `this.ctx.acceptWebSocket(server)` | accepts a player; poad sees it (presence, counters). Always accept this way, never with `server.accept()` |
| `webSocketMessage(ws, message)` | a message from a player |
| `webSocketClose(ws, code)` | a player left |
| `this.ctx.getWebSockets()` | the players present |
| `this.ctx.storage` | the kept state (SQLite): it survives the closing of the room and comes back when it reopens |
| `x-poad-role`, `x-poad-user` | headers of the entry request: role of the token (`anon`, `authenticated`…) and user id, set by poad, never by the client |
| `console.log` | goes to the [log sink](https://docs.poad.io/0.93/en/journaux/), with the room, the game and the request of the player |
| `env` | the project variables, `POAD_URL`, `POAD_ANON_KEY`, `POAD_ROOM_NAME` |

An exception of a handler is written to the sink (`event=room_error`) without stopping the game.

## Who opens, who joins

`room.toml`, next to the code, says who may **open** a room (the first player of an id still closed) and who may **join** it. The token is checked by poad, with the same keys as the rest of the project; a refusal is readable.

```toml
# poad/rooms/pong/room.toml (optional: these values are the defaults)
create = "authenticated"   # who opens a room: anon, authenticated, service_role or a list of roles
join = "anon"              # who joins an open room
max_players = 100          # beyond: room_full
```

| Value | Who |
| --- | --- |
| `"anon"` | anyone with the project key |
| `"authenticated"` | a signed-in user |
| `"service_role"` | the server only |
| `["admin", "arbitre"]` | these roles (and service_role) |

## Joining a room

In the application, `poad.rooms.join(name, id)` of `@poadio/client-js` opens the connection, adds the session token (or the key) and reconnects by itself. The id (`partie-42`) is chosen by the application: 1 to 64 characters among letters, digits, `_` and `-`.

```typescript
import { createClient } from '@poadio/client-js';

const poad = createClient(POAD_URL, ANON_KEY);

// «le salon « pong » numéro « partie-42 » : ouvert s'il ne l'est pas (droit create), rejoint sinon (droit join)|room "pong" number "partie-42": opened if it is not (create right), joined otherwise (join right)»
const salon = poad.rooms.join('pong', 'partie-42', { presence: { key: user.id }, params: { niveau: 'facile' } });

salon.on('message', (m) => jouer(m));                          // what the room code sends
salon.on('presence', { event: 'join' }, ({ key }) => arrive(key));
salon.on('presence', { event: 'leave' }, ({ key }) => part(key));
salon.on('error', (e) => montrer(e.message));                   // e.code: room_full, room_cpu_exceeded…

salon.send({ t: 'raquette', y: 120 });   // object sent as JSON; a string or an ArrayBuffer as is
salon.track({ nom: 'Alice' });              // what the others see of you
salon.leave();
```

**Presence** has the same shape as in [realtime](https://docs.poad.io/0.93/en/temps-reel/): each accepted player is present (`ref`, `key`, `user_id`, `meta`); `track` changes what the others see of them, `presenceState()` gives those present by key. These exchanges are handled by poad: they never reach the room code.

| Code | When |
| --- | --- |
| `room_not_found` | no room of that name in `poad/rooms` |
| `room_create_forbidden` | the room is closed and this role may not open it (`create`) |
| `room_join_forbidden` | the room is open and this role may not join it (`join`) |
| `room_full` | `max_players` reached |
| `room_join_refused` | the join event of the room refused the player; the message is yours |
| `room_message_refused` | a message refused by « Refuse »; the reason is yours, the player stays in the room |
| `room_rate_limited` | too many refused joins from your connection in a short time (10 in 10 s): try again in a few seconds; the game of the others is not disturbed |
| `room_busy` | too many players are trying to join at the same time (more than 256 waiting): try again in a few seconds |
| `room_not_started` | `auto_start = false` and the game has not been started |
| `room_cpu_exceeded` | the room kept the processor too long: it was stopped (see the CPU guard) |
| `rooms_limit` | too many open rooms on this project |
| `token_other_branch` | the token comes from another branch and renewing the session failed: `room.ready` is rejected |

A player whose token comes from another branch gets `401 { error: { code: "token_other_branch" } }`. `poad.rooms.join` then renews the session once, and reconnects on its own. If the renewal fails, `room.ready` is rejected with that code.

## In a page: the Room store

A page designed in poad reads a room with a **store of source Room** — the same store as for a table, not a separate notion. Its record is the room’s **shared state**, up to date on every change; a text bound to `{{ partie.tour }}` follows the game without writing anything. The room keeps authority over its state: the page sends it messages, the room decides.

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

**Game** (`key`): the game id, often `{{ route.params.id }}` (page `/morpion/:id`). When the address changes, the store leaves the game and joins the new one. The **fields** are taken from the `[[state]]` of `room.toml` when you pick the room. **Save** (optional, `write.message`): “Save” sends the changed fields in a message of this type; without it, the record is read-only.

```javascript
{ "store": "partie", "method": "send", "type": "jouer", "data": { "case": 4 } }

// in code, in a page function
await stores.partie.send('jouer', { case: 4 });
```

| Store event | When | What it receives |
| --- | --- | --- |
| Player joined (`playerJoin`) | a player comes in | `event.player`, `event.players` |
| Player left (`playerLeave`) | a player goes out | `event.player`, `event.players` |
| Message received (`message`, or `message:etat` for one type) | the room sends a message | `event.type`, `event.data` |
| Message refused (`refused`) | the room refuses a message (“Refuse”) | `event.message`: the room’s reason |
| Connection lost · restored | network cut, then back | — |

Logs: `poad logs app room=morpion` shows what the pages go through (`app_room_joined`, `app_room_refused`, `app_room_lost`…) with the store, the room and the game; never the state nor a message content. Assistant (MCP): `front_get_catalog section=realtime` describes the Room store with a complete shared counter.

## Versions: never a cut

An open room keeps **the version of its code** until it closes; a room opened after a save or a deploy gets the new one. A game in progress is neither cut nor duplicated: there are never two processes for the same room. The console shows the version of each open room.

## CPU guard, closing and limits

- **CPU guard**: poad listens to the heartbeat of each room. A room that has not answered for `POAD_FUNCTIONS_ROOMS_CPU_MS` (1,500 ms by default), an endless loop for instance, is stopped alone: its players get `room_cpu_exceeded` with a readable message, a line goes to the sink, the other rooms and the functions go on.
- **Closing**: without players for 30 s, the process of a room stops; what is in `this.ctx.storage` stays and comes back when the same id reopens.
- **Limits**: rooms open at once per project, 50 locally and 20 on poad.io on the free plan (`POAD_FUNCTIONS_ROOMS_MAX`); beyond it, a new room is refused to the player with `room_limit_reached` (a game already open can always be joined, an empty room closes after 30 s); 4 KB per presence state (`track`).

## Example: a game

The server is the authority: players only send **intents**, the room applies them at each tick (30 per second) and sends the state to all. The client smooths positions between two states with `createInterpolator`.

```typescript
// poad/rooms/points/index.ts : each player is a dot on a 64 × 64 grid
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
    this.ctx.acceptWebSocket(server); // poad sees the player: presence, counters
    const j: Joueur = { id: this.prochain++, x: Math.floor(Math.random() * TAILLE), y: Math.floor(Math.random() * TAILLE), seq: 0, dx: 0, dy: 0 };
    this.joueurs.set(server, j);
    server.send(JSON.stringify({ t: 'bonjour', id: j.id, taille: TAILLE }));
    // 30 states per second, while there are players
    this.minuteur ??= setInterval(() => this.pas(), 1000 / 30);
    return new Response(null, { status: 101, webSocket: client });
  }

  pas() {
    this.tick++;
    const etat: number[] = [];
    for (const j of this.joueurs.values()) {
      // the server decides: one input per player and per tick, kept on the grid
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
    // an intent, never a position: { t: 'in', seq, dx, dy } with dx, dy ∈ {-1, 0, 1}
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
      console.log(`game over after ${this.tick} ticks`);
    }
  }
}
```

```toml
# poad/rooms/points/room.toml
create = "anon"     # anyone with the project key opens a game
join = "anon"
max_players = 8
```

```typescript
import { createClient, createInterpolator } from '@poadio/client-js';

const poad = createClient(POAD_URL, ANON_KEY);
const salon = poad.rooms.join('points', 'partie-42');

// positions smoothed between two server states (30 per second)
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

`createInterpolator({ delayMs })` keeps the last states received and returns, at each frame (`at()`), the state interpolated `delayMs` ms in the past: movement stays smooth even when a state arrives late.

## Example: a chat

Messages are kept in `this.ctx.storage` (the last 50, sent back at each entry); "who is typing" goes through presence, keeping nothing.

```typescript
// poad/rooms/discussion/index.ts : messages of a chat room, kept (last 50)
import { DurableObject } from 'cloudflare:workers';

type Message = { de: string | null; texte: string; a: string };

export default class Discussion extends DurableObject {
  async fetch(request: Request): Promise<Response> {
    const { 0: client, 1: server } = new WebSocketPair();
    // x-poad-user: the signed-in user, set by poad (never by the client)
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
create = "authenticated"   # only a signed-in user opens a room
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

## Seeing, understanding

Console: **Automation › Rooms** (right after Channels): **New room** creates a no-code room (one state field, one event) and opens its sheet; a template (shared counter…) or a room in code (PoadRoom class) stay possible. The screen lists the **Rooms** (mode, status, rights; a click opens the sheet, **Delete** removes the folder and ends its open games) and the **Open games**: players, messages per second, processor, memory, version, logs; a game can be closed there. The sheet of a no-code room is filled in tabs — Rules, Shared state, Events, Timers, Tables — and shows room.toml read only (File); the **Actions · Code** tabs turn it into an index.ts, and you can go back to actions as long as the code has not changed (otherwise the room stays in code, nothing lost). A room is a game server: it holds the state, applies the rules and decides; for plain broadcast and presence between clients, with no server, see [Automation › Channels](https://docs.poad.io/0.93/en/temps-reel/).

Logs: everything goes to the sink, under the `rooms` service: opening, players joining and leaving, closing, refusals, errors, CPU guard and the `console.log` of the room. A no-code room writes one line per event and per action (`room_event`, `action`, result, duration). Never a token nor the content of a message.

```bash
poad logs rooms                          # every room
poad logs rooms room=pong                # one room type
poad logs rooms room_id=partie-42        # one game
poad logs rooms room_event=message       # messages handled (no code)
poad logs rooms event=room_cpu_exceeded  # rooms stopped by the CPU guard
poad logs rooms -f                       # live
```

Assistant (MCP): `rooms_list` (declared and open rooms), `room_status`, `room_create` (a new room, without code or from a template of poadio/templates such as the shared counter), `room_validate` and `room_schema` (check a `room.toml`), `room_start` and `room_stop`, `room_to_code`, `room_read_file` and `room_write_file`, `room_delete` (deletes the room; its open games end), `room_close`, `room_logs`.

## Measurements

Reference bench (engine 0.93.130, an M-series Mac under Docker Desktop): the example game room, 4 players per room, 30 states per second to each, 20 s.

**100 rooms × 4 players**: 400 connections out of 400, none lost; median round trip 19 ms, p99 35 to 44 ms depending on the run; a game room opens in ~20 ms.

**200 rooms × 4 players**: 800 connections out of 800, p99 63 ms. An endless loop in one room: stopped alone after 1.5 s, the other rooms and the functions did not slow down.
