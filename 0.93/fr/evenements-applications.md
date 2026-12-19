# Événements des applications

> Ce qui se passe quand on charge, crée, modifie, enregistre ou supprime une fiche dans une application : l’ordre des événements, comment annuler une opération, commander un composant, les événements communs des composants, de la page et de l’application.

*Enregistrer une fiche : un événement Avant annulé arrête tout, aucun Après ne suit.*

- validate — chaque champ modifié
- beforeSave — peut annuler
- Envoi — au serveur, sous tes droits
- saved ou saveError — la réponse
- dirtyChange, stateChange — l’état de la fiche

Les applications du designer suivent le modèle de Delphi : le **store** tient les données, et ses événements disent ce qui va se passer (**Avant**) puis ce qui s’est passé (**Après**). Ils valent quel que soit le chemin : un bouton, un formulaire, le navigateur d’enregistrements, le code d’une fonction.

## L’ordre des événements

| Opération | Ordre |
| --- | --- |
| Enregistrer | validate de chaque champ modifié → beforeSave → envoi → saved ou saveError → dirtyChange → stateChange |
| Supprimer | beforeDelete → envoi → deleted ou deleteError |
| Créer | beforeInsert → newRecord → stateChange |
| Modifier | beforeEdit (première modification d’une fiche propre) → change du champ → dirtyChange → stateChange |
| Abandonner | beforeCancel → canceled → dirtyChange → stateChange |
| Charger | beforeLoad → load ou error |

Les actions d’un événement Avant peuvent attendre une confirmation ou une fonction : l’opération attend avec elles.

## Les événements du store

| Groupe | Événements |
| --- | --- |
| Avant (annulables) | beforeLoad, beforeInsert, beforeEdit, beforeSave, beforeDelete, beforeCancel |
| Après | load, newRecord, saved, deleted, canceled |
| Fiche | current, selection, stateChange, dirtyChange : la fiche courante, la sélection, le mode, les modifications en attente |
| Erreurs | error, saveError, deleteError |
| Temps réel | remoteInsert, remoteUpdate, remoteDelete : une fiche changée par quelqu’un d’autre |
| Salon (store Salon) | playerJoin, playerLeave, message, message:<type>, refused, connectionLost, connectionRestored |

Dans l’onglet Événements, ils sont rangés par groupe, toujours dans le même ordre : Avant, Après, Fiche, Erreurs, Temps réel, et Salon pour un store Salon. Le petit **i** du groupe Avant rappelle l’ordre.

## Les événements d’un champ

**Avant validation** (`validate`) et **Valeur changée** (`change`) se règlent sur le champ du store, pas sur le composant : ils valent pour tous les composants liés à ce champ. `validate` peut refuser la valeur : son message s’affiche sous le champ et l’enregistrement ne part pas.

| Événement | Ce que contient event |
| --- | --- |
| beforeLoad | query (where, search, order, params) : se modifie, la lecture part avec |
| beforeSave | row, changes, inserted |
| beforeDelete, beforeCancel, deleted | row |
| beforeInsert | values : se modifie, la fiche neuve part avec (préremplissage) |
| beforeEdit | row, field |
| newRecord, saved | row (saved : aussi ids, inserted) |
| stateChange | state (browse, edit, insert), previous |
| dirtyChange | dirty |
| saveError, deleteError | error (code, message), row |
| validate, change | value, old, field, row |

## Annuler une opération

Dans un événement Avant (ou dans `validate`), l’action **Annuler l’opération** arrête tout. Une confirmation refusée ou une action en échec annulent aussi. Ailleurs, l’action est grisée et refusée à l’enregistrement.

```json
{ "store": "clients", "events": {
    "beforeDelete": [
      { "if": "{{ event.row.factures_ouvertes > 0 }}",
        "then": [{ "ui": "cancelOperation", "message": "Ce client a des factures ouvertes" }] }
    ] },
  "fieldEvents": {
    "email": { "validate": [
      { "if": "{{ not event.value }}", "then": [{ "ui": "cancelOperation", "message": "L’adresse est obligatoire" }] }
    ] } } }
```

