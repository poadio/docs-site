# Qui exécute ton code

> Déclencheurs, migrations, imports, tests, éditeur de données et étapes SQL des flows tournent sous un rôle qui ne lit jamais le coffre : ce qui est permis, ce qui est refusé, ce qui change dans un déclencheur.

Tout le code que tu écris pour un projet s’exécute sous un rôle qui **ne lit jamais le coffre** : ni les variables secrètes, ni les clés des connexions, ni les clés de signature de l’authentification, ni les jetons de session. Seul le code de poad s’en sert, pour faire marcher tes fonctions, tes flows et tes connexions.

## Ce qui ne lit jamais le coffre

- Les fonctions de tes déclencheurs, quel que soit celui qui écrit la ligne (API, authentification, stockage, console).
- Tes migrations, qu’elles passent par `poad migrate`, un déploiement, la console ou l’assistant.
- L’éditeur SQL, l’import SQL, l’éditeur de données de la console et l’outil MCP `db_execute_sql`.
- Les tests SQL (`poad test`).
- Les imports de fichiers, les seeds et les hooks SQL de l’authentification.
- Les étapes SQL des flows : chacune tourne sous un rôle à durée limitée, jamais en superutilisateur.

Une lecture du coffre est refusée (`secret_read_refused`, 403), même détournée (`execute 'va' || 'ult…'`). Tes secrets servent par référence, `{{ vars.NOM }}` : dans une fonction (`env.NOM`), un flow, l’en-tête d’une API externe. Voir [Variables et connexions](https://docs.poad.io/0.93/fr/variables-et-credentials/).

## Ce qu’une migration peut faire

- `create extension` pour une extension de la liste : PostGIS, pgRouting, pgvector, pg_trgm, pg_cron, pg_net, pg_partman… Les autres (file_fdw, dblink, plpython…) sont refusées.
- `create extension postgis` sans `with schema` l’installe dans le schéma `extensions`, comme avant, et `geometry` se trouve sans préfixe. `with schema public` est respecté.
- Un déclencheur sur `auth.users`, dont la fonction est dans `public` ou un schéma de ton projet (le classique `handle_new_user`).
- Une politique sur `storage.objects`.
- Les rôles du projet : ils se déclarent dans une migration, plus dans l’éditeur SQL.
- Les tâches `pg_cron`.
- `CREATE INDEX CONCURRENTLY`, `VACUUM`, `ALTER TYPE … ADD VALUE` : un seul par fichier, appliqué à part.
- Ce qu’une migration crée dans `public` reçoit les droits par défaut du projet (anon, authenticated, service_role), comme une table créée dans l’éditeur SQL ; un `GRANT` ou un `REVOKE` écrit dans la migration les remplace. Une migration peut aussi mettre une table au temps réel.

```sql
create extension if not exists postgis;   -- va dans le schéma extensions
create extension if not exists pg_cron;

create function public.handle_new_user() returns trigger
language plpgsql as $$
begin
  insert into public.profils (id, email) values (new.id, new.email);
  return new;
end $$;

create trigger on_auth_user_created
  after insert on auth.users
  for each row execute function public.handle_new_user();

create policy "chacun lit les avatars" on storage.objects
  for select to authenticated using (bucket_id = 'avatars');

select cron.schedule('purge-brouillons', '0 3 * * *', 'delete from brouillons where cree_le < now() - interval ''30 days''');
```

## Dans un déclencheur

La fonction d’un déclencheur de ton projet s’exécute au nom du rôle du projet (`poad_sql`), pas de celui qui écrit la ligne :

- `current_user` vaut `poad_sql`, plus `authenticated` ni `anon`.
- **Le RLS ne s’applique pas** : ce que la fonction écrit dans d’autres tables passe outre leurs politiques. Vérifie toi-même ce qu’elle a le droit de faire.
- Pour savoir qui écrit, lis `auth.uid()` et `auth.role()` : ils viennent de la requête.
- À la montée de version, l’avertissement `poad_trigger_reads_current_user` nomme chaque déclencheur existant qui lit `current_user`, `session_user` ou `current_role`.

```sql
create function public.noter_auteur() returns trigger
language plpgsql as $$
begin
  new.auteur := auth.uid();   -- et non current_user
  return new;
end $$;
```

## Une fonction SECURITY DEFINER qui lisait le coffre

Une fonction `SECURITY DEFINER` de ton projet appartient au rôle du projet : si elle lisait un secret dans le coffre, elle ne le peut plus (avertissement `poad_definer_lowered` à la montée). Range la valeur dans une variable secrète et passe-la par `{{ vars.NOM }}` là où elle sert : une fonction, un flow, l’en-tête d’une [API externe](https://docs.poad.io/0.93/fr/api-externes/). Un hook SQL de l’authentification ne lit plus le coffre non plus (`hook_failed`, code 42501).

## Refus

| Code | Quand |
| --- | --- |
| `secret_read_refused` | Ton code lit le coffre : éditeur de données, import, SQL libre (403). |
| `migration_psql_command` | Une ligne de migration commence par une commande psql (`\c`, `\i`, `\!`) : refusé avant d’appliquer quoi que ce soit. Une migration ne change pas de base. |
| `system_table_alter_refused` | Une valeur par défaut, une contrainte, un index, une règle ou un type de ton projet sur une table de poad, ou la suppression d’un de ses objets. |
| `system_trigger_refused` | Un déclencheur de ton projet sur une table de poad qui appelle une fonction de poad ou d’une extension. |
| `cron_job_owner_refused` | Une tâche `pg_cron` créée au nom d’un autre rôle : elle tourne toujours sous le rôle des migrations. |
| `migration_apart_refused` | Un fichier appliqué à part (`CREATE INDEX CONCURRENTLY`, `VACUUM`, `ALTER TYPE … ADD VALUE`) qui contient autre chose. |

Un déclencheur que ton projet a posé sur une table de poad se retire par `select poad.drop_system_trigger('auth.users', 'nom');`. Chaque refus est dans [poad logs](https://docs.poad.io/0.93/fr/journaux/), avec son code.
