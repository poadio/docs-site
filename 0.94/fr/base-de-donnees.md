# Base de données

> Tes données vivent dans Postgres. L’application les lit et les écrit directement, sans que tu écrives de serveur : ce sont les règles posées sur chaque table qui décident de ce que chacun voit.

*Chaque requête part avec le jeton de l’utilisateur. La base applique tes règles avant de répondre.*

- poad.from('notes') — select, find, create…
- Jeton de l’utilisateur — qui demande
- Politiques RLS — ce qu’il a le droit de voir
- Table — les lignes autorisées

## Lire des lignes

```typescript
// Colonnes et tables liées dans une chaîne, filtres en maillons
const { data: orders, error } = await poad
  .from('orders')
  .select('id, title, customer(name, city(name)), lines(qty, product(name))')
  .where({ paid: false, created_at: { gte: '2026-11-01' } })
  .order('created_at', 'desc')
  .limit(20);
// customer : un objet ou null ; lines : un tableau, chacune avec son produit

// find est la même lecture, en un seul objet d’options
await poad.from('orders').find({
  select: ['id', 'title'],
  where: { paid: false },
  include: { customer: { select: ['name'] }, lines: { count: true } },
  order: [['created_at', 'desc']],
  limit: 20,
});
```

| Méthode | Ce qu’elle rend |
| --- | --- |
| `select('id, titre, client(nom)')` puis `.where()` `.order()` `.limit()` `.offset()` `.include()` | Des lignes, comme `find` : la requête part au premier `await`, une seule fois. `.single()` : une ligne ou `null` ; `.count()` : un nombre. `select()` ou `select('*')` : toutes les colonnes. |
| `find({ select, where, include, order, limit, offset })` | Des lignes, 1 000 au plus par défaut. La même lecture que `select`, en un objet. |
| `findOne(…)` | Une ligne, ou `null`. |
| `get(clé)` | Une ligne par sa clé primaire. |
| `count({ where })` | Un nombre. |
| `aggregate({ group, count, sum, avg, min, max })` | Une ligne par groupe. |

## Filtrer avec where

Une valeur veut dire « égal à ». `null` veut dire « vide ». Un tableau veut dire « l’une de ces valeurs ». Un objet donne des opérateurs, tous à respecter.

```typescript
where: {
  done: false,
  priority: ['high', 'urgent'],
  score: { gte: 2, lt: 10 },
  title: { ilike: '%poad%' },
  'meta.lang': 'fr',                              // dans une colonne JSON
  or: [{ reviewer_id: null }, { done: true }],
  not: { archived: true },
}
```

Opérateurs : `eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `in`, `notIn`, `like`, `ilike`, `is`, `not`, `between`, `contains`, `containedBy`, `overlap`, et `match` pour la recherche plein texte.

Une clé `relation.colonne` lit une relation vers une seule ligne (une clé étrangère de la table) : `'materiel.nom': { ilike: '%vélo%' }` garde les lignes dont le matériel lié correspond, sous les droits (RLS) de la table liée. Elle marche aussi dans un `or`, pour `find`, `count` et `aggregate` ; le temps réel et les écritures la refusent. Une colonne de la table du même nom l’emporte toujours (colonne JSON).

## Suivre les relations

Les relations sont déduites des clés étrangères. Si `notes.author_id` pointe vers `profiles`, alors une note a un `author`, et un profil a des `notes`. Dans `select`, écris-les entre parenthèses, sur autant de niveaux que voulu : `select('id, author(name), comments(text, author(name))')` (une relation « un » donne un objet ou `null`, « plusieurs » un tableau ; `author(*)` : toutes ses colonnes ; `author!inner(name)` : seulement les notes qui en ont un ; `redacteur:author(name)` : rendue sous un autre nom). `include`, en maillon ou dans `find`, y ajoute filtre, tri, limite ou comptage :

```typescript
include: {
  author: { select: ['name'] },          // une ligne
  comments: { count: true },             // seulement leur nombre
  tags: { where: { public: true }, limit: 5, required: true },
}
```

## Écrire

```typescript
await poad.from('notes').create({ body: 'Bonjour' }, { returning: ['id'] });
await poad.from('notes').update({ where: { id: 3 }, set: { done: true } });
await poad.from('notes').upsert({ id: 3, body: 'Corrigé' });      // crée, ou met à jour si elle existe
await poad.from('notes').destroy({ where: { id: 3 } });
```

> **where est obligatoire pour modifier et supprimer**
> `update` et `destroy` refusent de partir sans `where` : on ne vide pas une table par accident. Sans `returning`, une écriture rend `{ count }`.

## Tu viens de supabase-js ?

`select('id, sujet, auteur(nom)')` s’écrit comme avec supabase-js, et TypeScript vérifie la chaîne : une colonne ou une relation inconnue est soulignée. Les filtres passent tous par un seul maillon, `.where({ … })`, le même objet que celui des liaisons des applications, du MCP et de l’API REST. Les autres méthodes de supabase-js (et `findAll`, `findMany` de Sequelize et Prisma) sont soulignées dans l’éditeur, et lèvent à l’exécution une erreur qui donne la méthode de poad, avant tout envoi.

| supabase-js | poad |
| --- | --- |
| `.select('id, sujet')` | `.select('id, sujet')` (le même) |
| `.select('*, auteur(nom), commentaires(texte)')` | le même : `auteur` objet ou `null`, `commentaires` tableau |
| `.eq('statut', 'ouvert')`, `.in('id', [1, 2])`, `.is('fin', null)` | `.where({ statut: 'ouvert', id: [1, 2], fin: null })` |
| `.gt` `.gte` `.lt` `.lte` `.neq` `.ilike` | `.where({ age: { gte: 3 }, nom: { ilike: '%x%' } })` |
| `.or('a.eq.1,b.eq.2')` | `.where({ or: [{ a: 1 }, { b: 2 }] })` |
| `.order('date', { ascending: false })` | `.order('date', 'desc')` |
| `.limit(10)`, `.range(20, 29)` | `.limit(10)`, `.offset(20).limit(10)` |
| `.single()`, `.maybeSingle()` | `.single()` (une ligne ou `null`) |
| `.select('*', { count: 'exact', head: true })` | `.select().where({ … }).count()` |
| `.insert(v).select()` | `.create(v, { returning: true })` |
| `.update(v).eq('id', 1)` | `.update({ where: { id: 1 }, set: v })` |
| `.delete().eq('id', 1)` | `.destroy({ where: { id: 1 } })` |

```typescript
// TypeError: poad.from('tickets').select(…).eq() does not exist:
//   use poad.from('tickets').select(…).where({ statut: 'ouvert' }). …
const { data } = await poad.from('tickets').select('id, sujet, auteur(nom)').where({ statut: 'ouvert' }).limit(1000);
```

## Décider qui voit quoi

Une table sans règle est fermée aux applications. Tu l’ouvres par des politiques RLS : des conditions SQL que Postgres ajoute lui-même à chaque requête. Dans une politique, `auth.uid()` est l’identifiant de l’utilisateur connecté.

```sql
alter table notes enable row level security;