En code, `return false` dans un événement Avant annule.

```typescript
export async function clients_beforeDelete({ event, ui }: PoadEvent) {
  if (event.row.factures_ouvertes > 0) {
    ui.toast('Ce client a des factures ouvertes', { severity: 'warning' });
    return false; // annule la suppression
  }
}

export async function bouton1_click({ ui }: PoadEvent) {
  await ui.video1.seek(30);
  await ui.video1.play();
  await ui.carte.flyTo(45.76, 4.84, 12);
  ui.timer1.start();
}
```

`ui.toast(texte, { severity, detail, toast })` montre une notification. `severity` : `'info'` (par défaut), `'success'`, `'warning'` (ou `'warn'`), `'danger'` (ou `'error'`), `'secondary'`, `'contrast'`. `detail` : un texte secondaire ; `toast` : le nom d’une notification du bac (sa position, sa durée).

> **Une règle qui doit toujours tenir**
> Ces événements tournent dans le navigateur. Pour une règle qui doit tenir quoi qu’il arrive, déclare une règle métier (un trigger) : son refus revient en `saveError` ou `deleteError`.

## Événements communs à tous les composants

Chaque composant visuel a, en plus des siens, des événements communs. Dans l’onglet Événements, ils sont rangés dans trois groupes : **Affichage**, **Souris et clavier** et **Erreur**. Rien n’est écouté tant qu’aucun gestionnaire n’est réglé.

| Événement | Quand | Ce que contient event |
| --- | --- | --- |
| load | le composant apparaît pour la première fois dans la page |  |
| unload | la page est quittée |  |
| show, hide | la règle Visible, une politique ou un volet le montre ou le cache | reason (visible, policy, pane) |
| inView, outOfView | il entre à l’écran ou en sort (défilement) | ratio |
| dblClick, contextMenu | double-clic, clic droit (le menu du navigateur ne s’ouvre pas) | x, y |
| mouseEnter, mouseLeave | la souris entre ou sort |  |
| focus, blur | le focus entre dans le composant ou le quitte |  |
| keyDown | une touche pressée dans le composant | key, ctrl, shift, alt, meta |
| resize | sa taille change | width, height |
| error | Erreur : une erreur dans le composant ou dans ce qu’il contient (enregistrement, lecture, affichage) | error (message) |

**Touche** se règle sur les touches à écouter : `Ctrl+S`, `Enter`, `Escape`, `Shift+Alt+F2`… (vide : toutes). Avec Ctrl ou Cmd, le raccourci du navigateur est retenu : Ctrl+S enregistre la fiche au lieu d’enregistrer la page web. **Défilement : entrée** peut ne se déclencher **qu’une seule fois**.

```json
{ "name": "ficheClient", "eventOptions": { "keyDown": { "keys": ["Ctrl+S"] } },
  "events": { "keyDown": [ { "store": "clients", "method": "save" } ] } }
```

## Commander un composant

L’action **Commander un composant** appelle une méthode d’un composant de la page. Chaque type déclare ses méthodes, le designer ne propose que celles-là.

| Composant | Méthodes |
| --- | --- |
| Vidéo, audio | play, pause, stop, seek(secondes), mute, unmute |
| Champs de saisie | focus, clear, reset |
| Carte | flyTo(lat, lng, zoom), fitToData |
| Tableau | scrollToRow(index) |
| Onglets, étapes, accordéon | select(n), next, previous |
| Minuterie | start, stop, reset |
| Dialogue, panneau latéral | open, close |
| Tous les composants visibles | scrollIntoView |

En code, tout ce qui est dans les Calques est sous `ui.` : `ui.video1.play()`, `ui.timer1.start()`, `ui.clients` (le même objet que `stores.clients`). La complétion propose les méthodes, une méthode inconnue est soulignée.

