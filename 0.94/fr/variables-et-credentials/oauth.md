# OAuth : autorisations et jetons

> Jetons rafraîchis de fond, état et alertes, connexions machine à machine (client_credentials).

Une connexion OAuth 2 garde ses jetons dans le coffre de l’environnement : poad les rafraîchit lui-même, ne les montre jamais, et te prévient quand une autorisation est perdue.

## Rafraîchissement de fond

Les jetons ne sont plus seulement rafraîchis quand un appel part : toutes les minutes, poad rafraîchit d’avance le jeton du projet qui expire dans moins de 10 minutes, et tout jeton de rafraîchissement qui arrive en fin de vie quand le fournisseur le renouvelle à chaque usage (Airtable, Xero : 60 jours). Une connexion inutilisée pendant des semaines reste donc branchée.

- **Un seul rafraîchissement à la fois**, même avec plusieurs instances de l’engine : le verrou est en base. Un fournisseur à jetons tournants (l’ancien jeton est invalidé dès qu’un nouveau est rendu) ne voit jamais deux fois le même jeton.
- **Fin de vie connue** : celle que rend le fournisseur (`refresh_expires_in`, `refresh_token_expires_in`), sinon celle que déclare le type de connexion (`auth.refresh_token_ttl`, en secondes).
- **Fin de vie fixe** (Google avec un écran de consentement en mode « Test » : 7 jours) : un rafraîchissement ne la repousse pas ; la connexion passe à « à réautoriser bientôt » avec la date.

## État d’une autorisation

| État | Ce qui se passe | À faire |
| --- | --- | --- |
| `ok` | Jetons valables, rafraîchis tout seuls. | Rien. |
| `retrying` | Le fournisseur n’a pas répondu (panne, limite de débit) : nouvel essai dans 1, 2, 4… minutes, une heure au plus. Le jeton en cours sert encore. | Rien, sauf si cela dure. |
| `expiring` | Le fournisseur ne prolonge pas l’autorisation. | Réautoriser avant la date indiquée. |
| `dead` | Le fournisseur refuse (autorisation retirée, `invalid_grant`) : plus aucun appel ne part, chaque appel rend `egress_oauth_dead`. | Réautoriser la connexion. |

Dans la console, Services externes affiche en tête un bandeau pour chaque connexion morte ou bientôt échue, avec un lien vers elle ; la carte « Autorisation OAuth 2 » de la connexion donne l’état, la date du dernier rafraîchissement et la fin de validité. Par utilisateur, la console compte les utilisateurs qui doivent rebrancher leur compte.

Côté assistants, l’outil MCP `connection_list` rend `alerts` (les connexions mortes ou bientôt échues) et, par connexion, `oauth.health` ou `mcp.health` ; jamais un jeton.

## Dans les journaux

```bash
poad logs meta event=oauth_refreshed        # trigger: background ou use, rotated
poad logs meta event=oauth_refresh_failed   # reason, dead, retry_at
poad logs meta event=oauth_connection_dead  # une seule fois par autorisation perdue
```

> Aucune ligne ne contient de jeton, de code ni de secret : seulement le nom de la connexion, le code d’erreur du fournisseur et des dates.

## Machine à machine (client_credentials)

Certains services ne demandent pas l’accord d’un utilisateur : l’application s’identifie elle-même. La connexion n’a alors ni bouton « Autoriser » ni adresse de rappel ; poad demande le jeton au fournisseur avec les valeurs de la connexion, le garde au coffre et en redemande un avant sa fin, une seule fois pour toutes les instances. « Tester » en obtient un tout de suite.

| Service | Type et mode | Particularités |
| --- | --- | --- |
| PISTE (Légifrance, Judilibre…) | `piste`, modes Production et Bac à sable | « Tester » obtient un jeton. |
| Microsoft Graph, permissions d’application | `microsoft365`, mode Application (sans utilisateur) | Locataire précis, consentement administrateur ; les produits cochés ne s’appliquent pas. |
| Sellsy | `sellsy` | Client API « personnel », demande en JSON. |
| Zoom | `zoom` | Application Server-to-Server OAuth, identifiant du compte. |

Pour un autre service, un type de connexion du projet (`poad/connections/types`) décrit la demande :

```yaml
auth:
  type: oauth2
  grant: client_credentials      # ou jwt_bearer
  token_url: https://login.example.com/oauth/token
  client_auth: basic             # body (défaut), basic, private_key_jwt
  grant_type: account_credentials  # si ce n'est pas client_credentials
  token_params: { account_id: '{{account_id}}' }
  token_format: json             # form (défaut) ou json
  scopes: [read]
```

Avec `client_auth: private_key_jwt`, poad signe une assertion JWT (RS256 ou ES256, 5 minutes) avec la clé privée du champ secret `private_key` ; `key_id` et `x5t` donnent les en-têtes attendus par le fournisseur (Microsoft : empreinte du certificat). Un refus du fournisseur rend `egress_oauth_token_refused` : corrige les valeurs, la connexion n’est jamais « morte ».

```bash
poad logs meta event=oauth_token_issued
poad logs meta event=oauth_token_failed
```

## Jeton ou OAuth, au choix

Asana, Typeform, Webflow, Acuity Scheduling, MeisterTask, SurveyMonkey, TickTick et Webex (jeton de bot) acceptent aussi un jeton personnel : à la création de la connexion, choisis « Jeton » pour coller ce jeton sans déclarer d’application OAuth. Airtable, Linear, Jira et Confluence proposent en plus leur serveur MCP officiel (« Se connecter avec … »), comme Notion.

> Avant de passer en production : une connexion sur les clés OAuth de développement de poad bloque le déploiement ; les contrôles de mise en production le disent au moment de fusionner, d’approuver ou de pousser (Livraison › Git).
