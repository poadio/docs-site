# Textes et formules

> Une seule syntaxe dans toute la plateforme : une valeur lue avec {{ chemin }}, un calcul avec {{ formule }} (= facultatif), une valeur entière en formule avec = … Un texte affiché (le Texte d’un composant, un libellé) reste un texte : un = au début s’y écrit tel quel, et un calcul s’y met entre {{ }}.

Tout texte d’un composant (libellé, contenu d’un Texte, titre, message d’une confirmation…) peut mêler des mots et des valeurs de la page. Deux formes, à retenir :

| Écrire | Ce qui s’affiche |
| --- | --- |
| `{{ chemin }}` | une valeur lue : `{{ user.email }}`, `{{ clients.current.nom }}`, `{{ query.id }}` |
| `{{ formule }}` | un calcul, `=` facultatif : `{{ lignes.current.qte * lignes.current.pu }}`, `{{ upper(clients.current.nom) }}` — tout ce qui n’est pas un simple chemin est une formule ; `{{ = … }}` reste accepté |
| `= formule` | dans un champ **valeur** seulement (couleur, nombre, choix, date, Visible…) : toute la propriété est une formule, son résultat garde son type |

```jsonc
"text": "Bonjour {{ user.email }}"
"text": "Total : {{ = lignes.current.qte * lignes.current.pu | currency:'EUR' }}"
"label": "{{ upper(clients.current.nom) }}"
"color": "= if(stock > 0, 'green', 'red')"
"visible": "= contains(user.roles, 'admin')
```

> **Le signe = seul, au milieu d’un texte, ne calcule rien**
> `Total : = qte * pu` s’affiche tel quel. Dans un texte qui mêle des mots et un calcul, mets toujours le calcul entre `{{ … }}` (le `=` y est facultatif).

## Le = au début : selon le type du champ, partout

| Champ | = au début | Un calcul |
| --- | --- | --- |
| **Texte** : Texte et libellé d’un composant, message, sujet et corps d’un e-mail (flow ou modèle d’authentification), paramètre d’une action de connexion, paramètre texte d’un connecteur | reste du texte : `= Bonjour` s’affiche `= Bonjour` | entre accolades : `= {{ prix * qte }} €` s’affiche `= 12 €` |
| **Valeur** : nombre, couleur, choix, date, Visible et autres conditions, valeur d’un « Définir », entrée d’une fonction, formule d’une transformation | une formule entière : `= prix * qte` vaut `12` (un nombre) | `{{ prix * qte }}` seul donne aussi `12` |

La règle est la même dans une page, un flow, une transformation et un e-mail : la même formule donne le même résultat partout. Une expression `{{ … }}` seule dans un champ, texte ou valeur, rend sa valeur telle quelle (nombre, liste, objet).

> **Une seule syntaxe, partout**
> Pages et actions des applications, flows (« Définir » et les réglages de chaque étape), transformations, connexions, e-mails, gabarits, MCP : les accolades s’écrivent et se lisent de la même façon, avec le même éditeur (le panneau Logique), les mêmes fonctions et les mêmes messages. Une formule copiée d’une page vers un flow donne le même résultat.

## Le panneau Logique

Dans le designer, une condition ou une formule ne s’écrit pas dans un petit champ : elle s’ouvre dans le **panneau Logique**, au-dessus du canevas, qui reste visible et suit chaque changement valide sans attendre « Appliquer ». **Annuler** remet la valeur d’avant ; ouvrir puis fermer ne réécrit rien. **Échap** ferme le panneau ; avec des modifications pas encore appliquées, il demande d’abord « Abandonner les modifications ? » : **Abandonner** ferme sans rien garder, **Continuer** rend le panneau tel quel.

- **Visible, Désactivé, Lecture seule, Obligatoire** : `Toujours · Jamais · Si…`. « Si… » ouvre le panneau ; ensuite l’inspecteur montre un résumé, par exemple « ƒ Si actif et taille > 1 000 », qui le rouvre.
- **Une propriété en formule** (couleur, nombre, icône…, bouton ƒ) et **un texte à {{ }}** (bouton `</>`, ou ses pastilles) s’ouvrent dans le même panneau.
- **Étapes** et **Formule** sont deux vues de la même formule, sans perte : Lire, Si… alors… sinon avec des conditions ET / OU, Selon la valeur (les cas proposés viennent des vraies valeurs de la colonne), Texte, Nombre, Date, Liste. Le « + » entre deux étapes ouvre « Que faire ? ».
- **Testé avec** : choisis une ligne du store (et, si la formule lit `user`, un membre connecté ou un visiteur) ; chaque étape et chaque condition montrent leur valeur et leur verdict, le chemin pris est en couleur, et le canevas suit la ligne choisie (un bouton masqué pour elle s’estompe, un libellé se recalcule).
- **Formule** : un grand éditeur avec la complétion (type et valeur de chaque champ), un seul verdict — valide avec son résultat, ou l’erreur à sa ligne avec la correction proposée (« Vouliez-vous dire « taille » ? ») — et les valeurs lues. « Appliquer » reste grisé tant qu’il y a une erreur.
- Une formule qui ne se dessine pas en étapes (un texte avec un filtre `| upper`, par exemple) reste en vue Formule, telle quelle, avec la raison.
- Le même panneau règle la condition d’une étape **Si** des actions et celle d’une **politique de la page**.