Si le composant n’est pas affiché (masqué, autre page), l’action échoue avec `component_not_found`. Si le navigateur refuse de lancer une vidéo sans geste de l’utilisateur, le code est `autoplay_blocked`. Ces erreurs arrivent dans « si échec ».

Un nom inconnu dans le code est signalé dès l’enregistrement, sans attendre qu’un visiteur clique : `ui.carteCommunez` absent de la page (`code_unknown_component`), méthode que le composant n’a pas (`code_unknown_method`), `stores.evenements` qui n’est ni un store de la page ni de l’application (`code_unknown_store`). L’avertissement donne la fonction et la ligne ; l’enregistrement est accepté. Les commentaires et le texte des chaînes ne comptent pas.

Dans l’inspection d’une page (`front_inspect_page` avec `run`), chaque appel à l’interface figure dans `ui`, dans l’ordre : notification, navigation, dialogue, minuterie, et chaque commande de composant avec son composant, sa méthode, ses arguments et son résultat.

## Quitter une page : beforeLeave

L’événement **Avant départ** (`beforeLeave`, dans les événements de la page) se déclenche avant d’ouvrir une autre page : menu, lien, **Aller à une page**, retour arrière du navigateur. `event.to` dit où l’on va (`page`, `path`). Comme tout événement Avant, **Annuler l’opération**, une confirmation refusée, une action en échec ou `return false` retiennent le visiteur sur la page ; une ligne `page_leave_canceled` part au puits.

```json
{ "beforeLeave": [
  { "ui": "cancelOperation", "message": "Enregistrez ou annulez la fiche avant de partir",
    "when": "{{ = clients.dirty }}" } ] }
```

## Événements de l’application

Écran **Événements** de l’application. Ils tournent dans la page affichée : ses stores, ceux de l’application, les notifications, **Aller à une page**. Ce sont des listes d’actions ; pour du code, appelle une fonction depuis un événement de page.

| Événement | Quand | Ce que contient event |
| --- | --- | --- |
| start | l’application démarre (une fois, à la première page) | page |
| authChange | connexion ou déconnexion | signedIn, reason |
| online, offline | le navigateur retrouve ou perd le réseau |  |
| error | une erreur non rattrapée dans la page | message, source (script, promise) |

## Les noms des événements

Partout dans le designer (Propriétés › Événements, panneau d’actions, écran Tous les événements, salons), un événement se lit ainsi : à gauche son **libellé** dans la langue de l’interface, à droite sa **clé technique** en gris, celle qu’on écrit dans le JSON ou le code. La clé est masquée quand elle ne dit rien de plus que le libellé (« Click » et `click` en anglais). Au survol, une bulle donne l’aide complète. La recherche trouve un événement par son libellé ou par sa clé : « dbl » trouve Double-clic.

Quand l’utilisateur agit, le libellé est un nom (Clic, Double-clic, Touche, Survol : entrée) ; quand quelque chose arrive, un participe (Affiché, Valeur changée, Avant suppression, Erreur). Le MCP donne les mêmes libellés : `front_get_catalog` renvoie pour chaque composant `event_info` (`key`, `label`, `help`, `group`) dans la langue demandée (`lang: "fr"`).

### Store

