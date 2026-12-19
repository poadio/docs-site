# Répéteur

> Une fiche pour chaque ligne d’un store : en liste, en grille de cartes ou en rangée qui défile. La fiche se dessine avec des composants, en HTML, ou par champs.

*Une fiche dessinée une fois, répétée pour chaque ligne du store.*

- Store — les lignes
- Fiche — dessinée une fois
- item, index — la ligne de chaque fiche
- Cartes — liste, grille, rangée

Le **répéteur** (composant `dataview`) affiche une fiche pour chaque ligne de son store. On dessine **une** fiche dans le designer, avec une ligne d’exemple ; l’aperçu montre toutes les autres.

## Trois façons de dessiner la fiche

| Fiche | Ce qu’on fait | Pour quoi |
| --- | --- | --- |
| Composants | On pose textes, images, boutons, badges, champs, graphiques… dans la fiche, comme sur la page. | Le cas courant : cartes riches, édition en place, boutons par ligne. |
| HTML | On écrit un gabarit HTML avec `{{ item.x }}` et des formules, dans un éditeur de code. | Une mise en forme libre, façon XTemplate. |
| Champs | On choisit les champs par rôle : image, libellé, description. | La fiche simple d’avant : rien à dessiner. |

Un répéteur d’avant garde sa fiche par champs. **Dessiner la fiche** (menu des onglets du designer) la transforme en composants liés aux mêmes champs, qu’on déplace et complète ensuite.

## Dans une fiche : item et index

| On écrit | On obtient |
| --- | --- |
| `{{ item.nom }}` | Le champ nom de la ligne de cette fiche |
| `{{ index }}` | Le rang de la ligne dans le store, 0 pour la première |
| `{{ = if(item.stock > 0, 'En stock', 'Rupture') }}` | Une formule sur la ligne |
| `{{ catalogue.item.nom }}` | La ligne du répéteur catalogue, au-dessus (répéteur imbriqué) |

Ce sont les mêmes textes et formules que partout ailleurs (voir [Textes et formules](https://docs.poad.io/0.93/fr/textes-et-formules/)) : `item` et `index` s’ajoutent seulement dans une fiche.

## Agir sur la ligne d’une fiche

- Un champ lié au store du répéteur (un nombre, une case, un texte) lit et **écrit la ligne de sa fiche**. L’action **Enregistrer** du store envoie les changements.
- Un bouton de la fiche reçoit sa ligne : avant ses actions, elle devient la ligne courante du store ; ses actions lisent `{{ item.x }}`, `event.row`, `event.index`.
- **Clic sur une fiche** (`rowClick`) donne `event.row`, `event.index`, `event.id`.
- **Choisissable** : un clic choisit la fiche ; elle devient la ligne courante du store, marquée et annoncée aux lecteurs d’écran.

## Exemple : Catalogue produits

Une grille de cartes : image, nom, prix, badge de stock et un bouton **Ajouter**, désactivé quand il n’y a plus de stock. On le trouve aussi dans le catalogue du designer.

```json
{
  "id": "catalogue", "type": "dataview", "name": "catalogue",
  "x": 0, "y": 0, "w": 24, "h": 14,
  "data": { "store": "produits" },
  "props": { "card": "components", "layout": "grid", "gridMin": "220px", "selectable": true },
  "templates": [{ "id": "fiche", "kind": "*", "grid": { "items": [
    { "id": "c-img", "type": "image", "x": 0, "y": 0, "w": 24, "h": 4, "data": { "store": "produits", "field": "image" } },
    { "id": "c-nom", "type": "heading", "x": 0, "y": 4, "w": 24, "h": 1, "data": { "store": "produits", "field": "nom" } },
    { "id": "c-prix", "type": "text", "x": 0, "y": 5, "w": 12, "h": 1, "props": { "text": "{{ item.prix | currency }}" } },
    { "id": "c-stock", "type": "tag", "x": 12, "y": 5, "w": 12, "h": 1,
      "props": { "value": "= if(item.stock > 0, 'En stock', 'Rupture')", "severity": "= if(item.stock > 0, 'success', 'danger')" } },
    { "id": "c-ajout", "type": "button", "name": "ajouter", "x": 0, "y": 6, "w": 24, "h": 1,
      "props": { "label": "Ajouter", "disabled": "= item.stock = 0" },
      "events": { "click": [
        { "store": "produits", "method": "setField", "field": "panier", "value": { "op": "inc" } },
        { "ui": "toast", "summary": "{{ item.nom }} ajouté au panier" }
      ] } }
  ] } }]
}
```

## Gabarit HTML

Avec **Fiche : HTML**, chaque fiche est ce gabarit, rempli par sa ligne. Les valeurs sont échappées : une ligne ne peut jamais injecter de balise. Le gabarit est assaini comme le composant HTML (ni script, ni formulaire, ni attribut `on…`) et son CSS reste dans la fiche.

```html
<style>
  .p { display: flex; flex-direction: column; gap: 6px; padding: 12px; border: 1px solid #d0d7de; border-radius: 10px; }
  .ko { color: #b42318; }
</style>
<div class="p">
  <b>{{ item.nom }}</b>
  <span>{{ item.prix | currency }}</span>
  <span class="{{ = if(item.stock > 0, 'ok', 'ko') }}">{{ = if(item.stock > 0, concat('En stock : ', item.stock), 'Rupture') }}</span>
  <a href="#" data-action="ajouter">Ajouter</a>
</div>
```

Un clic sur un élément `data-action="…"` lance **Clic sur une fiche** avec `event.action` (ici `ajouter`) et `event.element`. Un bouton s’écrit `<a href="#" data-action="…">`.

## Répéteur imbriqué

Un répéteur posé dans une fiche répète une liste de la ligne (la propriété **Liste**, par exemple `{{ item.avis }}`). Dans sa fiche, `item` est la ligne intérieure ; celle du dessus se lit par le nom de son répéteur. Trois niveaux au plus.

```json
{
  "type": "dataview", "name": "avisListe",
  "props": { "card": "components", "layout": "list", "source": "{{ item.avis }}" },
  "templates": [{ "id": "avis", "kind": "*", "grid": { "items": [
    { "type": "text", "props": { "text": "{{ catalogue.item.nom }} : {{ item.note }}/5" } }
  ] } }]
}
```

## Disposition, pages et grands volumes

| Réglage | Effet |
| --- | --- |
| Disposition | Liste, grille (colonnes par largeur d’écran, ou largeur minimale d’une carte) ou rangée qui défile |
| Pages ou Charger plus | Un paginateur, ou un bouton qui ajoute la suite |
| Message si vide, squelettes | Ce qu’on voit sans ligne, et pendant le chargement |
| Défilement virtuel | Automatique au-delà de 200 fiches : seules les fiches visibles sont dessinées |

> Une fiche qui ne se dessine pas laisse une ligne `app_repeat_template_error` dans les journaux (`poad logs app`), avec le nom du répéteur et du composant ; un gabarit HTML assaini, une ligne `app_repeat_html_sanitized`. Jamais les valeurs des lignes.

Avec l’assistant (MCP), `front_place_component` pose un composant dans la fiche : `into: { panel: { canvas: "catalogue", kind: "*" } }`.
