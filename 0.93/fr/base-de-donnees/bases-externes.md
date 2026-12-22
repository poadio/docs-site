# Bases externes

> PostgreSQL, MySQL, Oracle, SQL Server ou un fichier SQLite du Stockage : une connexion, des tables liées lues sans copie, et l’écriture seulement si tu l’autorises.

Une base qui vit ailleurs (l’ERP, la compta, un entrepôt de données) se branche à ton projet par une connexion. Tu la lis en SQL comme une table du projet, sans rien copier : c’est une **table liée**. Tes fonctions, tes flows et le MCP l’interrogent aussi. Tout est **en lecture seule par défaut**.

| Base | Type de connexion | À savoir |
| --- | --- | --- |
| PostgreSQL | Base PostgreSQL | Port 5432 par défaut. |
| MySQL, MariaDB | Base MySQL | Port 3306 par défaut. |
| Oracle | Base Oracle (ou Oracle Database) | Port 1521 ; le champ « Service » prend le SERVICE_NAME, par exemple `ORCLPDB1`. |
| SQL Server, Azure SQL | Base SQL Server (ou Microsoft SQL Server) | Port 1433 ; un identifiant SQL Server, pas un compte Windows. |
| SQLite | Fichier SQLite | Un fichier du Stockage du projet (`.sqlite`, `.sqlite3`, `.db`), 512 Mio au plus. Aucun réseau. |

## Déclarer une connexion

Dans **Projet › Services externes**, crée une connexion du type de ta base. Remplis Hôte, Port, Base (Service pour Oracle), Utilisateur, Mot de passe et Chiffrement (TLS). Pour un fichier SQLite, choisis seulement le fichier dans le Stockage.