| Groupe | Libellé | Clé | Ce qui se passe |
| --- | --- | --- | --- |
| Avant | Avant chargement | `beforeLoad` | Avant chaque lecture des lignes (ouverture de la page, Recharger, Chercher, tri, page suivante). On peut y changer le filtre, le tri ou la recherche. |
| Avant | Avant création | `beforeInsert` | Avant de créer une fiche neuve. « Annuler l’opération » l’empêche. |
| Avant | Avant modification | `beforeEdit` | À la première modification d’une fiche qui n’en avait pas. « Annuler l’opération » l’empêche. |
| Avant | Avant enregistrement | `beforeSave` | Avant d’envoyer la fiche au serveur. « Annuler l’opération » l’empêche, par exemple après une vérification. |
| Avant | Avant suppression | `beforeDelete` | Avant de supprimer la fiche. « Annuler l’opération » l’empêche, par exemple après une confirmation refusée. |
| Avant | Avant abandon | `beforeCancel` | Avant d’abandonner les modifications en cours de la fiche. « Annuler l’opération » les garde. |
| Après | Après chargement | `load` | Les lignes viennent d’être lues ; leur nombre est donné. |
| Après | Après création | `newRecord` | Une fiche neuve vient d’être créée et devient la fiche courante : c’est le moment de la préremplir. Rien n’est encore écrit en base. |
| Après | Après enregistrement | `saved` | La fiche est enregistrée, qu’elle soit nouvelle ou modifiée. |
| Après | Après suppression | `deleted` | La fiche est supprimée. |
| Après | Après abandon | `canceled` | Les modifications en cours de la fiche sont abandonnées : elle revient comme avant. |
| Fiche | Fiche courante changée | `current` | Une autre fiche devient la fiche courante, par un clic sur une ligne ou une navigation. |
| Fiche | Sélection changée | `selection` | Les lignes cochées changent. |
| Fiche | Mode changé | `stateChange` | Le store passe d’un mode à l’autre : consultation, modification ou création. |
| Fiche | Modifications en attente | `dirtyChange` | La fiche passe de « rien à enregistrer » à « des modifications à enregistrer », ou l’inverse. |
| Erreurs | Erreur de chargement | `error` | La lecture des lignes a échoué (réseau, droits, requête refusée). |
| Erreurs | Erreur d’enregistrement | `saveError` | Le serveur refuse l’enregistrement : droits, contrainte de la base ou règle métier. Le motif est donné. |
| Erreurs | Erreur de suppression | `deleteError` | Le serveur refuse la suppression ; le motif est donné. |
| Temps réel | Ajouté ailleurs | `remoteInsert` | Une ligne vient d’être créée par quelqu’un d’autre ou dans un autre onglet. |
| Temps réel | Modifié ailleurs | `remoteUpdate` | Une ligne vient d’être modifiée ailleurs ; l’ancienne version est donnée. |
| Temps réel | Supprimé ailleurs | `remoteDelete` | Une ligne vient d’être supprimée ailleurs. |
| Salon | Joueur arrivé | `playerJoin` | Un joueur entre dans le salon, moi compris. La liste des joueurs présents est donnée. |
| Salon | Joueur parti | `playerLeave` | Un joueur quitte le salon. La liste de ceux qui restent est donnée. |
| Salon | Message reçu | `message` | Le salon envoie un message (action « Envoyer » du salon) ; son type et ses données sont donnés. |
| Salon | Message refusé | `refused` | Le salon refuse mon message ou mon enregistrement ; le motif écrit par l’auteur du salon est donné. |
| Salon | Liaison perdue | `connectionLost` | La liaison avec le salon est coupée ; elle se rétablit toute seule. |
| Salon | Liaison rétablie | `connectionRestored` | La liaison avec le salon est revenue ; l’état partagé est relu en entier. |
| Salon | Message reçu · <type> | `message:<type>` | Le salon envoie un message de ce type seulement ; ses données sont données. |

### Champ du store

| Libellé | Clé | Ce qui se passe |
| --- | --- | --- |
| Avant validation | `validate` | Avant d’accepter la valeur, à la saisie puis à l’enregistrement. « Annuler l’opération » la refuse et affiche son message sous le champ. |
| Valeur changée | `change` | La valeur du champ a changé, quel que soit le composant lié qui l’a changée. |

### Communs à tous les composants visuels

