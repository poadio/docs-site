# Valeurs à formules

> Une valeur qui contient des {{ }} se lit en puces, s’édite en grand, se contrôle par son type ; un store attend au lieu d’envoyer une valeur vide.

Partout où une valeur peut contenir des `{{ }}` — la valeur d’une condition du **Filtre** d’un store, un argument de fonction, un texte, un libellé —, le designer te la montre **en entier** et te dit si elle convient avant que la base ne la refuse.

## Au repos : des puces

Hors de la saisie, chaque `{{ }}` devient une puce lisible ; le texte fixe reste en clair. La case passe à la ligne au lieu de couper la fin.

| Tu écris | Tu vois |
| --- | --- |
| `{{ route.params.id }}` | Adresse :id |
| `{{ route.query.tour }}` | Requête ?tour |
| `{{ coups.current.notation }}` | coups · notation |
| `{{ user.email }}` | Utilisateur · email |
| `{{ upper(nom) }}` | ƒ upper(nom) |

Quand le type attendu est connu — la colonne d’un filtre, l’argument d’une fonction —, un badge le contrôle avec l’aperçu : **uuid ✓**, ou **texte, uuid attendu** en orange avec la raison dessous.

> Deux `{{ }}` collés, comme `{{ route.query.x }}{{ route.params.id }}`, donnent du **texte** mis bout à bout : jamais un uuid ni un nombre. Le badge le dit : « 2 morceaux mis bout à bout donnent du texte, pas un uuid. Garde une seule puce, ou passe en formule. »

## L’éditeur de formule en grand

Un clic sur les puces, ou **⌘ E** (**Ctrl E**) dans la case, ouvre le panneau **Logique** en vue **Formule**, le même partout :

- toute l’expression, colorée ;
- **Insérer** : **+ Adresse :id**, **+ Requête ?tour** (les paramètres déclarés de la page), **+ Champ d’un store**, **+ Utilisateur**, **+ Fonction…** — sans syntaxe à connaître ;
- le **Résultat** calculé avec l’adresse d’essai et les données de l’aperçu, et le morceau vide s’il y en a un (« Requête ?x est vide ») ;
- **Morceaux** : la valeur en puces et le contrôle du type attendu ;
- **Annuler** / **Appliquer**.

La saisie directe reste possible : Tab entre dans la case, la complétion `{{` marche comme avant.

## Le store en attente

Si une valeur du filtre est vide — `{{ route.params.id }}` sans id dans l’adresse, ou un morceau vide d’une valeur composée —, le store **n’interroge pas la base**. La table ou la vue de données liée le dit avec un sablier : « En attente de l’adresse :id ». Un message vide que la page a écrit elle-même passe devant.

Dans le designer, l’**Aperçu** du store nomme le filtre et le morceau vide (« Filtre partie_id : « Requête ?x » est vide avec l’adresse d’essai. Rien n’est lu. ») avec **Ouvrir le filtre**.

## Une valeur du mauvais type

Si la base refuse quand même une valeur (code 22P02 et voisins), le message nomme la colonne et le type attendu : « « partie_id » attend un uuid : la valeur du filtre n’en est pas un. » — au lieu de « La base a refusé cette valeur. ». Jamais la valeur elle-même.

## Pour l’assistant (MCP)

`front_inspect_page` rend `filter_value_composed` (store, colonne, puces), `store_waiting` (les expressions vides ; `stores[].waiting`) et `filter_value_type` (colonne, type).

## Journaux

```bash
poad logs app event=app_store_waiting
poad logs app store=coups
```

`app_store_waiting` porte `store` et `waiting` (les libellés, `:id`) ; `app_store_error` d’une valeur du mauvais type porte `column` et `expected_type`. Jamais une valeur.
