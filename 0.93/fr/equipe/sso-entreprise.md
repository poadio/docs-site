# SSO d’entreprise

> Se connecter à poad.io avec le compte de l’entreprise : domaine vérifié, fournisseur OpenID Connect ou SAML 2.0, SSO exigé.

Avec le **SSO d’entreprise**, les personnes de ton organisation se connectent à poad.io avec le compte de ton entreprise (Microsoft Entra ID, Okta, Google Workspace, Keycloak ou tout fournisseur OpenID Connect). Quand tu pars, l’accès part avec toi : il suffit de désactiver le compte chez le fournisseur.

> Réservé aux organisations Équipe. Écran : Réglages de l’organisation › SSO. Propriétaire et Admin seulement.

## En bref

1. **Domaine** : prouve que `client.fr` est à toi (enregistrement DNS).
2. **Connexion** : déclare ton fournisseur OpenID Connect, puis **Tester**.
3. **Activer** : le bouton « SSO d’entreprise » de poad.io/login mène chez ton fournisseur.

## 1. Vérifier un domaine

1. SSO › Domaines › Ajouter : saisis le domaine, par exemple `client.fr`.
2. poad.io affiche un jeton. Publie chez ton hébergeur DNS un enregistrement TXT nommé `_poad-verification.client.fr`, de valeur `poad-verification=<jeton>`.
3. Clique sur **Vérifier**. Si l’enregistrement n’est pas encore visible, réessaie plus tard : la propagation DNS peut prendre de quelques minutes à quelques heures.

```text
_poad-verification.client.fr.  TXT  "poad-verification=<jeton>"
```

- **Revérifié chaque jour.** Laisse l’enregistrement en place : après trois absences de suite, le domaine est perdu et retiré du SSO.
- **Une seule organisation** peut vérifier un domaine donné.
- **Messageries publiques refusées** : gmail.com, outlook.com et les autres domaines de messagerie grand public ne peuvent pas être vérifiés.

## 2. Déclarer la connexion OpenID Connect

Dans SSO › Connexion, renseigne :

| Champ | Ce qu’il faut y mettre |
| --- | --- |
| Émetteur | L’adresse `https://` de ton fournisseur. poad.io lit sa configuration à `<émetteur>/.well-known/openid-configuration`. |
| Identifiant client | Donné par le fournisseur quand tu y crées l’application. |
| Secret client | Donné par le fournisseur. Saisie seulement : poad.io ne le réaffiche jamais. Pour le changer, saisis-en un nouveau. |
| Adresse de retour | Affichée par poad.io dans l’écran (lecture seule). Copie-la telle quelle dans la liste des adresses de redirection de l’application, chez le fournisseur. |

poad.io demande les scopes `openid email profile`. Le fournisseur doit rendre une adresse e-mail **vérifiée** : la revendication `email_verified` à vrai, ou, pour Microsoft Entra ID, la revendication facultative `xms_edov`. Cette adresse doit appartenir à un domaine vérifié de l’organisation.

**Tester** lit la configuration de l’émetteur et vérifie que le fournisseur accepte l’identifiant et le secret. Personne n’est connecté pendant l’essai.

## 2 bis. Ou une connexion SAML 2.0

Ton fournisseur ne parle que SAML (ADFS, Shibboleth, un ancien Okta…) ? Dans SSO › Connexion, choisis **SAML 2.0** au lieu d’OpenID Connect. Les règles restent les mêmes : domaine vérifié, **Exiger le SSO**, arrivée en Membre sans projet, départ, jeton du CLI borné.

| À déclarer chez le fournisseur | Valeur |
| --- | --- |
| ACS (Assertion Consumer Service) | L’adresse **ACS (retour)** affichée, liaison HTTP-POST |
| Entity ID (ou Audience) | L’**Entity ID** affiché ; c’est aussi l’adresse des métadonnées de poad.io |
| Identifiant (NameID) | L’adresse e-mail ; sinon un attribut `email` (ou `mail`) |
| Signature | Assertions (ou réponse) signées en RSA-SHA256 ; pas de chiffrement |