| Groupe | Libellé | Clé | Ce qui se passe |
| --- | --- | --- | --- |
| Affichage | Apparu | `load` | Le composant arrive dans la page, une seule fois, à l’ouverture de la page ou quand il est ajouté. |
| Affichage | Disparu | `unload` | Le composant quitte la page : la page est quittée, ou le bloc qui le contient est retiré. |
| Affichage | Affiché | `show` | Le composant devient visible : sa règle Visible, une politique ou l’onglet qui le contient le montre. |
| Affichage | Masqué | `hide` | Le composant est caché par sa règle Visible, une politique ou un onglet fermé. |
| Affichage | Défilement : entrée | `inView` | En faisant défiler la page, le composant entre à l’écran. On peut ne le déclencher qu’une fois et régler la part visible. |
| Affichage | Défilement : sortie | `outOfView` | En faisant défiler la page, le composant sort de l’écran. |
| Affichage | Taille changée | `resize` | Le composant change de taille, quand la fenêtre change ou qu’un panneau s’ouvre ; sa largeur et sa hauteur sont données. |
| Souris et clavier | Double-clic | `dblClick` | L’utilisateur clique deux fois de suite sur le composant. |
| Souris et clavier | Clic droit | `contextMenu` | L’utilisateur fait un clic droit sur le composant ; le menu du navigateur ne s’ouvre pas. |
| Souris et clavier | Survol : entrée | `mouseEnter` | La souris arrive sur le composant. |
| Souris et clavier | Survol : sortie | `mouseLeave` | La souris quitte le composant. |
| Souris et clavier | Focus reçu | `focus` | Le composant devient celui qui reçoit le clavier, par un clic ou la touche Tab. |
| Souris et clavier | Focus perdu | `blur` | Le composant ne reçoit plus le clavier : l’utilisateur est passé ailleurs. |
| Souris et clavier | Touche | `keyDown` | L’utilisateur appuie sur une touche dans le composant. Les réglages peuvent ne retenir que certaines touches (Entrée, Ctrl+S…). |
| Erreur | Erreur | `error` | Une erreur est survenue (enregistrement refusé, lecture impossible, session expirée, affichage en échec). Traitée ici, elle s’arrête là ; l’action « Laisser remonter » la passe au niveau du dessus. |

### Propres à un composant

