# Assistants (MCP)

> Le projet a son propre serveur MCP : un assistant comme Claude Code, Claude Desktop ou Cursor y lit la structure de la base, les données, les journaux, et peut écrire une migration, avec un jeton que tu lui donnes et que tu peux révoquer.

*Le jeton choisit les outils (scopes) et le rôle : le RLS s’applique à tout ce que l’assistant lit et écrit.*

- Assistant — Claude Code, Cursor…
- Jeton MCP — scopes, échéance
- Rôle — anon, utilisateur, mcp
- Projet — données, journaux…

## Créer un jeton

Dans **Projet › MCP**, « Nouveau jeton ». Un jeton par assistant ou par personne : il se révoque seul, sans toucher aux autres. Il n’est affiché qu’une fois ; le projet n’en garde que l’empreinte.

| Rôle | Ce que le jeton voit |
| --- | --- |
| Visiteur (anon) | Ce qu’un visiteur sans compte peut lire et écrire : tes politiques RLS `to anon`. |
| Un utilisateur | Ce que cet utilisateur voit : `auth.uid()` vaut son identifiant. |
| Rôle mcp | Rien au départ. Tu lui donnes exactement ce qu’il faut : `grant select on public.tickets to mcp` et une politique `to mcp`. |

| Scope | Outils |
| --- | --- |
| schema:read | schémas, tables, colonnes, politiques, migrations ; aucune donnée |
| data:read · data:write | lire, compter ; ajouter, modifier, supprimer des lignes, toujours avec un filtre |
| migrations:write | une migration appliquée et écrite dans `poad/migrations`, à mettre dans git |
| functions:read · functions:invoke | lister et lire les fonctions ; les appeler au nom du rôle |
| flows:read · flows:run | lire les flows et leurs exécutions ; lancer un flow par son déclencheur client |
| connections:run | les actions des connexions du projet, un outil `<connexion>__<action>` par action (plus `list_connection_actions` et `run_connection_action`) : l’appel passe par la sortie de l’engine, le secret reste invisible |
| logs:read · storage:read · variables:read | les journaux ; les fichiers (avec le RLS) ; les noms des variables, jamais une valeur privée |
| sql | SQL libre avec les droits d’administration, sans RLS |
| dev (profil Développement) | toute l’API du projet et de sa branche, chaque capacité avec son outil : connexions (créer, tester, OAuth, catalogue), sources (tables d’API et connecteurs poadPipe, fichiers distants, bases liées, tables synchronisées), transformations, flows (écrire, lancer), stockage (écrire, supprimer), utilisateurs, fournisseurs de connexion, modèles et envoi d’e-mails, politiques RLS, rôles, énumérés, déclencheurs, API publiée, fronts (les poadApps), usage, infrastructure (lecture seule), schéma GraphQL ; `call_api` en recours. Un secret donné est écrit, jamais rendu. Seule exception : créer un jeton MCP |

> **Ce qui reste dans la console**
> Agrandir le disque ou changer la taille de l’engine (irréversible ou facturé), créer une clé d’API ou un jeton MCP (montrés une seule fois), changer de fournisseur de stockage : l’assistant peut lire l’infrastructure (`get_infrastructure`), pas la modifier.

> **Le scope sql ouvre toute la base**
> Il n’est jamais accordé par défaut. Réserve-le à un assistant de confiance, sur une base que tu peux restaurer ; pour changer la structure, migrations:write suffit et laisse une trace dans git.

## Changer les droits d’un jeton

Dans l’écran MCP, « Modifier » sur la ligne du jeton : son nom, ses scopes, son échéance. Le jeton reste le même, rien à recoller dans l’assistant : le serveur relit ses droits à chaque appel, la modification vaut dès l’appel suivant.

| Modification | Ce qui est demandé |
| --- | --- |
| Retirer un scope, raccourcir l’échéance, renommer | Rien : c’est immédiat. |
| Ajouter un scope, repousser ou retirer l’échéance | Une confirmation : les droits de l’assistant s’élargissent. |
| Ajouter sql | La même confirmation qu’à la création : taper « sql ». |
| Changer de rôle ou d’utilisateur | Impossible : crée un nouveau jeton, puis révoque celui-ci. |

