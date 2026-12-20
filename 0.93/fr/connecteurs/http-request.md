# Requête HTTP

> Appelle une adresse HTTP ou HTTPS et rend le code, les en-têtes et le corps de la réponse.

*Le flow remet les paramètres et le credential au conteneur ; l’étape rend son résultat aux suivantes.*

- Étape du flow — http-request@1.2.0
- Credential — En-tête HTTP
- Conteneur — curlimages/curl:8.11.1
- Résultat — status, headers, body…

## Dans un flow

Dans l’éditeur de flows, l’étape « Requête HTTP » est dans le groupe « Internet » : glisse-la sur le graphe, puis règle-la dans son panneau. Dans le fichier du flow, c’est une étape de type `connector`, qui désigne le connecteur et sa version : `http-request@1.2.0`.

```json
{
  "id": "http-request",
  "name": "http-request",
  "type": "connector",
  "connector": "http-request@1.2.0",
  "params": {
    "url": "https://api.exemple.fr/v1/ressources",
    "method": "GET",
    "follow_redirects": false,
    "public_only": false,
    "fail_on_error": true
  }
}
```

Les valeurs montrées sont celles par défaut, et un exemple pour chaque paramètre obligatoire. `id` et `name` sont libres, uniques dans le flow : c’est par son nom que les étapes suivantes lisent le résultat.

## Paramètres

| Paramètre | Type | Obligatoire | Défaut | Description |
| --- | --- | --- | --- | --- |
| `url` | texte | oui | — | Adresse. Adresse complète, en http:// ou https://. Avec une connexion (connection: de l'étape), un chemin : /v1/ressources. |
| `method` | choix : `GET`, `POST`, `PUT`, `PATCH`, `DELETE` | non | `"GET"` | Méthode. |
| `headers` | paires clé / valeur | non | — | En-têtes. En-têtes ajoutés à la requête. L'en-tête d'authentification se règle plutôt avec un identifiant. |
| `body` | code (json) | non | — | Corps. Envoyé tel quel. Sans en-tête Content-Type, il est déclaré en application/json. Ne sert que si `method` vaut `POST`, `PUT` ou `PATCH`. |
| `follow_redirects` | booléen | non | `false` | Suivre les redirections. Cinq redirections au plus, chacune repassant par la sortie gardée de l'engine. Les en-têtes ajoutés sont renvoyés à l'adresse de redirection, sauf Authorization quand l'hôte change. Sans effet avec une connexion. |
| `public_only` | booléen | non | `false` | Adresses publiques seulement. Exige la sortie gardée de l'engine (poad-egress), qui refuse toujours une adresse interne, y compris après une redirection. Gardé pour les flows existants. |
| `fail_on_error` | booléen | non | `true` | Échouer sur un code d'erreur. Si coché, un code 400 ou plus fait échouer l'étape. Sinon la réponse est rendue telle quelle. |
| `save_as` | texte | non | — | Enregistrer la réponse sous. Nom de fichier. S'il est renseigné, le corps est déposé en fichier, entier, au lieu d'être rendu dans le résultat. |

Les paramètres s’écrivent dans `params`. Une valeur peut contenir une expression, remplacée à l’exécution : `{{ input.dossier }}`, `{{ vars.API_URL }}`. Un paramètre facultatif absent prend sa valeur par défaut, s’il en a une.

## Credential

Cette étape peut utiliser un credential de type `http_header` (En-tête HTTP), facultatif. Crée-le dans l’écran Services externes (une connexion de ce type), puis donne son nom à l’étape : `"credential": "mon-http-header"`.

En-tête d'authentification ajouté à une requête HTTP.

| Champ | Type | Obligatoire | Rôle |
| --- | --- | --- | --- |
| `name` | texte | oui | Nom de l'en-tête. |
| `value` | secret | oui | Valeur. Par exemple « Bearer … ». |

> **Le secret ne quitte pas l’engine**
> Le fichier du flow ne contient que le nom du credential. Ses valeurs sont remises au conteneur au moment de l’exécution ; elles n’apparaissent ni dans une expression, ni dans les journaux.

## Ce que l’étape rend

| Clé | Type | Description |
| --- | --- | --- |
| `status` | nombre | Code HTTP de la réponse. |
| `headers` | objet | En-têtes de la réponse, noms en minuscules. |
| `body` | texte | Corps de la réponse en texte, tronqué à 256 Kio. null si le corps est binaire ou déposé en fichier. |
| `body_json` | objet | Corps décodé, présent seulement si la réponse est du JSON valide et n'a pas été tronquée. |
| `body_size` | nombre | Taille du corps reçu, en octets. |
| `body_truncated` | booléen | Vrai si le corps dépassait 256 Kio. |
| `body_binary` | booléen | Présent et vrai si le corps est binaire et n'a pas été rendu. |
| `file` | texte | Nom du fichier déposé, si « Enregistrer la réponse sous » est renseigné. |

Une étape placée après elle lit une clé par le nom de l’étape : `{{ steps.http-request.status }}`.

Elle peut aussi déposer des fichiers. Ils se voient et se téléchargent dans l’écran Flows, sur l’étape d’une exécution.

## Exécution

| Réglage | Valeur |
| --- | --- |
| Référence | `http-request@1.2.0` |
| Image | `curlimages/curl:8.11.1` |
| Ressources | 0,5 cœur, 256Mi de mémoire |
| Délai maximal | 300 secondes, sauf `timeoutSeconds` sur l’étape |
| Mots-clés | api, http, rest, webhook, téléchargement |

L’étape tourne seule, dans un conteneur neuf. Ce que le conteneur écrit sur sa sortie arrive dans les journaux du projet, avec le nom du flow, de l’exécution et de l’étape.

## Dans la console

- Automatisation › Flows
- Automatisation › Services externes
- Livraison › Journaux