| Composants | Libellé | Clé | Ce qui se passe |
| --- | --- | --- | --- |
| button, split-button, filter-chip, chip, icon, image… | Clic | `click` | L’utilisateur clique sur le composant. |
| field, textarea, number, password, mask, color… | Valeur changée | `change` | La valeur saisie ou choisie a changé. |
| signature, upload, microphone | Fichier envoyé | `upload` | Le fichier est arrivé dans le Stockage ; son chemin est donné. |
| upload | Fichiers choisis | `select` | Des fichiers sont choisis, sans être encore envoyés. |
| table, dataview | Clic sur une ligne | `rowClick` | L’utilisateur clique sur une ligne ; elle devient la fiche courante du store. |
| table | Sélection changée | `select` | Les lignes cochées du tableau changent. |
| tree | Nœud choisi | `select` | Un nœud de l’arbre est choisi. |
| flow | Clic sur une étape | `stepClick` | L’utilisateur clique sur une étape ; elle devient la fiche courante du store. |
| flow | Ajout demandé | `insert` | L’utilisateur clique sur « + » entre deux étapes ; l’endroit voulu est donné, rien n’est encore écrit. |
| flow | Étape déplacée | `move` | Une étape est glissée ailleurs ; sa nouvelle place est déjà écrite. |
| flow | Étape retirée | `remove` | Une étape est retirée du flow. |
| node-canvas, diagram | Clic sur un nœud | `nodeClick` | L’utilisateur clique sur un nœud ; sa ligne devient la fiche courante du store. |
| node-canvas, diagram | Nœud déplacé | `move` | Un nœud est déplacé ; sa position est écrite si les champs x et y sont liés. |
| node-canvas | Nœuds reliés | `connect` | L’utilisateur tire un lien entre deux nœuds. |
| node-canvas | Nœud supprimé | `nodeDelete` | Un nœud est supprimé du canevas. |
| form, json-form | Envoi | `submit` | Le formulaire est envoyé, par son bouton ou la touche Entrée. |
| timer | Minuterie écoulée | `tick` | La minuterie arrive au bout de son intervalle ; elle recommence si elle est répétée. |
| video, audio | Lecture lancée | `play` | La lecture démarre ou reprend. |
| video, audio | Mis en pause | `pause` | La lecture est mise en pause. |
| video, audio | Lecture terminée | `ended` | La lecture arrive à la fin du fichier. |
| media | Ouverture | `open` | L’utilisateur clique sur « Ouvrir » ; l’adresse du fichier est donnée. |
| media-gallery | Image choisie | `select` | Une vignette est choisie ; sa ligne devient la fiche courante. |
| media-gallery | Visionneuse ouverte | `open` | La visionneuse plein écran s’ouvre. |
| media-gallery | Visionneuse fermée | `close` | La visionneuse plein écran se ferme. |
| pdf-viewer | Document ouvert | `load` | Le PDF est ouvert ; son nombre de pages est donné. |
| pdf-viewer | Page changée | `pageChange` | On passe à une autre page du document ; son numéro est donné. |
| map | Clic | `click` | L’utilisateur clique sur la carte ou sur un objet ; la ligne d’un objet cliqué devient la fiche courante. |
| scene3d | Clic | `click` | L’utilisateur clique dans la scène, sur un objet ou à côté. |
| scene3d | Objet choisi | `select` | L’utilisateur clique sur un objet de la scène ; sa ligne devient la fiche courante. |
| scene3d | Objet survolé | `entityEnter` | La souris arrive sur un objet de la scène. |
| scene3d | Objet quitté | `entityLeave` | La souris quitte un objet de la scène. |
| html | Clic sur un lien | `linkClick` | L’utilisateur clique sur un lien du contenu HTML ; son adresse est donnée. |
| iframe | Contenu chargé | `frameLoad` | La page intégrée a fini de se charger. |
| iframe | Message du contenu | `frameMessage` | La page intégrée envoie un message, depuis une origine acceptée dans les réglages. |
| whiteboard | Élément ajouté | `elementAdd` | Un élément est ajouté au tableau blanc, par moi ou par un autre. |
| whiteboard | Élément modifié | `elementChange` | Un élément du tableau blanc est modifié, par moi ou par un autre. |
| whiteboard | Élément supprimé | `elementRemove` | Un élément du tableau blanc est supprimé, par moi ou par un autre. |
| whiteboard | Sélection changée | `selectionChange` | Les éléments sélectionnés du tableau blanc changent. |
| context-menu | Action choisie | `select` | L’utilisateur choisit une entrée du menu ; la ligne visée devient la fiche courante. |
| scanner | Code lu | `scan` | Un code-barres ou un QR code est lu ; sa valeur est donnée. |
| scanner | Caméra ouverte | `start` | La caméra s’ouvre pour lire un code. |
| scanner | Caméra fermée | `stop` | La caméra se ferme. |
| json-form | Envoi refusé | `invalid` | L’envoi est bloqué : des champs ne respectent pas les règles du formulaire. |
| microphone | Micro ouvert | `start` | Le micro commence à écouter. |
| microphone | Son capté | `recorded` | La prise de son est finie ; le fichier, sa durée et sa taille sont donnés. |
| microphone | Texte reconnu | `transcript` | Le son est transcrit en texte. |
| chart | Clic | `click` | L’utilisateur clique sur un élément du graphique (barre, point, part) ; sa valeur et sa série sont données. |
| otp | Code complet | `complete` | Toutes les cases du code sont remplies. |
| countdown | Terminé | `ended` | Le compte à rebours arrive à zéro. |
| record-nav | Fiche courante changée | `recordChange` | Le navigateur passe à une autre fiche, qui devient la fiche courante du store. |
| ai-chat | Message envoyé | `send` | L’utilisateur envoie un message à l’IA. |
| ai-chat | Réponse reçue | `reply` | La réponse de l’IA est arrivée en entier. |
| ai-chat | Avis donné | `feedback` | L’utilisateur note une réponse, pouce levé ou baissé. |
| comments | Commentaire publié | `submit` | Un commentaire est publié. |
| auth | Connecté | `signedIn` | L’utilisateur s’est connecté. |
| auth | Compte créé | `signedUp` | Un compte vient d’être créé ; il peut attendre la confirmation de son adresse. |
| auth | Fournisseur choisi | `provider` | L’utilisateur clique sur un fournisseur de connexion (Google, GitHub…). |
| filter-bar | Filtres changés | `change` | Les filtres ou la recherche de la barre changent. |
| drawer | Ouvert | `open` | Le panneau s’ouvre. |
| drawer | Fermé | `close` | Le panneau se ferme. |
| help-popover | Ouvert | `open` | La bulle d’aide s’ouvre. |
| help-popover | Fermé | `close` | La bulle d’aide se ferme. |