Le rôle est l’identité sous laquelle le jeton lit et écrit (le RLS s’applique à lui), et tout ce qu’il a déjà fait est rangé sous elle dans les journaux : en changer en silence mélangerait deux identités sous le même jeton.

La fiche du jeton montre son « Historique des droits » : chaque modification, son auteur, sa date, ce qui a changé. Il ne s’efface pas. Chaque modification écrit aussi une ligne dans les journaux, sous le service `meta` : avant, après, qui ; jamais le jeton.

```bash
poad logs meta since=1d grep="jeton MCP"     # les modifications de droits du jour
```

Le jeton agit aussi avec les droits, dans le projet, de la personne qui l’a créé : une fusion vers une branche protégée demande qu’elle soit Intégrateur. Son SQL passe par le rôle `poad_sql`, comme l’éditeur SQL : propriétaire de tes objets, pas superutilisateur, et le coffre ne se relit jamais ([Base de données](https://docs.poad.io/0.93/fr/base-de-donnees/)).

## Brancher un assistant

À la création, l’écran donne la configuration prête à coller, avec l’adresse du projet et le jeton. Pour Claude Code :

```bash
claude mcp add --transport http poad-local-54321 http://localhost:54321/mcp/v1 --header "Authorization: Bearer <jeton>"
```

Pour Cursor, dans `.cursor/mcp.json` :

```json
{
  "mcpServers": {
    "poad-local-54321": {
      "url": "http://localhost:54321/mcp/v1",
      "headers": { "Authorization": "Bearer <jeton>" }
    }
  }
}
```

> **Un jeton, jamais une clé du projet**
> Le serveur refuse les clés anon et service_role : seul un jeton MCP l’ouvre. Un jeton révoqué ou expiré est refusé aussitôt.

## Appels signés

Le serveur MCP signe chacun de ses appels à l’API d’administration avec un secret propre à l’engine, tiré à chaque démarrage et jamais affiché. Un appel qui se présente comme venant du MCP sans signature valide, ou signé depuis plus de 60 secondes, est refusé en 401 `mcp_signature_invalid` et tracé dans les journaux. La clé service_role ne permet donc plus d’agir au nom de la personne qui a créé un jeton MCP. Rien à changer côté agent.

```bash
poad logs meta event=mcp_signature_invalid     # les appels refusés
```

Les résultats des outils masquent les valeurs secrètes, mais jamais les identifiants (`…_id`, `prefix`, `last4`) ni les codes d’erreur.

## Suivre ce que fait l’assistant

Chaque appel écrit une ligne dans les journaux, sous le service `mcp` : l’outil, le nom du jeton, son rôle, la durée et le résultat. Jamais le jeton, ni la valeur des arguments.

```bash
poad logs mcp since=1h                    # les appels de la dernière heure
```

Un essai à blanc n’écrit jamais rien : `dry_run`, `check_only` ou `preview` renvoient ce qui changerait et les avertissements, sans aucune écriture (`front_save` accepte `dry_run` avec une page ou une définition entière). Un appel refusé n’a rien écrit ; si une erreur arrive après une écriture déjà faite, la réponse le dit (`written`) et une ligne `tool_error_after_write` part dans les journaux.

Une page réservée aux utilisateurs connectés, inspectée en anonyme, répond `needs_login: true` et marque ses stores « non chargés : connexion requise », avec ou sans capture.

## Enchaîner les outils : Code Mode

Depuis l’engine 0.90.5, l’assistant peut écrire un court script qui enchaîne les outils dans un bac à sable de l’engine (`run_code`), avec les droits de son jeton : un appel au lieu de dizaines, et beaucoup moins de jetons. Voir [Code Mode (MCP)](https://docs.poad.io/0.93/fr/code-mode/).

## Dans la console

- Projet › MCP
- Base de données › Politiques RLS
- Livraison › Journaux