Rien ne change dans ce qui est écrit : une condition reste `true`, `false` ou une formule `= …`, un texte reste un texte avec ses `{{ }}`. Pour l’utilisateur, une formule lit `user.id`, `user.email`, `user.role` (`authenticated` pour un membre connecté) et `user.roles` (les rôles de l’application, par exemple `contains(user.roles, 'admin')`) ; « Testé avec » propose alors « Membre · admin », « Membre » et « Visiteur ».

## Filtres

Après la valeur, un filtre la met en forme dans la langue de l’application : `date`, `datetime`, `number`, `currency`, `percent`, `bool`, `upper`, `lower`, `slice`. Par exemple `{{ commande.current.cree_le | date:'long' }}` ou `{{ = ht * 1.2 | currency:'EUR' }}`.

## La formule

C’est la même grammaire que les champs calculés des stores et les flows : `+ - * / %`, `= != < <= > >=`, `and`, `or`, `not`, `condition ? alors : sinon`, et des fonctions (`round`, `concat`, `upper`, `today`, `days`…). Jamais de JavaScript : `==`, `&&` ou un appel de méthode sont refusés. Grammaire et liste des fonctions : [ui.poad.io › Stores › Formule](https://ui.poad.io/fr/data/formula/#formule).

```text
Total : = qte * pu                                       # affiché tel quel
Total : {{ lignes.current.qte * lignes.current.pu }}    # calculé
```

Mise en forme et motifs : `format_number(x, décimales?)` et `format_date(d, 'motif'?)` écrivent dans la langue de l’application (« 1 234,50 », « 01/12/2026 » ; motif : `YYYY MM DD HH mm ss`, `MMMM` le mois en lettres, `dddd` le jour, `[texte]` tel quel). `matches(texte, 'regex')` teste une expression régulière écrite entre apostrophes, bornée pour ne jamais bloquer la page : ni référence arrière (`\1`), ni lookaround (`(?=…)`), ni quantificateur imbriqué (`(a+)+`), 200 caractères au plus ; sinon `formula_regex`. `\d`, `\w` et `\s` ne prennent que l’ASCII. `if(condition, alors, sinon)` existe aussi : c’est `condition ? alors : sinon`.

```json
"text": "Payé le {{ = format_date(facture.current.paye_le, 'dddd D MMMM YYYY') }}"
"text": "{{ = format_number(total, 2) }} €"
"disabled": "= not matches(saisie.current.cp, '^[0-9]{5}$')"
```

Une formule invalide est signalée en rouge sur le champ, dans le designer comme dans un flow, avec son code (par exemple `formula_unexpected_end`) et, quand c’est possible, la correction : `{{ a && b }}` → « écrire : {{ a and b }} » (bouton **Corriger**). Quand une action s’exécute, l’erreur part au puits de logs : `poad logs front event=app_action_error`.

## Dans les transformations

Étape Calculer : une colonne calculée s’écrit avec la formule de poad (`= round(prix * qte, 2)`), les mêmes fonctions et les mêmes messages que dans les applications et les flows, dans le panneau Logique. Les chemins sont les colonnes de l’étape d’entrée, et la ligne d’exemple de l’aperçu sert de valeurs en direct. poad la compile en SQL (même résultat qu’au navigateur) et garde la formule dans le fichier, sur une ligne `-- poad:formula = …` au-dessus du SQL généré. Modifie la formule, pas ce SQL : un SQL retouché à la main sous le commentaire est gardé tel quel, en mode SQL. L’expression SQL libre reste possible (Écrite en : SQL).

Étape Filtrer : une condition peut être une formule (`= prix * qte > 100 and statut != 'annulée'`) ; la ligne est gardée si elle vaut vrai (vide, 0 et '' sont faux).

Sources, transformer une colonne : l’étape Formule (`{ formula: "= upper(v)" }`) lit `v`, la valeur qui arrive (`= coalesce(v, 0)`, `= round(v * 1.2, 2)`). C’est la même formule que partout, calculée par Postgres à chaque chargement. L’étape Expression SQL (`{v}`) reste pour le SQL libre.