- **Métadonnées de l’IdP** : donne leur URL (relue à chaque essai : un certificat renouvelé est repris) ou colle le XML.
- **Tolérance d’horloge** : 0 à 600 secondes (120 par défaut) entre l’horloge de l’IdP et celle de poad.io.
- poad.io vérifie chaque réponse : signature par un certificat des métadonnées (SHA-1 refusé), émetteur, audience, destinataire, demande d’origine, échéances ; une réponse déjà reçue est refusée (rejeu).
- La connexion part toujours de poad.io (pas de connexion lancée depuis le portail de l’IdP).

**Tester** relit les métadonnées et vérifie qu’un certificat de signature est valable. Passer d’OIDC à SAML (ou l’inverse) remplace la connexion : le SSO reste désactivé jusqu’au prochain essai réussi.

## 3. Activer et exiger

**Activer** demande un domaine vérifié et un essai réussi. L’option **Exiger le SSO** est cochée par défaut :

- Les adresses des domaines vérifiés ne se connectent plus que par le SSO. Mot de passe, Google, GitHub et lien magique sont refusés, avec un renvoi vers le SSO.
- `poad login` (CLI) passe par la page de connexion de poad.io, donc par le SSO.
- À l’activation, les sessions et les jetons du CLI de ces adresses sont coupés, sauf ceux de la personne qui active.

> **Bris de glace** : si le fournisseur est en panne, un Propriétaire peut toujours se connecter par mot de passe. poad.io lui envoie alors un lien ou un code par e-mail. Chaque bris de glace est tracé dans le journal.

**Durée de session** : 1, 4, 8, 12 (par défaut), 24, 72 ou 168 heures. Passé ce délai, poad.io renvoie la personne chez le fournisseur pour une nouvelle vérification.

## 4. Se connecter

1. Sur poad.io/login, choisis **SSO d’entreprise**.
2. Saisis ton adresse professionnelle.
3. Tu es envoyé chez ton fournisseur, puis tu reviens connecté.

