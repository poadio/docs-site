# Erreurs

> Ce que voient tes utilisateurs quand une requête échoue : une phrase claire dans leur langue, et un gestionnaire à chaque niveau de l’application.

*Une erreur remonte jusqu’au premier niveau qui la traite ; sinon, le comportement par défaut.*

- Composant — le bouton, la grille…
- Conteneurs — cadre, volets
- Page — Erreur
- Application — dernier gestionnaire
- Défaut — notification, reconnexion, page d’erreur

## Ce que reçoit le client

Toute erreur de `/rest/v1` a la même forme, dans la langue demandée (`Accept-Language`, français par défaut). Le `message` est une phrase à montrer telle quelle : jamais un nom de contrainte, du SQL ou une valeur saisie.

```json
{
  "error": {
    "kind": "duplicate",
    "message": "La valeur de « E-mail » est déjà utilisée.",
    "code": "23505",
    "request_id": "80e99a64-…",
    "resource": "clients",
    "operation": "insert",
    "fields": [
      "email"
    ],
    "existing": {
      "id": 1
    }
  }
}
```

| kind | Statut | Quand |
| --- | --- | --- |
| forbidden | 403 | une règle RLS refuse l’écriture |
| forbidden_or_missing | 403 | modifier ou supprimer une ligne par sa clé, sans rien toucher (absente ou interdite) |
| duplicate | 409 | valeur unique déjà prise (`fields`, `existing`) |
| linked | 409 | suppression d’une ligne référencée (`linked.resource`, `linked.count`) |
| overlap | 409 | chevauchement avec une ligne existante (contrainte d’exclusion) ; `fields` donne ses colonnes, et l’erreur s’affiche sous ces champs |
| required | 422 | champ obligatoire vide (`column`) |
| invalid | 422 | valeur refusée par un CHECK ou mal formée |
| session | 401 | session expirée ou absente |
| too_large | 413 | corps trop gros, ou carte de plus de 2 Mo (`geo_too_large`, avec une aide `hint` traduite : envoyer le zoom, filtrer) |
| timeout | 500 | trop long (504 avant l’engine 0.93.153 : teste `kind`, pas le statut) |
| unavailable | 503 | base indisponible |

Une écriture de masse qui ne touche aucune ligne reste un succès ; l’en-tête `x-poad-rows` dit combien de lignes ont été touchées. Le détail technique va au puits de logs avec le même `request_id` : `poad logs data error_kind=duplicate`.

## Tes propres messages

Dans une migration, donne à une règle RLS ou à une contrainte le message que verront tes utilisateurs :

```sql
select poad.set_message('policy', 'tickets_insert_support',
  'Seuls les membres de l''équipe support peuvent créer un ticket.',
  'Only support team members can create a ticket.');
```

Le nom peut être préfixé par la table (`tickets.tickets_insert_support`). Un nom inconnu fait échouer la migration ; un message vide retire le message. L’assistant le fait aussi (outil MCP `db_set_error_message`).

Sans écrire de migration : **Base de données › Tables › Contraintes** donne, pour chaque contrainte (unique, lien, vérification, exclusion…), le message que voit l’utilisateur quand elle refuse une écriture. Sans message, l’API dit une phrase par défaut :

- unique : la valeur est déjà utilisée ;
- lien : la valeur n’existe pas ;
- vérification : la condition dite en clair, par exemple « « Retour » doit être supérieur ou égal à « Emprunt » » ;
- exclusion : la période en chevauche une autre.

- Dans une phrase, une colonne prend son libellé : le libellé déclaré, sinon le nom de la relation pour une clé étrangère (`materiel_id` → « Matériel », jamais « Materiel id »), « Créé le » pour `created_at`, sinon son nom rendu lisible (`debut` → « Début ») : la même règle que les formulaires et les listes des applications.
- La réponse porte `labels`, le libellé écrit pour chaque colonne citée (`{ "materiel_id": "Matériel" }`). `@poadio/data` le transmet : dans une application, le libellé du champ du formulaire lié le remplace (« Du », « Au »).
- Une contrainte `NOT NULL` a sa pastille **Obligatoire** dans l’écran Contraintes ; sans message, la phrase est « … est obligatoire. ».

```sql
select poad.set_message('constraint', 'prets.retour_apres_emprunt',
  'Le retour ne peut pas précéder l''emprunt.',
  'The return cannot come before the loan.');
```

Lancé dans l’éditeur SQL, `poad.set_message` apparaît aussi dans **À enregistrer** et devient une migration (type d’objet `constraint` ou `policy`). Côté assistant, `db_describe_table` rend le message de chaque contrainte.

## Dans une application

Chaque composant, chaque page et l’application ont l’événement **Erreur**. Le premier niveau qui a des actions traite l’erreur ; l’action **Laisser remonter** la passe au niveau au-dessus. **Celui de l’application est le gestionnaire global** (engine 0.93.150) : toutes les erreurs du front y arrivent si personne ne les a traitées avant — affichage d’un composant, exception d’un clic, d’une saisie ou d’une étape Code, lecture ou écriture d’un store refusée (droits, 404, réseau), action (flow, fonction, navigation), promesse non gérée, erreur JavaScript. Les variables `error.kind` (`forbidden`, `not_found`, `network`, `render`, `code`…), `error.message` (la phrase pour l’utilisateur, au vouvoiement), `error.code`, `error.request_id`, `error.component`, `error.store`, `error.existing`, `error.linked`… sont disponibles dans les actions, le code et le panneau Logique.

> Sans rien régler : une notification discrète avec la phrase et le numéro de la demande ; le composant fautif montre son cadre d’erreur et le reste de la page continue de fonctionner ; une session refusée ouvre l’écran de connexion par-dessus la page, sans autre notification, et on y reste. Un visiteur jamais connecté y lit « Connectez-vous pour continuer. », pas « Votre session a expiré » (`app_reauth_requested` porte `had_session`). La page d’erreur système n’apparaît que si la page entière ne peut pas s’afficher. Chaque erreur va au puits de logs (`app_render_error`, `app_component_error`, `app_store_error`, `app_error_handled`…), même traitée, jamais avec une valeur saisie.

### Formulaire sans fiche

Un formulaire lié à une table sans fiche courante (table vide, aucune ligne visible pour l’utilisateur) est un formulaire de **création** : la première saisie ouvre une fiche nouvelle, **Enregistrer** l’insère. Le texte « Aucun enregistrement à afficher » n’apparaît que sur un formulaire en lecture seule.

## data-js

```ts
const poad = createClient(url, anonKey, { locale: 'fr' });
const { error } = await poad.from('clients').create({ nom, email });
if (error?.kind === 'duplicate') toast(error.message, error.existing);
```
