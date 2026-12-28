# Requête nommée

> Une requête SQL avec des :paramètres devient une fonction servie en RPC ; Postgres déduit les types.

Dans **Base de données › Fonctions SQL › Nouvelle fonction**, le choix **Requête** part d’une requête (**SQL** garde le formulaire assisté et la définition complète). Chaque `:nom` devient un paramètre.

```sql
select c.id, c.total, c.passee_le
from commandes c
where c.client_id = :client
  and c.passee_le >= :depuis
order by c.passee_le desc
```

## Déduit

Tout vient de Postgres (prepare / describe, puis le plan), jamais d’une supposition :

- **Paramètres** et leurs types ;
- **Résultat** : les colonnes et leurs types ;
- **Nature** : lecture seule (`stable`) ou écriture (`volatile`), RLS appliqué sur chaque table lue, toujours `security invoker` ;
- **Adresse** : `POST /rest/v1/rpc/<nom>`, à copier.

## Essai, SQL généré, Utilisations

**Essai** joue la requête sous un utilisateur choisi (ou en visiteur), avec son RLS, dans une transaction toujours annulée : rien n’est écrit. **SQL généré** montre la fonction ; **Utilisations** les applications, flows, fonctions et tests qui l’appellent.

```sql
create or replace function public.commandes_recentes(client uuid, depuis date)
returns table (id uuid, total numeric, passee_le timestamptz)
language sql stable security invoker set search_path = ''
as $$
  select c.id, c.total, c.passee_le
  from public.commandes c
  where c.client_id = client and c.passee_le >= depuis
  order by c.passee_le desc
$$;
grant execute on function public.commandes_recentes(uuid, date) to authenticated;
```

**Créer la fonction** l’écrit en migration dans `poad/migrations` ; la requête d’origine est gardée dans son commentaire.

```typescript
const { data } = await poad.rpc('commandes_recentes', { client: 'b9…', depuis: '2026-11-01' });
```

## Assistants (MCP)

`db_named_query` : `describe`, `try`, `create`, `usages`. L’appel se fait ensuite par `project_call_api` (`POST /rest/v1/rpc/<nom>`).

## Journaux

```bash
poad logs meta event=named_query_created
poad logs meta event=named_query_tried function=commandes_recentes
```

> Jamais le texte de la requête, une valeur de paramètre ni une ligne du résultat dans les journaux.