- **Première connexion** : le compte est créé et devient membre de l’organisation avec le rôle Membre, sans aucun projet. Un Admin lui donne ensuite ses accès (voir [Équipe](https://docs.poad.io/0.93/fr/equipe/)).
- **Compte existant** avec la même adresse : il est rattaché, rien n’est dupliqué.

## 5. Départs

Un compte désactivé chez le fournisseur ne peut plus entrer : l’accès s’arrête au plus tard à la fin de la durée de session. Pour couper tout de suite, retire aussi la personne dans Membres : ce retrait est retenu, le SSO ne la réintègre pas (seule une nouvelle invitation le fait). Quand le SSO est exigé, un jeton du CLI (`poad login`) expire au bout de la durée de session SSO. La synchronisation SCIM n’est pas encore disponible.

## 6. Journal

Tout passe dans le [journal](https://docs.poad.io/0.93/fr/journaux/) : domaine ajouté, vérifié ou perdu ; SSO configuré, testé, activé, exigé ; connexions réussies ou refusées ; arrivées ; bris de glace. Aucun secret n’y figure.

## 7. MCP

L’outil `team_sso` donne l’état SSO de l’organisation : domaines, connexion, activation, exigence. Lecture seule.

## Fiches par fournisseur

Dans chaque cas, l’adresse de redirection à déclarer est l’adresse de retour affichée dans l’écran SSO › Connexion.

### Microsoft Entra ID

1. Centre d’administration Microsoft Entra › Inscriptions d’applications › Nouvelle inscription.
2. URI de redirection : plateforme **Web**, colle l’adresse de retour.
3. Certificats et secrets › Nouveau secret client : copie la valeur (elle n’est montrée qu’une fois).
4. Configuration du jeton › Ajouter une revendication facultative, jeton d’ID : ajoute `email` et `xms_edov`.
5. Dans poad.io : émetteur `https://login.microsoftonline.com/<tenant-id>/v2.0`, identifiant client = ID d’application (client).

### Okta

1. Console d’administration Okta › Applications › Create App Integration : **OIDC - OpenID Connect**, type **Web Application**.
2. Sign-in redirect URIs : colle l’adresse de retour. Affecte l’application aux personnes ou groupes concernés.
3. Copie le Client ID et le Client secret.
4. Dans poad.io : émetteur `https://<domaine>.okta.com`, ou l’adresse de ton serveur d’autorisation (par exemple `https://<domaine>.okta.com/oauth2/default`).

### Google Workspace

1. Dans Google Cloud, dans un projet de ton organisation Workspace : configure l’écran de consentement OAuth avec le type d’utilisateur **Interne**.
2. Identifiants › Créer des identifiants › ID client OAuth, type **Application Web**.
3. URI de redirection autorisés : colle l’adresse de retour. Copie l’ID client et le code secret du client.
4. Dans poad.io : émetteur `https://accounts.google.com`.

### Keycloak

1. Dans le realm : Clients › Create client, type **OpenID Connect**. **Client authentication** activé (client confidentiel) ; dans Authentication flow, **Standard flow** seul.
2. Valid redirect URIs : colle l’adresse de retour affichée par poad.io. Web origins : `https://poad.io`.
3. Onglet Credentials : copie le Client secret.
4. Dans poad.io : émetteur `https://<hôte>/realms/<realm>`, ou `https://<hôte>/auth/realms/<realm>` sur les anciens hébergeurs.
5. L’utilisateur qui essaie a **Email verified** activé et une adresse sur un domaine vérifié de l’organisation ; sinon sa connexion est refusée.
6. **Tester**, puis **Activer**. Au premier essai, décoche **Exiger le SSO** : les mots de passe restent possibles tant que tout n’est pas vérifié.

### Keycloak (SAML)

1. Dans le realm : Clients › Create client, type **SAML** ; Client ID = l’**Entity ID** de poad.io.
2. Valid redirect URIs et « Assertion Consumer Service POST Binding URL » = l’adresse **ACS**.
3. Name ID format **email** (Force name ID format) ; Sign assertions activé, Encrypt assertions désactivé.
4. Métadonnées : `https://<hôte>/realms/<realm>/protocol/saml/descriptor`.

## Erreurs fréquentes

| Situation | Cause et remède |
| --- | --- |
| Domaine non vérifié | L’enregistrement TXT n’est pas encore visible (propagation DNS) ou son nom ou sa valeur diffère. Vérifie-le, attends, puis Vérifier de nouveau. |
| Adresse non vérifiée chez le fournisseur | Le fournisseur ne certifie pas l’adresse (`email_verified` absent ou faux). Entra : ajoute `xms_edov` ; Keycloak : active Email verified. |
| Adresse hors des domaines vérifiés | L’adresse rendue par le fournisseur n’est pas dans un domaine vérifié de l’organisation. Vérifie ce domaine, ou corrige l’adresse chez le fournisseur. |
| Essai refusé | Le fournisseur rejette l’identifiant ou le secret client : secret expiré, mal copié, ou d’une autre application. Saisis-en un nouveau et teste. |
| SAML : signature invalide | Le certificat de l’IdP a changé : relance **Tester** (URL) ou recolle le XML. |
| SAML : assertion pas encore valable / expirée | Horloges décalées : augmente la tolérance d’horloge. |
| SAML : audience ou destinataire inattendus | L’Entity ID ou l’ACS déclarés chez l’IdP ne sont pas ceux affichés par poad.io. |
| SAML : assertion chiffrée | Désactive le chiffrement des assertions chez l’IdP (la signature suffit sur HTTPS). |
| Un autre compte que celui saisi | Tu étais déjà connecté chez ton fournisseur avec un autre compte : il l’a renvoyé sans rien demander (refus sso_account_mismatch). poad.io envoie pourtant l’adresse saisie (login_hint). Déconnecte-toi de ton fournisseur ou utilise une fenêtre privée. |
