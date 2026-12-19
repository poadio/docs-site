# Colonnes calculées

> Une formule du store calculée par la base : la colonne se lit, se filtre et se trie comme une autre, sans migration.

`computed` ajoute à une lecture des colonnes calculées par la base à partir des formules du store (le même langage que les champs calculés des applications). Elles se lisent, se filtrent et se trient comme une vraie colonne ; rien n’est écrit dans la table.

```typescript
const { data } = await poad.from('passages').find({
  computed: {
    retard_min: '= round(retard_s / 60, 1)',
    en_retard: '= retard_min > 5',
  },
  where: { en_retard: true },
  order: [['retard_min', 'desc']],
  limit: 20,
});
// chaque ligne porte retard_min et en_retard
```

`count` et `calc` les acceptent aussi :

```typescript
const { data: n } = await poad.from('passages').count({
  computed: { semaine: '= days(date, today()) <= 7' },
  where: { semaine: true },
});
```

## Ce qu’une formule peut faire

| Famille | Fonctions |
| --- | --- |
| Calcul | `+ - * / %`, `round`, `abs`, `min`, `max` |
| Comparaison et logique | `= != > >= < <=`, `and`, `or`, `not`, `if`, `coalesce` |
| Texte | `concat`, `lower`, `upper`, `trim`, `len`, `matches` (expression régulière bornée, écrite entre apostrophes) |
| Dates | `now`, `today`, `year`, `month`, `day`, `days`, `add_days` |
| Mise en forme | `format_number`, `format_date` (en français au serveur) |
| Agrégats (dans `calc` seulement) | `sum`, `avg`, `count`, `count_distinct`, `min`, `max` |

Une formule lit les colonnes de la table et les colonnes calculées déclarées avant elle. Les fonctions de listes et d’objets (`list`, `pluck`, `toggle`…) restent dans le navigateur. Dans un champ de store, `format_number` et `format_date` aussi : elles écrivent dans la langue de la page, que la base ne connaît pas.

> Le navigateur et la base donnent la même valeur pour une même formule : les deux jouent le même jeu de cas à chaque version.

## Règles

- Un nom en lettres minuscules, chiffres et `_`, 64 caractères au plus, qui n’est pas déjà une colonne de la table.
- Une formule invalide, une fonction hors de la liste ou une colonne inconnue : refus `400`, avec le chemin fautif (`computed.retard_min`).
- `today()` et les tranches de dates sont en UTC.

Pour calculer des totaux sur ces colonnes, voir [Calculer dans une liaison](https://docs.poad.io/0.93/fr/base-de-donnees/calculer-dans-une-liaison/). Depuis un assistant, `db_select_rows`, `db_count_rows` et `db_calc` prennent le même `computed`.
