# Dépôt git

> Le code de ton projet dans son propre dépôt git : cloner, brancher, pousser ; un push sur une branche met à jour, tout ou rien, les environnements qui la suivent en automatique ; la production attend « Mettre à jour ».

*Le code du projet vit dans son propre dépôt git, sauvegardé avec lui.*

- Ton poste — git push
- CI — jeton de déploiement
- Dépôt du projet — /git

## Où il est

Chaque projet a son dépôt git à l’adresse `<adresse du projet>/git/<ref>.git`, par exemple `https://aij2t3mo17gq.poad.dev/git/aij2t3mo17gq.git` (engine 0.93.6 ; avant, `/git`, toujours accepté). C’est le vrai serveur de git : clone, branches, fetch et push marchent comme sur n’importe quelle forge. Le dépôt est rangé avec le projet et part dans ses sauvegardes.

Dans la console : **Livraison › Git** (commande de clone complète, branches, derniers commits, jetons de déploiement). Dans un terminal : `poad cloud info`.

## Cloner sans rien copier

```bash
npm i -g poad && poad login        # une fois par poste
git clone https://aij2t3mo17gq.poad.dev/git/aij2t3mo17gq.git demo
cd demo
poad start                          # aucune question
```

- Le CLI devient l’assistant d’identification de git pour `*.poad.dev` et `*.poad.io` : git ne demande ni nom ni mot de passe. C’est posé par `poad login`, par `poad git setup`, et tout seul à la première commande poad après une mise à jour si une session poad.io existe.
- `poad start` dans un clone choisit les ports de ta machine et les range dans `poad/local.toml`, hors git (deux développeurs, deux machines) ; il démarre sur la version d’engine du dépôt sans question et relie le dossier à son projet poad.io (comme `poad link`).
- Dans un projet déjà lié, `poad link` ajoute le remote `poad` : `git push poad main`.

## Brancher et pousser

```bash
git switch -c feature/map
# … modifications dans poad/ …
git commit -am "Map of the sites"
git push -u origin feature/map
```

Sans poad (une CI) : nom d’utilisateur libre (`poad`), mot de passe = un jeton de déploiement. Quand git est refusé, il affiche ces deux chemins.

## Un push déploie, tout ou rien

Depuis l’engine 0.93.9, un push sur une branche **reliée** à un environnement le déploie avant d’être accepté : `main` est la production ; une autre branche est reliée quand un environnement du même nom existe (`poad env create dev`). Les autres branches sont rangées et sauvegardées, rien ne démarre. Chaque environnement suit le réglage **Mise à jour** : en automatique, il se déploie ainsi ; à la demande (la production, par défaut), le commit est rangé et attend (voir « Mise à jour des environnements »).

```bash
poad deploy -m "Table emprunts"          # git add poad/, commit, git push poad, puis le détail
git push poad main                        # la même chose à la main, ou depuis une CI
git push -o dry-run poad HEAD:main        # essai à blanc : le plan, rien n’est rangé ni déployé
git push -o allow-destructive poad main   # production : accepter des migrations qui perdent des données
```

