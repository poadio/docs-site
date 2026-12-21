# Journaux

> Tout ce qui s’exécute pour ton projet écrit au même endroit : les services de l’engine, tes fonctions, les étapes de tes flows. Un seul écran et une seule commande pour comprendre ce qui s’est passé.

*Chaque ligne garde de quoi la retrouver : la requête, la fonction, le flow, l’exécution, l’étape.*

- Services — auth, données, fichiers
- Ton code — console.log d’une fonction
- Étapes de flow — sortie des conteneurs
- Journaux — un seul endroit

## L’écran Journaux

- En haut, le nombre de lignes par tranche de temps, coloré par niveau. Glisse sur le graphique pour zoomer sur une période.
- Les pastilles masquent un niveau ou ne gardent qu’un service.
- Une ligne s’ouvre sur ses attributs. « filtrer » à côté d’une valeur ne garde que les lignes qui la partagent : toute une requête, toute une exécution.
- « Direct » fait arriver les nouvelles lignes au fil de l’eau.

## En ligne de commande

```bash
poad logs flows since=15m                 # un service
poad logs level=warn since=1h             # ce qui a mal tourné
poad logs function=hello -f               # une fonction, en direct
poad logs flow=traiter-dossier            # toutes les exécutions d'un flow
poad logs run=dafb44e1                    # une exécution, par le début de son identifiant
poad logs request=99110867                # une requête, d'un service à l'autre
poad logs auth event=auth_mail_sent      # e-mails de l'auth envoyés (hébergé)
poad logs app event=app_map_load_error   # couches de carte refusées
poad logs variable=TVDB_KEY             # une variable : enregistrée, retirée (jamais sa valeur)
poad logs grep=timeout                   # dans le message, l'événement et la valeur de chaque attribut
```

Chaque ligne écrite pendant une requête porte son `request_id` : `poad logs request=…` la suit d’un service à l’autre. `grep=` (et `/logs/v1/entries?grep=`) cherche dans le message, l’événement et la valeur de chaque attribut.

## Retrouver les refus

Chaque lecture refusée du coffre a sa ligne, la même partout : `event=secret_read_refused`, avec `surface` (sql_editor, data_editor, migration, import, flow, test, api) et `object`, jamais le SQL ni une valeur. Tous les refus de fusion, ceux du dépôt comme ceux que `poad merge` décide lui-même (`decided_by: cli`), portent `event=git_merge_refused` ; `via` dit qui a fusionné (cli, console, mcp, assistant). Les messages des étapes de flow sont en anglais.

```
poad logs event=secret_read_refused since=1d   # tous les refus du coffre
poad logs event=git_merge_refused             # refus de fusion en local
poad logs event=git_merge_refused --env main  # sur poad.io
```

## Niveaux

| Niveau | Ce qu’il signale |
| --- | --- |
| debug | Le détail utile pour comprendre un comportement. |
| info | Le fonctionnement normal : une requête servie, une étape terminée. |
| warning | Un refus ou une anomalie sans gravité : requête rejetée, sortie d’erreur d’un conteneur. |
| error | Un échec : une requête en erreur, une étape qui ne se termine pas. |
| fatal | Un service qui ne peut pas démarrer. |

## Écrire dans les journaux

Rien à installer. Dans une fonction, `console.log` suffit. Dans une étape de flow, ce que le conteneur écrit sur sa sortie devient des lignes, avec le nom du flow, de l’exécution et de l’étape. Les applications envoient les leurs depuis le navigateur (`poad logs app`) : un attribut peut y être une liste de valeurs simples, comme les champs en erreur d’`app_store_write_error`, gardée jusqu’à 20 éléments, chaque texte coupé à 120 caractères, secrets masqués.

> **Jamais de secret dans une ligne**
> Un journal se lit, se cherche et se partage. N’y écris ni mot de passe, ni jeton, ni clé.

Un attribut de ligne nommé `code` (un code d’erreur) reste visible. Un `?code=` de rappel OAuth reste un secret dans les paramètres, les en-têtes et les corps (sources, flows, API externes). Les codes secrets se nomment explicitement (`auth_code`, `verification_code`, `otp`, `passcode`) et restent masqués partout.

Les lignes sont gardées quelques jours, puis retirées automatiquement.

## Dans la console

- Livraison › Journaux
