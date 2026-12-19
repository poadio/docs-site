# Calculer dans une liaison

> Totaux, moyennes, top N, pieds de table, pivot et période précédente calculés par la base, sur tout le résultat filtré, en une seule requête : le store navigue, la liaison calcule.

Le store d’une application ne charge qu’une page de lignes. Un total, une moyenne ou un classement portent pourtant sur **tout** le résultat filtré : c’est la base qui les calcule, sous le rôle de l’utilisateur (les règles RLS s’appliquent), et tous les calculs d’un écran partent en une seule requête.

## Dans le designer

Un composant qui montre un chiffre ou des groupes (KPI, texte, titre, badge, jauge, barre de progression, graphique, table, barre de répartition, liste, frise) a une section **Calcul** dans sa liaison, sous le choix du store. La carte, le calendrier, le Gantt, l’arbre ou le diagramme lisent les lignes une à une : ils n’en ont pas.

### Un KPI

- **Fonction** : Aucune (la valeur de la fiche courante), Nombre, Somme, Moyenne, Médiane, Min, Max, Valeurs distinctes ou Formule (`= sum(ttc) / count()`).
- **Colonne** : les colonnes du store qui conviennent (numériques pour une somme ou une moyenne). Une colonne calculée dans le navigateur seulement est grisée, avec l’explication en bulle.
- **Condition** : ajoutée au filtre du store, avant le calcul (« retards de plus de 5 min »).
- **Comparer** : la période précédente sur une colonne de date. Le store doit filtrer une période sur cette colonne ; la variation du KPI en est déduite.

Sous la valeur, le KPI dit sur quoi il porte : « moyenne sur 2 189 lignes ». La propriété **Base du calcul** la cache. Pendant le calcul, la valeur laisse place à un squelette de même hauteur : rien ne bouge. Un KPI lié ne montre jamais les valeurs d’exemple du catalogue (la comparaison 11200 d’un indicateur neuf), même dans le designer : une propriété d’exemple que tu n’as pas écrite reste vide.

### Un graphique

- **Regrouper par** : une colonne, une barre par valeur ; une date se regroupe par jour, semaine, mois, trimestre ou année.
- **Valeur** : **Nombre** compte les lignes de chaque groupe, sans colonne de valeur. Somme, Moyenne… demandent une colonne numérique ; sans aucune, la section le dit : utilise Nombre, ou une colonne calculée par une Transformation.
- **Plusieurs valeurs** : « Ajouter une valeur » donne une série de plus (nombre de passages et retard moyen par gare, par exemple).
- **Portée** : **Tout** le résultat filtré, ou la **Sélection** (les lignes cochées d’une table liée au même store, 1 000 au plus).
- **Tri** : décroissant, croissant ou par libellé ; **Top** : les N premiers groupes, et la case **Autres** ajoute la somme exacte du reste.
- Un groupe sans valeur s’affiche « (vide) ».

Sans calcul, un graphique lié dessine les lignes de la **page** du store, pas tout : la section le dit (« Montre la page du store (15 lignes) ») et le bouton **Calculer…** pose en un clic un regroupement par le libellé (ou la première colonne de texte), qui compte, ou additionne la valeur si elle est numérique. Plus de 1 000 groupes sans top N : le graphique montre les 1 000 premiers et le dit, « 1 000 groupes sur 2 190 : ajoute une limite (top N) ».

### Une table

- **Pied** : pour chaque colonne, une fonction (Aucun, Nombre, Somme, Moyenne, Médiane, Min, Max, Distinctes) et sa portée (Tout ou Sélection). Le pied dit sur quoi il porte : « Moyenne · sur 2 189 lignes », « Somme · 3 lignes sélectionnées » ; une table en saisie par lot ajoute « hors 2 modifications en cours ».
- **Regrouper par** : la table montre une ligne par groupe (lecture seule, 1 000 groupes au plus), avec une colonne par valeur.
- **Pivot** : une seconde colonne dont chaque valeur devient une colonne de la table (par mois pour une date) : les gares en lignes, les mois en colonnes. Sans top N.

Dans l’inspecteur d’un store, **Calculs liés** liste en lecture seule les calculs des composants qui le lisent, pied compris (`passagesTable.footer.retard_min`) ; un clic mène au composant.

Sous la section, une ligne d’état suit l’aperçu : « Moyenne de retard_min · sur 2 189 lignes · 12 ms · serveur ». En cas d’erreur, elle donne le message et le geste qui la règle (ajouter un filtre de période au store, calculer dans une Transformation…).

> Changer de page, trier ou sélectionner des lignes dans une table ne relance aucun calcul. Changer le filtre du store en relance un seul, pour tous les composants qui calculent sur ce store ; en temps réel, les changements d’une seconde sont regroupés.

### Le résultat dans une expression

Un composant qui calcule expose son résultat sous son nom, partout où une expression est permise (texte, titre, visibilité, condition d’un événement) :

