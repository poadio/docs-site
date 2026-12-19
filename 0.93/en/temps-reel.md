# Real-time

> Real-time broadcast, presence and private channels: what people sharing a page, a document or a room see live.

*A message leaves a browser, a function or the database; the relay carries it to everyone listening on the channel.*

- Your app — ch.send, ch.track
- /realtime/v1 — WebSocket, rights checked
- Relay — Valkey or Postgres
- Everyone else — same channel

A **channel** links the people connected to the same thing: a room, a document, a board. On a channel you can **broadcast** ephemeral messages (a moving cursor, a chat message), track **presence** (who is here, in which state) and listen to **table changes** (see [Database](https://docs.poad.io/0.93/en/base-de-donnees/)).

> **Coming from Supabase?**
> The API is the same: `channel`, `on('broadcast' | 'presence' | 'postgres_changes')`, `subscribe`, `send`, `track`, `presenceState`. Private channels are set with the same policies on `realtime.messages`. The table at the bottom of the page lists the differences.

## Join a channel

The client connects to `/realtime/v1` with the first channel. It reconnects on its own: on reconnection it joins its channels again and sends its presence again.

```typescript
import { createClient } from '@poadio/client-js';

const poad = createClient(POAD_URL, ANON_KEY);

const ch = poad.channel('salle-1', {
  config: { private: false, broadcast: { self: false, ack: false }, presence: { key: user.id } },
});

ch.subscribe((status, err) => {
  // 'SUBSCRIBED' | 'CHANNEL_ERROR' | 'TIMED_OUT' | 'CLOSED'
  if (status === 'CHANNEL_ERROR') console.log(err?.message);
});

// Later: leave
await poad.removeChannel(ch);   // or poad.removeAllChannels(); poad.getChannels() lists them
```

| Option | Default | Effect |
| --- | --- | --- |
| `private` | `false` | private channel: the policies on `realtime.messages` decide who gets in (see below) |
| `broadcast.self` | `false` | you also receive your own messages |
| `broadcast.ack` | `false` | `send` waits for the server acknowledgement before answering `'ok'` |
| `presence.key` | the connection | presence key: several tabs of one user under a single key |

## Broadcast

A broadcast message goes to everyone listening on the channel, then disappears: it is stored nowhere. To keep a history, also write to a table.

```typescript
ch.on('broadcast', { event: 'curseur' }, (msg) => {
  // msg = { type: 'broadcast', event, payload, from }
  bouger(msg.payload);
}).subscribe();

const r = await ch.send({ type: 'broadcast', event: 'curseur', payload: { x: 10, y: 20 } });
// r: 'ok' | 'timed out' | 'rate limited' | 'error'
```

Without `ack`, `send` answers `'ok'` as soon as the message has left the browser. With `ack: true`, it waits until the server has accepted it and handed it to the relay: slower, but `'rate limited'` and refusals come back to you. The older form `ch.send('curseur', payload)` still works.

## Presence

Each connection announces a small state (`track`): a name, a colour, the open page. The server sends the full state on entry, then only arrivals and departures. When a connection closes, its state goes away on its own.

```typescript
ch.on('presence', { event: 'sync' }, () => afficher(ch.presenceState()))
  .on('presence', { event: 'join' }, ({ key, newPresences }) => console.log('joined', key, newPresences))
  .on('presence', { event: 'leave' }, ({ key, leftPresences }) => console.log('left', key, leftPresences))
  .subscribe(async (status) => {
    if (status === 'SUBSCRIBED') await ch.track({ nom: 'Alice', couleur: '#e11d48' });
  });

await ch.track({ nom: 'Alice', couleur: '#e11d48', page: 'devis' });   // replaces the state
await ch.untrack();                                                    // removes the state
```

| Read | Shape |
| --- | --- |
| `ch.presenceState()` | `{ [key]: [{ ...state, presence_ref }] }`: one entry per key, one row per tab |
| `ch.presenceList()` | `[{ ref, key, user_id, meta }]`: one row per connection, with the token’s user |

Without `presence.key`, each connection is its own key. With the user id as key, their three tabs count as one person.

## Private channels

A channel is **public** by default: any connection holding the project key (anon included) can join it, broadcast on it and announce its presence. With `private: true`, the RLS policies on the `realtime.messages` table decide, as in Supabase. A public channel and a private channel with the same name are two separate channels.

| Policy | Right |
| --- | --- |
| `for select` | **receive**: join, receive broadcasts (`extension = 'broadcast'`), see presence (`extension = 'presence'`) |
| `for insert` | **send**: broadcast, announce presence |

`realtime.topic()` gives the channel name during the check, `auth.uid()` the user. Policies go in a migration, like any database rule:

```sql
-- Each user receives and broadcasts in their own room salle:<their id>
create policy "salle : recevoir" on realtime.messages for select to authenticated
  using (realtime.topic() = 'salle:' || auth.uid()::text);

create policy "salle : envoyer" on realtime.messages for insert to authenticated
  with check (realtime.topic() = 'salle:' || auth.uid()::text);

-- Presence on "equipe": members only
create policy "equipe : presence" on realtime.messages for insert to authenticated
  with check (realtime.topic() = 'equipe' and extension = 'presence'
              and exists (select 1 from public.membres m where m.user_id = auth.uid()));
```

```typescript
const ch = poad.channel(`salle:${user.id}`, { config: { private: true } });
ch.on('broadcast', { event: 'alerte' }, ({ payload }) => afficher(payload)).subscribe();
```

Without a policy, a private channel is open to no one except the `service_role` key. A refusal arrives as an error of kind `forbidden` (status `CHANNEL_ERROR`). An assistant can set these policies for you (MCP tool `realtime_set_channel_policy`): it writes them as a migration too.

## Send from the server

A [function](https://docs.poad.io/0.93/en/fonctions/) or a [flow](https://docs.poad.io/0.93/en/flows/) step broadcasts over HTTP, without opening a WebSocket. With `poadAdmin(env)`, the `service_role` key goes everywhere, private channels included; with `poadFromRequest`, the caller’s policies apply.

```typescript
import { poadAdmin, type PoadEnv } from '@poadio/functions';

export default {
  async fetch(request: Request, env: PoadEnv): Promise<Response> {
    const poad = poadAdmin(env);
    const { texte } = await request.json();
    await poad.channel('alertes').httpSend('alerte', { texte });
    await poad.channel('salle:42', { config: { private: true } }).httpSend('alerte', { texte });
    return Response.json({ ok: true });
  },
};
```

Without a client, from any server: `POST /realtime/v1/broadcast` (alias of `/realtime/v1/api/broadcast`), 1 to 100 messages per call. Response `202` with the result of each message.

```bash
curl -X POST "$POAD_URL/realtime/v1/broadcast" \
  -H "apikey: $POAD_SERVICE_ROLE_KEY" -H "Content-Type: application/json" \
  -d '{ "messages": [ { "topic": "alertes", "event": "alerte", "payload": { "texte": "Break at 4 pm" } } ] }'
# 202 { "sent": 1, "results": [ { "topic": "alertes", "ok": true } ] }
```

From the database (trigger, SQL function, stream): `realtime.send(payload, event, topic, private)`, reserved to `service_role` and `security definer` functions.

```sql
select realtime.send('{"texte": "train 6201 cancelled"}'::jsonb, 'alerte', 'trains');
select realtime.send(jsonb_build_object('n', 3), 'notification', 'salle:' || some_uid, true);
```

## Examples

### Shared cursors

```typescript
const ch = poad.channel('tableau:42', { config: { presence: { key: user.id } } });
const curseurs = new Map();

ch.on('broadcast', { event: 'curseur' }, ({ payload }) => {
  curseurs.set(payload.id, payload);
  dessiner(curseurs);
})
  .on('presence', { event: 'leave' }, ({ key }) => {
    curseurs.delete(key);           // gone: remove their cursor
    dessiner(curseurs);
  })
  .subscribe((status) => {
    if (status === 'SUBSCRIBED') ch.track({ nom: user.nom });
  });

let dernier = 0;
document.addEventListener('pointermove', (e) => {
  if (performance.now() - dernier < 50) return;   // 20 sends per second at most
  dernier = performance.now();
  ch.send({ type: 'broadcast', event: 'curseur', payload: { id: user.id, x: e.clientX, y: e.clientY } });
});
```

### Minimal chat

```typescript
const ch = poad.channel('chat:general', { config: { broadcast: { self: true, ack: true } } });

ch.on('broadcast', { event: 'message' }, ({ payload }) => ajouter(payload)).subscribe();

formulaire.addEventListener('submit', async (e) => {
  e.preventDefault();
  const r = await ch.send({ type: 'broadcast', event: 'message', payload: { auteur: user.nom, texte: champ.value } });
  if (r === 'ok') champ.value = '';
  else alerter(r === 'rate limited' ? 'Too many messages, wait a moment.' : 'Message not sent.');
});
```

`self: true`: your message shows up through the same path as everyone else’s. To keep the history, insert each message into a table and listen to it with `postgres_changes` instead of broadcasting.

### Who is online

```typescript
const ch = poad.channel('equipe', { config: { private: true, presence: { key: user.id } } });

ch.on('presence', { event: 'sync' }, () => {
  const presents = Object.entries(ch.presenceState()).map(([cle, etats]) => ({
    cle,
    nom: etats[0].nom,
    onglets: etats.length,
  }));
  afficher(presents);
})
  .subscribe(async (status) => {
    if (status === 'SUBSCRIBED') await ch.track({ nom: user.nom, depuis: new Date().toISOString() });
  });
```

## Apps (designer)

In a designer app, realtime is set up without code:

- the **Broadcast** action sends a message on a channel (channel name, event, content), from any event;
- the **Broadcast received** event runs actions for each message received on a channel; the message content is available in those actions;
- the **Presence** store source holds the list of people present on a channel: bind it to a list or a table, it updates on its own.

### A chat in the designer

An input is not read directly in an action: bind it to a field of a **Local** store (here `brouillon.texte`), and the action reads that store. Received messages are added to a Local list store shown by a table.

- Local store `brouillon` (record, field `texte`); the *Message* input is bound to it;
- *Send* button, on click: **Broadcast** on `salle-1`, event `nouveau-message`, content `texte = {{ brouillon.texte }}`, `auteur = {{ user.email }}`, *Send to me too* checked; then clear `brouillon.texte`;
- page, **Broadcast received** on `salle-1`: insert `{ auteur: {{ message.payload.auteur }}, texte: {{ message.payload.texte }} }` into the Local list store `fil`, bound to a table;
- **Presence** store `presents` on `salle-1`, with `nom = {{ user.email }}` in *My state*, bound to a second table.

```json
{ "ui": "broadcast", "channel": "salle-1", "event": "nouveau-message",
  "payload": { "texte": "{{ brouillon.texte }}", "auteur": "{{ user.email }}" }, "self": true }
```

Private channels follow the same policies there. App events are described in [App events](https://docs.poad.io/0.93/en/evenements-applications/).

## Collaborative whiteboard

The **Whiteboard** component (designer palette, Data group) holds sticky notes, shapes, text, arrows that follow their elements, freehand strokes, storage images, frames and mind-map nodes (Tab: a child, Enter: a sibling). Everyone present sees the others’ cursors and selections, and every gesture live.

- **One row per element** in a project table, bound to a store: the board survives a reload, and RLS decides who writes (a refusal puts the element back and says so).
- **Conflicts**: each field carries its clock (`clock` column); the latest wins, field by field. The example’s trigger applies the same rule in the database.
- **Channel** `board:<board>`: presence and gestures in progress go through broadcast, saved elements through the table.
- **Settings**: channel, element store, read-only, visible tools, grid, minimap, image bucket.
- **Events**: Element added, changed, removed; Selection changed. **Methods**: fit, zoom, select, add elements, export (PNG, SVG, JSON), undo, redo.

To start: the **Sticky-note workshop** SQL example (`board_items` table, read-only readers, policies, merge) then the **Sticky-note workshop** page of the catalogue.

An AI agent reads and writes the board through MCP: `board_read` returns the elements, `board_write` adds (notes placed under the existing ones, a mind-map child under its last sibling), changes or removes them; open browsers see it at once.

```
board_write { "table": "board_items", "board": "atelier",
  "add": [{ "kind": "note", "text": "Agent idea", "color": "green" }] }
```

## In the console

The **Realtime › Channels** screen (Realtime group of the menu, right after Project) shows what is live on the project: active channels (public or private, connections, people present, messages per second), the people present on a channel, and a tester to **listen** to a channel and **send** a message to it. Handy to check a policy before writing the front end. Realtime is broadcast and presence: clients send each other messages and see who is here, with no server. For a game server that holds the state, applies the rules and decides, see [Rooms](https://docs.poad.io/0.93/en/salons/).

| MCP tool | What it does |
| --- | --- |
| `realtime_broadcast` | broadcasts one or more messages |
| `realtime_presence` | lists active channels, or the people present on a channel |
| `realtime_set_channel_policy` | declares a private channel policy, written as a migration |

See [Assistants (MCP)](https://docs.poad.io/0.93/en/assistants/) to connect an assistant.

## Limits and errors

| Limit | Default | Engine variable |
| --- | --- | --- |
| events per second per connection (broadcast, track, untrack, join) | 100 | `POAD_REALTIME_MAX_EVENTS_PER_SECOND` |
| message size | 64 KB | `POAD_REALTIME_MAX_PAYLOAD_BYTES` |
| presence state size | 4 KB | `POAD_REALTIME_MAX_PRESENCE_BYTES` |
| channels per connection | 100 | `POAD_REALTIME_MAX_CHANNELS` |

A refusal has the same shape as other [errors](https://docs.poad.io/0.93/en/erreurs/): `kind` (`forbidden`, `rate_limited`, `too_large`, `invalid`, `session`, `unavailable`, `internal`), a `message` to show as is, and the `request_id` that leads to the log sink.

Several servers: when the project has a Valkey, every process of the service serves realtime and they pass messages through it; otherwise, through Postgres. Nothing to set on the client side.

## Logs

```bash
poad logs data channel=salle-1 -f              # one channel, live
poad logs data event=realtime_rate_limited      # who sends too much
poad logs data event=realtime_error             # refusals
```

Each line carries the channel, the user and the `request_id`; never a message content, a presence state or a token. See [Logs](https://docs.poad.io/0.93/en/journaux/).

## Compared with Supabase Realtime

| Topic | Supabase | poad |
| --- | --- | --- |
| Client API | `channel`, `on`, `subscribe`, `send`, `track`, `presenceState` | the same |
| Library | `@supabase/realtime-js`, Phoenix protocol | in-house library (`@poadio/client-js`), poad JSON protocol: `realtime-js` does not connect to it |
| Private channels | policies on `realtime.messages` | the same, same SQL |
| Public or private | “private channels only” setting | public by default, private per channel |
| Presence key | `config.presence.key` | the same; `presenceList()` also gives the user |
| Broadcast over HTTP, from the database | `/realtime/v1/api/broadcast`, `realtime.send` | the same, plus the alias `/realtime/v1/broadcast` and `httpSend` |
| Across servers | Elixir cluster | Valkey relay, otherwise Postgres |
| Limits | quotas per plan | engine settings (table above) |

## Measurements

Measured on 16/12/2026 on a Mac (Apple Silicon, Docker Desktop), local project, 4 data processes, Valkey bus. Each subscriber has its own WebSocket connection; latency runs from the sender’s send to each subscriber’s receipt.

| Subscribers | Rate | Deliveries | p50 | p99 |
| --- | --- | --- | --- | --- |
| 2 | 20 /s | 400 / 400 | 1.2 ms | 2.3 ms |
| 100 | 20 /s | 20 000 / 20 000 | 2.2 ms | 5.0 ms |
| 1 000 | 5 /s | 100 000 / 100 000 | 8.3 ms | 19.1 ms |

No loss. Clients spread over several processes all see each other: broadcast, presence and table changes go through Valkey.

For a server that **decides** (a game that moves on, a score kept, a room that keeps its messages), use a [room](https://docs.poad.io/0.93/en/salons/): code of the project, one process per open room, the same presence.
