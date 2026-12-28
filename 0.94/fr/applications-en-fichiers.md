# Applications en fichiers

> Chaque application est un dossier de poad/fronts, versionné par git : la console l’écrit, git checkout la change, poad deploy et poad pull la transportent.

Chaque application dessinée dans la console est aussi un dossier du projet, `poad/fronts/<dossier>/`. Ce dossier est la référence : il va dans git avec le reste de `poad/`, se relit dans une revue de code, suit les branches, et poad.io le reçoit par `poad deploy`. La console, l’API et le MCP modifient l’application comme avant ; l’engine local écrit le dossier à chaque enregistrement.

## Le dossier d’une application

```text
poad/fronts/boutique/
├── front.json
├── app.json
├── pages/accueil.json
├── pages/contact.json
├── pages/contact/btnEnvoyer_click.ts
└── published/
```

| Fichier | Ce qu’il contient |
| --- | --- |
| `front.json` | identifiant, accès, version publiée |
| `app.json` | le brouillon : réglages et liste des pages |
| `pages/<page>.json` | une page entière |
| `pages/<page>/<fonction>.ts` | le code d’une fonction d’événement |
| `published/` | la version publiée, si elle diffère du brouillon |

Le nom du dossier vient du nom de l’application à sa première écriture et ne change plus ensuite, même si l’application est renommée. Tu peux le renommer toi-même : l’application est reconnue par l’identifiant écrit dans `front.json`, pas par le nom du dossier.

- Les fichiers JSON ont leurs clés triées et sont indentés : le même contenu donne toujours le même fichier, et un diff ne montre que ce qui a vraiment changé.
- Le code des fonctions d’événement est un vrai fichier TypeScript, `pages/<page>/<fonction>.ts`, lisible et commentable dans une revue.
- Quand la version publiée est exactement le brouillon, `front.json` dit `"same_as_draft": true` et il n’y a pas de dossier `published/`.
- Aucune date de mise à jour, aucun port, aucun jeton ni empreinte du lien d’aperçu : rien de volatil ni de secret dans ces fichiers.

## En local : le dossier et la base restent d’accord

| Ce qui se passe | Ce que fait l’engine |
| --- | --- |
| Tu enregistres dans la console, par l’API ou le MCP | Le dossier est réécrit tout de suite. `git diff` montre le changement. |
| `git pull`, `git checkout` d’une branche, modification à la main | L’engine voit le dossier changer (en quelques secondes) et met l’application à jour. |
| Le dossier disparaît (branche sans cette application) | L’application est retirée du projet local ; elle revient avec le dossier. |
| Un dossier nouveau arrive | L’application est créée, avec sa version publiée. |
| Premier démarrage d’un projet qui avait déjà des applications | Elles sont écrites une fois dans `poad/fronts/`. Il ne reste qu’à les commiter. |

```bash
git add poad/fronts && git commit -m "Boutique : page contact"
```

## En local : le port de chaque application

En local, chaque application répond sur son propre port, rangé dans `poad/local.toml` (hors git). `poad start` garde aussi une réserve de ports libres, pour les applications que tu crées dans la console.

- Une application créée quand la réserve était vide reçoit son port au démarrage suivant : `poad start` agrandit la réserve d’un port par application qui attend, puis lui en donne un. Elle répond aussitôt.
- Jamais un port déjà tenu par une autre application, ni un port occupé sur ta machine.
- Tant qu’une application attend, `poad info` le dit à sa ligne (« no port yet ») : redémarre le projet, `poad stop` puis `poad start`.
- Chaque étape va au puits de logs : `front_port_assigned`, `front_spare_reserved`, `front_port_pending`, `front_port_claim_failed`. Il faut le CLI 2.81.92 ou plus récent.

```bash
poad logs cli event=front_port_assigned
```

## Quand le dossier et le brouillon ont changé tous les deux

Rare, mais possible : tu modifies l’application dans la console pendant qu’un `git pull` change son dossier. La règle :

