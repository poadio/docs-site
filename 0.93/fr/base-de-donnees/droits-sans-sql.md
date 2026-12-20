# Droits sans SQL

> Qui lit, crée, modifie et supprime quoi, réglé dans une matrice : poad écrit les politiques RLS, en migration.

Dans **Base de données › Politiques RLS**, une table s’ouvre en **Matrice** : une ligne par rôle (Visiteur = `anon`, Connecté = `authenticated`), une colonne par action (Lire, Créer, Modifier, Supprimer). Chaque case cochée a sa portée ; **Enregistrer** écrit une migration dans `poad/migrations` (visible dans Modifications, réversible par Revenir à…). La vue **Liste** montre les politiques telles qu’en base.

## Portées

| Portée | La ligne est permise si… | SQL écrit |
| --- | --- | --- |
| Tous | toujours | `true` |
| Ses lignes | la colonne de l’auteur est l’utilisateur | `auteur_id = (select auth.uid())` |
| Son groupe | l’utilisateur est membre du groupe de la ligne (lien direct vers une table d’appartenance) | `projet_id in (select private.groupe_…())` |
| Condition… | la condition réglée dans le panneau Logique est vraie | la formule compilée |

Créer et Modifier reçoivent toujours un `WITH CHECK` : on ne peut pas écrire une ligne qu’on n’aurait pas le droit de voir. L’utilisateur est lu une seule fois par requête (`(select auth.uid())`), jamais pour chaque ligne.

## Conditions

« Condition… » ouvre le panneau Logique, en vue Étapes ou Formule, avec les colonnes de la table et l’objet `user`. La formule est celle des applications et des flows ; poad la compile en SQL.

```text
= user.email_verified and (user.email_domain = 'masociete.fr' or user.organization_id = organisation_id)
```

Une condition peut aussi appeler une fonction SQL du projet par son nom : `est_gestionnaire()`, `gere_materiel(materiel_id)`, ou `auth.uid() = user.id`. La complétion propose les fonctions du projet. Sans argument écrit, chaque argument se relie tout seul : à la colonne de la ligne qui porte le même nom (`p_objet_id` → `objet_id`), sinon, pour un argument uuid, à l’utilisateur connecté (`auth.uid()`). L’ancienne écriture `fn.est_gestionnaire` reste acceptée.

