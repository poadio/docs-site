# Code Mode (MCP)

> Un assistant écrit un court script qui enchaîne les outils du serveur MCP dans l’engine, avec les droits de son jeton : un appel au lieu de dizaines, et beaucoup moins de jetons.

*Un seul appel : le script tourne dans un bac à sable de l’engine, appelle les outils avec les droits du jeton, et seul son résultat revient.*

- Assistant — écrit un script
- run_code — un seul appel MCP
- Bac à sable — workerd jetable, sans réseau
- Outils du jeton — scopes, rôle, RLS
- Résultat — seul ce que le script renvoie

Avec des appels d’outils classiques, l’assistant fait un tour par étape et lit chaque résultat. En **Code Mode**, il écrit un court script qui enchaîne les appels et ne lit que ce que le script renvoie : moins de tours, beaucoup moins de jetons. Sur le calcul de 50 commandes, on passe de 51 appels (environ 5 900 jetons) à un seul (environ 110). Disponible depuis l’engine 0.90.5 (serveur MCP 0.16.0).

## Lancer un script : run_code

```typescript
const { tables } = await tools.db_list_tables({ fields: ["name"] });
const out: Record<string, number> = {};
for (const t of tables) out[t.name] = await data.from(t.name).count();
return out;
```

Le script est le corps d’une fonction `async`, en TypeScript ou en JavaScript : `await` partout, puis `return`. Il trouve, déjà branchés sur le jeton MCP de l’appelant (ses scopes, son rôle et le RLS) :

| Nom | Ce qu’il donne |
| --- | --- |
| `tools` | tous les outils du jeton, typés ; un échec lève `PoadToolError` (`code`, `message`, `hint`) |
| `data` | `from(table)`, `.find(filtre)`, `.select(…)`, `.order(…)`, `.limit(n)`, `.count(filtre)`, `.insert(lignes)`, `.update(filtre, valeurs)`, `.delete(filtre)`, `graphql(requête, variables)` |
| `storage` | `list(bucket, préfixe?)`, `read(bucket, chemin)`, `write(bucket, chemin, texte, type?)`, `remove(bucket, chemins)`, `signedUrl(bucket, chemin)` |
| `flows` | `run(nom, entrée)`, `get(runId)` |

```typescript
const table = await tools.db_describe_table({ table: "notes" });
const open = await data.from("notes").find({ done: false })
  .select("id", "title").order("id").limit(10);
```

Les types sont dans la ressource `poad://types/run_code.d.ts`. Le résultat :

```json
{
  "result": { "m_clients": 150, "m_commandes": 300 },
  "logs": [{ "level": "info", "msg": "…" }],
  "duration_ms": 44,
  "tool_calls": 9
}
```

En cas d’échec, l’erreur est structurée et garde les lignes de console écrites avant : `timeout`, `script_error` (avec la pile), `compile_error`, `sandbox_error` (mémoire), `too_many_calls`, `output_too_large`, ou le code d’un outil (`scope_missing`, `not_found`…).

> **Les droits du jeton, rien de plus**
> Le script ne voit aucune clé ni aucun jeton : ses appels portent une capacité éphémère qu’il ne peut pas lire, reliée par le serveur MCP au jeton de l’appelant. Un jeton au nom d’un utilisateur ne lit que les lignes que le RLS lui laisse ; un outil hors de ses scopes est refusé (`scope_missing`).

## Limites

- Un workerd jetable par exécution, le même moteur que les fonctions du projet, tué à la fin ou au délai : une boucle infinie ne bloque rien d’autre.
- 10 s par défaut, 30 s au plus (`timeout_ms`) ; 128 Mo de mémoire ; 4 scripts à la fois par projet ; 200 appels d’outils par exécution.
- Pas de réseau (`fetch`, sockets et WebSocket refusés, Postgres compris), pas de Node (`process`, `require`, modules, fichiers). `run_code` ne s’appelle pas lui-même.

## Journaux

```bash
poad logs mcp tool=run_code     # l’appel et chaque console.* du script
poad logs request=<id>           # en plus, chaque appel d’outil du script
```

## Mesures

Trois tâches réelles sur une base de 8 tables (engine 0.90.2 contre serveur MCP 0.16.0, projet local, 07/12/2026). Jetons estimés à 4 caractères par jeton, ce que le modèle écrit et lit. Chaque appel classique coûte aussi un tour de modèle, de l’ordre de quelques secondes ; run_code ajoute environ 20 ms.

| Tâche | Mode | Appels (tours) | Jetons estimés |
| --- | --- | --- | --- |
| Compter les lignes de chaque table | avant 0.90.5 | 10 | ~980 |
|  | outils classiques | 10 | ~235 |
|  | `run_code` | **1** | **~116** |
| Tables sous RLS sans politique | avant 0.90.5 | 2 | ~1 580 |
|  | outils classiques | 2 | ~590 |
|  | `run_code` | **1** | **~112** |
| Calculer le TTC de 50 commandes | avant 0.90.5 | 51 | ~5 900 |
|  | outils classiques | 51 | ~4 780 |
|  | `run_code` | **1** | **~107** |

La liste des outils raccourcit, alors que chaque outil y gagne un schéma de sortie :

| `tools/list` (jeton de développement) | Outils | Caractères | Jetons estimés |
| --- | --- | --- | --- |
| avant (mcp 0.15.1) | 143 | 119 540 | ~29 900 |
| mcp 0.16.0 | 147 | 115 445 | ~28 900 |

## Trouver un outil

`tools_search { query: "count rows" }` rend les outils les plus proches (nom, famille, résumé). Avec `detail: "full"`, il ajoute leur notice, leurs schémas et leur signature TypeScript ; `family: "flow"` liste une famille. Les outils sont rangés par familles : `db_`, `storage_`, `flow_`, `function_`, `auth_`, `logs_`, `front_`…

## Ton propre bac à sable

Si ton client exécute déjà du code (Cloudflare Code Mode, exécution de code d’Anthropic…), il trouve l’API typée du serveur dans ses ressources :

| Ressource | Contenu |
| --- | --- |
| `poad://types/tools.d.ts` | chaque outil du jeton, avec ses types d’entrée et de sortie |
| `poad://types/<famille>.d.ts` | une seule famille (`db`, `flow`, `storage`…) |
| `poad://types/run_code.d.ts` | ce qu’un script `run_code` trouve |
| `poad://code/client.ts` | `createPoadTools({ url, token })`, un client prêt à importer |

```typescript
import { createPoadTools } from './client';

const poad = createPoadTools({
  url: 'https://example.com/mcp/v1',
  token: process.env.POAD_MCP_TOKEN!,
});
const { rows } = await poad.db_select_rows({ table: 'notes', limit: 5 });
```

## Des résultats compacts

- Chaque outil décrit sa sortie (`outputSchema`), et le résultat la suit toujours.
- Les listes prennent `limit`, `cursor`, `fields` et `filter`.
- Un résultat trop long est raccourci (`_cut`) ; le résultat entier reste lisible en ressource (`poad://results/<id>`).
- Une erreur donne `code`, `message`, `hint` et `request_id`.

> **Après une montée de version de l’engine**
> Relance ton client MCP (Claude Code, Cursor…) : sinon il garde l’ancienne liste d’outils. Les anciens noms (`select_rows`, `list_tables`…) marchent encore, mais ils sont dépréciés.

Créer et brancher le jeton : [Assistants (MCP)](https://docs.poad.io/0.93/fr/assistants/).