- `{{ retardMoyen.value }}` : la valeur d’un calcul à une mesure ;
- `{{ retardMoyen.basis.rows }}` : le nombre de lignes sur lequel il porte, `{{ retardMoyen.previous.value }}` la période précédente ;
- `{{ garesEnRetard.rows }}` : les groupes d’un calcul regroupé ; `{{ k.values.<as> }}` chaque mesure d’un calcul à plusieurs mesures ;
- `{{ retardMoyen.status }}` (`computing`, `ready`, `error`) et `{{ retardMoyen.error }}`. Un store du même nom l’emporte.

Exemple : un texte « Moyenne {{ retardMoyen.value }} min sur {{ retardMoyen.basis.rows }} passages » suit le KPI, filtre compris, sans calcul de plus. L’autocomplétion de l’éditeur d’expression propose ces noms. L’onglet **Calculs** de l’inspecteur de la page (aperçu) liste chaque composant qui calcule : sa valeur ou ses groupes, sa base, sa durée, serveur ou navigateur, le cache et l’erreur.

Un nombre exact de Postgres (`numeric` : moyenne, médiane, somme d’une colonne `numeric`) arrive en texte par l’API, pour ne rien perdre. Dans une application, le résultat devient un nombre JavaScript : `{{ retardMoyen.value }}` se lit `4,71` en français dans un texte (2 décimales au plus, plus avec `| number:'0.000'`), se compare et se calcule. Un nombre JavaScript garde 15 à 17 chiffres significatifs ; au-delà, il est arrondi. Seule la valeur d’une mesure est convertie : une colonne de regroupement (un code « 01 ») reste du texte.

## Dans la définition d’une application

Le calcul s’écrit dans la liaison du composant, `data.calc`. C’est ce qu’écrit le designer, ce que lit l’assistant (MCP `front_get_catalog`, section `calc`) et ce que vérifie l’enregistrement (codes `calc_*`).

```json
{
  "type": "kpi",
  "name": "retardMoyen",
  "props": { "label": "Retard moyen", "suffix": " min", "decimals": 1 },
  "data": {
    "store": "passages",
    "calc": { "fn": "avg", "field": "retard_min", "compare": { "on": "date", "shift": "period" } }
  }
}
```

```json
{
  "type": "chart",
  "name": "garesEnRetard",
  "props": { "chartType": "bar" },
  "data": {
    "store": "passages",
    "calc": {
      "group": ["gare"],
      "fn": "count",
      "where": { "retard_min": { "gt": 5 } },
      "order": "desc", "limit": 10, "others": true
    }
  }
}
```

```json
{
  "type": "table",
  "name": "passagesTable",
  "data": {
    "store": "passages",
    "footer": {
      "retard_min": { "fn": "avg" },
      "gare": { "fn": "count" },
      "retard_s": { "fn": "sum", "scope": "selection" }
    }
  }
}
```

```json
{
  "type": "table",
  "name": "parGareEtMois",
  "data": {
    "store": "passages",
    "calc": {
      "group": ["gare", { "field": "date", "by": "month", "as": "mois" }],
      "fn": "count",
      "pivot": { "field": "mois" }
    }
  }
}
```

Le premier regroupement tient le libellé, le second la série, les mesures la valeur : un graphique à calcul n’a pas de rôles à choisir. Les anciennes formes n’existent plus : le mode Totaux du store (`summary`, `aggregate`), la source « Vue » (`derived`), le raccourci `{ field, fn }` d’une liaison et la propriété `showSummary` de la table. Un total se pose toujours dans la liaison du composant qui le montre.

### Dans le code

```typescript
// dans le code d'une page
const r = await stores.passages.calc({ fn: 'avg', field: 'retard_min' });
r.value        // 4.2
r.basis.rows   // 2189 : le nombre de lignes du calcul
r.where        // 'server' (table, vue) ou 'client' (store local)
```

```html
<script setup lang="ts">
import { useCalc } from '@poadio/data/vue';
const moyen = useCalc({ store: 'passages', calc: { fn: 'avg', field: 'retard_min' } });
</script>
<template>
  <p>{{ moyen.value }} min · {{ moyen.basis.rows }}</p>
</template>
```

Les adaptateurs React (`useCalc`), Angular (`injectCalc`) et sans framework (`createCalcController`) rendent le même état : `status`, `value` ou `rows`, `basis`, `previous`, `where`, `ms`.

## Avec @poadio/data

```typescript
const { data, error } = await poad.from('passages').calc({
  where: { date: { gte: '2026-12-01', lt: '2026-12-15' } },
  computed: { retard_min: '= round(retard_s / 60, 1)' },
  calcs: {
    moyen: { fn: 'avg', field: 'retard_min', compare: { on: 'date' } },
    enRetard: { fn: 'count', where: { retard_s: { gt: 300 } } },
    top: {
      group: ['gare'],
      measures: [{ fn: 'avg', field: 'retard_min', as: 'retard' }],
      order: 'desc', limit: 15, others: true,
    },
    parMois: { group: [{ field: 'date', by: 'month', as: 'mois' }], fn: 'count' },
  },
});
```

La réponse donne chaque calcul par son nom, avec le nombre de lignes sur lequel il porte :

