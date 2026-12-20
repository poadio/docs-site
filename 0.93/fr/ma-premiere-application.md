# Ma première application

> Créer une table, poser un tableau qui se lie tout seul au store, double-cliquer sur un bouton, voir l’aperçu, publier : une application en ligne en dix minutes.

Dix minutes, une table, une page, un bouton : à la fin, une application en ligne qui lit tes données. Chaque étape a sa capture, prise sur la console d’un projet tout neuf.

> **Avant de commencer**
> Un projet qui tourne : [Démarrer](https://docs.poad.io/0.93/fr/demarrer/) (Docker, `npm i -g poad`, `poad init`, `poad start`), puis `poad console` pour ouvrir la console. Sur poad.io, ouvre la console de ton projet : les écrans sont les mêmes.

## 1. Créer une table

**Base de données › Tables**, bouton **Nouvelle table**. Donne-lui un nom, `taches`, et garde les réglages proposés : une clé UUID, le RLS activé, la table servie par l’API. **Créer la table**.

![Nouvelle table : un nom, le reste est déjà réglé.](https://docs.poad.io/img/docs/ma-premiere-application/fr/01-table.webp)
*Nouvelle table : un nom, le reste est déjà réglé.*

Ajoute deux champs avec **+** au bout des colonnes : `titre` de type **Texte**, puis `fait` de type **Case à cocher**. Le SQL appliqué s’affiche sous le formulaire ; il rejoint « À enregistrer », la migration que git gardera.

![Nouveau champ : un type, un nom.](https://docs.poad.io/img/docs/ma-premiere-application/fr/02-champ.webp)
*Nouveau champ : un type, un nom.*

Avec **Nouvelle ligne**, saisis trois ou quatre tâches.

![La table et ses lignes.](https://docs.poad.io/img/docs/ma-premiere-application/fr/03-lignes.webp)
*La table et ses lignes.*

## 2. Dire qui peut lire

Le RLS est activé et aucune politique n’existe encore : personne ne lit la table, pas même ton application. **Base de données › Politiques RLS**, choisis `taches` ; dans la ligne **Visiteur**, colonne **Lire**, choisis **Tous**, puis **Enregistrer**.

![Droits par rôle : les visiteurs lisent toutes les lignes.](https://docs.poad.io/img/docs/ma-premiere-application/fr/04-droits.webp)
*Droits par rôle : les visiteurs lisent toutes les lignes.*

> **Pour une vraie application**
> Ouvre la lecture aux seuls utilisateurs connectés, ou à leurs propres lignes : [Droits sans SQL](https://docs.poad.io/0.93/fr/base-de-donnees/droits-sans-sql/).

## 3. Créer l’application

**Applications › Applications**, **Créer la première application** (ou **Nouvelle application**). Un nom, `Mes tâches`, puis **Créer**. Elle commence avec une page « En construction » et n’est en ligne qu’après **Publier**.

![Nouvelle application : un nom suffit.](https://docs.poad.io/img/docs/ma-premiere-application/fr/05-application.webp)
*Nouvelle application : un nom suffit.*

La **Vue d’ensemble** de l’application s’ouvre : à gauche ce que voient tes visiteurs, à droite ton brouillon. Bouton **Designer**.

![Vue d’ensemble de l’application : jamais publiée, un brouillon à publier.](https://docs.poad.io/img/docs/ma-premiere-application/fr/00-accueil-application.webp)
*Vue d’ensemble de l’application : jamais publiée, un brouillon à publier.*

## 4. Un store, puis un tableau

Le store est la source de données de l’application. En bas du designer, **Composants non visuels**, ligne **Application** : **+ Store**. Dans le panneau **Propriétés**, source **Table**, puis la table `taches` : le store lit ses lignes, sous le RLS.

![Le store : source Table, table taches, toutes les colonnes.](https://docs.poad.io/img/docs/ma-premiere-application/fr/06-store.webp)
*Le store : source Table, table taches, toutes les colonnes.*

Dans la palette de gauche, catégorie **Données**, clique sur **Tableau**. Il se lie tout seul au store : la section **Données** montre `store1`, et les lignes s’affichent déjà dans la page.

![Le tableau posé : lié au store, rempli.](https://docs.poad.io/img/docs/ma-premiere-application/fr/07-tableau.webp)
*Le tableau posé : lié au store, rempli.*

## 5. Un bouton et son clic

Catégorie **Formulaires**, clique sur **Bouton**. Double-clique dessus dans la page : le designer crée `button1_click`, la fonction de son clic, et l’ouvre. Écris une ligne :

```typescript
export async function button1_click({ stores, ui, user, page }: PoadEvent) {
  ui.toast('Bonjour depuis poad !');
}
```

![Double-clic sur le bouton : button1_click, prêt à écrire.](https://docs.poad.io/img/docs/ma-premiere-application/fr/08-clic.webp)
*Double-clic sur le bouton : button1_click, prêt à écrire.*

Le code s’enregistre tout seul. Il tourne dans le navigateur ; un `console.log` part dans **Livraison › Journaux**. Sans code, l’onglet **Actions** fait la même chose en étapes.

## 6. Aperçu

**Aperçu**, en haut à droite : la page tourne pour de vrai, avec les données de la table. Clique sur le bouton, le message s’affiche. **Design** te ramène au designer.

![Aperçu : le tableau, le bouton, son message.](https://docs.poad.io/img/docs/ma-premiere-application/fr/09-apercu.webp)
*Aperçu : le tableau, le bouton, son message.*

## 7. Publier

**Publier** liste les changements du brouillon. Une note de version si tu veux, décoche **Garder privée** pour l’ouvrir à tous (une application naît Privée), puis **Publier la version 1** : tes visiteurs la voient à leur prochain chargement.

![Publier 2 changements : la page et l’écran de connexion.](https://docs.poad.io/img/docs/ma-premiere-application/fr/10-publier.webp)
*Publier 2 changements : la page et l’écran de connexion.*

![Vue d’ensemble de l’application : en ligne, version 1, rien à publier.](https://docs.poad.io/img/docs/ma-premiere-application/fr/11-accueil-publiee.webp)
*Vue d’ensemble de l’application : en ligne, version 1, rien à publier.*

**Ouvrir le site** : ton application, à son adresse.

![L’application en ligne.](https://docs.poad.io/img/docs/ma-premiere-application/fr/12-en-ligne.webp)
*L’application en ligne.*

## Et ensuite

- Choisir les colonnes du tableau et leurs libellés : [Applications](https://docs.poad.io/0.93/fr/applications/), le panneau Propriétés.
- Une fiche pour créer et modifier les tâches : [Formulaires](https://docs.poad.io/0.93/fr/formulaires/).
- Ce que le bouton peut faire d’autre : [Événements des applications](https://docs.poad.io/0.93/fr/evenements-applications/).
- Que chacun voie ses tâches : [Droits sans SQL](https://docs.poad.io/0.93/fr/base-de-donnees/droits-sans-sql/).

> **Tout est dans git**
> La table est une migration, l’application un dossier du projet : [Applications en fichiers](https://docs.poad.io/0.93/fr/applications-en-fichiers/).
