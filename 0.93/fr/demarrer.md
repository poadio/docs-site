# Démarrer

> poad est le backend de ton application : une base Postgres, des comptes utilisateurs, des fichiers, des fonctions et des automatisations, dans un seul conteneur que tu lances sur ta machine, ou hébergé sur poad.io.

*Ton application ne connaît qu’une adresse et une clé. Tout le reste est derrière.*

- Ton application — navigateur, mobile, serveur
- client-js — createClient(url, clé)
- Passerelle — une seule adresse
- Services — auth, données, fichiers, fonctions, flows
- Postgres — tes tables, tes règles

## Installer d’abord

Une fois par poste. Il faut **Docker**, démarré (Docker Desktop sur Mac et Windows, Docker Engine suffit sur Linux), **Node.js** 20 ou plus récent et **git**. Puis le CLI, depuis npm :

```bash
npm i -g poad
poad doctor        # cette machine est-elle prête ?
```

`poad doctor` vérifie tout, une ligne par point (Docker installé et démarré, place disque, mémoire, git, réseau) et dit quoi faire pour chaque problème. Mac et Linux d’abord ; Windows en bêta, avec Docker Desktop et WSL2.

## Un projet en trois commandes

Un projet poad est un dossier. Il contient un sous-dossier `poad/` avec tout ce qui décrit ton backend : la structure de la base, les fonctions, les flows. Ce dossier se range dans git avec ton application.

**1. Créer le projet**  
Dans le dossier de ton application. La commande ne pose aucune question : elle crée `poad/`, y range la configuration, prépare git, et répond en une ligne. Quand elle crée le dépôt git, elle y fait aussi le premier commit, « Projet poad créé », avec les seuls fichiers qu’elle a écrits (jamais `secrets.toml`, `local.toml` ni `data/`). Il faut pour cela que ton identité git soit réglée (`git config --global user.name` et `user.email`) ; sinon rien n’est commité et une ligne dit quoi faire. Dans un dépôt qui existe déjà, rien n’est commité : le premier commit reste le tien. `--no-commit` crée le dépôt sans commit.

```bash
poad init
# ✔ poad/ created (git ready, first commit 1a2b3c4) · next: poad start
```

