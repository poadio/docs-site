# Image Docker

> Exécute n'importe quelle image Docker comme étape du flow.

*Le flow remet les paramètres au conteneur ; l’étape rend son résultat aux suivantes.*

- Étape du flow — custom-image@1.0.0
- Conteneur — l’image que tu choisis
- Résultat — ce que le conteneur rend

## Dans un flow

Dans l’éditeur de flows, l’étape « Image Docker » est dans le groupe « Code » : glisse-la sur le graphe, puis règle-la dans son panneau. Dans le fichier du flow, c’est une étape de type `connector`, qui désigne le connecteur et sa version : `custom-image@1.0.0`.

```json
{
  "id": "custom-image",
  "name": "custom-image",
  "type": "connector",
  "connector": "custom-image@1.0.0",
  "params": {
    "image": "ghcr.io/organisation/outil:1.4.2"
  }
}
```

Les valeurs montrées sont celles par défaut, et un exemple pour chaque paramètre obligatoire. `id` et `name` sont libres, uniques dans le flow : c’est par son nom que les étapes suivantes lisent le résultat.

## Paramètres

| Paramètre | Type | Obligatoire | Défaut | Description |
| --- | --- | --- | --- | --- |
| `image` | texte | oui | — | Image. Référence complète de l'image. Préférer une version précise ou un digest à « latest ». |
| `command` | texte | non | — | Commande. Vide : la commande par défaut de l'image. Le moteur la découpe en arguments, sans jamais la passer à un shell. |
| `env` | paires clé / valeur | non | — | Variables d'environnement. Variables passées au conteneur. Les noms réservés (POAD_*, PATH...) sont refusés par le moteur. |

Les paramètres s’écrivent dans `params`. Une valeur peut contenir une expression, remplacée à l’exécution : `{{ input.dossier }}`, `{{ vars.API_URL }}`. Un paramètre facultatif absent prend sa valeur par défaut, s’il en a une.

## Ce que l’étape rend

La fiche de ce connecteur ne déclare aucune clé : le résultat est ce que le conteneur rend à poad. Une étape placée après elle le lit par le nom de l’étape, `{{ steps.custom-image }}`.

Elle peut aussi déposer des fichiers. Ils se voient et se téléchargent dans l’écran Flows, sur l’étape d’une exécution.

## Exécution

| Réglage | Valeur |
| --- | --- |
| Référence | `custom-image@1.0.0` |
| Image | Celle du paramètre `image` |
| Ressources | 1 cœur, 512Mi de mémoire |
| Délai maximal | 900 secondes, sauf `timeoutSeconds` sur l’étape |
| Mots-clés | docker, conteneur, image, personnalisé |

L’étape tourne seule, dans un conteneur neuf. Ce que le conteneur écrit sur sa sortie arrive dans les journaux du projet, avec le nom du flow, de l’exécution et de l’étape.

## Dans la console

- Automatisation › Flows
- Livraison › Journaux
