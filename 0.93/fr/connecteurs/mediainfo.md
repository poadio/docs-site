# Informations sur un média

> Lit la durée, le codec et les dimensions d'un fichier audio ou vidéo. Provisoire : mediainfo est installé au démarrage (apk) faute d'image dédiée épinglée.

*Le flow remet les paramètres au conteneur ; l’étape rend son résultat aux suivantes.*

- Étape du flow — mediainfo@0.1.0
- Conteneur — alpine:3.20.3
- Résultat — format, duration, codec…

## Dans un flow

Dans l’éditeur de flows, l’étape « Informations sur un média » est dans le groupe « Vidéo » : glisse-la sur le graphe, puis règle-la dans son panneau. Dans le fichier du flow, c’est une étape de type `connector`, qui désigne le connecteur et sa version : `mediainfo@0.1.0`.

```json
{
  "id": "mediainfo",
  "name": "mediainfo",
  "type": "connector",
  "connector": "mediainfo@0.1.0",
  "params": {
    "url": "https://exemple.fr/videos/film.mp4"
  }
}
```

Les valeurs montrées sont celles par défaut, et un exemple pour chaque paramètre obligatoire. `id` et `name` sont libres, uniques dans le flow : c’est par son nom que les étapes suivantes lisent le résultat.

## Paramètres

| Paramètre | Type | Obligatoire | Défaut | Description |
| --- | --- | --- | --- | --- |
| `url` | texte | oui | — | Adresse du fichier. Adresse http:// ou https:// du fichier à analyser. Un fichier produit par une étape précédente se désigne par son adresse. |

Les paramètres s’écrivent dans `params`. Une valeur peut contenir une expression, remplacée à l’exécution : `{{ input.dossier }}`, `{{ vars.API_URL }}`. Un paramètre facultatif absent prend sa valeur par défaut, s’il en a une.

## Ce que l’étape rend

| Clé | Type | Description |
| --- | --- | --- |
| `format` | texte | Format du conteneur (MPEG-4, Matroska...). |
| `duration` | nombre | Durée en secondes ; null si inconnue. |
| `codec` | texte | Codec de la première piste vidéo (AVC, HEVC...) ; null sans piste vidéo. |
| `width` | nombre | Largeur en pixels ; null sans piste vidéo. |
| `height` | nombre | Hauteur en pixels ; null sans piste vidéo. |
| `frame_rate` | nombre | Images par seconde ; null si inconnu. |
| `audio_codec` | texte | Codec de la première piste audio ; null sans piste audio. |

Une étape placée après elle lit une clé par le nom de l’étape : `{{ steps.mediainfo.format }}`.

## Exécution

| Réglage | Valeur |
| --- | --- |
| Référence | `mediainfo@0.1.0` |
| Image | `alpine:3.20.3` |
| Ressources | 0,5 cœur, 256Mi de mémoire |
| Délai maximal | 600 secondes, sauf `timeoutSeconds` sur l’étape |
| Mots-clés | vidéo, audio, métadonnées, durée, codec |

L’étape tourne seule, dans un conteneur neuf. Ce que le conteneur écrit sur sa sortie arrive dans les journaux du projet, avec le nom du flow, de l’exécution et de l’étape.

## Dans la console

- Automatisation › Flows
- Livraison › Journaux