- Les migrations en attente passent dans **une seule transaction**, puis le code est activé. À la moindre erreur, tout est annulé : le push est refusé et l’environnement reste sur son commit précédent.
- Si le nouveau code ne démarre pas, l’environnement reprend le code de son commit précédent ; les migrations déjà appliquées restent.
- Ce qui ne peut pas tourner dans une transaction (`CREATE INDEX CONCURRENTLY`…) passe à part, après la transaction, et c’est signalé.
- Une migration déjà appliquée dont le fichier a changé n’est jamais rejouée : le déploiement est refusé (`migration_changed`).
- Une migration plus ancienne arrivée tard (par une fusion) est appliquée, avec un avertissement.
- Production : les [contrôles de mise en production](https://docs.poad.io/0.93/fr/depot-git/#controles-de-mise-en-production), et une sauvegarde de la base avant les migrations.
- En production, le dépôt vit dans l’engine qu’on redémarre : le push est accepté dès que les migrations sont faites et le code rangé (« ✓ migrations appliquées, code rangé »), puis le code s’active quelques secondes plus tard. S’il ne démarre pas, le code précédent est remis tout seul ; `poad deploy` et `poad status` donnent le résultat final.
- Projet avec la seule production : les contrôles de mise en production ne bloquent jamais le push ; les points à voir s’affichent en avertissement (`remote: poad: ⚠ …`).

Le résultat arrive dans la sortie de git (`remote: poad: …`) : déployé, refusé ou en échec, avec la raison. `poad deploy` fait le commit si tu le veux (`-m`), montre le plan et demande confirmation pour la production, puis pousse.

### Langue et points à voir

Les lignes `remote: poad: …` et les points des contrôles de mise en production suivent la langue du projet : `lang` au premier niveau de `poad/config.toml` (`"fr"` ou `"en"` ; anglais par défaut).

```toml
# poad/config.toml
lang = "fr"
```

Quand les **contrôles de mise en production** ont quelque chose à dire, chaque point est listé dans la sortie du push, avec son libellé : « Bloque » (le push est refusé) ou « À voir » (le push passe). Seul un administrateur de poad.io peut lever un blocage, pour le prochain déploiement de la production (valable 1 h) ; c’est tracé, et le push suivant passe.

### Statut et retour arrière

- `poad status` montre trois états côte à côte : ton poste (changements non commités, en avance ou en retard), la branche sur poad.io, et l’environnement (le commit qui y tourne, le dernier déploiement).
- Dans **Livraison › Git**, chaque commit porte son statut (déployé, échoué, refusé) et son environnement ; l’assistant le lit aussi.
- **Revenir au déploiement précédent** remet le code du commit déployé avant. Code seulement : la base reste telle quelle. Pour remettre aussi la base, utilise **Restaurer** (ci-dessous).
- Pousser à nouveau le même commit ne déploie rien (git n’a rien à envoyer). Pour redéployer le commit courant d’un environnement, migrations comprises et toujours tout ou rien : `poad deploy --again` (`--env dev` pour un environnement), ou **Redéployer** sur le commit dans **Livraison › Git**.

> `poad deploy` n’envoie plus d’archive : il passe par git. Avec un engine antérieur à 0.93.9, mets à jour l’engine du projet (console › Paramètres), puis le CLI (`npm i -g poad`) et `poad link`.

### Restaurer la sauvegarde d’avant un déploiement

Avant d’appliquer les migrations d’un déploiement de la production, poad sauvegarde sa base, et garde les trois dernières sauvegardes. Dans **Livraison › Git**, **Restaurer** sur un déploiement remet la base telle qu’elle était juste avant lui, puis le code du déploiement précédent.

- Avant tout, l’état actuel est sauvegardé : tu peux revenir en arrière.
- Tout ce qui a été écrit depuis est perdu (lignes, comptes, réglages en base), et les migrations de ce déploiement et des suivants sont défaites.
- Les fichiers du Stockage ne sont pas dans la sauvegarde.
- Pour la production, tape le nom du projet pour confirmer : l’assistant MCP ne peut pas le faire à ta place.

En local, `poad migrate` sauvegarde la base avant d’appliquer des migrations (`--no-backup` pour passer outre), et `poad restore --before-migrate` la remet.

```bash
poad restore --before-deploy latest --confirm biblio   # ou l’identifiant du déploiement ; biblio = le nom du projet
poad migrate                      # en local : sauvegarde la base, puis applique
poad migrate --no-backup          # sans sauvegarde
poad restore --before-migrate     # la base d’avant le dernier poad migrate
poad logs backup                  # les sauvegardes et les restaurations
```

### Après une restauration

Restaurer la base défait les migrations appliquées depuis la sauvegarde, mais leurs fichiers restent dans le code. poad ne les rejoue plus : `poad migrate` et le déploiement les refusent (`migration_restored_pending`) tant qu’elles y sont. Juste après la restauration, la console, `poad restore` et l’outil MCP `git_restore_undo` te proposent de les retirer dans un commit à part. « Défaire la fusion » annule le commit qui les a apportées : tout ce qu’il a apporté part, pas seulement les migrations. « Supprimer les fichiers » ne retire que les migrations. Pour les rejouer quand même : `poad migrate --replay-restored` en local, `poad deploy --replay-restored` sur poad.io. Chaque étape est dans `poad logs`.

- Les types de `poad/types`, régénérés sur la base restaurée, sont commités à part (« Types régénérés après restauration… ») ; `--no-types-commit` les laisse non commités.
- En local, `poad upgrade` sauvegarde la base avant chaque montée d’engine, dès qu’il y a quelque chose à perdre (comptes, variables, connexions, fichiers, tables, lignes…). `poad restore --before-upgrade` la remet. Trois sauvegardes de chaque sorte sont gardées.

```bash
poad restore --before-migrate                   # propose de retirer les migrations défaites
poad restore --before-migrate --undo remove     # Supprimer les fichiers, dans un commit à part
poad restore --before-migrate --undo revert     # Défaire la fusion : annule le commit qui les a apportées
poad restore --before-migrate --no-types-commit # sans commiter les types régénérés
poad migrate --replay-restored                  # les rejouer quand même, en local
poad deploy --replay-restored                   # les rejouer quand même, sur poad.io
poad restore --before-upgrade                   # la base d’avant la dernière montée d’engine
```

## Mise à jour des environnements

`main` est le tronc : les branches y sont fusionnées. Chaque environnement suit une branche (la production suit toujours `main` et ne change jamais de branche) et a un réglage **Mise à jour**, dans **Livraison › Environnements** :

- **Automatique** : il se met à jour dès que sa branche avance (push ou fusion), si les contrôles de mise en production passent. C’est le réglage par défaut des environnements de travail (Recette, Démo…).
- **À la demande** : un push ou une fusion range le code, mais l’environnement garde sa version. Sa carte affiche « N changements en attente » (par exemple « main a avancé de 2 fusions : carte-gares, fix-legende »). C’est le réglage par défaut de la production.
- **Mettre à jour** ouvre un dialogue : ce qui change, objet par objet, les contrôles de mise en production (un point « Bloque » empêche le geste) et l’approbation de l’environnement, puis **Mettre à jour** ou **Programmer** (date et heure). L’approbation et la planification décrites plus bas s’appliquent à ce geste.
- **Versions servies** : chaque version qu’a servie l’environnement, avec **Revenir à cette version**. Seul le code revient : aucune migration n’est défaite.
- Dans **Git › Fusionner**, sous la cible, une ligne par environnement : « Recette (automatique) se met à jour », « Production (à la demande) ne change pas : N changements l’attendront ».
- Les assistants (MCP) règlent le mode avec `env_update_mode`, lisent ce qui attend avec `env_updates` et mettent à jour avec `env_update` (`at` pour planifier, `sha` pour revenir à une version).

```bash
git push poad main          # production à la demande : le commit est rangé, « 2 changements en attente »
poad deploy --again         # mettre l’environnement à jour vers la tête de sa branche, sans push
poad deploy --again --at 2026-12-15T22:00:00+01:00   # planifier la mise à jour
```

## Fusionner : conflits de schéma

Quand deux branches changent la même colonne (défaut, type, obligatoire, suppression, renommage, ou ajout du même nom), la fusion (**Git › Fusionner**) s’arrête sur un conflit, présenté comme un conflit de page. Tu choisis :

| Choix | Ce qui se passe |
| --- | --- |
| Ta version | Ta migration passe après, ta valeur gagne. |
| Version de la cible | Ta migration est écartée, et poad dit ce qu’elle faisait d’autre. |
| Les deux | Ta migration entre, puis l’instruction de la cible est rejouée. |

```bash
poad merge --keep <id>=mine     # ta version ; theirs = la cible, both = les deux ; un --keep par conflit
poad merge feature/albums --local               # fusion dans le dépôt de ton dossier, sur ton poste
poad merge feature/albums --local --outside     # les fichiers changés hors de la console partent d’abord dans « Avant la fusion »
```

- Deux `--keep` contraires pour le même conflit sont refusés avant tout appel (`merge_choice_conflict`) : rien ne change, garde-en un.
- `poad merge --local` fusionne dans le dépôt de ton dossier, avec l’engine local, comme **Git › Fusionner** dans la console locale ; c’est le défaut quand le dossier n’est relié à aucun projet de poad.io. Tes fichiers ne sont pas touchés et rien n’est poussé. Avec `--outside`, les fichiers modifiés hors de la console partent d’abord dans un commit « Avant la fusion ».
- Une fusion vers une branche protégée exige le rôle [Intégrateur](https://docs.poad.io/0.93/fr/equipe/), y compris depuis l’API ou le MCP.
- Le MCP agit avec les droits de la personne qui a créé son jeton.
- Les seaux et `poad/types` sont commités avec le geste qui les change, et un `git checkout` n’est plus bloqué par un fichier réécrit par l’engine.

## Pause des environnements

Un environnement qui ne reçoit aucune requête se met en veille : son engine s’arrête, ses données sont gardées, et il ne coûte plus rien en calcul. Chaque carte de **Livraison › Environnements**, Production comprise, a un réglage **Pause** : le délai sans requête avant la mise en veille.

- Valeurs : **Toujours allumé**, **10 min**, **30 min**, **1 h**, **12 h**, **7 jours**. Par défaut : 7 jours pour la Production, 30 min pour les environnements de travail.
- **Réveil automatique** : la première requête réveille l’environnement, Production comprise. Un navigateur voit une page d’attente qui se recharge seule dès que tout répond (en général moins d’une minute). Un client de l’API reçoit `503` avec l’en-tête `Retry-After: 10` et le code `project_waking` : il réessaie après ce délai.
- Gestes de chaque carte : **Mettre en pause** et **Reprendre** (Production comprise : ton API et tes applications répondront après réveil), **Mettre à jour**, **Supprimer** (jamais la Production). Un environnement en pause montre **Reprendre** et, à côté, **Supprimer**, avec son nom à taper pour confirmer.
- Offre Départ : la mise en veille y est imposée, **Toujours allumé** n’est pas proposé (la bulle de l’option dit pourquoi). Un environnement de travail qui a épuisé les heures de ton organisation pour le mois reste en veille jusqu’au mois suivant : la première requête ne le réveille pas.
- Assistants (MCP) : `env_pause`, `env_resume` et `env_autopause` (le délai : `never`, `10m`, `30m`, `1h`, `12h`, `7d`). CLI : `poad env pause [<env>]` et `poad env resume [<env>]` (sans nom : la Production).
- Chaque mise en veille (inactivité, geste manuel ou plafond), chaque réveil (avec sa durée) et chaque changement du réglage ont leur ligne dans les journaux : `poad logs branching`.

```bash
poad env pause demo        # mettre Démo en pause : la première requête la réveille
poad env resume demo       # la réveiller tout de suite
poad env pause             # la Production (confirmation demandée)
```

## Approbation et planification

Un push sur une branche reliée met à jour les environnements qui la suivent en automatique ; une mise à jour à la demande passe par les mêmes règles. Avec le réglage **Approbation** d’un environnement (engine 0.93.21+), le push **garde le commit sans le déployer** : il passe **En attente**, et une personne habilitée le déploie ou le planifie, par exemple pour une fenêtre de mise en production. Tant que l’organisation et les rôles n’existent pas, c’est le propriétaire du projet qui approuve.

- Réglage : **Livraison › Git**, interrupteur **Approbation** de l’environnement, ou `poad env approval prod on` (`off` pour revenir au déploiement à chaque push ; sans argument, le réglage de chaque environnement).
- Sur le commit, dans **Livraison › Git** et dans le graphe : pastille **En attente** ou **Planifié** (la date dans la bulle), et trois actions : **Déployer** (maintenant, tout ou rien comme un push), **Programmer** (date et heure), **Annuler** (le commit reste dans le dépôt, l’environnement garde ce qu’il sert).
- La planification est tenue par poad.io : elle part à l’heure dite même si personne n’est connecté, et survit à un redémarrage. Un seul déploiement à la fois par environnement ; une nouvelle planification d’un environnement remplace la précédente.
- Un nouveau push mis en attente remplace l’attente non planifiée précédente du même environnement (elle est annulée, raison `superseded`).
- Toujours : sauvegarde avant les migrations de la production, statut sur le commit, retour au déploiement précédent.

```bash
poad env approval main on                         # la production attend une approbation
git push poad main                                # rangé, « En attente »
poad deploy --queue                               # ce qui attend
poad deploy --approve 3f2a9c1                     # déployer maintenant
poad deploy --approve 3f2a9c1 --at 2026-12-12T22:00:00+01:00   # planifier
poad deploy --cancel 3f2a9c1                      # annuler
```

Les assistants font de même avec `git_deploy_queue`, `git_deploy_approve` (`at` pour planifier, `upgrade` pour un engine plus récent), `git_deploy_cancel` et `git_approval` (lire ou changer le réglage).

## Contrôles de mise en production

Avant de mettre un projet en production, poad vérifie qu’il n’utilise plus rien de ce qu’il te prête pour développer (boîte de test des e-mails, Mailpit, clés OAuth de développement), et relit le code (RLS des tables servies, surface de l’API, migrations en attente). Ces contrôles n’ont pas d’écran à eux : ils s’affichent là où l’on décide de mettre en ligne. Chaque point est « Bloque » ou « À voir », avec son explication et un bouton « Régler » qui ouvre l’écran concerné.

### Où ils s’affichent

- **Git › Fusionner** vers la production : sous « Avant d’envoyer », la liste des points bloquants et à voir.
- **Déploiement en attente** (Git › Historique, carte « En attente ») : les points juste au-dessus de **Déployer** et **Programmer**. Un point « Bloque » grise ces boutons et dit pourquoi, avec le lien pour régler.
- **Environnements › Mettre à jour** la production : les mêmes points ; « Bloque » empêche **Mettre à jour** et **Programmer**.
- **Partout ailleurs** (MCP `git_deploy_approve` et `git_env_update`, `poad deploy --approve`, avec ou sans `--at`) : approuver, planifier ou mettre à jour la production est refusé tant qu’un point bloque, avec les mêmes points.
- Terminal : `poad deploy` et `poad push` vers la production les lisent sur le commit avant tout envoi ; un point « Bloque » refuse, rien n’est poussé (`--dry-run` les montre seulement ; `--json` : `release_checks`).
- Assistants : l’outil MCP `release_checks` (`enforced`, `enforcement`, `strict` sur chaque point).
- API : `GET /meta/v1/release-checks?lang=fr` (clé `service_role`) ; `POST` avec `{ files }` : évalués sur le contenu d’un commit.

Les points de la production se lisent depuis la console de la production : depuis celle d’un autre environnement, ses propres réglages ne diraient rien de la production. Le déploiement les rejoue de toute façon.

### Bloque ou À voir

- **Production seule** (cas des offres gratuites) : rien ne bloque jamais le déploiement. Les points restent visibles en « À voir », dans la console et dans le compte rendu du déploiement.
- **Au moins un autre environnement** (recette, aperçu…) : un point « Bloque » refuse le déploiement en production. Tu as un endroit où régler les choses avant.
- Pour couper le blocage d’un projet, même avec d’autres environnements : `[release_checks] block = false` dans `poad/config.toml` (versionné avec le projet). Les points restent « À voir ».

```toml
# poad/config.toml
[release_checks]
block = false
```

### Ce qui est vérifié

| Point | Compte quand… | Réglage |
| --- | --- | --- |
| Expéditeur des e-mails | le projet envoie vraiment des e-mails sans serveur SMTP à lui, ou avec un serveur de test (Mailpit…). | E-mails › Envoi. |
| Clés OAuth de développement | une connexion OAuth utilisée (source, flow, fonction, réglage, jetons) a les clés de développement fournies par poad. | Crée ton application chez le fournisseur et renseigne ses clés dans la connexion. |
| Autorisation OAuth | jamais bloquant : « À voir » quand l’autorisation d’une connexion utilisée est morte ou expire bientôt. | Autorise de nouveau la connexion. |
| RLS des tables servies | jamais bloquant : une table servie par l’API sans RLS. | Politiques RLS, ou retirer la table de l’API. |
| Migrations | jamais bloquant : des changements de structure pas encore en migration. | Migrations › À enregistrer. |
| Surface de l’API | jamais bloquant : ce que l’API sert a changé depuis sa photo. | Tests › surface de l’API. |

### « Le projet envoie des e-mails » : seulement sur preuve

poad ne le dit jamais à cause d’un de ses réglages par défaut. Il faut l’une de ces preuves :

- l’authentification a déjà produit un e-mail (confirmation, invitation, mot de passe oublié, changement d’adresse) ;
- tu as choisi d’exiger la confirmation de l’adresse (inscription ouverte), ou le code par e-mail avant un changement de mot de passe ;
- un flow a une étape « email », ou une fonction appelle `poad.mail.send`.

Avec un hook `send_email`, c’est toi qui envoies : rien n’est reproché à l’authentification.

### Au déploiement

Le déploiement en production sur poad.io relit cette liste juste avant d’écrire quoi que ce soit. S’il y a un autre environnement et un point « Bloque », il s’arrête avec le message de chaque point et le lien vers son réglage. Sinon il passe et liste les points « À voir ». Les environnements de branche ne sont pas concernés.

Un blocage ne se force pas depuis le projet : seul un administrateur de poad.io peut le lever, pour le prochain déploiement de la production (valable 1 h). C’est tracé dans les journaux, et le push suivant passe.

```bash
poad logs meta event=release_blocked   # refusé (autre environnement)
poad logs meta event=release_warned    # accepté, points à voir
poad logs meta event=release_previewed  # lus par poad deploy / poad push avant l’envoi
```

Les anciens liens vers l’écran « Avant la mise en production » mènent ici, et l’adresse de la console mène aux déploiements (Livraison › Git).

## Version d’engine et git

La ligne `engine = "x.y.z"` en tête de `poad/config.toml` voyage avec le code. C’est la seule ligne de ce fichier que poad.io lit au déploiement : le reste de `config.toml` n’est pas déployé tel quel.

- **poad.io → local, automatique.** Une mise à jour d’engine faite sur poad.io (console, Paramètres) écrit un commit `engine x.y.z` sur la branche de l’environnement, à ton nom. Après `git pull poad main`, `poad start` le suit : sauvegarde d’abord, et une question pour une nouvelle version mineure.
- **Local → poad.io, jamais en douce.** Un push dont l’engine est plus récent que celui de l’environnement est gardé mais **pas déployé** : **En attente : engine**. Le terminal le dit (`poad.io est en 0.93.18, ce commit demande 0.93.21 : pas déployé.`) avec les commandes. Actions : **Mettre à jour** (sauvegarde, mise à jour de l’engine, puis le déploiement ; rien n’est déployé si la mise à jour échoue), **Programmer**, **Annuler**.
- `poad deploy` le voit **avant** de pousser et demande : « Mettre à jour puis déployer · Planifier · Annuler » (`--upgrade-engine` ou `--at <date>` sans question).
- Un push qui **descend** la ligne `engine` sous celle de l’environnement est refusé, avec quoi faire : récupérer le commit `engine x.y.z` de poad.io (`git pull poad main`). Une ligne simplement en retard que le push ne change pas (projet d’avant ce commit) est déployée avec un avertissement (`engine_line_behind`) : `git pull poad`, ou `engine = "x.y.z"`, pour les aligner. Aucun de ces contrôles tant que l’engine de l’environnement est antérieur à 0.93.21.

```bash
git push -o poad.engine=upgrade poad main                          # mettre à jour l’engine, puis déployer
git push -o poad.engine=schedule=2026-12-12T22:00:00+01:00 poad main   # les deux, planifiés
poad deploy --approve 3f2a9c1 --upgrade             # depuis l’attente : mettre à jour puis déployer
```

> Une version d’engine n’est jamais proposée avant d’être publiée sur poad.io : un commit qui demande une version que poad.io ne propose pas encore reste en attente, avec ce message.

## Jetons de déploiement

- Créés dans **Livraison › Git** ou par `poad deploy-token create <nom>`, pour une CI ou un outil : montrés une seule fois, révocables à tout moment (`poad deploy-token ls`, `revoke`).
- **Peut pousser** désactivé : clone et fetch seulement.
- **Branches** : limiter le push à certaines branches (`dev`, `feature/*`).
- Mets le jeton dans un secret de la CI, jamais dans un fichier du dépôt.

## Relier GitHub, GitLab ou Bitbucket

Dans **Livraison › Git**, la carte **Code du projet** relie le projet hébergé à un dépôt GitHub, GitLab ou Bitbucket. La forge fait foi : tu pousses sur elle, chaque push y déploie, et le dépôt de poad.io devient un miroir en lecture seule. poad.io affiche l’état du déploiement sur le commit. **Détacher** ramène l’historique dans le dépôt de poad.io ; le dépôt de la forge reste tel quel. Relier et détacher : Admin du projet, depuis la console de la production.

- **Connecter GitHub** : installe l’application poad sur ton compte ou ton organisation, puis choisis un dépôt. **Ajouter un dépôt** ouvre GitHub pour en donner d’autres ; la liste se met à jour à ton retour.
- **Connecter GitLab** (gitlab.com, ouvert à tous) : tu autorises poad sur GitLab, puis tu choisis un dépôt où tu es Mainteneur. **Nouveau dépôt** en crée un, privé, dans un de tes espaces (ton compte ou un groupe).
- **Connecter Bitbucket** (bitbucket.org, ouvert à tous) : tu autorises poad sur Bitbucket, puis tu choisis un dépôt dont tu es administrateur (il le faut pour le webhook). **Nouveau dépôt** en crée un, privé, dans un de tes workspaces ; Bitbucket le range dans le projet par défaut du workspace. Bitbucket Data Center (auto-hébergé) n’est pas proposé.
- Tout l’historique du projet part vers le dépôt choisi, qui doit être vide ou avoir le même historique. poad.io pose lui-même le webhook sur le dépôt : un push, une branche créée ou supprimée sont suivis.

### GitLab auto-hébergé (Équipe)

Une organisation **Équipe** peut relier ses projets à son propre GitLab, en plus de gitlab.com. Ailleurs, c’est refusé. Le Propriétaire ou un Admin de l’organisation le déclare une fois, sur poad.io : page de l’organisation, bouton **GitLab**.

1. Sur ton GitLab : **Admin › Applications** (ou les applications du groupe), une application **Confidentielle**, adresse de redirection `https://api.poad.io/forge/v1/gitlab/callback`, portée `api` seulement.
2. Sur poad.io : l’adresse de l’instance (`https://gitlab.example.com`), l’Application ID et le secret. Le secret est gardé chiffré et n’est jamais réaffiché ; laisse le champ vide pour garder l’actuel.
3. **Tester** : poad.io vérifie que l’adresse répond comme un GitLab et que l’identifiant et le secret sont acceptés.
4. Webhooks : rien à créer, poad.io les pose sur chaque dépôt relié, vers `https://api.poad.io/forge/v1/gitlab/webhook`. Ton GitLab doit pouvoir joindre cette adresse (autorise-la si les requêtes sortantes sont filtrées).

Dans la console, **Connecter GitLab** propose alors gitlab.com ou ton instance.

### Reconnecter

Si l’accès à GitLab ou à Bitbucket est retiré (autorisation révoquée, personne partie, application supprimée), la liaison passe en **Erreur** avec la raison. **Reconnecter** te fait autoriser poad de nouveau et la liaison reprend ; sinon, **Détacher**. Le jeton de la liaison est renouvelé tout seul, tant que l’accès tient.

### Limites

- poad.io doit joindre ton GitLab en HTTPS, à une adresse publique. Une adresse privée, la boucle locale ou un service interne est refusée (« adresse refusée »), à la déclaration comme à chaque appel.
- Une instance par organisation. Changer son adresse ou la retirer demande d’abord de détacher les projets qui y sont reliés.
- Déplacer un projet relié à l’instance vers une autre organisation : détache-le d’abord. Une liaison à gitlab.com suit le projet.
- Une organisation qui quitte l’offre Équipe garde ses liaisons existantes, synchronisées ; en relier une nouvelle, ou reconnecter, est refusé.
- Bitbucket : détacher retire le webhook ; Bitbucket ne permet pas à poad de révoquer son accès, retire-le toi-même si tu veux (réglages Bitbucket › App authorizations).

## Postes liés et « poussé par »

Chaque `poad link` (et `poad cloud create` qui lie le dossier) enregistre le poste sur poad.io : le compte de `poad login`, le nom de la machine, son système, la version du CLI et la date. Un poste n’apparaît qu’une fois : le relier de nouveau le met à jour, `poad unlink` le marque délié. Ni chemin de dossier, ni autre donnée personnelle.

- **Réglages › Postes liés** (console du projet hébergé) : qui, quel poste, depuis quand, son dernier push. Un poste lié avant ce suivi apparaît **inconnu** à son premier push, puis s’enregistre.
- **Révoquer** coupe ce poste pour ce projet : ni `git push`, ni `poad push`, et ses sessions git en cours sont fermées. Le compte garde ses autres postes et ses autres projets. **Réautoriser** le rend.
- Chaque push garde le compte authentifié qui a poussé, distinct des auteurs déclarés des commits : **Modifications** et **Livraison › Git** affichent « Poussé par Anne (portable-anne) · 3 commits de Anne, Paul ». Pour un dépôt relié à une forge, c’est le compte de la forge annoncé par son webhook, marqué comme tel (« octocat sur GitHub »).
- Les assistants lisent les postes avec `project_list_devices` ; révoquer reste dans la console, comme créer un jeton MCP.

## Ce qu’un push refuse

- Un fichier de plus de 50 Mo : le push est refusé en entier, avec le chemin du fichier. Les gros fichiers vont au [Stockage](https://docs.poad.io/0.93/fr/stockage/).
- Supprimer la branche `main` (la production).
- Une branche que le jeton ne permet pas.
- Autre chose que des branches et des étiquettes.
- Un déploiement refusé ou en échec sur une branche reliée : le push entier est refusé, l’environnement ne bouge pas.
- Plusieurs branches reliées dans un même push (une à la fois), ou supprimer une branche reliée.

## Le premier commit

Le dépôt d’un projet a toujours un premier commit sur `main`, écrit par poad.io (marqué `Poad-Via: poad.io`, à ton nom) ou par ton premier push. Il décrit ce qui tourne déjà : rien n’est déployé.

- **Projet créé sur poad.io** (console, ou `poad cloud create` hors d’un dossier poad) : le commit **Projet créé** arrive tout de suite, avec le dossier `poad/` de départ. `git clone` puis `poad start` donnent un dossier propre.
- **`poad cloud create` depuis ton dossier poad** : poad.io n’écrit rien ; le dépôt attend ton premier `poad deploy` (ou `git push poad main`), et ton histoire git devient celle du projet.
- **Projet créé dans la console, puis relié à un dossier qui a déjà son histoire** : `poad link` l’accepte tant que le dépôt n’a que **Projet créé** ; ton premier `poad deploy` remplace ce seul commit par ton histoire. Dès qu’un autre commit existe, il faut repartir d’une copie (`poad cloud clone`).
- **Projet plus ancien, dépôt vide** : à sa prochaine mise à jour d’engine, poad.io écrit **État déployé au …** avec le contenu en service, puis le commit `engine x.y.z`. Tu peux aussi le faire tout de suite : **Créer le premier commit avec le contenu déployé** dans **Livraison › Git**, ou pousser ton dossier `poad/`.

Jamais dans ce commit : `secrets.toml`, `local.toml`, `.env`, `data/`, `backups/`, les fichiers trop gros. Un `poad/.gitignore` y est posé s’il manque.

## Ce que tu enregistres dans la console devient un commit

Sur un projet hébergé, chaque geste enregistré dans la console, par l’assistant ou par un agent MCP (une page, un flow, une fonction, une migration, une source, une connexion, un réglage…) devient un commit sur la branche de l’environnement. L’auteur est la personne, ou `agent MCP <nom du jeton>` ; le message est écrit pour toi (« Page Emprunts : pageSize 20 → 50 », « Flow relance : étape ajoutée », « Migration 20261211_index_titres ») et le commit porte `Poad-Via: console`, `mcp` ou `assistant`. La console affiche « Enregistré · `a1b2c3d` » ; un agent MCP reçoit `git_commit` dans le résultat de l’outil.

Pour ne pas alourdir l’historique, les gestes rapprochés d’une même personne sur un même objet forment un seul commit : il s’allonge tant que tu continues (30 s de calme au plus entre deux gestes, 2 min au total), jamais un commit par frappe, et aucun commit si rien n’a changé. Dès que quelqu’un récupère le dépôt (`git fetch`), le commit suivant est un nouveau commit.

Ces commits décrivent ce qui tourne déjà : ils ne redéploient rien. L’environnement est marqué « déployé (console) » sur ce commit dans **Livraison › Git**. Si un développeur a poussé entre-temps une modification du même fichier qui n’est pas encore déployée (en attente d’approbation, par exemple), ton geste n’écrase rien : il est gardé à part sur une branche `console/<toi>-<date>` et la console te le dit. Un geste sur un autre fichier part normalement, au-dessus du push.

Un push en attente (approbation, planification) part avec les gestes enregistrés pendant qu’il attendait : à l’approbation, poad déploie ton commit plus ces gestes, jamais ton commit seul qui les retirerait. Si un push plus récent est déjà là sans être approuvé, seuls ton commit et les gestes partent. Si un geste touche un fichier que ton commit change autrement (un push plus récent déployé avant lui, par exemple), rien n’est déployé : le déploiement reste « en attente : conflit » et on te dit quels fichiers ; pousse un commit qui réunit les deux (`git pull`, puis `git push`) ou annule.

En local (`poad start`), rien n’est commité pour toi : le dossier `poad/` est le tien, dans ton propre dépôt git ; la console y écrit les fichiers et tu commites quand tu veux. Les environnements de branche hébergés (hors production) ne commitent pas encore leurs gestes : ils viendront avec le relais par poad.io.

## Migrations : une seule règle

Une seule règle, sur ton poste comme sur poad.io.

- Toutes les migrations en attente passent dans **une seule transaction** : tout ou rien.
- Les instructions qui ne peuvent pas tourner en transaction (`CREATE INDEX CONCURRENTLY`…) passent ensuite, à part, et sont nommées.
- Une migration ne gère jamais sa transaction : `BEGIN`, `COMMIT`, `ROLLBACK`, `END`, `START TRANSACTION` ou `SAVEPOINT` au niveau des instructions sont refusés avant que quoi que ce soit soit appliqué (`migration_transaction_control`, avec le fichier et la ligne). Dans un corps `$$` ou une chaîne, c’est permis.
- Un fichier modifié après avoir été appliqué est refusé (`migration_changed`) : écris une nouvelle migration, ou corrige le journal volontairement avec `poad migration accept <version>` (`--local` sur ton poste).
- Une migration plus ancienne que la dernière appliquée passe, avec un avertissement (`migrations_late`).
- Après un échec, poad relit le journal et dit exactement ce qui est appliqué.
- Une migration renumérotée à la fusion garde son origine en première ligne (`-- poad:renumbered-from <version>`) : déjà appliquée sous son ancien numéro, elle n’est pas rejouée, et le journal prend le nouveau.

```sql
-- poad:renumbered-from 20261218_ajout_isbn
alter table livres add column isbn text;
```

### Journal des migrations

Chaque environnement tient le journal des migrations appliquées, avec l’empreinte de chaque fichier. **Base de données › Migrations** et l’assistant (MCP) disent si une migration appliquée a été modifiée depuis, ou si une migration plus ancienne est arrivée en retard (par une fusion). Au déploiement, une migration appliquée puis modifiée est refusée ; une migration en retard est appliquée avec un avertissement.

## Journaux

```bash
poad logs git                         # tout le dépôt
poad logs git event=git_push          # les push acceptés
poad logs git event=git_push machine=portable-anne  # les push d’un poste (pushed_by, machine, authors)
poad logs git event=machine_sessions_revoked     # sessions fermées par une révocation
poad logs git event=git_push_refused  # les refus, avec la raison
poad logs git event=deploy_succeeded  # les déploiements (deploy_failed, deploy_refused, rollback_succeeded…)
poad logs git event=deploy_queued     # en attente (approbation, engine), avec la raison
poad logs git event=git_deploy_conflict   # push en attente gardé : conflit avec des gestes de la console
poad logs git event=deploy_approved   # approuvés (deploy_scheduled, deploy_cancelled)
poad logs git event=engine_upgrade_requested  # mises à jour d’engine demandées avant un déploiement
poad logs git event=engine_commit_written     # commits « engine x.y.z » écrits par poad.io
poad logs git event=git_console_commit  # les commits des gestes (auteur, objets, via)
poad logs git event=git_console_conflict  # les gestes gardés à part après un push
poad logs deploy                      # le détail d’un déploiement (migrations, code)
poad logs git branch=dev              # une branche
```

Chaque ligne porte la branche, le commit, l’environnement, qui a poussé et l’identifiant du déploiement ; jamais le jeton.

Les assistants lisent le dépôt avec `git_repository` et `git_history` (statut de chaque commit), suivent les déploiements avec `git_deploys` et reviennent au déploiement précédent avec `git_rollback` ; ils approuvent, planifient ou annulent un déploiement en attente avec `git_deploy_approve` et `git_deploy_cancel` (voir [Assistants](https://docs.poad.io/0.93/fr/assistants/)).
