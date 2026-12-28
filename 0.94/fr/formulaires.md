# Formulaires

> Disposer une fiche en sections, onglets et colonnes, relier les tables (listes déroulantes, étiquettes, listes liées) et laisser chaque utilisateur personnaliser sa disposition.

Le composant **Formulaire** affiche une fiche de son store. Posé sur une table, il reçoit seul ses champs ; ce qui suit montre comment les disposer et comment il traite les tables liées.

## Disposition

Dans le designer, le panneau **Disposition** (sous les champs du formulaire) range la fiche comme la Form Layout de ServiceNow : on glisse les champs par leur poignée, dans le panneau ou directement sur le canevas (poignée en haut à droite de chaque case du formulaire choisi), ou avec les flèches haut et bas, on ajoute sections, onglets, traits de séparation et textes d’aide, on règle la largeur de chaque champ.

| Élément | Ce qu’il fait |
| --- | --- |
| Section | un cadre titré de 1 à 3 colonnes ; **Repliable** pour la fermer d’un clic |
| Onglet | regroupe des sections ; sans onglet, tout est sur une seule page |
| Largeur | Auto, 3, 4, 6, 8, 12 colonnes sur 12, ou par taille d’écran : `12 md:6` (pleine largeur sur téléphone, moitié dès md) |
| Trait de séparation | une ligne, avec un libellé facultatif |
| Texte d’aide | un encadré d’information dans la section |
| Verrouillé | le champ garde sa place : l’utilisateur ne peut ni le déplacer ni le masquer |

Les tailles d’écran sont celles des pages (xs, sm, md, lg, xl, 2xl). En JSON, la disposition est la propriété `formLayout` du formulaire :

```json
"formLayout": {
  "tabs": [{ "id": "general", "title": "Général" }, { "id": "lignes", "title": "Lignes" }],
  "sections": [
    { "id": "commande", "title": "Commande", "tab": "general", "columns": 2, "items": [
      { "field": "numero", "locked": true },
      { "field": "client_id", "span": "full" },
      { "field": "date_commande" }, { "field": "statut" },
      { "kind": "separator", "id": "s1" },
      { "field": "remarque", "span": "12 md:6" } ] },
    { "id": "classement", "title": "Classement", "tab": "general", "collapsible": true, "items": [
      { "kind": "many", "id": "etiquettes", "label": "Étiquettes",
        "options": { "store": "etiquettes", "display": "{{ nom }}" },
        "junction": { "store": "commandeEtiquettes", "self": "commande_id", "other": "etiquette_id" } },
      { "kind": "help", "id": "aide", "text": "Les étiquettes s’enregistrent avec la commande." } ] },
    { "id": "lignes-commande", "title": "Lignes", "tab": "lignes", "items": [
      { "kind": "related", "id": "liste-lignes", "store": "lignesCommande", "title": "Lignes de la commande" } ] } ] }
```

Les **politiques d’interface** visent un champ du formulaire par `fiche.statut` (nom du formulaire, point, colonne) : masqué, lecture seule ou obligatoire selon une condition, comme pour un composant.

## Tables liées

Une colonne qui référence une autre table (clé étrangère) devient une liste déroulante quand le formulaire est posé : son store de référence est créé, la recherche se fait sur le serveur (10 000 lignes ne sont jamais chargées d’un coup), le libellé peut combiner plusieurs colonnes, et un choix vide est proposé si la colonne accepte `null`. Tes règles d’accès (RLS) s’appliquent : on ne voit que les lignes qu’on a le droit de lire.

```json
{ "field": "client_id", "control": "select",
  "options": { "store": "clients", "display": "{{ nom }} ({{ ville }})" },
  "controlProps": { "filter": true, "clearable": true, "openButton": true, "createButton": true } }
```

- **Ouvrir** (`openButton`) : la fiche liée dans une fenêtre, modifiable.
- **Créer** (`createButton`) : une nouvelle ligne de la table liée dans une fenêtre ; une fois enregistrée, elle est choisie dans la liste.
- **En cascade** : le `where` du store de référence suit une autre valeur de la fiche, par une formule.

```json
{ "name": "villes", "type": "store", "store": { "table": "villes", "reference": true,
  "where": { "pays_id": "{{ commandes.current.pays_id }}" } } }
```

Une table de liaison (plusieurs à plusieurs) donne un champ d’**étiquettes** (`kind: "many"`) : ajouter ou retirer une étiquette écrit dans la table de liaison **dans la même transaction** que la fiche, y compris pour une fiche nouvelle : la fiche et ses lignes partent en un seul lot, la clé créée y est reprise, et un refus n’écrit rien. La table de liaison doit avoir une clé d’une colonne (une colonne `id` et le couple unique) : avec une clé composée, le choix multiple n’est pas proposé et le designer dit pourquoi. Une table qui référence la fiche (un à plusieurs) donne une **liste liée** (`kind: "related"`) avec Ajouter et Supprimer.

> La même liste déroulante sert partout où le formulaire modifie une clé étrangère, fenêtre Créer comprise. Le générateur de pages et le MCP proposent ces champs d’eux-mêmes.

## Créer et vérifier une fiche

Un store **Enregistrement** sur une table, sans clé ni dépendance, est une fiche à créer : la page s’ouvre sur une fiche nouvelle, ses champs la remplissent, et **Enregistrer** crée la ligne.

Un **Enregistrer** qui n’a rien à écrire (aucune modification, ou une fiche vide) arrête l’action et le dit (`nothing_to_save`, `nothing_filled`) : les actions suivantes ne tournent pas.