### Page

| Libellé | Clé | Ce qui se passe |
| --- | --- | --- |
| Page ouverte | `load` | La page s’ouvre ; ses paramètres d’adresse sont donnés. |
| Page quittée | `unload` | La page est quittée. |
| Paramètres changés | `paramsChange` | Les paramètres de l’adresse (?id=…, :id) changent sans changer de page. |
| Avant départ | `beforeLeave` | Avant de quitter la page pour une autre (menu, lien, retour arrière). « Annuler l’opération » garde l’utilisateur sur la page. |
| Erreur | `error` | Une erreur de la page qu’aucun composant n’a traitée. Traitée ici, elle s’arrête là ; « Laisser remonter » la passe à l’application. |
| Diffusion reçue | `message` | Un message envoyé par l’action « Diffuser » arrive sur le canal choisi. Les réglages de l’événement disent quel canal écouter. |

### Application

| Libellé | Clé | Ce qui se passe |
| --- | --- | --- |
| Application démarrée | `start` | L’application démarre, une seule fois, à la première page ouverte. |
| Connexion / déconnexion | `authChange` | L’utilisateur se connecte ou se déconnecte. |
| Réseau retrouvé | `online` | Le navigateur retrouve le réseau. |
| Réseau perdu | `offline` | Le navigateur perd le réseau ; ce qui part au serveur peut échouer. |
| Erreur | `error` | Une erreur que ni le composant, ni ses conteneurs, ni la page n’ont traitée, ou une erreur imprévue du code. Sans rien régler, poad montre la phrase en notification. |
| Diffusion reçue | `message` | Un message envoyé par l’action « Diffuser » arrive sur le canal choisi, quelle que soit la page ouverte. |

### Salon (room.toml, côté serveur)

| Libellé | Clé | Ce qui se passe |
| --- | --- | --- |
| Partie démarrée | `start` | La partie s’ouvre, à la première arrivée ou par « Démarrer ». |
| Joueur arrivé | `join` | Un joueur entre. « Refuser » l’empêche d’entrer. |
| Joueur parti | `leave` | Un joueur part. |
| Message reçu | `message` | Un joueur envoie un message de ce type. « Refuser » l’ignore. |
| Minuterie écoulée | `timer` | La minuterie nommée arrive au bout de son délai. |
| Partie arrêtée | `stop` | La partie se ferme : plus personne, délai écoulé ou « Arrêter le salon ». |

## Dans les journaux

- `store_op_canceled` : une opération annulée par un événement Avant (store, opération, événement, raison).
- `app_component_command` : chaque commande de composant (composant, méthode, résultat, code d’erreur).
- `page_leave_canceled` : un départ de page retenu par `beforeLeave` (`page`, `to`, `reason`).

