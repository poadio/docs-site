# Applications

> Dessiner une application dans la console : le Designer, les réglages des composants, les stores, les événements, l’Aperçu et la publication.

Une application se dessine dans la console, sans serveur à toi : des pages, des composants liés à tes tables par des stores, du code ou des actions sur les événements. poad la sert à sa propre adresse ; elle se connecte avec les utilisateurs du projet et suit leurs droits RLS. Pour la première, suis [Ma première application](https://docs.poad.io/0.93/fr/ma-premiere-application/).

## Où la trouver

Dans le menu, **Applications › Applications** liste les applications du projet ; **Nouvelle application** en crée une (un nom suffit, l’adresse ne change plus ensuite). Chaque application a son sous-menu :

| Écran | Ce qu’il montre |
| --- | --- |
| Vue d’ensemble | Ce que voient tes visiteurs (en ligne, version, adresse) et ton brouillon (changements non publiés) ; visites sur 7 jours, utilisateurs connectés, erreurs d’affichage, temps d’affichage ; la liste des pages et leur état (Nouvelle, En ligne, Hors ligne). |
| Pages | Toutes les pages, en **Canevas** ou en **Tableau** ; **Nouvelle page** (vide, gabarit ou **Depuis une table**), **Aller à une page** (⌘K), les **Adresses** et l’**Accès** de chaque page. |
| Menu | Le menu de l’application, commun à ses pages. |
| Apparence | Thème, couleurs. |
| Écran de connexion | L’écran de connexion de l’application. |
| Événements | Tous les gestionnaires d’événements, page par page. |

## Le Designer

Le designer dessine une page. À gauche, **Composants** (la palette, rangée par catégories : Mise en page, Formulaires, Éditeurs, Données, Carte, Planification, Navigation, Affichage, Intégration, Non visuels) et **Calques** (l’arbre de la page). Un clic sur un composant l’ajoute, un glisser le place. Au centre, la page ; à droite, le panneau **Propriétés** du composant choisi.

En haut : **Ordinateur**, **Tablette**, **Téléphone** pour la largeur ; **Voir comme** pour voir la page avec les droits d’un autre utilisateur (un rôle ou un utilisateur précis du projet) ; **Historique** pour revenir à une version ; **Politiques** pour les règles de la page ; **Assistant** pour la faire construire par l’IA ; **Aperçu** et **Publier**.

## Les réglages d’un composant

Le panneau **Propriétés** a deux onglets. **Propriétés** : chaque réglage réel du composant, rangé en sections (Données, Visibilité, Général, Contenu, Apparence, Comportement), avec une recherche ; un clic sur un réglage affiche son aide en bas du panneau. **Événements** : ce qui se passe quand on clique, quand une valeur change, quand le composant apparaît…

- **Une valeur fixe ou une formule** : chaque réglage accepte `{{ }}` (une valeur lue, un calcul) ; voir [Valeurs à formules](https://docs.poad.io/0.93/fr/valeurs-a-formules/) et [Textes et formules](https://docs.poad.io/0.93/fr/textes-et-formules/).
- **Visible** : Toujours, Jamais ou Si… (une condition) ; **Visibilité** ajoute des règles par rôle.
- **Données** : le store du composant, ses colonnes, un calcul (regrouper, totaliser) ; voir [Calculer dans une liaison](https://docs.poad.io/0.93/fr/base-de-donnees/calculer-dans-une-liaison/).
- **Double-clic** sur un composant de la page : son événement principal s’ouvre (`button1_click` pour un bouton), en code ou en actions.

> **Ce que fait chaque composant**
> Les composants sont les mêmes dans tous les frameworks : leur documentation, avec des exemples à essayer, est sur [ui.poad.io](https://ui.poad.io/). Ici, ce qui est propre au designer : les stores, les événements, la publication.

## Les stores

Un store est une source de données non visuelle. Il se crée en bas du designer, **Composants non visuels** : sur la ligne **Page** (lu par cette page) ou **Application** (lu par toutes les pages et le layout). Les composants de données s’y lient ; un composant posé quand un store existe s’y lie tout seul.

| Source | Ce que lit le store |
| --- | --- |
| Table | Les lignes d’une table, sous le RLS. |
| Vue SQL | Une vue de la base. |
| Fonction Postgres | Le résultat d’une fonction SQL, avec ses paramètres. |
| Fonction | Le résultat d’une [fonction](https://docs.poad.io/0.93/fr/fonctions/) du projet. |
| Locale | Des champs déclarés, gardés dans le navigateur. |
| Présence | Qui est là, en [temps réel](https://docs.poad.io/0.93/fr/temps-reel/). |
| Salon | L’état d’un [salon](https://docs.poad.io/0.93/fr/salons/). |

Pour une table : **Ce que lit le store** (**Liste**, **Enregistrement**, **Détail**), les **Colonnes** lues, un **Filtre**, un **Tri**, **Charger à l’affichage**, **Temps réel**. Le store ne lit que les colonnes cochées et celles qu’un composant utilise. Un store ne vise jamais `auth.users` : les colonnes d’auteur (`created_by`, `updated_by`) ne se saisissent pas.

Un store sur une table peut inclure ses relations vers une seule ligne : avec `include: ["materiel"]`, les champs `materiel.nom`, `materiel.etat`… se lisent, en lecture seule, dans les liaisons, les filtres, les formules et les colonnes. Un libellé lié se filtre aussi : `materiel_nom: "Vélo"` garde les lignes dont la clé mène à « Vélo ».

```json
{ "name": "prets", "type": "store", "store": { "table": "prets",
  "include": ["materiel"],
  "where": { "materiel_nom": "Vélo" } } }
```

- **Recherche** : `ilike`, `notIlike` et la recherche ignorent les accents et les majuscules : « velo » trouve « Vélo ».
- **Recherche dans les relations incluses** : la recherche d’une liste (tableau, barre de filtres) cherche aussi dans les colonnes de texte des relations incluses. « vélo » trouve la réservation dont `materiel.nom` vaut « Vélo cargo ». Le serveur cherche sur la table liée, sous ses droits (RLS).
- **Barre de filtres** : les filtres se règlent en cases. La valeur écrite reste `colonne=Libellé|genre|options`, et une colonne peut être `relation.colonne`.
- **Temps réel d’une vue** : la vue suit les tables qu’elle lit (`realtimeFrom`, rempli à l’enregistrement, 20 tables au plus). Une vue qui ne lit aucune table ne peut pas être en temps réel (`store_realtime_view`).
- **Temps réel** : éteint par défaut, et changer de source ne l’allume plus. Allumé, la case annonce la migration avant l’enregistrement (« À l’enregistrement : active le temps réel sur prets (migration). ») ; la migration ne concerne que les tables nouvellement demandées par cette application.
- **Un champ, une entrée** : une règle ajoutée à un champ déjà relié complète son entrée. Deux champs qui lisent la même colonne sont signalés par un avertissement (`field_same_column`).
- **Déclarer un champ** s’ouvre sur le genre **Colonne** : un défaut ou une règle sur une colonne. **Formule (calculé)** se choisit dans la liste ; une formule vide (« = » seul) n’est jamais enregistrée, et le champ garde sa liaison. Aucune erreur ne s’affiche avant que la formule soit commencée ; ensuite, chaque erreur s’affiche sous le champ déclaré, en français, jamais dans un bandeau au-dessus.
- **Changer de source** : `store_fields_remapped` donne aussi `lookups: [{ field, key, to }]` ; `to` vaut `null` quand la clé est à relier à la main.
- Une valeur technique sans libellé s’affiche lisible, accents compris : `en_cours` devient « En cours », `demandee` « Demandée ».
- **Mise en forme déclarée dans le store** : un `format` d’un champ du store (décimales, devise, pourcentage, date, séparateur de milliers, `user`) vaut pour toute liaison de ce store qui n’en donne pas, la liste liée d’une fiche comme la Liste, comme l’en-tête, la référence et les choix.

### Tableau de tâches et calendrier

Les colonnes du **Tableau de tâches** sont les choix du champ Statut, avec leur valeur, leur libellé, leur couleur et leur ordre. Elles s’affichent même vides. poad les remplit depuis la contrainte `CHECK` de la colonne, et **Depuis la base** les relit.

- Une carte dont la valeur n’est dans aucune colonne va dans **Autres**, qui n’apparaît que s’il le faut.
- Le rôle **Échéance** montre la date limite sur la carte.
- **Calendrier** : la barre du haut (‹ Aujourd’hui ›) change de période ; elle s’affiche par défaut. Sans date, il s’ouvre sur le mois courant.
- Les comptages ont des graduations entières.
- Les gabarits **Kanban** et **Calendrier** (version 2) n’ont plus de date écrite en dur : le calendrier s’ouvre sur le mois courant, et les cartes du kanban montrent l’échéance et la personne de chaque tâche.

## Nouvelle page depuis une table

**Nouvelle page** › **Depuis une table** part du schéma réel d’une table servie par l’API, sans exemple à retirer. Choisis la table, puis la sorte de page ; le nom et l’adresse sont proposés.

| Sorte | Ce que fait la page |
| --- | --- |
| **Formulaire** | Une fiche à créer ; après « Enregistré », le formulaire repart vide. |
| **Liste** | Un tableau avec recherche, tri et pagination. |
| **Fiche** | Une ligne lue par l’identifiant de l’adresse (`/<table>/:id`), en lecture seule. |
| **Liste et fiche** | Le tableau à gauche ; la ligne cliquée devient la fiche de droite, modifiable ; **Ajouter**. |

- Chaque champ a un libellé lisible, par la même règle que les formulaires, les listes, les fiches, les listes liées et les messages des contraintes : une clé étrangère prend le nom de sa relation (`materiel_id` → « Matériel »), `created_at` devient « Créé le » (`updated_at` : « Modifié le »), une valeur de choix montre son libellé (« En panne », « Demandée », jamais `en_panne`).
- Une clé étrangère devient une liste qui montre le libellé de la ligne liée ; un `CHECK` devient une liste de choix ; une colonne `NOT NULL` sans défaut devient Obligatoire.
- Les colonnes remplies par la base ne sont jamais à saisir : défaut `now()` (ou `current_timestamp`…), auteur `auth.uid()`, identité, colonne générée. Une date proposée (défaut `current_date`) reste un champ, qu’on peut changer. Une date de création reste lisible dans la Liste et la Fiche. La même règle vaut pour un gabarit relié à une table.
- Une clé étrangère obligatoire, rendue par sa liste, porte l’astérisque comme tout champ Obligatoire.
- Une table hors de l’API (`auth.users`, tables internes) est refusée (`table_outside_api`).
- Une colonne qui vise un utilisateur (clé étrangère vers `auth.users`) montre son nom, jamais un uuid brut : voir [Formulaires](https://docs.poad.io/0.93/fr/formulaires/), « Utilisateurs dans les listes ».
- MCP : `front_save` avec `from_table: { table, kind }`, `kind` valant `form`, `list`, `record` ou `list-record`. Chaque page générée laisse une ligne `front_page_generated` (table, sorte, champs).

## Événements, code et actions

Chaque événement se remplit en **Actions** (des étapes, sans code) ou en **Code** (TypeScript, exécuté dans le navigateur). Le code reçoit les stores, les composants (`ui`), l’utilisateur et la page :

```typescript
export async function button1_click({ stores, ui, user, page }: PoadEvent) {
  ui.toast('Enregistré');
}
```

L’ordre des événements, l’annulation d’une opération, les événements de la page et de l’application : [Événements des applications](https://docs.poad.io/0.93/fr/evenements-applications/). Les erreurs vues par les utilisateurs : [Erreurs](https://docs.poad.io/0.93/fr/erreurs/). Les paramètres de l’adresse : [Adresse et paramètres](https://docs.poad.io/0.93/fr/adresse-et-parametres/).

## Aperçu

**Aperçu** fait tourner la page pour de vrai, avec les données et les droits de la session (ou de l’utilisateur choisi dans **Voir comme**). La barre du bas propose **Design** (retour au designer) et **Inspecteur** (l’état des stores, leur graphe, la trace des événements). L’inspecteur montre les stores de la page, puis ceux de l’application, marqués **Application** (lus une fois, lisibles sur toutes les pages) ; il reste ouvert sur une page refusée et sur l’écran de connexion. **Lecture** ouvre l’application en vrai, brouillon compris, dans un nouvel onglet.

## Accès d’une page

Dans l’inspecteur de la page, **Accès** a trois choix : **Tous** (sans connexion), **Membres** (utilisateurs connectés) ou **Condition**. Une condition se règle dans le panneau Logique, en cases ou en formule. Elle lit l’utilisateur (`user`), l’adresse (`route`, `query`) et les stores de l’application. Dans une application **Privée**, la bulle de **Tous** le rappelle : la page s’ouvre sans connexion, mais seulement avec le lien d’aperçu, tant que l’application n’est pas **Ouverte** (Visibilité).

Exemple : réserver une page aux gestionnaires dont le rôle est rangé dans une table. Ajoute un store de l’application `profil` sur la table `profils`, clé `{{ user.id }}`, puis la condition `profil.current.role` égal à `gestionnaire`. Le store est lu une fois à la connexion ; un store de la page ne sert pas ici.

```json
{ "name": "profil", "type": "store",
  "store": { "source": "table", "table": "profils", "key": "{{ user.id }}", "keyColumn": "id" } }

"access": "= profil.current.role = 'gestionnaire'"
```

- Une page à condition demande d’abord la connexion. Connecté, pour qui la condition est fausse : son entrée du menu disparaît, et son adresse directe affiche « Accès refusé » au lieu de la page. Une ligne `app_page_denied` part au puits (la page, la raison, les stores lus ; l’identifiant de l’utilisateur, `user_id`, comme toute ligne, jamais son e-mail ni une valeur lue par la condition).
- Le menu suit l’accès des pages, partout : menu du layout, barre du haut, barre de navigation. Dans **Menu**, une entrée peut aussi avoir sa propre condition : l’œil de l’entrée, **Visible si…**. Une page réservée est marquée dans la liste des pages par l’étiquette **Condition**, et dans l’éditeur du menu par une pastille sans texte (icône bouclier) dont la bulle dit « Condition d’accès de la page : l’entrée se cache pour qui ne peut pas l’ouvrir. ». Une ligne du menu trop pleine passe à la ligne, rien ne sort du cadre.
- **Voir comme**, en haut du designer, propose aussi les utilisateurs du projet (recherche par e-mail). L’aperçu montre alors son menu, ses pages et ses données, en lecture seule. Seul l’identifiant est gardé, jamais un jeton.
- Une condition illisible est signalée à l’enregistrement (`page_access_invalid`, `menu_visible_invalid`) et vaut « faux » à l’affichage. Elle n’est jamais publiée : voir « Jamais publiée invalide » plus bas.
- **Une fonction SQL dans la condition** : `= est_gestionnaire()`, ou `= est_gestionnaire() or profil.current.role = 'admin'`. Le panneau Logique propose, contrôle et accepte les mêmes fonctions : les fonctions SQL booléennes du projet qu’`authenticated` peut exécuter (`GRANT EXECUTE`). En vue **Formule**, la complétion et la recherche des fonctions les proposent (groupe **Fonctions SQL**), et la formule est acceptée telle quelle ; un « = » tapé en tête par habitude est ignoré. En vue **Étapes**, le « + » a une section **Fonctions SQL** qui pose l’appel avec une case par argument. Le champ **Formule** d’une entrée du menu (**Visible si…**) complète et souligne avec la même liste.
- Sa valeur vient du serveur, jamais du navigateur : il appelle la fonction avec la session du visiteur (son rôle et son identifiant) ; dans l’aperçu, pour l’utilisateur choisi sous **Voir comme**. L’appel est en lecture seule, coupé après 3 secondes, toujours annulé.
- Le résultat est gardé une minute. Tant que l’appel court, ni la page ni l’entrée ne s’affichent ; un échec (fonction écartée, refus, délai) vaut un refus.
- Seules les fonctions écrites dans les conditions de l’application (pages et menu, 8 au plus par condition) sont appelées, et seulement si un droit pourrait les appeler (mêmes règles que les [Droits sans SQL](https://docs.poad.io/0.93/fr/base-de-donnees/droits-sans-sql/) : exécutable par `authenticated`, une seule version, une seule valeur) et si elles renvoient un booléen. Sinon, l’enregistrement avertit (`page_access_function`, `menu_visible_function`), une ligne `front_access_function` part au puits sous le service app (`poad logs app event=front_access_function`), et la condition vaut « faux ».
- Journaux : `front_access_call` (service meta), une ligne par appel avec la fonction, le résultat (`true`, `false` ou `error` et son `error_code`) et la durée, jamais la valeur d’un argument. Une page refusée par la fonction laisse `app_page_denied` avec `reason=function` (le serveur a répondu non) ou `reason=function_error` (l’appel a échoué) et `function=…` : `poad logs app event=app_page_denied reason=function_error`.
- **Visiteur sans session** : face à une fonction qu’`anon` ne peut pas exécuter, la condition vaut « faux » sans appel (la page demande la connexion, l’entrée du menu se cache). Une seule ligne info `front_access_call` avec `reason=not_signed_in` pour la demande, jamais un avertissement à chaque visite.
- L’aperçu d’un brouillon dont la condition appelle une fonction pas encore publiée laisse une ligne info `front_access_call` (`error_code=not_in_conditions`), pas un avertissement ; chez un visiteur, la même erreur reste un avertissement.

> **Cacher une page ne protège pas les données**
> L’API reste ouverte à qui a le droit de lire. Ce sont les droits de la base qui protègent les lignes : règle-les dans [Droits sans SQL](https://docs.poad.io/0.93/fr/base-de-donnees/droits-sans-sql/). L’inspecteur de la page met un lien vers les droits de chaque table qu’elle lit.

Le sous-titre de l’écran de connexion dit pourquoi il s’ouvre : « Cette page est réservée aux utilisateurs du projet. » pour une page réservée, « Connectez-vous pour enregistrer. » pour un enregistrement qui demande une connexion sur une page ouverte, « Connectez-vous à votre compte. » quand on choisit Se connecter. MCP : `front_save` écrit `pages[].access` et `visible` d’une entrée du menu.

### Étape « Fonction SQL »

Dans la vue **Étapes** du panneau Logique, une fonction SQL du projet devient une carte « Fonction SQL · nom() ». Chaque argument de la fonction a sa case, et une fonction sans argument affiche « Sans argument. ». La carte donne la valeur (vrai ou faux) pour l’utilisateur choisi dans **Voir comme**. Cette valeur est calculée par le serveur sous sa session, en lecture seule. La croix retire l’étape.

### Jamais publiée invalide

Une condition d’accès de page ou de menu qui ne se lit pas, ou qui appelle une fonction inutilisable (sans `GRANT EXECUTE … TO authenticated`), n’est jamais enregistrée depuis l’éditeur de menu. Si le brouillon en contient une, la publication est refusée (`front_field_errors`) avec le chemin du champ à corriger.

### Utilisateurs lisibles partout

Toute colonne liée à `auth.users` s’affiche avec le nom de l’utilisateur, dans tous les composants et sur les pages déjà générées (voir [Formulaires](https://docs.poad.io/0.93/fr/formulaires/)).

## Publier

Tout ce que tu fais dans le designer reste un brouillon. **Publier** liste les changements (pages nouvelles ou modifiées), accepte une note de version, et en fait une version numérotée : les visiteurs la voient à leur prochain chargement. **Garder privée**, cochée tant que l’application n’est pas ouverte, publie sans l’ouvrir à tous. Chaque version publiée reste dans l’**Historique**.

Une application naît **Privée** : seuls ceux qui ont le lien d’aperçu la voient, même après sa première publication. L’ouvrir à tous est un geste explicite : **Visibilité** › **Ouverte**, ou **Garder privée** décochée dans la fenêtre Publier (`access: "public"` depuis le MCP ou l’API, `access` dans `front.json`). Ensuite, publier ne change plus l’accès, sauf si tu le demandes. Les applications déjà publiées gardent leur accès : rien ne se ferme.

## État d’une application

Une application a un seul état, le même dans la liste, la Vue d’ensemble, Publications et le canevas :

| État | Ce que voient les visiteurs |
| --- | --- |
| **En ligne · version N** | Publiée et **Ouverte** : tout le monde peut ouvrir son adresse. |
| **Privée · version N** | Publiée mais **Privée** : seuls ceux qui ont le lien d’aperçu la voient. Ses pages publiées sont bien en ligne. |
| **Jamais publiée** | Rien : il n’y a qu’un brouillon. Pas encore de lien d’aperçu : il apparaît à la première publication. |

Le MCP le dit de la même façon : `front_list` rend `state` (`published`, `private` ou `never_published`), et `preview_url` seulement pour une application publiée et Privée.

## Supprimer une application

**Supprimer**, dans la liste des applications, demande de retaper son nom. La suppression est définitive : ses pages, son brouillon et ses versions publiées sont effacés, son dossier `poad/fronts/<nom>` est retiré et son adresse ne répond plus. Les tables, les utilisateurs et les fichiers du projet ne changent pas. C’est la même suppression depuis la console, l’API ou le MCP.

Sur poad.io, une suppression est un commit du dépôt du projet, qu’elle vienne de la console, de l’API ou du MCP : « Application Prêts : supprimée ». La ligne `front_deleted` part au puits, avec le nom, le dossier et l’origine (`via`).

> **Dans git**
> Une application est un dossier du projet, versionné par git : [Applications en fichiers](https://docs.poad.io/0.93/fr/applications-en-fichiers/).

## Dans les journaux

Les erreurs d’affichage, les `console.log` du code des événements et les appels des stores arrivent dans **Livraison › Journaux**, avec le nom de l’application, de la page et de la fonction : [Journaux](https://docs.poad.io/0.93/fr/journaux/).