- **Le dossier est plus récent** que le dernier enregistrement du brouillon : le dossier gagne. Le brouillon remplacé est gardé ; la Vue d’ensemble de l’application propose « Le rétablir ».
- **Sinon**, rien n’est écrasé, ni dans la base ni dans le dossier. La Vue d’ensemble de l’application affiche un bandeau : « Garder le dossier » ou « Garder le brouillon ». Le MCP voit `file.state: "conflict"`.

> Rien n’est jamais écrasé en silence : chaque choix de l’engine laisse une ligne dans les journaux, et un éditeur ouvert dans la console qui enregistre sur un brouillon déjà changé est refusé (il relit, puis réapplique).

## Sur poad.io : poad deploy, poad push, poad pull

Un projet hébergé garde ses applications dans sa base. Les fichiers y vont et en reviennent par le CLI, par l’accès direct à la base de l’environnement ; l’engine local doit tourner (`poad start`).

| Commande | Ce qu’elle fait des applications |
| --- | --- |
| `poad deploy` | Écrit chaque application de `poad/fronts/` dans l’environnement visé : brouillon, accès, version publiée. Le brouillon remplacé là-bas est gardé. Une application qui n’existe que sur poad.io n’est jamais retirée. |
| `poad push` | Passe par `poad deploy` : même chose. Une application changée seule suffit à redéployer. |
| `poad pull` | Passe par git (`git pull --ff-only`) : sur poad.io, chaque geste de la console est un commit, les applications changées là-bas arrivent avec lui. Rien de non commité n’est écrasé : `poad pull` le refuse d’abord. |

```bash
poad deploy --env recette     # les applications partent avec le code
poad pull --env recette       # et reviennent en fichiers
```

Une application publiée pour la première fois sur poad.io reçoit son adresse quand tu la publies depuis la console hébergée.

## Publier : ouverte ou privée

Publier, c’est ouvrir : la **première** publication d’une application la rend **Ouverte** (tout le monde peut ouvrir son adresse), sauf si tu coches **Garder privée** dans la fenêtre Publier, ou si sa visibilité est déjà réglée sur Privée (**Visibilité**, `settings.access`, ou `access` dans `front.json`) : la case est alors déjà cochée. **Privée** : seuls ceux qui ont le lien d’aperçu la voient. Une application déjà publiée garde sa visibilité à chaque nouvelle publication, sauf demande explicite (`access: "public"`) ; elle se change dans **Visibilité** (canevas des pages). Dans tous les cas, les données restent protégées par le RLS.

| Depuis | Comment |
| --- | --- |
| Console | bouton **Publier ·N** (N : changements de toute l’application), case **Garder privée** à la première publication |
| MCP | `front_save` avec `publish: true` et `access: "private"` ou `"public"` ; le résultat dit `access`, `access_changed`, `first_publish` |
| CLI | `poad app publish <id\|nom> [--private \| --public]` ; `poad app ls` liste les applications et leur visibilité |

```bash
poad app publish boutique --private   # première publication, gardée privée
poad logs app event=front_published  # access, access_changed, first_publish
```

## Dans les journaux

| Événement | Quand |
| --- | --- |
| `front_file_written` | l’engine a écrit le dossier (enregistrement, premier export, application supprimée) |
| `front_file_applied` | le dossier a mis l’application à jour (création, modification, retrait) |
| `front_file_conflict` | dossier et brouillon ont changé tous les deux : rien n’est écrasé |
| `front_file_invalid` | le dossier ne se lit pas (JSON cassé, fichier en trop) : rien n’est appliqué |
| `front_files_migrated` | premier démarrage : applications existantes écrites dans `poad/fronts/` |
| `fronts_deployed`, `fronts_pulled` | le CLI a envoyé ou rapatrié des applications |

```bash
poad logs meta front=<id>
poad logs meta event=front_file_conflict
```

Chaque ligne porte l’application (`front`) et le dossier, jamais son contenu.