Aucune valeur de champ n’y est jamais écrite. Pour les voir : `poad logs front event=store_op_canceled`.

## Paramètres d’un store qui suivent la page

Un paramètre du filtre d’un store (`:statut`) peut citer un champ de saisie de la page : `{{ filtreStatut.value }}`. Le store se relit à chaque changement du champ, sans action « Relire avec des paramètres ». Un champ lié à un store donne la valeur de son champ ; un champ non lié garde sa valeur dans la page.

- **Ignorer si vide** (case sous le paramètre, `ignoreEmpty` dans le JSON du store) : quand le paramètre est vide, sa condition est retirée du filtre et le store lit toutes les lignes. Sans la case, un paramètre vide ne lit rien.
- **Relire avec des paramètres** : un champ par paramètre du filtre du store, qui accepte `{{ event.value }}` ou une formule ; plus de JSON à écrire.
- Une condition de filtre dont la valeur n’est pas encore écrite reste dans l’éditeur (« Pas encore appliquée ») et n’est pas envoyée au serveur.

## Actions, code et formules

- La vue **Code** d’une liste d’actions reprend toutes les étapes, **Selon une valeur** comprise (un `switch`) : aucune étape n’y devient un commentaire. Une étape sans écriture propre passe par `actions.run({ … })`, qui exécute l’étape telle que le designer la décrit et rend `false` si l’opération est annulée.
- Toute propriété d’un composant accepte une formule `= …` (texte, nombre, couleur, longueur, date, icône, choix) : bouton **Écrire une formule** à côté du champ. Une formule fausse est signalée sous sa propriété, en rouge, sans empêcher d’enregistrer la page ; dans l’application, la propriété garde sa valeur par défaut.
- Dans `{{ }}`, le `=` est facultatif : tout ce qui n’est pas un simple chemin est une formule, avec la même grammaire et les mêmes fonctions que le mode Formule — `{{ qte * pu }}`, `{{ upper(nom) }}`, `{{ statut = 'ouvert' }}`. `{{ = … }}` reste accepté ; un chemin reste un chemin. Cela vaut partout : textes, libellés, messages (notification, confirmation), paramètres d’actions, conditions, valeurs par défaut des paramètres de store. Pour une valeur entière (Visible, couleur, nombre…), on écrit toujours `= …`.
- Dans un champ `{{ }}`, la complétion propose ensemble les chemins et les fonctions ; Tab ou Entrée insère le choix à l’endroit du curseur. Sous le champ, **Aperçu** montre la valeur calculée avec les lignes de l’aperçu des stores.
- Le message, le titre et les boutons d’une **Confirmation** acceptent `{{ … }}` et les formules, comme un message.

## L’assistant IA dans le designer

Le designer est en plein écran : son bouton **Assistant** est au bout de sa barre, après « Publier ». `⌘ J` (Mac) ou `Ctrl+J` l’ouvre et le ferme. Le panneau prend la place de l’inspecteur, qui revient à la fermeture ; la page n’est jamais cachée.

La puce **Page · <titre>** rappelle de quoi il parle : il reçoit la page ouverte (composants, stores, événements, composant choisi, stores de l’application) et lit le projet par le MCP, en lecture seule (tables, politiques, fonctions, flows, journaux).

- Un changement arrive en **proposition**, composant par composant : « Appliquer » le pose dans le brouillon de la page (« Annuler » ou ⌘ Z le retire), « Montrer » choisit le composant.
- Rien n’est publié par l’assistant : « Publier » reste ton geste.
- Suggestions de départ : filtrer un store sur un paramètre de l’adresse (`{{ route.params.id }}`, voir [Adresse et paramètres](https://docs.poad.io/0.93/fr/adresse-et-parametres/)), expliquer les événements de la page, ajouter un bouton.

Ouvertures et fermetures du panneau au puits : `event=assistant_panel_opened`, `screen=page`, le titre de la page en `subject`, jamais le texte écrit.
