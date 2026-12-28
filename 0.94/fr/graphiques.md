# Graphiques

> Les 20 types du composant Graphique, quel type pour quelle question, le calcul sur le serveur, le format, l’export et le clic qui filtre.

Le composant **Graphique** du designer dessine 20 types. Choisis le type d’après la **question** posée aux données ; le designer et l’assistant proposent le même.

## Quel type pour quelle question

| Question | Type | Données |
| --- | --- | --- |
| Comparer des catégories | Barres (horizontal pour des libellés longs) | label + value, ou un calcul groupé |
| Évolution dans le temps | Courbe, Aire | calcul groupé par jour, semaine, mois |
| Parts d’un tout | Secteurs, Anneau (≤ 6 parts), Treemap | calcul avec top N et « Autres » |
| Composition qui évolue | Aire ou Barres empilées, 100 % | deux regroupements (date, catégorie) |
| Deux grandeurs d’unités différentes | Mixte, second axe | deux mesures |
| Lien entre deux mesures | Nuage, Bulles | rôles x, y (et size) |
| Étapes qui perdent du monde | Entonnoir | calcul groupé, ordre décroissant |
| De quoi est fait un écart | Cascade | postes et variations ; le total s’ajoute seul |
| Intensité selon deux catégories | Heatmap | deux regroupements (colonnes, lignes) |
| Activité par jour sur l’année | Calendrier | calcul groupé par jour |
| Hiérarchie | Treemap, Sunburst | deux regroupements (case, bloc parent) |
| Flux d’une origine vers une destination | Sankey | rôles source, target, value |
| Une valeur contre un objectif | Jauge, Progression | un calcul sans regroupement, min et max |
| Dispersion d’une mesure | Boxplot | label + value, valeurs une à une |

## Brancher sur une table

Lie le graphique à un store, puis donne-lui un **calcul** : la base regroupe sur **tout** le résultat filtré, en une requête, sous tes droits. Le store navigue, la liaison calcule : aucun total n’est calculé dans le store. Sans calcul, le graphique montre la page courante du store, comme une table.

```
{
  "type": "chart",
  "props": {
    "chartType": "treemap",
    "format": "currency"
  },
  "data": {
    "store": "ventes",
    "calc": {
      "group": [
        "produit",
        "categorie"
      ],
      "fn": "sum",
      "field": "montant"
    }
  }
}
```

Un nuage, des bulles ou un boxplot lisent les lignes une à une (rôles x, y, size ; ou label et value) ; un sankey lit source, target et value.

## Présentation

- **Empilement** : aucun, empilé ou 100 %. **Horizontal**, **Tracé** lissé, droit ou en escalier, **Second axe** pour un mixte.
- **Format** : nombre, monnaie, pourcentage ou abrégé ; les dates ISO des libellés se lisent seules (jour, mois, année).
- **Légende**, couleurs du thème clair ou sombre, table de données pour les lecteurs d’écran, **Export** PNG, SVG et CSV.
- **Options avancées** : un objet JSON d’options Chart.js, fusionné en dernier.

## Filtrer un autre composant au clic

L’événement **Clic** du graphique donne `event.label`, `event.value` et `event.series` (sankey : `event.source`, `event.target` ; calendrier : `event.date`). Une action « Filtrer » sur un autre store avec `{{ event.label }}` suffit.

> Pas de Plotly ni d’ECharts : les barres, courbes et cascades passent par Chart.js (chargé seulement si la page en a un) ; l’entonnoir, la heatmap, le calendrier, le treemap, le sunburst, le sankey, la jauge, la progression et le boxplot sont dessinés en SVG par poad, sans dépendance.
