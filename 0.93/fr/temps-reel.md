# Temps réel

> Diffusion, présence et canaux privés en temps réel : ce que voient en direct ceux qui partagent une page, un document ou une salle.

*Un message part d’un navigateur, d’une fonction ou de la base ; le relais le porte à tous ceux qui écoutent le canal.*

- Ton application — ch.send, ch.track
- /realtime/v1 — WebSocket, droits contrôlés
- Relais — Valkey ou Postgres
- Les autres connectés — même canal

Un **canal** relie les personnes connectées à une même chose : une salle, un document, un tableau. Sur un canal, tu peux **diffuser** des messages éphémères (un curseur qui bouge, un message de chat), suivre la **présence** (qui est là, dans quel état) et écouter les **changements d’une table** (voir [Base de données](https://docs.poad.io/0.93/fr/base-de-donnees/)).

> **Tu viens de Supabase ?**
> L’API est la même : `channel`, `on('broadcast' | 'presence' | 'postgres_changes')`, `subscribe`, `send`, `track`, `presenceState`. Les canaux privés se règlent par les mêmes politiques sur `realtime.messages`. Le tableau en bas de page liste les différences.

## Rejoindre un canal

Le client se connecte à `/realtime/v1` au premier canal. Il se reconnecte seul : à la reconnexion, il rejoint de nouveau ses canaux et renvoie sa présence.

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

// Plus tard : quitter
await poad.removeChannel(ch);   // ou poad.removeAllChannels() ; poad.getChannels() les liste
```

| Option | Défaut | Effet |
| --- | --- | --- |
| `private` | `false` | canal privé : les politiques de `realtime.messages` décident qui entre (voir plus bas) |
| `broadcast.self` | `false` | tu reçois aussi tes propres messages |
| `broadcast.ack` | `false` | `send` attend l’accusé du serveur avant de répondre `'ok'` |
| `presence.key` | la connexion | clé de présence : plusieurs onglets d’un même utilisateur sous une seule clé |

## Diffusion

Un message diffusé part vers tous ceux qui écoutent le canal, puis disparaît : il n’est enregistré nulle part. Pour garder un historique, écris aussi dans une table.

```typescript
ch.on('broadcast', { event: 'curseur' }, (msg) => {
  // msg = { type: 'broadcast', event, payload, from }
  bouger(msg.payload);
}).subscribe();

const r = await ch.send({ type: 'broadcast', event: 'curseur', payload: { x: 10, y: 20 } });
// r : 'ok' | 'timed out' | 'rate limited' | 'error'
```

Sans `ack`, `send` répond `'ok'` dès que le message est parti du navigateur. Avec `ack: true`, il attend que le serveur l’ait accepté et passé au relais : plus lent, mais `'rate limited'` et les refus te reviennent. L’ancienne forme `ch.send('curseur', payload)` marche toujours.

## Présence

Chaque connexion annonce un petit état (`track`) : un nom, une couleur, la page ouverte. Le serveur envoie l’état complet à l’entrée, puis seulement les arrivées et les départs. Quand une connexion se ferme, son état part tout seul.

```typescript
ch.on('presence', { event: 'sync' }, () => afficher(ch.presenceState()))
  .on('presence', { event: 'join' }, ({ key, newPresences }) => console.log('arrive', key, newPresences))
  .on('presence', { event: 'leave' }, ({ key, leftPresences }) => console.log('part', key, leftPresences))
  .subscribe(async (status) => {
    if (status === 'SUBSCRIBED') await ch.track({ nom: 'Alice', couleur: '#e11d48' });
  });

await ch.track({ nom: 'Alice', couleur: '#e11d48', page: 'devis' });   // remplace l'état
await ch.untrack();                                                    // retire l'état
```

| Lecture | Forme |
| --- | --- |
| `ch.presenceState()` | `{ [clé]: [{ ...état, presence_ref }] }` : une entrée par clé, une ligne par onglet |
| `ch.presenceList()` | `[{ ref, key, user_id, meta }]` : une ligne par connexion, avec l’utilisateur du jeton |

Sans `presence.key`, chaque connexion est sa propre clé. Avec l’identifiant de l’utilisateur comme clé, ses trois onglets comptent pour une personne.

## Canaux privés

Un canal est **public** par défaut : toute connexion qui a la clé du projet (anon comprise) peut le rejoindre, y diffuser et y annoncer sa présence. Avec `private: true`, ce sont les politiques RLS de la table `realtime.messages` qui décident, comme chez Supabase. Un canal public et un canal privé de même nom sont deux canaux distincts.

| Politique | Droit |
| --- | --- |
| `for select` | **recevoir** : rejoindre, recevoir les diffusions (`extension = 'broadcast'`), voir la présence (`extension = 'presence'`) |
| `for insert` | **envoyer** : diffuser, annoncer sa présence |

`realtime.topic()` donne le nom du canal pendant le contrôle, `auth.uid()` l’utilisateur. Les politiques s’écrivent dans une migration, comme toute règle de la base :

```sql
-- Chacun reçoit et diffuse dans sa salle salle:<son id>
create policy "salle : recevoir" on realtime.messages for select to authenticated
  using (realtime.topic() = 'salle:' || auth.uid()::text);

create policy "salle : envoyer" on realtime.messages for insert to authenticated
  with check (realtime.topic() = 'salle:' || auth.uid()::text);

-- Présence sur « equipe » : seulement les membres
create policy "equipe : presence" on realtime.messages for insert to authenticated
  with check (realtime.topic() = 'equipe' and extension = 'presence'
              and exists (select 1 from public.membres m where m.user_id = auth.uid()));
```

```typescript
const ch = poad.channel(`salle:${user.id}`, { config: { private: true } });
ch.on('broadcast', { event: 'alerte' }, ({ payload }) => afficher(payload)).subscribe();
```

Sans politique, un canal privé n’est ouvert à personne, sauf à la clé `service_role`. Un refus arrive comme une erreur de kind `forbidden` (statut `CHANNEL_ERROR`). Un assistant peut poser ces politiques pour toi (outil MCP `realtime_set_channel_policy`) : il les écrit aussi en migration.

## Envoyer depuis le serveur

Une [fonction](https://docs.poad.io/0.93/fr/fonctions/) ou une étape de [flow](https://docs.poad.io/0.93/fr/flows/) diffuse par HTTP, sans ouvrir de WebSocket. Avec `poadAdmin(env)`, la clé `service_role` passe partout, canaux privés compris ; avec `poadFromRequest`, les politiques de l’appelant s’appliquent.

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

Sans client, depuis n’importe quel serveur : `POST /realtime/v1/broadcast` (alias de `/realtime/v1/api/broadcast`), 1 à 100 messages par appel. Réponse `202` avec le résultat de chaque message.

```bash
curl -X POST "$POAD_URL/realtime/v1/broadcast" \
  -H "apikey: $POAD_SERVICE_ROLE_KEY" -H "Content-Type: application/json" \
  -d '{ "messages": [ { "topic": "alertes", "event": "alerte", "payload": { "texte": "Pause à 16 h" } } ] }'
# 202 { "sent": 1, "results": [ { "topic": "alertes", "ok": true } ] }
```

Depuis la base (trigger, fonction SQL, flux) : `realtime.send(payload, event, topic, private)`, réservée à `service_role` et aux fonctions `security definer`.

```sql
select realtime.send('{"texte": "train 6201 supprimé"}'::jsonb, 'alerte', 'trains');
select realtime.send(jsonb_build_object('n', 3), 'notification', 'salle:' || some_uid, true);
```

## Exemples

### Curseurs partagés

```typescript
const ch = poad.channel('tableau:42', { config: { presence: { key: user.id } } });
const curseurs = new Map();

ch.on('broadcast', { event: 'curseur' }, ({ payload }) => {
  curseurs.set(payload.id, payload);
  dessiner(curseurs);
})
  .on('presence', { event: 'leave' }, ({ key }) => {
    curseurs.delete(key);           // parti : on efface son curseur
    dessiner(curseurs);
  })
  .subscribe((status) => {
    if (status === 'SUBSCRIBED') ch.track({ nom: user.nom });
  });

let dernier = 0;
document.addEventListener('pointermove', (e) => {
  if (performance.now() - dernier < 50) return;   // 20 envois par seconde au plus
  dernier = performance.now();
  ch.send({ type: 'broadcast', event: 'curseur', payload: { id: user.id, x: e.clientX, y: e.clientY } });
});
```

### Chat minimal

```typescript
const ch = poad.channel('chat:general', { config: { broadcast: { self: true, ack: true } } });

ch.on('broadcast', { event: 'message' }, ({ payload }) => ajouter(payload)).subscribe();

formulaire.addEventListener('submit', async (e) => {
  e.preventDefault();
  const r = await ch.send({ type: 'broadcast', event: 'message', payload: { auteur: user.nom, texte: champ.value } });
  if (r === 'ok') champ.value = '';
  else alerter(r === 'rate limited' ? 'Trop de messages, patientez un instant.' : 'Message non envoyé.');
});
```

`self: true` : ton message s’affiche par le même chemin que celui des autres. Pour garder l’historique, insère chaque message dans une table et écoute-la avec `postgres_changes` plutôt que de diffuser.

### Liste des présents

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

## Applications (designer)

Dans une application du designer, le temps réel se règle sans code :

- l’action **Diffuser** envoie un message sur un canal (nom du canal, événement, contenu), depuis n’importe quel événement ;
- l’événement **Diffusion reçue** lance des actions à chaque message reçu sur un canal ; le contenu du message est disponible dans ces actions ;
- le store source **Présence** tient la liste des présents d’un canal : lie-le à une liste ou à un tableau, il se met à jour tout seul.

### Un chat dans le designer

Un champ de saisie ne se lit pas directement dans une action : lie-le à un champ d’un store **Locale** (ici `brouillon.texte`), et l’action lit ce store. Les messages reçus s’ajoutent à un store Locale liste affiché par un tableau.

- store Locale `brouillon` (fiche, champ `texte`) ; le champ *Message* lui est lié ;
- bouton *Envoyer*, au clic : **Diffuser** sur `salle-1`, événement `nouveau-message`, contenu `texte = {{ brouillon.texte }}`, `auteur = {{ user.email }}`, *Me l’envoyer aussi* coché ; puis vider `brouillon.texte` ;
- page, **Diffusion reçue** sur `salle-1` : insérer `{ auteur: {{ message.payload.auteur }}, texte: {{ message.payload.texte }} }` dans le store Locale liste `fil`, lié à un tableau ;
- store **Présence** `presents` sur `salle-1`, avec `nom = {{ user.email }}` dans *Mon état*, lié à un second tableau.

```json
{ "ui": "broadcast", "channel": "salle-1", "event": "nouveau-message",
  "payload": { "texte": "{{ brouillon.texte }}", "auteur": "{{ user.email }}" }, "self": true }
```

Les canaux privés y suivent les mêmes politiques. Les événements des applications sont décrits dans [Événements des applications](https://docs.poad.io/0.93/fr/evenements-applications/).

## Tableau blanc collaboratif

Le composant **Tableau blanc** (palette du designer, groupe Données) pose post-it, formes, texte, flèches qui suivent leurs éléments, traits à main levée, images du stockage, cadres et nœuds de carte mentale (Tab : un enfant, Entrée : un frère). Les présents voient les curseurs et les sélections des autres, et chaque geste en direct.

- **Une ligne par élément** dans une table du projet, liée à un store : le tableau survit au rechargement, et le RLS décide qui écrit (un refus remet l’élément comme avant et l’affiche).
- **Conflits** : chaque champ porte son horloge (colonne `clock`) ; le plus récent gagne, champ par champ. Le déclencheur de l’exemple applique la même règle dans la base.
- **Canal** `board:<tableau>` : la présence et les gestes en cours passent par la diffusion, les éléments enregistrés par la table.
- **Réglages** : canal, store des éléments, lecture seule, outils visibles, grille, vue d’ensemble, bucket des images.
- **Événements** : Élément ajouté, modifié, supprimé ; Sélection changée. **Méthodes** : cadrer, zoomer, choisir, ajouter des éléments, exporter (PNG, SVG, JSON), annuler, rétablir.

Pour démarrer : l’exemple SQL **Atelier post-it** (table `board_items`, lecteurs en lecture seule, politiques, fusion) puis la page **Atelier post-it** du catalogue.

Un agent IA lit et écrit le tableau par le MCP : `board_read` rend les éléments, `board_write` en ajoute (post-it rangés sous l’existant, enfant de carte mentale sous son dernier frère), en modifie ou en retire ; les navigateurs ouverts le voient tout de suite.

```
board_write { "table": "board_items", "board": "atelier",
  "add": [{ "kind": "note", "text": "Idée de l’agent", "color": "green" }] }
```

## Dans la console

L’écran **Temps réel › Canaux** (groupe Temps réel du menu, juste après Projet) montre ce qui vit sur le projet : les canaux actifs (public ou privé, connexions, présents, messages par seconde), les présents d’un canal, et un testeur pour **écouter** un canal et y **envoyer** un message. Pratique pour vérifier une politique avant d’écrire le front. Temps réel, c’est la diffusion et la présence : les clients s’envoient des messages et voient qui est là, sans serveur. Pour un serveur de partie qui tient l’état, applique les règles et décide, vois [Salons](https://docs.poad.io/0.93/fr/salons/).

| Outil MCP | Ce qu’il fait |
| --- | --- |
| `realtime_broadcast` | diffuse un ou plusieurs messages |
| `realtime_presence` | liste les canaux actifs, ou les présents d’un canal |
| `realtime_set_channel_policy` | déclare la politique d’un canal privé, écrite en migration |

Voir [Assistants (MCP)](https://docs.poad.io/0.93/fr/assistants/) pour brancher un assistant.

## Limites et erreurs

| Limite | Défaut | Variable de l’engine |
| --- | --- | --- |
| événements par seconde et par connexion (diffuser, track, untrack, rejoindre) | 100 | `POAD_REALTIME_MAX_EVENTS_PER_SECOND` |
| taille d’un message | 64 Ko | `POAD_REALTIME_MAX_PAYLOAD_BYTES` |
| taille d’un état de présence | 4 Ko | `POAD_REALTIME_MAX_PRESENCE_BYTES` |
| canaux par connexion | 100 | `POAD_REALTIME_MAX_CHANNELS` |

Un refus a la forme des autres [erreurs](https://docs.poad.io/0.93/fr/erreurs/) : `kind` (`forbidden`, `rate_limited`, `too_large`, `invalid`, `session`, `unavailable`, `internal`), un `message` à montrer tel quel et le `request_id` qui mène au puits de logs.

Plusieurs serveurs : quand le projet a un Valkey, tous les processus du service servent le temps réel et se passent les messages par lui ; sinon, par Postgres. Rien à régler côté client.

## Journaux

```bash
poad logs data channel=salle-1 -f              # un canal en direct
poad logs data event=realtime_rate_limited      # qui envoie trop
poad logs data event=realtime_error             # les refus
```

Chaque ligne porte le canal, l’utilisateur et le `request_id` ; jamais le contenu d’un message, ni un état de présence, ni un jeton. Voir [Journaux](https://docs.poad.io/0.93/fr/journaux/).

## Comparaison avec Supabase Realtime

| Sujet | Supabase | poad |
| --- | --- | --- |
| API client | `channel`, `on`, `subscribe`, `send`, `track`, `presenceState` | la même |
| Bibliothèque | `@supabase/realtime-js`, protocole Phoenix | bibliothèque maison (`@poadio/client-js`), protocole JSON de poad : `realtime-js` ne s’y connecte pas |
| Canaux privés | politiques sur `realtime.messages` | les mêmes, même SQL |
| Public ou privé | réglage « canaux privés seulement » | public par défaut, privé par canal |
| Clé de présence | `config.presence.key` | la même ; `presenceList()` donne aussi l’utilisateur |
| Diffuser par HTTP, depuis la base | `/realtime/v1/api/broadcast`, `realtime.send` | les mêmes, plus l’alias `/realtime/v1/broadcast` et `httpSend` |
| Entre serveurs | cluster Elixir | relais Valkey, sinon Postgres |
| Limites | quotas selon l’offre | réglages de l’engine (tableau plus haut) |

## Mesures

Mesurées le 16/12/2026 sur un Mac (Apple Silicon, Docker Desktop), projet local, 4 processus data, bus Valkey. Chaque abonné a sa propre connexion WebSocket ; la latence va de l’envoi par l’émetteur à la réception par chaque abonné.

| Abonnés | Cadence | Livraisons | p50 | p99 |
| --- | --- | --- | --- | --- |
| 2 | 20 /s | 400 / 400 | 1,2 ms | 2,3 ms |
| 100 | 20 /s | 20 000 / 20 000 | 2,2 ms | 5,0 ms |
| 1 000 | 5 /s | 100 000 / 100 000 | 8,3 ms | 19,1 ms |

Aucune perte. Les clients répartis sur plusieurs processus se voient tous : diffusion, présence et changements des tables passent par Valkey.

Pour qu’un serveur **décide** (une partie qui avance, des points comptés, une salle qui garde ses messages), utilise un [salon](https://docs.poad.io/0.93/fr/salons/) : du code du projet, un processus par salon ouvert, la même présence.
