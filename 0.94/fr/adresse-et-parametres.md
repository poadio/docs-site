# Adresse et paramètres

> Les paramètres de l’adresse d’une page (/partie/:id, ?tour=3) : les déclarer dans l’inspecteur, leur donner un type et une valeur par défaut, et les utiliser partout comme variables.

Une page d’application a une **adresse** : `/clients`, `/partie/:id`. Ce qui varie dans l’adresse s’appelle un **paramètre** : un paramètre de **chemin** (`:id` dans `/partie/:id`) ou un paramètre de **requête** (`?tour=3` à la fin de l’adresse). Chaque paramètre est une variable de la page, utilisable partout sans rien coder.

## Déclarer les paramètres

Dans le designer, ouvre **Page** : sous l’adresse, la section **Paramètres** liste ceux du chemin, tirés de l’adresse elle-même, et ceux de la requête, que tu ajoutes par leur nom (**Paramètre ?x=**). Pour chacun :

- **Type** : Texte, Nombre ou Oui / non. La valeur lue dans l’adresse est convertie : `?tour=3` donne le nombre 3, `?archive=oui` le booléen vrai (true, 1, yes, oui, on, vrai ; false, 0, no, non, off, faux). Un uuid se garde en Texte.
- **Défaut** : la valeur quand le paramètre manque ou est vide. Proposé pour un paramètre de requête et pour un paramètre de chemin facultatif (`:coup?`).
- **Aide** : une phrase, montrée dans la complétion des formules.
- Le bouton de copie donne l’expression toute faite : `{{ route.params.id }}`, `{{ route.query.tour }}`.

La déclaration vit dans la page, donc dans son fichier versionné `poad/fronts/<application>/pages/<page>.json` :

```json
{ "id": "partie", "path": "/partie/:id",
  "params": [
    { "name": "id", "in": "path", "description": "La partie" },
    { "name": "tour", "in": "query", "type": "number", "default": 1 }
  ] }
```

Un paramètre de chemin en texte, sans défaut ni aide, n’a pas besoin d’être écrit : il existe dès qu’il est dans l’adresse. Quand tu changes l’adresse, la déclaration d’un paramètre de chemin qui n’y est plus part avec lui. Sans déclaration, tout paramètre reste du texte, comme avant.

## Les utiliser partout

`route.params.x` (chemin) et `route.query.x` (requête) se lisent dans tous les textes et formules, les conditions **Si**, les politiques d’interface, le panneau Logique, les filtres (`where`) et la clé des stores, les actions et les événements des composants, des stores, de la page et de l’application. `query.x` reste un raccourci de `route.query.x`. Les valeurs suivent l’adresse : passer de `/partie/A` à `/partie/B` relit les stores filtrés, sans recharger la page.

Dans un champ de formule, **Données disponibles** commence par les puces **Adresse** (`:id`, `?tour`) : un clic insère la variable. La complétion les propose d’abord, par leur nom.

```json
{ "name": "coups", "type": "store",
  "store": { "source": "table", "table": "coups",
             "where": { "partie_id": "{{ route.params.id }}" } } }
```

> Un uuid se manipule comme du texte : `{{ route.params.id }}` suffit pour filtrer une colonne uuid, sans conversion ni fonction `beforeLoad`. `page.id` est l’identifiant de la page dans l’application (`partie`), pas un paramètre de l’adresse.

Dans une fonction de page, `route.params`, `route.query` et `query` sont typés d’après la déclaration (`route.query.tour` est un `number`).

## Valeur illisible

Une valeur qui ne se convertit pas (`?tour=abc` pour un nombre) prend la valeur par défaut, ou rien. La page s’affiche quand même, et une ligne `app_route_param_invalid` tombe dans les journaux (`poad logs app`) avec la page, le paramètre, son emplacement et son type, jamais la valeur reçue.

## Par le MCP

Un agent déclare les paramètres avec `front_save` (page + patch : `{"params": [...]}`) ; `front_get_catalog` les décrit dans la section routing, et la portée des expressions les rend dans `address`. Une erreur de déclaration a son code : `page_param_name`, `page_param_duplicate`, `page_param_type`, `page_param_default`.