Pour une règle qui lit une autre table (« son profil est gestionnaire »), écris d’abord la fonction, en [requête nommée](https://docs.poad.io/0.93/fr/base-de-donnees/requete-nommee/) ou en SQL, puis appelle-la par son nom dans la condition.

- Une fonction écartée est dite avec sa raison, jamais tue : `authenticated` ne peut pas l’exécuter (`GRANT EXECUTE … TO authenticated`), elle renvoie plusieurs lignes, ou plusieurs versions portent ce nom. Les fonctions internes de poad ne sont jamais proposées.
- Une fonction appelée sans colonne de la ligne (`est_gestionnaire()`, `seuil(3)`, `peut_voir(auth.uid())`) est évaluée une seule fois par requête : poad l’écrit `(select …)`, comme `auth.uid()`. Une fonction qui reçoit une colonne (`gere_materiel(materiel_id)`) tourne pour chaque ligne : préfère alors une condition sur une colonne indexée.
- Seule, une égalité entre une colonne et une valeur du même type (`emprunteur_id = user.id`, écrite `emprunteur_id = (select auth.uid())`) passe par l’index de la colonne : pense à indexer les colonnes que tes conditions comparent ; le contrôle **Index manquant** le rappelle. Une condition « fonction OU ses lignes » (`est_gestionnaire() or emprunteur_id = user.id`) reste un parcours complet de la table, désormais rapide : la fonction n’est calculée qu’une fois (quelques millisecondes au lieu de 847 sur 50 000 lignes).
- Annuler une condition remet toujours la case comme elle était.
- « Ses lignes » est aussi proposé quand la clé mène à une table de profils dont la clé référence `auth.users`, quel que soit le nom de cette table.

## L’objet Utilisateur

Un seul nom par notion, partout : `user.<nom>` dans une formule, `auth.<nom>()` en SQL.

| Valeur | SQL | Ce que c’est |
| --- | --- | --- |
| `user.id` | `auth.uid()` | l’identifiant de l’utilisateur |
| `user.email` | `auth.email()` | son adresse |
| `user.email_verified` | `auth.email_verified()` | adresse confirmée (lue en table) |
| `user.email_domain` | `auth.email_domain()` | domaine de l’adresse, seulement si elle est confirmée |
| `user.phone` | `auth.phone()` | son téléphone |
| `user.is_anonymous` | `auth.is_anonymous()` | session anonyme |
| `user.provider` | `auth.provider()` | fournisseur de connexion (email, google…) |
| `user.mfa` | `auth.mfa()` | connecté avec un second facteur |
| `user.organization_id` | `auth.organization_id()` | son organisation (app_metadata, lue en table) |
| `user.organization_ids` | `auth.organization_ids()` | toutes ses organisations |
| `user.attributes` | `auth.attributes()` | attributs posés par un administrateur (app_metadata.attributes) |
| `user.created_at` | `auth.created_at()` | date de création du compte |
| `user.signed_in_at` | `auth.signed_in_at()` | début de la session |
| `user.session_age` | `auth.session_age()` | âge de la session |
| `user.is_server` | `auth.is_server()` | appel du serveur (service_role) |
| `user.request_id` | `auth.request_id()` | la requête en cours, le même identifiant que dans les journaux |
| `user.app` | `auth.app()` | l’application (front) depuis laquelle la session a été ouverte ; null sinon, jamais lue dans un en-tête |
| `user.team_role`, `user.groups` | `auth.has_role()`, `auth.in_group()` | bientôt (rôles d’Équipe) |

> Jamais `user_metadata` dans un droit : l’utilisateur l’écrit lui-même. Rôle, groupes et organisation se lisent en table (`app_metadata`, posé par un administrateur), jamais dans le jeton : un retrait vaut tout de suite.

## Toujours exiger

Au-dessus de la matrice, les règles « Toujours exiger » s’ajoutent à toutes les autres, pour tous les rôles (politiques `RESTRICTIVE`) : par exemple « supprime_le est vide ».

## Politiques écrites à la main

Une politique que la matrice ne reconnaît pas reste telle quelle : sa case montre « Condition » et le badge **écrite à la main**. La changer demande une confirmation ; rien n’est réécrit en silence.

## Contrôles

- **RLS activé** : l’interrupteur de la table.
- **Index manquant** : une colonne lue par une politique sans index ; **Créer l’index** l’ajoute.
- **Boucle évitée** : une politique qui relirait sa propre table (erreur 42P17) passe par une fonction `security definer` du schéma `private`, hors de l’API ; une boucle existante se corrige d’un clic.
- **WITH CHECK ajouté** : automatique sur Créer et Modifier.
- **Auteur automatique** : la colonne reçoit `auth.uid()` à la création et ne change plus ensuite (déclencheur `poad.auto_author`).

## SQL généré

```sql
create policy "taches : lire son groupe" on public.taches
  for select to authenticated
  using (projet_id in (select private.groupe_membres_projet_projet_id()));

create policy "taches : créer ses lignes" on public.taches
  for insert to authenticated
  with check (auteur_id = (select auth.uid()));

create policy "taches : toujours exiger" on public.taches
  as restrictive for all to public
  using (supprime_le is null) with check (supprime_le is null);
```

## Nouvelle table : colonnes de suivi

**Base de données › Tables › Nouvelle table** propose `created_at`, `created_by` (auteur automatique, indexée), `updated_at` / `updated_by`, `organization_id` (seulement si des utilisateurs ont une organisation) et `request_id`. Sur `created_by`, la matrice propose « Ses lignes » d’office.

## Assistants (MCP)

`db_rls_matrix` lit et écrit la matrice, `auth_user_values` donne les valeurs de l’utilisateur, `db_create_table` crée une table avec ses colonnes de suivi.

## Journaux

```bash
poad logs meta event=rls_matrix_saved table=taches
poad logs meta event=rls_matrix_refused
```