```json
{
  "results": {
    "moyen": { "value": 0.9, "rows": 2189, "previous": 1.1, "previous_rows": 2050 },
    "enRetard": { "value": 212, "rows": 212 },
    "top": {
      "rows": [{ "gare": "Lyon Part-Dieu", "retard": 2.4, "rows": 310 }, …],
      "others": { "retard": 0.7, "rows": 1204 },
      "groups": 412,
      "truncated": false
    },
    "parMois": { "rows": [{ "mois": "2026-12-01", "count": 2189, "rows": 2189 }], "groups": 1, "truncated": false }
  },
  "ms": 38,
  "cache": "miss"
}
```

## Un calcul

| Clé | Rôle |
| --- | --- |
| `fn`, `field` | Forme courte : `count` (sans `field` : le nombre de lignes), `sum`, `avg`, `median`, `min`, `max`, `distinct` (valeurs distinctes). |
| `measures` | Plusieurs mesures : `[{ fn, field, as }]` (16 au plus). |
| `formula` | Une formule d’agrégats : `= sum(montant) / count()`. |
| `where` | Condition ajoutée à celle de la requête, pour ce calcul seulement. |
| `group` | Jusqu’à 4 colonnes ; une date se regroupe par `day`, `week`, `month`, `quarter` ou `year` (en UTC) : `{ field: 'date', by: 'month', as: 'mois' }`. |
| `having` | Filtre sur les mesures : `{ total: { gt: 1000 } }`. |
| `order` | `'desc'` ou `'asc'` (première mesure), ou `[['mois', 'asc']]`. |
| `limit`, `others` | Top N (1 à 1 000) et une ligne « Autres » recalculée exactement sur le reste, groupes vides compris. |
| `pivot` | `{ field: 'mois', values? }` : table seulement. Le serveur rend les groupes à plat (`values` les restreint), la table pivote : une colonne par valeur (`Nord`, `Ile_de_France`, `v2026`), `<colonne>_<mesure>` avec plusieurs mesures. Jamais avec `limit` ni `others` (`calc_invalid`). |
| `compare` | `{ on: 'date', shift: 'period' }` : la même valeur sur la période précédente. La colonne doit être bornée dans le `where` (`gte` et `lt`, ou `between`) ; `shift` vaut aussi `day`, `week`, `month` ou `year`. |
| `scope`, `keys` | `'selection'` : seulement les lignes de `keys` (1 000 au plus), par exemple celles cochées dans une grille. |

La requête porte aussi `search: { term, columns }` (recherche libre) et `computed` (des [colonnes calculées](https://docs.poad.io/0.93/fr/base-de-donnees/colonnes-calculees/), utilisables partout dans les calculs).

## Limites et erreurs

- 32 calculs par requête, 1 000 groupes par calcul : au-delà, sans `limit`, les 1 000 premiers et `truncated: true`.
- 5 secondes au plus : au-delà, chaque calcul revient en erreur `calc_timeout`.
- Un calcul invalide revient seul en erreur, `{ error: { code, message, path } }` (`calc_unknown_column`, `calc_compare_no_range`, `calc_selection_too_large`…) ; les autres sont calculés.
- Une même requête, sous les mêmes droits, est servie par un cache de 2 secondes (`cache: 'hit'`), vidé dès qu’une ligne de la table change.
- `footer` (pied de colonne) se pose sur une table seulement : ailleurs, `calc_not_supported`. Une table à calcul doit regrouper (`calc_invalid` sinon).

> Seules les colonnes de la table (ou de la vue) et tes colonnes calculées sont acceptées, jamais du SQL : la requête est compilée par le service et passe par les mêmes règles que `find`.

## Par l’API

```bash
curl -X POST "$URL/rest/v1/passages/calc" \
  -H "apikey: ta-clé-publique" -H "Authorization: Bearer $JETON" \
  -H "Content-Type: application/json" \
  -d '{ "where": { "gare": "Lyon Part-Dieu" }, "calcs": { "n": { "fn": "count" } } }'
```

`POST /rest/v1/<table>/calc` ; pour une fonction qui rend des lignes (`setof`) : `POST /rest/v1/rpc/<fonction>/calc` avec `args`, ou `poad.rpcCalc('fonction', { args, calcs })`.

## Depuis un assistant (MCP)

L’outil `db_calc` prend la même requête, plus `table` (ou `rpc`), sous le rôle du jeton MCP :

```json
{ "table": "passages",
  "where": { "date": { "gte": "2026-12-01", "lt": "2026-12-15" } },
  "calcs": { "top": { "group": ["gare"], "fn": "count", "order": "desc", "limit": 10, "others": true } } }
```

## Dans les journaux

Chaque calcul écrit une ligne : `poad logs data event=calc` montre la table, le nombre de calculs, les fonctions, les groupes, le temps et le cache ; `event=calc_timeout` et `event=calc_refused` les délais dépassés et les refus. Pour un composant : `poad logs calc=retardMoyen` rassemble ses lignes, celles du service data et celles de l’application (`app_calc_*`). Jamais les valeurs filtrées ni les résultats. Voir [Journaux](https://docs.poad.io/0.93/fr/journaux/).
