# DuckDB (pg_duckdb)

> DuckDB dans Postgres : requêtes analytiques rapides et données froides archivées en Parquet compressé dans le Stockage du projet, relues ou rechargées à la demande.

## Activer

pg_duckdb est dans l’image de l’engine (version 1.2.2, licence MIT) mais pas installée dans ta base. Une migration l’active ; elle apparaît alors dans « Base de données › Extensions » et dans l’outil MCP `db_list_extensions`.

```sql
create extension if not exists pg_duckdb with schema extensions;
```

## Qui peut s’en servir

| Rôle | DuckDB | Fichiers du serveur | URL | Extensions DuckDB |
| --- | --- | --- | --- | --- |
| anon, authenticated, service_role, rôles du projet | non (« DuckDB execution is not allowed ») | non | non | non |
| membre de `poad_duckdb` (aucun par défaut) | oui, le RLS s’applique | non | non | non |
| administration (console, MCP, migrations) | oui | dossier d’échange seulement | non | non |

Les rôles de l’API n’exécutent jamais DuckDB : les fonctions de pg_duckdb ne sont pas des routes de l’API, et les appeler en SQL est refusé. Aucune extension DuckDB n’est téléchargée (parquet, json, icu et httpfs sont déjà dans la bibliothèque) et DuckDB n’appelle aucune adresse. Une requête passée par DuckDB lit les tables de Postgres avec les droits et les politiques RLS de qui l’exécute.

> Ne donne `poad_duckdb` à un rôle de l’API que si tu sais pourquoi. Et n’active pas `duckdb.force_execution` pour toute la base : réserve-le à une session d’analyse.

## Analytique

```sql
-- Analytique : DuckDB lit la table, le RLS de qui l'appelle s'applique
set duckdb.force_execution = on;
select capteur, avg(valeur), count(*) from public.mesures group by capteur;
reset duckdb.force_execution;
```

## Données froides en Parquet

Le chemin sûr passe par l’engine : il écrit le fichier Parquet (zstd par défaut), le dépose dans un bucket du projet, puis l’efface de son disque. Jamais d’accès direct au disque du Stockage ni d’URL donnée à DuckDB. Chaque export, lecture et restauration va au puits de logs (`poad logs meta event=duckdb_export`), avec la table, le bucket, le chemin, les lignes et la durée.

```text
db_duckdb_export_parquet  { table: "public.mesures", bucket: "archives", path: "mesures/2025.parquet" }
db_duckdb_read_parquet    { bucket: "archives", path: "mesures/2025.parquet", limit: 20 }
db_duckdb_restore_parquet { table: "public.mesures", bucket: "archives", path: "mesures/2025.parquet" }
```

Les mêmes opérations sont des routes de l’API d’administration (`/meta/v1/duckdb/export`, `/read`, `/restore`, clé service_role). Pour servir un fichier Parquet à tes utilisateurs, déclare une table distante sur ce fichier ([Base de données](https://docs.poad.io/0.93/fr/base-de-donnees/)) : l’API la sert comme une vue, à qui peut la lire.