Le fichier `poad/connections/<nom>.yaml` porte le type et suit git. Les valeurs vont au coffre, une par environnement : le mot de passe n’est jamais écrit dans un fichier ni dans un journal. Voir [Variables et connexions](https://docs.poad.io/0.93/fr/variables-et-credentials/).

```yaml
# poad/connections/entrepot.yaml
type: generique-oracle      # ou generique-postgres, -mysql, -sqlserver, -sqlite
# hôte, port, service, utilisateur, mot de passe et TLS : au coffre, une valeur par environnement
```

« Tester » essaie la connexion et rend le résultat, ou l’erreur de la base. En ligne de commande :

```shell
# le mot de passe ne passe jamais en argument : variable POAD_SECRET_<CLÉ>
POAD_SECRET_PASSWORD=… poad connection add entrepot --type generique-oracle \
  --set host=oracle.exemple.fr --set port=1521 --set database=ORCLPDB1 --set user=lecteur

poad connection test entrepot
```

### Chiffrement (TLS)

| Choix | Ce qui se passe |
| --- | --- |
| Exigé (par défaut) | La connexion est chiffrée, mais le certificat n’est pas vérifié. Pour une base à certificat interne ou auto-signé. |
| Exigé, certificat et nom d’hôte vérifiés | Chiffrée, et le certificat est contrôlé contre le nom d’hôte. Conseillé pour Azure SQL. |
| Désactivé | En clair : à éviter hors d’un réseau de confiance. Sur SQL Server, seule l’ouverture de session reste chiffrée. |

Une table liée MySQL passe par un relais : « Exigé » chiffre et vérifie que le certificat vient d’une autorité reconnue, mais pas son nom. Un serveur MySQL au certificat auto-signé se lit en « Désactivé ».

## Tables liées

Dans **Data › Sources**, « Nouvelle source », origine « Connecteur », choisis la connexion. Pour Oracle, SQL Server et SQLite, la connexion porte tout : clique sur « Tester ». Pour PostgreSQL et MySQL, l’assistant s’ouvre prérempli (hôte, base, TLS), puis « Tester la connexion ».

Tu choisis ensuite le schéma (sauf pour MySQL) et la table, parmi celles que l’utilisateur de la connexion peut lire. Les colonnes sont proposées d’après la table distante : garde-les, renomme-les ou change leur type. La table locale est créée dans `public`.

Quand la base a plusieurs tables, la carte « Plusieurs tables » les liste avec une case chacune : « Filtrer », « Tout cocher », puis « Créer N table(s) liée(s) ». Chaque table cochée devient une table liée, avec **une migration par table**. La migration ne contient ni identifiant ni mot de passe.

- **« Qui peut lire ? »** se choisit à la création : **Tous** (visiteurs et utilisateurs connectés), **Connectés** (sans compte : 403) ou **Personne** (absente de l’API, 403 `not_exposed` : lis-la en SQL). Tu le changes ensuite dans la carte API de la table.
- **Lecture seule par l’API** : une table liée est servie comme une vue. Une écriture reçoit 405, même quand la connexion autorise l’écriture.
- **La clé primaire est lue** et cochée d’office. Elle est indicative : rien n’est rangé par clé, elle documente la table et sert aux jointures.
- **Rien n’est copié** : chaque requête lit la base distante. Si elle est lente ou arrêtée, la requête l’est aussi. Seul un fichier SQLite est copié (voir plus bas).
- Les filtres simples (égalité sur un entier, `is null`…) sont transmis à la base ; le reste est filtré par Postgres après lecture.

```sql
-- Une table liée se lit comme une table du projet
select v.id, v.vu, c.nom
from public.ventes v                  -- SQL Server, lue à chaque requête
join public.communes c on c.id = v.commune_id
where v.id > 1000;                    -- filtre sur un entier : transmis à SQL Server
```

### Types et géométries

| Base | Géométries | Autres types |
| --- | --- | --- |
| Oracle | `SDO_GEOMETRY` lue en `geometry` PostGIS, avec le SRID des métadonnées spatiales (8307, 8192 et 4327 deviennent 4326). | `DATE` → `timestamp(0)` ; `NUMBER` sans précision → `numeric` exact, jamais un flottant ; `JSON` → `jsonb`. |
| SQL Server, Azure SQL | `geometry` et `geography` lues en `geometry` PostGIS, avec le SRID de chaque valeur : la colonne n’impose pas de SRID. | `uniqueidentifier` → `uuid` ; `datetime` → `timestamp(3)` ; `datetimeoffset` → `timestamptz` ; `money` → `numeric(19,4)`. |
| MySQL, MariaDB | Proposées en `text`. | `ENUM`, `bit` et `set` en `text`. |
| SQLite | — | Le type déclaré, selon l’affinité de SQLite. 200 lignes sont lues : des valeurs d’un autre genre que le type (texte dans un `INTEGER`, date non ISO) font proposer `text`. |

## Écrire dans la base

Une connexion de base est en lecture seule partout : fonctions, flows, MCP, console, tables liées. Pour écrire, coche « Autoriser l’écriture » dans la connexion. La console prévient : « poad pourra modifier cette base : fonctions, flows et MCP. Préfère un compte limité. »

```yaml
# poad/connections/entrepot.yaml
type: generique-postgres
allow:
  write: true      # poad peut écrire : fonctions, flows, MCP
```

- Est admise **une seule instruction** `INSERT`, `UPDATE`, `DELETE` ou `MERGE`, y compris dans un `WITH`. Le reste (création de table, `EXEC`, plusieurs instructions…) reste refusé.
- Sans la case, l’écriture est refusée avant de joindre la base : 403 `dbgate_write_refused`, avec le nom de la connexion et le fichier à modifier.
- L’écriture se fait dans une transaction, validée seulement si la réponse n’est pas coupée (sinon annulée, 413).
- Un fichier SQLite reste en lecture seule, même avec la case. Une table liée aussi.
- Donne à poad un compte limité aux tables utiles. Pour la lecture seule sur SQL Server, un membre de `db_datareader` suffit.

| Depuis | Appel | Dans les journaux |
| --- | --- | --- |
| Une fonction | `db('entrepot').query(sql, params, { mode })` de `@poadio/functions` | `function`, `request_id` |
| Un flow | Étape « Base de données » (`database@1.0.0`), sans conteneur | `flow`, `run_id`, `step` |
| Le MCP | Outil `connection_query` (droit `connections:run` ; écrire demande aussi le profil Développement) | `caller: meta` |

Les paramètres sont liés dans l’ordre des marques du moteur : `$1` (PostgreSQL), `?` (MySQL, SQLite), `:1` (Oracle), `@p1` (SQL Server). `mode: 'rows'` rend les lignes ; `mode: 'execute'` rend le nombre de lignes touchées.

```typescript
import { db } from '@poadio/functions';

export default {
  async fetch(request: Request): Promise<Response> {
    // Lecture : paramètres liés, jamais de valeur collée dans le SQL
    const { rows } = await db('entrepot').query('select id, nom from clients where pays = $1', ['FR']);

    // Écriture : seulement si la connexion porte allow.write
    const r = await db('entrepot').query('insert into visites(page) values ($1)', ['/'], { mode: 'execute' });
    return Response.json({ clients: rows, ajoutees: r.rowsAffected });
  },
};
```

```json
{ "type": "connector", "connector": "database@1.0.0", "connection": "entrepot",
  "params": { "sql": "insert into visites(page, vue_le) values ($1, now())", "params": ["{{ trigger.page }}"], "mode": "execute" } }
```

Sans « Autoriser l’écriture », l’étape échoue sans nouvelle tentative. Voir [Flows](https://docs.poad.io/0.93/fr/flows/) et [Fonctions](https://docs.poad.io/0.93/fr/fonctions/).

## La sortie et ses règles

Fonctions, flows, MCP, « Tester », inspection et tables liées Oracle et SQL Server joignent la base par la sortie de l’engine, comme tout appel vers l’extérieur. Une table liée MySQL passe par un relais de la sortie. Un fichier SQLite est lu dans le Stockage, sans réseau.

- Les adresses internes sont toujours refusées (réseau privé, localhost, lien local, l’engine lui-même) : `egress_internal_address`.
- Le nom est résolu une fois et la connexion part vers l’adresse vérifiée ; TLS se négocie sur le nom de l’hôte.
- En mode « déclaré seulement » de la sortie (`[egress]` de `poad/config.toml`), un hôte qui n’est ni dans la liste du projet ni l’adresse d’une connexion est refusé : `egress_not_declared`.

## Journaux

Chaque appel laisse une ligne dans le puits de logs, service `dbgate` : nom de la connexion, moteur, nombre de lignes, écriture ou non, durée. Jamais le SQL, les valeurs liées, l’identifiant ni le mot de passe. Voir [Journaux](https://docs.poad.io/0.93/fr/journaux/).

```shell
poad logs dbgate                          # une ligne par appel : essai, inspection, requête, lecture
poad logs dbgate connection=entrepot
poad logs dbgate event=db_refused         # refus avant la base (écriture non autorisée…)
poad logs dbgate event=db_scan            # lectures des tables liées Oracle, SQL Server, SQLite
poad logs egress caller=dbgate            # chaque tunnel ouvert par la sortie
```

## Limites connues

- **SQL Server, dates et heures** : un filtre sur une colonne `datetime`, `datetime2` ou `datetimeoffset` n’est jamais transmis, car SQL Server n’arrondit pas comme Postgres. Postgres filtre après lecture. Seuls les filtres sur `date` sont transmis.
- **SQL Server, `<>` sur du texte** : jamais transmis, car la collation ignore souvent la casse et les espaces de fin. `=` et `in` le sont ; Postgres revérifie les lignes rendues.
- **SQL Server, `geography`** : lue en `geometry` PostGIS, sans type `geography`. Pour un calcul sur la sphère, convertis côté Postgres (`::geography`).
- **Oracle, filtres** : jamais sur un `numeric`, une géométrie, du binaire, du `jsonb`, ni un `in` de plus de 1 000 valeurs. Jamais sur la chaîne vide, qu’Oracle tient pour NULL.
- **Oracle et SQL Server, `LIMIT` depuis psql** : quand un client s’arrête au milieu d’une page et se déconnecte aussitôt, la session ouverte sur la base distante reste jusqu’à 60 s. Par l’API, elle se ferme dans la seconde.
- **SQLite** : le fichier est copié (512 Mio au plus, sinon `dbgate_byte_cap`), jamais modifié. Remplacer le fichier dans le Stockage met la table à jour ; une lecture déjà commencée finit sur l’ancienne copie. Pas de filtre transmis sur `<>` entre textes, les dates, les booléens ni les décimaux.
- **MySQL** : pas de renommage de colonne dans une table liée ; le nom du certificat n’est pas vérifié (voir TLS).
- **PostgreSQL, table liée** : elle est lue par Postgres lui-même et sort encore en direct, pas par la sortie. L’adresse reste vérifiée à l’enregistrement, à chaque relecture et à chaque test.
- **Plafonds** : 100 000 lignes, 64 Mio et 16 Mio par cellule pour une lecture ; au-delà, une erreur (`dbgate_row_cap`, `dbgate_byte_cap`), jamais une réponse coupée sans le dire. Délai de 30 s par défaut, 120 s au plus (`dbgate_timeout`). Au plus 32 connexions à la fois (`dbgate_busy`).

## Dans la console

- Projet › Services externes
- Data › Sources