> **Réglages par défaut**
> E-mails capturés par Mailpit, migrations appliquées au démarrage, Keycloak éteint : il démarre de lui-même dès que tu actives le fournisseur Keycloak local (voir [Authentification](https://docs.poad.io/0.93/fr/authentification/)). `poad setup` change tout cela ensuite ; `poad init --interactive` pose les questions tout de suite, `poad init --with keycloak` (ou `kc=on mail=smtp smtp.host=…`) règle sans question, pour un script.

**2. Le démarrer**  
Le conteneur de l’engine démarre, les migrations sont appliquées, puis l’état du projet s’affiche : son adresse, ses clés, ses services. Au premier démarrage, l’engine écrit les déclarations de départ du projet (`auth/`, `storage/`, `types/`) : elles rejoignent le premier commit, et `git status` reste propre.

```bash
poad start
```

**3. Ouvrir la console**  
La console d’administration du projet s’ouvre dans le navigateur, sans mot de passe, sur cette machine seulement.

```bash
poad console
```

Première fois ? [Ma première application](https://docs.poad.io/0.93/fr/ma-premiere-application/) te mène en dix minutes d’une table vide à une application en ligne.

> **Retrouver l’adresse et les clés**
> L’**Accueil** de la console les montre, chacune avec un bouton **Copier**. En terminal : `poad info`.

### Le menu de la console

À gauche, **Accueil** puis neuf groupes : **Applications**, **Base de données**, **Utilisateurs**, **API**, **Stockage**, **Data**, **Automatisation**, **Livraison**, **Réglages**. Chaque groupe se replie, et l’écran ouvert ouvre le sien. Les écrans rares sont derrière **Plus (n)**, en fin de groupe.

- **Filtrer** trouve un écran sans les accents, et par ses anciens noms (« Connexions » trouve Services externes). **Entrée** ouvre le premier résultat, **Échap** vide le filtre.
- **API** rassemble tout ce qui touche aux API : l’API publiée à des tiers (**Routes**, **Consommateurs**, **Usage**, **Accès**), **GraphQL** (venu de Base de données), les **API externes** que le projet appelle (venues d’Automatisation) et le serveur **MCP** (venu de Réglages). **Stockage** rassemble **Fichiers** (les buckets, venus de Data) et **Emplacement** (où le contenu des fichiers est rangé : disque de l’engine, S3…, venu de Réglages).
- Onglets **Tout**, **Favoris**, **Récents**. L’étoile d’une entrée l’épingle : un écran (Tables, Éditeur SQL) dans tous tes projets, un objet (une table, une application) dans ce projet seulement. **Récents** garde les 10 derniers écrans de ce projet.
- Nouveaux noms : **Services externes** (avant Connexions), **Écran de connexion** d’une application (avant Connexion), **Vue d’ensemble** d’une application (avant Accueil), **Utilisateurs › Comptes** (avant Authentification › Utilisateurs), **Utilisateurs › Sécurité** (avant Authentification › Réglages), **API › Accès** (avant Réglages de l’API), **API › Routes** (avant API publiée), **Stockage › Emplacement** (avant Réglages du stockage). Les adresses des écrans ne changent pas.

## Ou sur poad.io, sans rien installer

poad.io héberge le même projet : rien à installer, la console s’ouvre dans le navigateur. Les comptes ouvrent sur liste d’attente : après la confirmation de ton adresse, un administrateur active le compte.

1. **Créer le projet**  
Sur poad.io, **Mon espace › « Vos projets » › Nouveau projet** : un nom, une région, puis **Créer le projet**. Il est prêt en moins d’une minute, à son adresse `<identifiant>.poad.dev`.
2. **Ouvrir la console**  
**Ouvrir la console** sur le projet : la console s’ouvre avec ton compte, sans clé à saisir.
3. **Retrouver l’adresse et les clés**  
L’**Accueil** de la console donne l’adresse de l’API, la clé `anon`, la version de l’engine et l’état de chaque service.

Le projet a son dépôt git. Pour le reprendre sur ton poste, clone-le puis démarre-le ; un dossier poad déjà à toi se relie par `poad link`. Détail : [Dépôt git](https://docs.poad.io/0.93/fr/depot-git/).

```bash
npm i -g poad && poad login        # une fois par poste
git clone https://<identifiant>.poad.dev/git/<identifiant>.git mon-projet
cd mon-projet
poad start
```

> **Projets allumés**
> Ton offre fixe un nombre de projets allumés. Un projet en pause ne compte pas et garde ses données ; un projet sans requête pendant 7 jours est mis en pause tout seul.

## Ce que contient le dossier poad/

| Dossier ou fichier | Ce qu’il contient |
| --- | --- |
| `config.toml` | Les réglages du projet : version de l’engine, ports. |
| `secrets.toml` | Les clés du projet. Ce fichier ne va pas dans git. |
| `migrations/` | La structure de la base, un fichier SQL par changement. |
| `queries/` | Des requêtes SQL nommées, appelées par `poad.query()`. |
| `functions/` | Les fonctions du projet, une par dossier. |
| `flows/` | Les flows, un fichier JSON par flow. |
| `fronts/` | Les applications dessinées dans la console, un dossier par application ([Applications en fichiers](https://docs.poad.io/0.93/fr/applications-en-fichiers/)). |
| `variables/`, `connections/` et `credentials/` | Les variables, les connexions (et leurs types propres au projet) et la liste des identifiants, sans aucun secret. |
| `types/` | Les types TypeScript générés à partir de la base. |
| `reference/` | Le contenu des tables de référence, un fichier par table. |
| `auth/` | Les réglages de l’authentification, ses fournisseurs et ses modèles d’e-mail, sans aucun secret. |
| `storage/` | La liste des buckets. |
| `keycloak.json` | Les comptes de test du Keycloak local. |

La console et le CLI écrivent dans ces dossiers. Tu peux aussi modifier les fichiers à la main : l’engine les relit.

## Reprendre un projet depuis git

Sur un poste où rien n’est installé, il faut Docker et le CLI. Ensuite une seule commande suffit, dans le dossier de l’application.

```bash
git clone <adresse du dépôt> && cd <dossier>
bun start
```

`bun start` installe les dépendances si elles manquent, puis lance le projet poad s’il ne tourne pas. Au premier démarrage, `poad start` crée les clés de ce poste et une base neuve, applique les migrations, remplit les tables de référence, puis joue `poad/seed.sql`. Les réglages de l’authentification et les buckets reviennent avec le dépôt.

| Ce qui ne revient pas | Pourquoi, et quoi faire |
| --- | --- |
| Les données et les comptes | Ils vivent dans `poad/data/`, propre à chaque poste. Le seed et les tables de référence remplissent la base neuve. |
| Les secrets | Clés du projet, secrets des connexions et des fournisseurs de connexion, valeurs des variables secrètes : à ressaisir. La console signale ceux qui manquent. |
| Les ports | Un port de `poad/config.toml` déjà pris sur ce poste est remplacé par un port libre, et le fichier est mis à jour. |

## Brancher ton application

Une seule bibliothèque, `@poadio/client-js`, donne accès à tous les services. Elle prend l’adresse du projet et sa clé `anon`, qui est publique : copie-les depuis l’**Accueil** de la console (bouton **Copier**). Un projet hébergé sur poad.io répond à `https://<identifiant>.poad.dev`.

```typescript
import { createClient } from '@poadio/client-js';

// Adresse et clé anon : Accueil de la console, bouton Copier
const poad = createClient('https://<identifiant>.poad.dev', ANON_KEY);   // en local : http://localhost:8000

await poad.auth.signInWithPassword({ email, password });
const { data: notes, error } = await poad.from('notes').find({ limit: 20 });
```

Chaque appel rend `{ data, error }`. Une erreur du service ou du réseau ne lève jamais d’exception : tu testes `error`.

> **Partir d’une application toute faite**
> `poad client init` crée une application Angular déjà branchée sur le projet, avec la connexion.

## Deux clés, deux usages

| Clé | Où elle va | Ce qu’elle permet |
| --- | --- | --- |
| `anon` | Dans l’application, visible de tous | Ce que tes politiques de sécurité autorisent, rien de plus. |
| `service_role` | Côté serveur uniquement | Tout. Elle contourne les politiques de sécurité. |

> **La clé service_role ne quitte jamais le serveur**
> Ne la mets ni dans une application, ni dans un dépôt git, ni dans une variable du projet. Une fonction du projet qui en a besoin la demande dans son `function.json`.

## Mettre l’engine à jour

`poad upgrade` passe le projet sur la dernière version de l’engine, après avoir sauvegardé le dossier `poad/`. Les changements de base apportés par la nouvelle version sont appliqués au démarrage.

```bash
poad upgrade              # dernière version
poad upgrade --list       # versions disponibles
poad upgrade --rollback   # revenir à la version précédente
```

## Dans la console

- Accueil
- Base de données › Tables