create policy "chacun lit ses notes" on notes
  for select to authenticated
  using (auteur = auth.uid());
```

L’écran Politiques RLS propose des modèles prêts à l’emploi : lecture pour tous, chacun ses lignes, réservé à un rôle.

> **Une erreur 42501 est un refus du RLS**
> Quand `error.code` vaut `42501`, la requête est correcte mais l’utilisateur n’a pas le droit. Regarde les politiques de la table, pas ton code.

> **Une session anonyme a aussi le rôle authenticated**
> Un visiteur connecté par `signInAnonymously()` reçoit un jeton au rôle `authenticated`, comme un vrai compte. Une politique `to authenticated using (true)` lui ouvre donc la table. La connexion anonyme est coupée sur tout projet créé depuis l’engine 0.92.64 ; un projet plus ancien peut l’avoir encore, et la console l’avertit alors à l’Accueil. Pour réserver une table aux vrais comptes, teste `is_anonymous` dans le jeton :

```sql
-- Lecture réservée aux vrais comptes : les sessions anonymes sont exclues
create policy "comptes réels seulement" on notes
  for select to authenticated
  using (not coalesce((auth.jwt() ->> 'is_anonymous')::boolean, false));

-- Écriture : ses propres lignes, et jamais depuis une session anonyme (restrictive : s'ajoute aux autres règles)
create policy "pas d'écriture anonyme" on notes
  as restrictive for insert to authenticated
  with check (not coalesce((auth.jwt() ->> 'is_anonymous')::boolean, false));
```

> **Les fonctions d’aide des politiques ont leur place dans private**
> Une fonction d’aide (souvent « avec les droits du propriétaire », pour ne pas relire une table sous RLS) marche aussi dans `public` : l’API ne la sert pas, la politique l’appelle quand même. Dans `private` (jamais exposé), c’est plus clair : `private.est_admin()`.

## Fonctions SQL

Quand une lecture ou une écriture demande plusieurs étapes, écris-la une fois dans la base et appelle-la par son nom. L’écran Fonctions SQL part de modèles et montre le SQL avant de l’appliquer.

```typescript
const { data, error } = await poad.rpc('notes_chercher', { q: 'poad' });
```

- Par défaut, une fonction s’exécute avec les droits de l’appelant : ses politiques RLS s’appliquent.
- Tu choisis qui peut l’appeler : `anon`, `authenticated`, `service_role`.
- `poad.env('NOM')` lit une variable du projet depuis le SQL.

> **Ce qui contournerait le RLS reste privé**
> Une fonction « avec les droits du propriétaire » (`security definer`), une vue sans `security_invoker = true` et une vue matérialisée lisent tout, sans RLS : l’API ne les sert jamais à `anon` ni à `authenticated` (`poad.rpc()` et `/rest/v1` répondent 403 `not_exposed`), ni dans leur documentation ni dans leurs types générés. La clé `service_role`, qui contourne déjà le RLS, les reçoit : code serveur, fonctions, scripts (sa documentation et `poad gen types role=service_role` les marquent « réservé à service_role »). Une application ne peut donc pas s’en servir. Elles restent utilisables en SQL : par une politique, un déclencheur, une autre fonction. Pour une RPC qu’une application appelle avec des droits élevés, expose une fonction ordinaire qui appelle la fonction « droits du propriétaire », et vérifie l’appelant (`auth.uid()`). La console marque ces objets « privée ».

Une fonction dont le résultat est « déclencheur » s’exécute toute seule quand une table est écrite. L’écran Déclencheurs montre ceux d’un schéma, table par table, et attache une même fonction à autant de tables que voulu : la date de modification ou l’audit, par exemple. Tu y choisis le moment (avant ou après), les événements, les colonnes surveillées et une condition, comme `old.statut is distinct from new.statut`. Un interrupteur désactive un déclencheur sans le supprimer.

## Délai d’une requête

Chaque requête de l’API s’arrête au bout d’un délai qui dépend du rôle de son jeton. Une requête coupée répond `504`, code `57014`.

> **Requête coupée par le RLS : le diagnostic**
> Une politique qui appelle une fonction pour chaque ligne (un `auth.uid()` nu, une fonction `VOLATILE`, une fonction qui reçoit une colonne) peut faire tomber une lecture en délai dépassé. La réponse `504` (`57014`) nomme alors la politique en cause et le conseil : envelopper l’appel dans `(select auth.uid())`, déclarer la fonction `STABLE`, indexer la colonne comparée. Le même diagnostic sort dans l’éditeur SQL, l’inspecteur des applications, le serveur MCP (`db_list_policies { performance: true }`) et les journaux (`poad logs data event=statement_timeout_diagnosed`). À l’écriture d’une politique (écran Politiques, migration, SQL), poad avertit, sans jamais refuser.

> **Des conseils d’index qui aident vraiment**
> Un index n’est conseillé que s’il servirait : jamais sur une colonne booléenne ou une colonne dont une valeur couvre une grande part des lignes (estimation par les statistiques de Postgres, `selectivity`), sauf pour une valeur rare, avec un index partiel (`where brouillon = true`). Pour une condition `OR`, un index par colonne de l’`OR` (`or_group`), ou rien si une branche est une sous-requête ou une colonne peu sélective. Sans statistiques, lance `analyze` sur la table puis redemande.
> **Fonctions appelées pour chaque ligne** : la liste des fonctions SQL (écran Fonctions, MCP `db_list_sql_functions`) signale dans `per_row` une fonction appelée par une vue, une politique ou une autre fonction que Postgres ne peut pas intégrer à la requête (`plpgsql`, `SECURITY DEFINER`, `set search_path`, `VOLATILE`, lecture de tables) : elle s’exécute à part pour chaque ligne. Réécris l’appel en jointure ou `exists (…)` sur des colonnes indexées, ou rends la fonction intégrable.

| Rôle | Délai | Qui l’utilise |
| --- | --- | --- |
| `anon` | 3 s | Un visiteur sans session. |
| `authenticated` | 8 s | Un utilisateur connecté. |
| `service_role` | 120 s, réglable | Une fonction avec `poadAdmin(env)`, un flow, un script : les traitements en lot. |

```toml
[data]
service_role_statement_timeout = 300   # secondes ; "500ms", "2min" aussi ; 0 = sans limite
```

Le réglage est repris au prochain `poad start`. Les délais d’`anon` et d’`authenticated` restent courts : une requête lente d’un visiteur ne doit pas bloquer la base.

> **La passerelle suit le même délai**
> Une requête passée par l’adresse du projet doit commencer à répondre avant 60 s. Avec la clé `service_role` du projet (`poadAdmin(env)`, une étape de flow), la passerelle attend le délai réglé ci-dessus, 15 minutes au plus. Au-delà, découpe le traitement en lots, ou lance-le dans la base (`pg_cron`).

> **Des données qui arrivent sans arrêt**
> Horaires de trains, positions de véhicules ou de navires : un [flux temps réel](https://docs.poad.io/0.94/fr/flux-temps-reel/) écrit une source GTFS-RT, WebSocket ou SSE au fil de l’eau dans une table, diffusée en temps réel.

## Garder la structure dans git

Ce que tu changes dans les écrans de la console (une table, une politique, y compris sur `storage.objects` ou `realtime.messages`, un déclencheur, un type énuméré, une extension, un rôle, l’API ou le temps réel d’une table) est appliqué tout de suite **et** écrit aussitôt en un fichier de `poad/migrations/` ; le message le nomme. Un collègue qui récupère le projet retrouve la même base au démarrage.

Le SQL libre (éditeur SQL, `psql`, un outil, `db_execute_sql` du serveur MCP) attend dans l’écran Migrations, onglet « À enregistrer », que tu l’enregistres en un fichier. Poad y place aussi ce que Postgres ne signale pas : rôles créés ou modifiés en SQL, appartenances (`grant x to y`), `alter role … set`, politiques sur `storage.objects`, `storage.buckets` et `realtime.messages`, déclencheurs sur `auth.users` (le classique `handle_new_user`) ou `storage.objects`. Leur origine s’affiche : « trouvé par poad : fait en SQL, hors journal ». Côté assistant (serveur MCP), `db_execute_sql` le signale dans sa réponse (`unsaved_structure`, code `structure_not_in_migration`) et `db_list_pending_changes { save: true }` écrit le tout en une migration. Les rôles que poad crée lui-même n’y entrent jamais : rôles temporaires des étapes de flow (`flows_step_…`, y compris pour les tests et l’exécuteur), rôles réservés (`poad_…`, `pg_…`, `supabase_…`…), rôles marqués `poad:` en commentaire, rôles à date d’expiration (`valid until`). `db_execute_sql` ne signale que ce que **son** SQL vient d’ajouter : un essai annulé par `rollback` ne signale rien.

> **Jamais de secret dans une migration**
> Un rôle à mot de passe n’est jamais proposé dans « À enregistrer » : crée-le par l’écran Rôles, qui écrit sa migration sans le mot de passe, ou par ta propre migration, puis pose le mot de passe sur chaque base (écran Rôles). Un réglage dont le nom évoque un secret (`alter role … set app.api_key = …`) est nommé (`-- SECRET : …`), jamais recopié.

```bash
poad migration new ajout_notes   # un fichier vide à remplir
poad migrate                     # applique ce qui manque
poad db reset                    # repart de zéro : migrations, puis poad/seed.sql
```

## L’éditeur SQL et le rôle poad_sql

L’éditeur SQL, le serveur MCP et l’assistant travaillent avec le rôle `poad_sql`. Ce rôle est propriétaire de tes tables, vues, fonctions et schémas, mais il n’est pas superutilisateur.

- Tu y crées tables, politiques RLS et fonctions.
- Tu lis `auth.users`.
- Tu gères les seaux.
- Tu essaies une requête en `set role authenticated`.

Le coffre ne se relit jamais : les variables secrètes et les clés des connexions servent aux fonctions, aux flows et aux API externes, et une lecture est refusée (`secret_read_refused`).

Ces gestes-là s’écrivent dans une migration (`poad/migrations/`) :

- une extension de la liste (PostGIS, pgvector, pg_cron…) ;
- un trigger sur `auth.users` ;
- une politique sur `storage.objects` ;
- un rôle ;
- une tâche `pg_cron` ;
- la modification d’une fonction `SECURITY DEFINER` déjà existante.

La migration est appliquée par `poad migrate` ou au déploiement. Le détail, et ce qui change dans un déclencheur : [Qui exécute ton code](https://docs.poad.io/0.94/fr/base-de-donnees/qui-execute-ton-code/).

## Tables de référence

Régions, départements, pays, statuts : certaines tables ont un contenu qui fait partie de l’application, au même titre que leur structure. Dans l’écran Tables, l’interrupteur « Référence » range ce contenu dans le projet, un fichier par table.

Voici `poad/reference/public.regions.jsonl` : une ligne de la table par ligne du fichier, triées par clé, pour que git montre exactement ce qui a changé.

```text
{"code":"11","nom":"Île-de-France"}
{"code":"84","nom":"Auvergne-Rhône-Alpes"}
```

| Quand | Ce qui se passe |
| --- | --- |
| Tu modifies une ligne dans la console | Le fichier est réécrit. Il part avec ton prochain commit. |
| Un collègue récupère le projet | Au démarrage, ou à `poad migrate`, sa base reçoit les lignes du fichier. |
| Une ligne disparaît du fichier | Elle est supprimée de la base, sauf si une autre table l’utilise encore : la synchronisation le signale et la garde. |

> **Le fichier fait foi**
> Une table de référence est en lecture seule pour l’application. Une ligne que l’application y écrit disparaît à la synchronisation suivante.

La table doit avoir une clé primaire stable, comme un code INSEE ou ISO, plutôt qu’un numéro attribué par la base. La structure, elle, reste dans les migrations : la synchronisation passe après elles.

## Tables liées

Une table liée lit une table d’une autre base PostgreSQL à chaque requête, sans rien copier : c’est une table étrangère (`postgres_fdw`). Elle se crée dans l’écran Sources, « Nouvelle source », origine « Connecteur », en choisissant une connexion PostgreSQL (hôte, base, utilisateur et mot de passe, rangés dans le coffre) : l’assistant de table liée s’ouvre prérempli, puis « Tester la connexion ». Le serveur se connecte en lecture seule et propose les tables que cet utilisateur peut lire, puis leurs colonnes, que tu peux garder, renommer ou retyper.

```yaml
name: clients
mode: virtual
origin:
  kind: postgres
  host: db.example.com
  database: crm
  schema: ventes
  table: Clients
  credential: crm-lecture   # utilisateur et mot de passe : dans le coffre, jamais ici
  sslmode: require          # require (défaut), verify-full ou disable
table: public.clients
columns:
  id: { type: integer, from: id }
  nom: { type: text, from: Nom Client }
```

Poad écrit une migration (`source_clients_liee`) qui crée le serveur et la table étrangère. Elle ne contient ni identifiant ni mot de passe : l’adresse vérifiée et le user mapping sont posés ensuite, depuis le coffre, au démarrage, à chaque relecture et à chaque test. Retirer la source supprime la table étrangère, puis le serveur s’il ne sert plus ; la base distante n’est jamais touchée.

| Règle | Pourquoi |
| --- | --- |
| Servie comme une vue, en lecture seule | Depuis la 0.70, à qui peut la lire (« Qui peut lire ? » : tous, connectés, personne), avec un filtre par utilisateur facultatif : vois « Tables distantes et liées : comme des vues ». Une écriture reçoit 405. Lisible par personne, l’API répond 403 `not_exposed` : lis-la alors en SQL, par une vue `security_invoker` ou une fonction. |
| Adresses internes refusées | Réseau privé, localhost, lien local, noms sans point, l’engine lui-même : refusés à l’enregistrement, à chaque relecture et à chaque test. Poad se connecte à l’adresse qu’il a vérifiée (`hostaddr`) ; le nom reste celui de l’hôte, pour TLS. |
| Rien n’est copié | Chaque requête interroge la base distante : si elle est lente ou arrêtée, la requête l’est aussi. Pour une copie tenue à jour, choisis plutôt une source synchronisée. |

```sql
-- Pour l'application : une vue qui lit avec les droits de l'appelant
create view public.clients_lecture with (security_invoker = true) as
  select id, nom from public.clients;
grant select on public.clients to authenticated;
grant select on public.clients_lecture to authenticated;
```

> **Le mot de passe dans la base**
> PostgreSQL garde le mot de passe du user mapping dans son catalogue : une sauvegarde complète de la base (pg_dump) l’emporte. Donne à cet utilisateur distant le seul droit de lecture des tables liées.

Dans les journaux, chaque création, test, refus et retrait porte l’attribut `source_name` : `poad logs meta source=clients`. Le bouton « Tester la connexion » de l’écran Sources refait la vérification de l’adresse et lit une ligne ; `poad source test clients` fait de même. MySQL, Oracle, SQL Server, un fichier SQLite du Stockage et l’écriture autorisée : voir [Bases externes](https://docs.poad.io/0.94/fr/base-de-donnees/bases-externes/).

## Tables distantes (fichier)

Une table distante fait d’un fichier une table du projet, sans l’importer — tout ce que lit `poad-files` : CSV, JSON, JSON-L, GeoJSON, TopoJSON, Parquet, classeur XLSX ou ODS, XML, KML, KMZ, GPX, agenda ICS, Shapefile zippé, GeoPackage, FlatGeobuf. C’est une table étrangère (`file_fdw` : PostgreSQL lance `poad-files`, qui lit le fichier en flux). Le fichier reste où il est, à une adresse http(s) publique ou dans le Stockage du projet, et chaque requête le relit : modifié, il est vu tel quel à la requête suivante. Elle se crée dans l’écran Sources, « Nouvelle source », origine « Table distante (fichier) » : l’adresse, ou le bucket et le chemin, puis « Tester l’accès au fichier ». Le format n’est pas à choisir : poad le reconnaît à l’extension, au type annoncé ou au contenu (un Shapefile zippé à ses `.shp`). Le serveur lit un échantillon, résume en une ligne ce qu’il a détecté (« CSV détecté : séparateur ; · en-tête · latin-1 · décimale , », « Shapefile détecté : Lambert 93 (EPSG:2154) · couche communes ») et propose les colonnes, que tu peux garder, renommer ou retyper. Les réglages à la main (format, séparateur, encodage, feuille, couche…) sont dans « Options avancées », fermées par défaut ; seule une archive ZIP de plusieurs fichiers demande un choix au premier plan : lequel lire.

```yaml
name: arrets_bus
mode: virtual
origin:
  url: https://exemple.org/donnees/arrets.geojson
  # ou, dans le Stockage du projet :
  # storage: { bucket: donnees, path: transport/arrets.geojson }
  format: geojson            # détecté ; écrit par l’assistant (csv, xlsx, shapefile, gpkg, fgb, topojson…)
table: public.arrets_bus
key: [id]                    # facultative, indicative
columns:
  id: { type: text, from: id }
  nom: { type: text, from: nom }
  code_commune: { type: text, from: insee }
  geom: { type: "geometry(Point, 4326)", from: geometry }
```

Rien à choisir pour un CSV : le séparateur (`,` `;` tabulation `|` `:`), la ligne d’en-tête, l’encodage (utf-8, latin-1, windows-1252, utf-16), la décimale à virgule et les dates jj/mm/aaaa sont détectés à « Tester l’accès au fichier » et écrits dans `csv` (`delimiter`, `header`, `encoding`, `decimal: ","`, `date: dmy`), où l’on peut les changer (« Options avancées » de l’assistant). Les options d’un autre format trouvées à la lecture sont écrites de même dans un bloc du nom du format : `xlsx: { sheet: Mesures, header: 3 }`, `xml: { records: channel/item }`, `shapefile: { layer: communes }`, `gpkg: { layer: … }`, `topojson: { object: regions }`. Une géométrie dans une autre projection que WGS 84 (Shapefile en Lambert 93, GeoPackage…) garde son SRID dans la table, et poad crée avec elle une vue `<table>_4326` qui la projette en WGS 84 (`st_transform`, `security_invoker`). Un fichier compressé (gzip, même deux fois) ou une archive ZIP d’un seul fichier se lit tel quel (`entry:` désigne le fichier d’une archive qui en contient plusieurs). Un JSON dont les lignes sont plus bas dit où dans `root` (`data.items`). Chaque valeur est convertie vers le type déclaré ; celle qui ne s’y prête pas devient vide. Une géométrie GeoJSON devient une `geometry` PostGIS.

Deux moteurs lisent une table distante, affichés dans l’écran Sources (« Moteur ») et par `poad source ls` : `file_fdw` relit tout le fichier et laisse Postgres filtrer ; Wasm transmet au lecteur les colonnes demandées et les filtres simples (`=`, `in`, `<`, `>`, `is null`…) et saute les blocs inutiles grâce au plan du fichier. Par défaut (`plan.moteur: auto`), Wasm est choisi pour un fichier d’au moins 8 Mo qui a une clé. Depuis l’engine 0.71.0 tous les types passent par Wasm, géométrie et `numeric` compris : la valeur est convertie par Postgres comme lors d’un import (montants exacts au centime, géométrie avec son SRID), et les filtres sur ces colonnes-là sont faits par Postgres ; ceux des autres colonnes restent transmis.

On s’en sert en SQL comme d’une vraie table : filtre, jointure avec les tables du projet, agrégats. Le fichier est relu en entier à chaque requête, en flux et en mémoire bornée : PostgreSQL filtre ensuite.

```sql
-- Nombre d'arrêts par commune : un GeoJSON en ligne joint à une vraie table
select c.nom, count(*)
from public.arrets_bus a
join public.communes c on c.code = a.code_commune
group by 1
order by 2 desc;

-- Un filtre
select id, nom from public.arrets_bus where code_commune = '69123';

-- Pour l'application : une vue qui lit avec les droits de l'appelant
create view public.arrets_lecture with (security_invoker = true) as
  select id, nom, geom from public.arrets_bus;
grant select on public.arrets_bus to authenticated;
grant select on public.arrets_lecture to authenticated;
```

| Règle | Pourquoi |
| --- | --- |
| Servie comme une vue, en lecture seule | Depuis la 0.70 : un fichier par adresse est lisible par tous, un fichier du Stockage par qui tu choisis à la création (tous, connectés, personne). Filtre par utilisateur facultatif ; une écriture reçoit 405. Vois « Tables distantes et liées : comme des vues ». |
| Adresses internes refusées | Réseau privé, localhost, lien local, NAT64, l’engine ou un autre projet : refusés à l’enregistrement, à chaque relecture et à chaque test. `poad-files` se connecte à l’adresse vérifiée et revérifie chaque redirection : il ne peut lire que le fichier déclaré. |
| Fichier du Stockage | Lu par `poad-files` avec un lien qui ne vaut que pour ce fichier, demandé à poad à chaque lecture, gardé en mémoire, jamais écrit dans la base, une migration ni un journal ; le bucket reste privé. |
| Lu à chaque requête | Un gros fichier ou une adresse lente rendent la requête lente : `statement_timeout` l’arrête comme une autre. Pour une copie indexée, choisis plutôt une source synchronisée. |
| Pas de credential | Une adresse publique ou un fichier du Stockage seulement, pour l’instant. |

Dans les journaux, le branchement, le retrait, les tests et les erreurs de lecture portent l’attribut `source_name` : `poad logs meta source=arrets_bus`, sans jamais l’adresse signée ni ses paramètres. Le bouton « Tester l’accès » de l’écran Sources refait la vérification et lit une ligne par PostgreSQL ; `poad source test arrets_bus` fait de même.

## Tables distantes et liées : comme des vues

Depuis l’engine 0.70, une table distante (fichier) ou liée (autre base) se comporte comme une vue : servie par l’API sous son nom (REST, OpenAPI, MCP), en lecture seule, à qui peut la lire. Une seule question, « Qui peut lire ? », posée par l’assistant à la création et reprise dans la carte API de la source : tous (`anon` et utilisateurs connectés), connectés (`authenticated`), ou personne (absente de l’API, 403 `not_exposed`). Un fichier par adresse est public par nature : il est lisible par tous sans question ; un fichier du Stockage et une table liée attendent ta réponse.

```yaml
api:
  lecture: connectes                     # tous | connectes | personne
  filtre: "owner_email = auth.email()"   # facultatif : un filtre par utilisateur, comme une politique RLS
  debit: 30/min                          # facultatif : par appelant ; 60/min par défaut
  pagination: 100                        # facultatif : lignes au plus par appel
  delai: 30s                             # facultatif : 1 s à 120 s ; 10 s par défaut
```

| Règle | Ce qui se passe |
| --- | --- |
| Lecture seule | `POST`, `PATCH` et `DELETE` reçoivent 405 : la donnée vit ailleurs, poad ne l’écrit pas. |
| Filtre par utilisateur | Facultatif (« Filtrer par utilisateur » dans la carte API) : une condition SQL sur les colonnes, vérifiée par Postgres avant d’être posée. La table n’est alors lue que par sa vue protégée, qui applique le filtre à chaque appel. |
| Débit | Par ressource et par appelant (l’utilisateur, sinon le rôle) : 60 appels par minute par défaut ; au-delà, 429. Une table distante relit souvent tout son fichier : c’est le garde-fou de l’origine. |
| Délai | 10 s par défaut, à la place de celui du rôle ; dépassé, 504 `remote_timeout`. Réglable de 1 s à 120 s (« Garde-fous » de la carte API). |

```bash
curl "$POAD_URL/rest/v1/arrets_bus?select=id,nom&code_commune=eq.69123" -H "apikey: $POAD_ANON_KEY"
```

> **Où le réglage est écrit**
> Dans la déclaration de la source : `poad/sources/<nom>.yaml` pour un projet dans git, la base de la console sinon. Il suit donc la source d’un environnement à l’autre.

## Relations sans clé étrangère

Postgres refuse une clé étrangère vers une table étrangère ou depuis une vue. Une relation déclarée en tient lieu pour l’API : `gares.code_commune → communes.code`, entre tables, vues, tables distantes et liées, suivie dans les deux sens par `include` (et `select=*,commune(*)`). Rien n’est imposé : une valeur sans correspondance ne bloque aucune écriture. Elles se gèrent dans l’écran Tables, bouton « Relations » : la liste de celles qui partent de la table et de celles qui y arrivent, l’ajout (colonne → table.colonne), le retrait, des suggestions d’après les noms, les types et un échantillon de valeurs, et une vérification à la demande des liens cassés (« 12 gares pointent vers une commune absente »).

| Colonne de… | Où la relation est gardée |
| --- | --- |
| Une source (table distante, liée ou copiée) | Dans `relations:` de `poad/sources/<nom>.yaml` : la table est recréée d’après ce fichier. |
| Une table ou une vue du projet | Dans le commentaire de la colonne, `@poad {"relation": …}`, écrit par une migration de `poad/migrations` (créée et appliquée tout de suite) : il suit le renommage de la table et part avec la colonne. |

```yaml
relations:
  - colonne: code_commune
    vers: public.communes.code
    nom: commune             # facultatif : le nom dans include et select=*,commune(*)
```

```sql
comment on column public.releves.code_commune is
  '@poad {"relation": {"to": "public.communes.code", "name": "commune"}}';
```

Le schéma de la base trace les clés étrangères en trait plein et les relations déclarées en pointillés.

## Montée de la 0.69 à la 0.70

Rien ne s’ouvre en douce à la montée. Une table distante ou liée déjà exposée en 0.69 garde son exposition, ses rôles et son filtre. Une table privée en 0.69 (sans bloc `api`) reste privée : poad écrit `lecture: personne` dans sa déclaration, et la carte API le signale ; choisis qui peut la lire pour la servir. Une table créée ensuite suit la règle de la 0.70 : un fichier par adresse est lisible par tous, un fichier du Stockage et une table liée par qui tu choisis.

| En 0.69 | Après la montée |
| --- | --- |
| Exposée (`api: { expose: true, roles: … }`) | Inchangée. |
| Privée (sans bloc `api`) | Privée, `lecture: personne` écrit dans sa déclaration. |
| Pas encore créée | La règle de la 0.70 : fichier par adresse, lisible par tous ; sinon, la réponse à « Qui peut lire ? ». |

## Importer un fichier : les formats

L’écran Sources lit une adresse ou un fichier envoyé et le range dans une table, une fois ou à intervalle régulier. Le format se reconnaît seul, à l’extension, au type annoncé ou au contenu ; l’assistant « Nouvelle source » résume en une ligne ce qu’il a détecté, garde les réglages à la main dans « Options avancées » (fermées par défaut) et montre les premières lignes avant d’écrire `poad/sources/<table>.yaml`.

| Format | Une ligne de la table, c’est… | Options (bloc du même nom dans origin) |
| --- | --- | --- |
| JSON, GeoJSON, JSONL | un élément du tableau de lignes, une Feature, une ligne du fichier | `root` (JSON) : où est le tableau |
| CSV | une ligne après l’en-tête | `csv` : `delimiter`, `header`, `encoding` |
| ICS (agenda) | un événement (VEVENT) : `uid`, `summary`, `dtstart`, `dtend`, `all_day`, `location`, `rrule`… | `ics: { expand: { until: "2027-12-31" } }` : une ligne par occurrence d’un événement répété |
| XLSX, ODS (classeurs) | une ligne de la feuille, sous la ligne d’en-tête | `xlsx: { sheet: "Feuil1", header: 3 }` : feuille par nom ou position (sinon la première qui a des lignes, écrite dans la déclaration), ligne d’en-tête (sinon devinée) |
| XML (RSS, Atom…) | un élément répété (`item`, `entry`) : attributs en `@nom` | `xml: { records: "channel/item" }` ; RSS et Atom sont reconnus seuls |
| KML, KMZ | un Placemark : `name`, `description`, `folder`, `geometry`, puis ses données étendues | aucune |
| GPX | un point de passage, un itinéraire ou une trace : `kind`, `name`, `geometry` | `gpx: { kinds: [trk] }` : seulement les traces |
| TopoJSON | un objet géométrique d’un objet de la topologie : ses propriétés, `geometry` | `topojson: { object: regions }` (sinon le premier) |
| Shapefile (archive .zip) | un enregistrement : ses attributs (.dbf, encodage du .cpg), `geometry` dans la projection du .prj | `shapefile: { layer: communes }` : le .shp à lire si l’archive en a plusieurs |
| GeoPackage | une ligne de la couche : ses colonnes, `geometry` dans le SRID de la couche | `gpkg: { layer: … }` (sinon la seule, ou la première) |
| FlatGeobuf | une entité : ses propriétés, `geometry` | aucune |
| Parquet | une ligne du fichier | aucune |

Un agenda déclaré pour un an glissant, avec les répétitions développées :

```yaml
name: agenda
mode: synchronized
origin:
  kind: rest
  url: https://www.exemple.fr/agenda.ics
  format: ics
  ics: { expand: { until: "2027-12-31" } }
table: public.agenda
key: [uid, instance]
columns:
  uid: { type: text }
  instance: { type: timestamptz }
  titre: { type: text, from: summary }
  debut: { type: timestamptz, from: dtstart }
  lieu: { type: "geometry(Point, 4326)", from: geo, transform: geojson }
refresh:
  every: "0 4 * * *"
```

- Heures : une heure avec fuseau (TZID, nom Windows d’Outlook, VTIMEZONE du fichier) arrive en UTC, `2026-12-24T19:30:00Z` ; un événement d’une journée garde sa date seule.
- Classeurs : les dates sont de vraies dates, une formule donne la valeur calculée par le tableur, une cellule fusionnée répète sa valeur. Les `.xls` ne sont pas lus : enregistre le fichier en `.xlsx`.
- Géométries (KML, KMZ, GPX, `geo` d’un agenda) : GeoJSON en deux dimensions, à charger avec `transform: geojson` dans une colonne `geometry`.

> **Un seul lecteur**
> Ces formats sont lus par l’étape « lire » du flow de la source, y compris pour l’aperçu de l’assistant : ce que tu vois est ce que la synchronisation chargera. L’aperçu apparaît dans l’historique des flows (`echantillon-…`) et ses lignes dans les journaux.

> **Fichiers refusés**
> Un XML avec une déclaration DOCTYPE (entités), une archive dont la compression est anormale (plus de 200 fois), qui dépasse 1 Gio décompressé par fichier ou compte plus de 10 000 fichiers : l’étape échoue avec un message, rien n’est chargé.

## Des types à jour

`poad gen types` écrit les types TypeScript de ta base. Avec eux, les noms de tables, de colonnes et de relations se complètent dans l’éditeur, et une faute de frappe devient une erreur de compilation.

```typescript
import type { Database } from './types/database';

const poad = createClient<Database>(url, ANON_KEY);
```

## Dans la console

- Base de données › Tables
- Base de données › Politiques RLS
- Base de données › Fonctions SQL
- Base de données › Déclencheurs
- Base de données › Migrations

### Nouvelle table

**Base de données › Tables › Nouvelle table** prend une liste de champs : nom, type, Obligatoire, valeur par défaut simple. La clé `id` est créée d’office, et tout part en une seule migration, avec un commit « Table prets : créée (4 champs) ». Les liens, les choix et la position s’ajoutent ensuite avec **+** dans la grille. L’outil MCP `db_create_table` accepte aussi `fields`.

L’onglet **Contraintes** d’une table règle le message que voit l’utilisateur quand une contrainte refuse une écriture : voir [Erreurs](https://docs.poad.io/0.94/fr/erreurs/).

## Changer un champ

Base de données › Tables, bouton Champs, puis le crayon d’un champ : son type, obligatoire, unique, sa valeur par défaut, ou un lien vers une autre table. Avant d’enregistrer, la console lit la table : si des valeurs n’entrent pas dans le nouveau type (« abc » dans un nombre, un lien vers une ligne absente), rien ne change et tu vois ces lignes. Tu les corriges, ou tu choisis de les vider : seulement celles qui sont montrées. Le changement devient une migration ; rejouée ailleurs, elle s’arrête sur une valeur que personne n’a vue.