- **Obligatoire**, coché sur un champ relié, devient une règle du store : tout est vérifié d’un coup, et chaque erreur s’affiche sous son champ, avec son libellé.
- En liant une table, les colonnes `NOT NULL` sans valeur par défaut rendent leurs champs Obligatoires, et les choix d’une contrainte `CHECK` remplissent les listes.
- L’astérisque suit la même règle pour tout champ, quel que soit son composant : une clé étrangère obligatoire rendue par sa liste (« Matériel ») l’a aussi.
- Libellés sans rien déclarer : une clé étrangère prend le nom de sa relation (`materiel_id` → « Matériel »), `created_at` devient « Créé le », une valeur de choix son libellé (« En panne »). La même règle sert aux listes, aux fiches, aux listes liées et aux messages des contraintes.
- Une colonne remplie par la base (défaut `now()` ou `auth.uid()`, identité, colonne générée) n’est jamais un champ à saisir, dans un gabarit relié comme dans une page « Depuis une table ».
- Un refus s’affiche une seule fois.
- Une erreur qui nomme deux champs s’affiche sous chacun d’eux : une vérification `CHECK (fin > debut)` refusée montre son message sous les deux champs, comme un chevauchement.
- Une date sans heure saisie pour une colonne date-heure (`timestamptz`) est enregistrée à minuit, heure locale du navigateur, et non plus à minuit UTC (01:00 à Paris). Une date avec son heure la garde ; une colonne `date` reste un jour.
- Relier un gabarit retire ses exemples (titres, sous-titre, séries, choix, valeurs, noms de personnes) et donne au titre le nom de la page ; un bouton qui ajoute une ligne au store relié prend le libellé « Ajouter ». Un titre écrit en `{{ }}` reste tel quel. La ligne `front_template_applied` nomme les exemples effacés (`examples_cleared`, `composant.propriété`) et les composants d’exemple retirés tout entiers (`examples_removed`), 20 au plus chacun : `poad logs app event=front_template_applied`.
- Un gabarit relié montre une clé étrangère par le libellé de la ligne liée (`categorie.nom`), jamais par sa clé ; il n’a plus de texte d’exemple, et ne vise jamais `auth.users` ni les colonnes d’auteur (`created_by`, `updated_by`), remplies par la base.

## Utilisateurs dans les listes

Une colonne qui vise un utilisateur (clé étrangère vers `auth.users`, comme `emprunteur_id`) se montre par son nom, dans les listes, les listes liées, les fiches et les listes déroulantes. Jamais un uuid brut. C’est vrai dans tous les composants, et aussi sur les pages déjà générées.

- Le nom vient de la **table de profils** du projet : une table du schéma public dont la clé primaire est elle-même une clé étrangère vers `auth.users` (`profils.id`).
- Sa colonne de nom est la première trouvée dans cet ordre : `display_name`, `full_name`, `nom_complet`, `nom`, `name`, `username`, `pseudo`, `prenom`, `first_name`, puis l’e-mail en dernier (`email`, `mail`, `courriel`), seulement s’il est une colonne de cette table.
- Le nom est lu par l’API, donc sous les droits (RLS) de la table de profils : un utilisateur ne voit que les noms qu’il a le droit de lire.
- Sans table de profils, ou sans nom lisible : « Utilisateur » suivi des 8 premiers caractères de l’identifiant (« Utilisateur 8b80aa3a »).
- `auth.users` n’est jamais lu.
- À l’enregistrement, le store qu’un composant modifie (formulaire, tableau modifiable, liste liée, choix multiple) reçoit la référence vers la table de profils et la mise en forme `format: { user: true }`, même pour une colonne remplie par la base (défaut `auth.uid()`). Ce `format` vaut pour toute liaison du store qui n’en donne pas.

## Personnaliser

Avec l’option **Personnaliser** (`personalize`), chaque utilisateur connecté réorganise sa fiche dans l’application publiée : bouton **Personnaliser**, glisser ou flèches, œil pour masquer, **Par défaut** pour revenir à la disposition du designer. `personalizeRoles` limite l’option à des rôles. Les champs verrouillés ne bougent pas.

La disposition de chacun est rangée dans une table système sous RLS : un utilisateur ne lit et n’écrit que la sienne, et le serveur refuse une disposition pour un formulaire qui ne l’autorise pas. Une disposition personnelle ne fait que ranger et masquer : elle n’ajoute aucun champ et ne contourne aucune politique.

## Par le MCP

L’outil `front_form_layout` lit la disposition (sans `ops`) ou applique des gestes en une fois :

```json
front_form_layout { "front": "…", "page": "commande", "form": "fiche", "ops": [
  { "op": "tab_add", "id": "general", "title": "Général" },
  { "op": "section_add", "id": "classement", "title": "Classement", "tab": "general", "collapsible": true },
  { "op": "move_item", "item": "choix-etiquettes", "section": "classement" },
  { "op": "span", "field": "client_id", "span": "full" },
  { "op": "lock", "field": "numero", "locked": true } ] }
```

## Exemple : Fiche commande

Le catalogue propose l’exemple **Fiche commande** : une commande avec son client (liste déroulante avec recherche, Ouvrir et Créer), ses étiquettes en plusieurs à plusieurs, et l’onglet Lignes avec la liste liée des lignes de commande.

## Journaux

- `front_form_layout` (meta) : une modification de disposition dans le designer ou par le MCP.
- `form_layout_saved`, `form_layout_reset`, `form_layout_refused` (data) : la disposition personnelle d’un utilisateur.
- `app_form_related_saved`, `app_relation_created`, `app_related_error` (app) : l’enregistrement avec les tables liées.
