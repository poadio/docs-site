# poad push et poad pull

> Le code par git, les données jamais : références toujours, jeu de données à la demande.

Un projet poad **est** un dépôt git. `poad push` et `poad pull` font passer le **code** par git, et seulement par git ; les **données** ne vont jamais dans git : les tables de référence suivent toujours, le jeu de données seulement quand tu le demandes.

## Ce qui passe

| Partie | Par quoi | Quand |
| --- | --- | --- |
| Code (`poad/`) | git : `poad deploy` (push), `git pull --ff-only` (pull) | toujours |
| Tables de référence | le magasin de références | toujours |
| Jeu de données | une transaction par l’accès direct à la base | `--dataset default` |
| Secrets | du coffre au coffre (connexions et variables secrètes), jamais git | `--with-secrets` |

## poad push

```bash
poad push -m "Table emprunts"      # commit de poad/, git push, attente du déploiement, références
poad push --dataset default         # aussi le jeu de données par défaut
poad push --dry-run                 # le plan : commits, migrations, tables ; rien ne change
poad push --env recette --json      # un autre environnement, sortie stable pour un script
```

- Le code part par `poad deploy` : git push du commit courant vers le remote `poad` (posé par `poad link`, identifiants de `poad login`), sur la branche de l’environnement. L’environnement se déploie tout ou rien et `poad push` attend son résultat.
- Refusé avant tout envoi : un dossier qui n’est pas un dépôt git (`git init`), sans remote `poad` (`poad link`), ou avec des modifications non commitées dans `poad/` : commite d’abord, ou `poad push -m "message"` les commite pour toi.
- Projet relié à GitHub, GitLab ou Bitbucket : la forge fait foi, le dépôt de poad.io n’en est que le miroir et refuse un push en disant où pousser. Faites pointer le remote `poad` vers la forge : `poad push` y pousse puis attend que poad.io déploie ce commit.
- Production : confirmation forte (taper l’identifiant du projet ; hors terminal `--yes --confirm <id>`), sauvegarde de sa base avant d’écrire le jeu de données.

## poad pull

```bash
poad pull                   # git fetch + fast-forward de la branche de l’environnement, références
poad pull --dataset default  # aussi les données (sauvegarde locale d’abord)
```

Ce que la console de poad.io, l’assistant ou un agent MCP ont changé arrive en commits (chaque geste en est un). Des modifications non commitées : commit ou `git stash` d’abord. Une branche qui a bougé des deux côtés n’avance pas : `git pull --rebase poad <branche>` ou une fusion, puis `poad push`. Les migrations reçues sont appliquées à l’engine local quand il tourne.

## Le jeu de données

Sans jeu nommé, le **jeu de données par défaut** est fait des tables du projet qui ne sont pas des références. L’aperçu donne, table par table, les lignes ajoutées, remplacées, supprimées et identiques (par empreintes, jamais une valeur) ; la copie se fait en une transaction, rien ne change en cas d’erreur. `--tables a,b` en garde quelques-unes. Les jeux nommés (`poad dataset`) arrivent ensuite.

> Retiré : `poad push` / `poad pull` ne copient plus ni les comptes ni les fichiers du stockage, et plus de copie complète de la base. `--only base|auth|s3` dit quoi faire à la place : `--dataset default`, `poad auth import`, `poad storage sync --env <nom>`.

## Journaux

```bash
poad logs cli event=project_push
poad logs cli event=project_pull
poad logs git event=git_push
```

Une ligne par partie et par table (lignes, octets, durée, issue), ici et dans les journaux de l’environnement ; jamais une valeur, jamais un secret. Voir aussi [Dépôt git](https://docs.poad.io/0.93/fr/depot-git/). Les variables secrètes suivent `--with-secrets` depuis le CLI 2.81.93, vers un engine qui les connaît (0.93.160 ou plus) ; l’empreinte compare des condensés, jamais une valeur.
