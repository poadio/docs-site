# PostgreSQL

> Exécute une requête SQL sur une base PostgreSQL et rend les lignes en JSON.

*Le flow remet les paramètres et le credential au conteneur ; l’étape rend son résultat aux suivantes.*

- Étape du flow — postgres@1.0.0
- Credential — PostgreSQL
- Conteneur — postgres:17.2-alpine
- Résultat — rows, row_count, truncated

## Dans un flow

Dans l’éditeur de flows, l’étape « PostgreSQL » est dans le groupe « Bases de données » : glisse-la sur le graphe, puis règle-la dans son panneau. Dans le fichier du flow, c’est une étape de type `connector`, qui désigne le connecteur et sa version : `postgres@1.0.0`.

```json
{
  "id": "postgres",
  "name": "postgres",
  "type": "connector",
  "connector": "postgres@1.0.0",
  "credential": "mon-postgres",
  "params": {
    "sql": "SELECT id, nom FROM clients WHERE actif",
    "mode": "rows",
    "max_rows": 1000
  }
}
```

Les valeurs montrées sont celles par défaut, et un exemple pour chaque paramètre obligatoire. `id` et `name` sont libres, uniques dans le flow : c’est par son nom que les étapes suivantes lisent le résultat. `credential` est le nom d’un credential de ton projet.

## Paramètres

| Paramètre | Type | Obligatoire | Défaut | Description |
| --- | --- | --- | --- | --- |
| `sql` | SQL | oui | — | Requête SQL. En mode « Lire des lignes » : une seule instruction qui rend des lignes (SELECT, ou INSERT / UPDATE / DELETE avec RETURNING). |
| `mode` | choix : `rows` (Lire des lignes), `execute` (Exécuter un script) | non | `"rows"` | Mode. « Exécuter un script » lance le SQL tel quel dans une transaction (plusieurs instructions, DDL...) et ne rend aucune ligne. |
| `max_rows` | nombre, de 1 à 100000 | non | `1000` | Nombre maximal de lignes. Au-delà, les lignes sont coupées et « truncated » vaut vrai. Ne sert que si `mode` vaut `rows`. |

Les paramètres s’écrivent dans `params`. Une valeur peut contenir une expression, remplacée à l’exécution : `{{ input.dossier }}`, `{{ vars.API_URL }}`. Un paramètre facultatif absent prend sa valeur par défaut, s’il en a une.

## Sans credential : la base du projet

Sans credential ni connexion, l’étape interroge la base de ce projet. C’est le choix par défaut dans l’éditeur (« Base du projet ») ; il suffit d’omettre `credential` dans le fichier. La requête est exécutée par le service des flows, sans conteneur : l’étape peut donc tourner dans une boucle « Pour chaque », et sur un engine hébergé.

```json
{
  "id": "tickets",
  "name": "tickets",
  "type": "connector",
  "connector": "postgres@1.0.1",
  "params": { "sql": "select id, sujet from tickets where relance_due" }
}
```

Le rôle utilisé est un rôle temporaire, créé pour l’étape et retiré après, qui hérite des droits de `service_role` : les mêmes qu’une fonction appelée avec la clé de service.

| Ce qu’il peut | Ce qu’il ne peut pas |
| --- | --- |
| Lire et écrire les tables de l’API, sans le RLS (comme la clé de service). | Modifier la structure des tables (pas propriétaire : ni ALTER, ni DROP). |
| Appeler les fonctions ouvertes à `service_role`. | Lire les tables internes de poad (`_poad`), ni se faire superutilisateur, ni prendre un autre rôle (`SET ROLE`). |

> **Pourquoi ce rôle**
> Un flow est du code du projet qui tourne côté serveur : il a besoin de lire et d’écrire toutes les lignes, comme une fonction avec la clé de service. Le superutilisateur ou le propriétaire des tables donneraient en plus le droit de changer la structure de la base et de lire les données internes de poad : inutile pour une étape, donc refusé. Pour une base externe, ou des droits plus étroits, donne un credential `postgres`.

Les journaux de l’étape portent `database: project`, `db_role: service_role`, le nombre de lignes et la durée ; jamais la requête, ni le nom du rôle temporaire, ni son mot de passe.

## Credential

Cette étape a besoin d’un credential de type `postgres` (PostgreSQL). Crée-le dans l’écran Services externes (une connexion de ce type), puis donne son nom à l’étape : `"credential": "mon-postgres"`.

Connexion à une base PostgreSQL.

| Champ | Type | Obligatoire | Rôle |
| --- | --- | --- | --- |
| `host` | texte | oui | Hôte. |
| `port` | nombre | oui | Port. |
| `database` | texte | oui | Base. |
| `user` | texte | oui | Utilisateur. |
| `password` | secret | oui | Mot de passe. |
| `sslmode` | texte | non | Mode SSL. disable, allow, prefer, require, verify-ca ou verify-full. |

> **Le secret ne quitte pas l’engine**
> Le fichier du flow ne contient que le nom du credential. Ses valeurs sont remises au conteneur au moment de l’exécution ; elles n’apparaissent ni dans une expression, ni dans les journaux.

## Ce que l’étape rend

| Clé | Type | Description |
| --- | --- | --- |
| `rows` | liste | Lignes rendues par la requête, un objet par ligne (colonne → valeur). |
| `row_count` | nombre | Nombre de lignes rendues. |
| `truncated` | booléen | Vrai si la requête avait plus de lignes que le maximum demandé. |

Une étape placée après elle lit une clé par le nom de l’étape : `{{ steps.postgres.rows }}`.

## Exécution

| Réglage | Valeur |
| --- | --- |
| Référence | `postgres@1.0.0` |
| Image | `postgres:17.2-alpine` |
| Ressources | 0,5 cœur, 512Mi de mémoire |
| Délai maximal | 600 secondes, sauf `timeoutSeconds` sur l’étape |
| Mots-clés | sql, postgresql, base de données, requête |

L’étape tourne seule, dans un conteneur neuf. Ce que le conteneur écrit sur sa sortie arrive dans les journaux du projet, avec le nom du flow, de l’exécution et de l’étape.

## Dans la console

- Automatisation › Flows
- Automatisation › Services externes
- Livraison › Journaux
