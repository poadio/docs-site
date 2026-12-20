# Applications

> Dessiner une application dans la console : le Designer, les réglages des composants, les stores, les événements, l’Aperçu et la publication.

Une application se dessine dans la console, sans serveur à toi : des pages, des composants liés à tes tables par des stores, du code ou des actions sur les événements. poad la sert à sa propre adresse ; elle se connecte avec les utilisateurs du projet et suit leurs droits RLS. Pour la première, suis [Ma première application](https://docs.poad.io/0.93/fr/ma-premiere-application/).

## Où la trouver

**Clients › Applications** liste les applications du projet ; **Nouvelle application** en crée une (un nom suffit, l’adresse ne change plus ensuite). Chaque application a son sous-menu :

| Écran | Ce qu’il montre |
| --- | --- |
| Accueil | Ce que voient tes visiteurs (en ligne, version, adresse) et ton brouillon (changements non publiés) ; visites sur 7 jours, utilisateurs connectés, erreurs d’affichage, temps d’affichage ; la liste des pages et leur état (Nouvelle, En ligne, Hors ligne). |
| Pages | Toutes les pages, en **Canevas** ou en **Tableau** ; **Nouvelle page**, **Aller à une page** (⌘K), les **Adresses** et l’accès (**Privée**). |
| Menu | Le menu de l’application, commun à ses pages. |
| Apparence | Thème, couleurs, écran de connexion. |

## Le Designer

Le designer dessine une page. À gauche, **Composants** (la palette, rangée par catégories : Mise en page, Formulaires, Éditeurs, Données, Carte, Planification, Navigation, Affichage, Intégration, Non visuels) et **Calques** (l’arbre de la page). Un clic sur un composant l’ajoute, un glisser le place. Au centre, la page ; à droite, le panneau **Propriétés** du composant choisi.

En haut : **Ordinateur**, **Tablette**, **Téléphone** pour la largeur ; **Voir comme** pour voir la page avec les droits d’un autre utilisateur ; **Historique** pour revenir à une version ; **Politiques** pour les règles de la page ; **Assistant** pour la faire construire par l’IA ; **Aperçu** et **Publier**.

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

Pour une table : **Ce que lit le store** (**Liste**, **Enregistrement**, **Détail**), les **Colonnes** lues, un **Filtre**, un **Tri**, **Charger à l’affichage**, **Temps réel**. Le store ne lit que les colonnes cochées et celles qu’un composant utilise.

## Événements, code et actions

Chaque événement se remplit en **Actions** (des étapes, sans code) ou en **Code** (TypeScript, exécuté dans le navigateur). Le code reçoit les stores, les composants (`ui`), l’utilisateur et la page :

```typescript
export async function button1_click({ stores, ui, user, page }: PoadEvent) {
  ui.toast('Enregistré');
}
```

L’ordre des événements, l’annulation d’une opération, les événements de la page et de l’application : [Événements des applications](https://docs.poad.io/0.93/fr/evenements-applications/). Les erreurs vues par les utilisateurs : [Erreurs](https://docs.poad.io/0.93/fr/erreurs/). Les paramètres de l’adresse : [Adresse et paramètres](https://docs.poad.io/0.93/fr/adresse-et-parametres/).

## Aperçu

**Aperçu** fait tourner la page pour de vrai, avec les données et les droits de la session (ou de l’utilisateur choisi dans **Voir comme**). La barre du bas propose **Design** (retour au designer) et **Inspecteur** (l’état des stores, leur graphe, la trace des événements). **Lecture** ouvre l’application en vrai, brouillon compris, dans un nouvel onglet.

## Publier

Tout ce que tu fais dans le designer reste un brouillon. **Publier** liste les changements (pages nouvelles ou modifiées), accepte une note de version, et en fait une version numérotée : les visiteurs la voient à leur prochain chargement. **Garder privée** publie sans ouvrir l’application à tous. Chaque version publiée reste dans l’**Historique**.

## État d’une application

Une application a un seul état, le même dans la liste, l’Accueil, Publications et le canevas :

| État | Ce que voient les visiteurs |
| --- | --- |
| **En ligne · version N** | Publiée et **Ouverte** : tout le monde peut ouvrir son adresse. |
| **Privée · version N** | Publiée mais **Privée** : seuls ceux qui ont le lien d’aperçu la voient. Ses pages publiées sont bien en ligne. |
| **Jamais publiée** | Rien : il n’y a qu’un brouillon. Pas encore de lien d’aperçu : il apparaît à la première publication. |

Le MCP le dit de la même façon : `front_list` rend `state` (`published`, `private` ou `never_published`), et `preview_url` seulement pour une application publiée et Privée.

## Supprimer une application

**Supprimer**, dans la liste des applications, demande de retaper son nom. La suppression est définitive : ses pages, son brouillon et ses versions publiées sont effacés, son dossier `poad/fronts/<nom>` est retiré et son adresse ne répond plus. Les tables, les utilisateurs et les fichiers du projet ne changent pas. C’est la même suppression depuis la console, l’API ou le MCP.

Sur poad.io, une suppression faite dans la console est un commit du dépôt du projet : « Application Prêts : supprimée ». La ligne `front_deleted` part au puits, avec le nom, le dossier et l’origine (`via`).

> **Dans git**
> Une application est un dossier du projet, versionné par git : [Applications en fichiers](https://docs.poad.io/0.93/fr/applications-en-fichiers/).

## Dans les journaux

Les erreurs d’affichage, les `console.log` du code des événements et les appels des stores arrivent dans **Projet › Journaux**, avec le nom de l’application, de la page et de la fonction : [Journaux](https://docs.poad.io/0.93/fr/journaux/).
