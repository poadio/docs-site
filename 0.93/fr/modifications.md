# Modifications

> Tout ce qui a changé dans le projet, en phrases ; revenir à un moment ou à une version d’un objet ; ce que ta branche change, avant de fusionner.

Chaque geste dans la console (une page, une table, un flow, une fonction…) est déjà enregistré dans git. L’écran **Livraison › Modifications** relit cet historique en phrases, sans vocabulaire git, en local comme sur poad.io.

## Tout le projet

- Les changements sont regroupés par jour, puis par séance : une même personne, des gestes à moins de 20 minutes d’écart.
- Filtres : type d’objet (pages, tables, flows, fonctions, sources), personne, période, branche.
- Un changement fait hors de la console (un commit à la main, un `git push`) apparaît aussi, avec son message.
- À droite, le détail : ce qui a été ajouté (+), modifié (~) ou retiré (−) dans l’objet, le SQL ou le code en couleurs.
- Les messages disent ce qui a changé, un verbe par objet : la page changée seule, « Table prets : temps réel activé », les liens d’un flow en phrases.
- Une table créée avec ses champs se dit pareil dans le message du commit et dans le fil : « Table prets : créée (5 champs) ». Activer le temps réel d’une table donne « Table materiels : temps réel activé », puis les pages changées dans le même geste. Les types régénérés ne sont cités que s’ils changent seuls.
- Un message de contrainte posé par `poad.set_message` se dit « Contrainte fin_apres_debut : message modifié » (« Politique … : message modifié » pour une règle RLS). Une règle de champ se dit en phrase : « Champ qte : obligatoire, au moins 1 ».
- **Ouvrir** mène à l’objet ; **Versions** ouvre sa fiche (voir plus bas).

## Revenir à un moment

Une sorte de Time Machine : **Revenir à…**, au-dessus du fil, remet le projet comme il était **juste après** un changement choisi.

- Survole ou clique un changement : il est marqué **Revenir ici**, et tout ce qui est au-dessus est barré, **sera défait**.
- La barre du bas résume : le moment, le nombre de changements défaits, d’objets touchés, et rappelle que la base garde ses données et ses migrations. **Voir l’aperçu** montre ce qui change, objet par objet, en phrases (− retiré, + ajouté, ~ modifié), sans JSON.
- Le retour crée un nouveau changement « Retour à … » : rien n’est effacé de l’historique, on peut revenir de nouveau, ou revenir sur le retour.
- Avec un filtre de type (Pages, Flows…), seul ce groupe revient ; le reste du projet ne bouge pas. Le filtre de personne ne fait que masquer des lignes : les changements des autres personnes au-dessus du moment sont défaits aussi.
- En local, chaque service relit les fichiers remis avant la fin du retour : rien à redémarrer. Sur poad.io, le retour part comme un push sur la branche, avec l’approbation si l’environnement la demande.
- **Quitter** ou Échap sort du mode.

## La fiche d’un objet

- **Versions**, dans le détail d’un changement, ouvre la fiche de l’objet : toutes ses versions, du plus récent au plus ancien, avec **Supprimé** quand il a été supprimé.
- Publier une application ne fait plus apparaître de faux **Supprimé** ou **Créé** dans l’historique de ses pages : la version en ligne appartient à l’application, pas à ses pages.
- Clique une version : la différence avec aujourd’hui s’affiche, puis **Revenir à cette version** remet cet objet seul ; le reste du projet reste tel quel.
- Un objet supprimé se retrouve aussi par **Objets supprimés**, au-dessus du fil : chaque ligne ouvre sa fiche, pour le faire revenir tel qu’il était.
- Une page supprimée y figure dès sa suppression du brouillon, même si la version publiée la contient encore : ouvre ses versions pour la faire revenir.
- Revenir à une version d’une page, ou faire revenir une page supprimée, la remet dans le brouillon seulement. La version en ligne ne change pas : elle suit à la prochaine publication.
- Les stores et les réglages communs d’une application reviennent par les versions de l’application.
- **Ouvrir** mène à l’objet (sauf s’il est supprimé). Une table ne revient pas ainsi : sa structure vit dans les migrations ; sa fiche liste ses migrations et propose **Écrire la migration inverse**.

## Les migrations ne se défont pas

Une migration a déjà touché la base : on ne la retire pas. **Écrire la migration inverse** ouvre l’éditeur SQL avec l’inverse prérempli quand il est sûr (table créée → supprimée, colonne ajoutée → retirée, index, vue, politique, déclencheur, RLS). Une insertion ou une suppression de données ne se défait pas d’elle-même : l’écran l’explique au lieu d’inventer. Seule exception : **Restaurer** un déploiement de la production remet toute la base d’avant lui, données comprises (voir [Dépôt git](https://docs.poad.io/0.93/fr/depot-git/)).

## Cette branche

- Ce que la branche change par rapport à `main`, objet par objet, avec le nombre de changements.
- **Migrations** : rejouées une à une sur une base vide pour vérifier qu’elles passent (bouton **Vérifier**).
- **Tests** : lance les tests du projet.
- **Conflits prévus** : la fusion est calculée à blanc, sans rien écrire. Pour chaque objet : fusion automatique (les deux côtés ont changé des choses différentes), ordre des migrations recalculé, ou un choix simple entre la valeur de la branche et celle de `main`.
- **Fusionner dans main** n’est possible qu’une fois chaque choix fait. **Actualiser depuis main** fait l’inverse : la branche reçoit ce que `main` a de nouveau.

## Accueil

La carte **Derniers changements** de l’accueil montre les cinq derniers, avec un lien vers l’écran.

## Assistants et API

- Un enregistrement par l’API ou le MCP est un geste comme dans la console : il devient un commit, même quand la page est publiée aussitôt après.
- Outils MCP : `project_changes` (le fil, mêmes filtres), `branch_changeset` (ce que la branche change, conflits prévus), `git_object_history` (versions d’un objet ; `compare` avec `sha` : ce qui change d’aujourd’hui à ce moment ; `deleted` : objets supprimés), `git_revert_preview` puis `git_revert` (revenir à un moment : `sha` = le changement, `object` absent pour tout le projet, un objet, ou `group:flows`).
- API (clé `service_role`) : `GET /meta/v1/git/changes` et `GET /meta/v1/git/changeset?from=dev&into=main`, `GET /meta/v1/git/history/compare?sha=…`, `GET /meta/v1/git/history/deleted`, `GET` puis `POST /meta/v1/git/revert`.

```bash
curl "$POAD_URL/meta/v1/git/changes?kinds=pages&since=2026-12-01T00:00:00Z&limit=20" \
  -H "Authorization: Bearer $SERVICE_ROLE_KEY"
```

## Journaux

Chaque lecture laisse une ligne dans le puits : `changes_listed` et `changeset_computed` (durée, nombre de changements, conflits), `migrations_replayed` pour la vérification des migrations. `poad logs meta` les montre. Chaque retour laisse une ligne `git_revert` (`poad logs git event=git_revert`) : le moment, ce qui revient (objet, groupe ou `project`), le nombre de changements défaits, la requête ; puis `git_revert_reloaded` quand les services ont relu les fichiers.
