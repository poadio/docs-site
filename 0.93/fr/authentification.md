# Authentification

> Tes utilisateurs s’inscrivent et se connectent par mot de passe, lien magique, ou par un fournisseur comme Keycloak ou GitHub. Une fois connectés, chacun de leurs appels porte leur identité.

*La connexion donne un jeton. Le client le joint à chaque appel et le renouvelle seul.*

- Connexion — mot de passe, lien, OAuth
- Service auth — vérifie, crée la session
- Jeton — identifiant, rôle, rôles applicatifs
- Tes données — auth.uid() dans les règles

## Inscrire et connecter

```typescript
await poad.auth.signUp({ email, password });
const { data, error } = await poad.auth.signInWithPassword({ email, password });
if (error) console.log(error.code);          // invalid_credentials, weak_password…

await poad.auth.signInWithOtp({ email });    // lien magique ou code
await poad.auth.signInWithOAuth({ provider: 'keycloak' });
await poad.auth.signOut();
```

Après une inscription, la session reste vide tant que l’adresse n’est pas confirmée. Un mot de passe refusé donne `weak_password`, avec la raison dans `error.reasons`.

## Suivre la session

```typescript
poad.auth.onChange((event, session) => {
  // INITIAL_SESSION, SIGNED_IN, SIGNED_OUT, TOKEN_REFRESHED, PASSWORD_RECOVERY…
});
await poad.auth.ready();        // session restaurée, retour d'un lien traité
poad.auth.user;                 // l'utilisateur courant, ou null
```

- Le jeton est renouvelé une minute avant son échéance, et au retour sur l’onglet.
- La session est partagée entre les onglets du navigateur.
- Une coupure réseau ne déconnecte pas : le client réessaie.
- `signOut()` ferme la session courante seulement. `signOut({ scope: 'global' })` les ferme toutes.

## Sessions et branches

Un jeton ne vaut que pour la branche qui l’a émis : ailleurs, il reçoit une erreur 401 `token_other_branch`. Après un changement de branche, le client poad renouvelle la session une fois, tout seul, puis rejoue la requête.

Si la session n’existe pas dans cette branche, elle est fermée : `poad.auth.onChange((event, session, info) => …)` reçoit `SIGNED_OUT` avec `info.reason === 'other_branch'`. Affiche alors « Reconnecte-toi ».

```typescript
poad.auth.onChange((event, session, info) => {
  if (event === 'SIGNED_OUT' && info?.reason === 'other_branch') {
    alert('Reconnecte-toi');   // la session n’existe pas dans cette branche
  }
});
```

Les clés anon et service ne changent pas.

## Rôles

Un jeton porte un rôle technique, `authenticated` pour un utilisateur connecté, et éventuellement des rôles de ton application, recopiés depuis ton fournisseur d’identité dans `app_metadata.roles`.

```sql
-- Dans une politique RLS ou une fonction SQL : réservé aux administrateurs
(auth.jwt() -> 'app_metadata' -> 'roles') ? 'admin'
```

Les mêmes rôles servent à dire qui peut lancer un flow depuis une application.

## Double authentification

```typescript
await poad.auth.mfa.enroll();                                 // rend de quoi afficher le QR code
await poad.auth.mfa.challengeAndVerify({ factorId, code });   // le code à six chiffres de l'utilisateur
await poad.auth.mfa.listFactors();
```

Pour exiger la double authentification sur une table, une politique teste `(auth.jwt() ->> 'aal') = 'aal2'`.

## Réglages d’inscription par défaut

Un projet neuf naît fermé : connexion anonyme coupée, adresse à confirmer avant la première session. L’inscription reste ouverte : c’est un choix de l’application (Utilisateurs › Sécurité).

|  | En local (`poad start`) | Projet hébergé |
| --- | --- | --- |
| Connexion anonyme | coupée | coupée |
| Confirmation de l’adresse | exigée ; le message arrive dans Mailpit (exigée d’office seulement si l’engine n’a aucun moyen d’envoyer) | exigée |
| Avertissement de la console | connexion anonyme ouverte | connexion anonyme ouverte, confirmation d’office |

> **Projet hébergé : les e-mails de l’authentification partent**
> Sans serveur SMTP à toi, confirmation d’inscription, invitation, mot de passe oublié, lien magique et changement d’adresse partent par poad.io vers toute adresse, sous un quota par jour (voir ci-dessous). Pour ton propre domaine ou plus de volume, branche ton serveur SMTP (Automatisation › Services externes, usage `auth.smtp`) : il garde la priorité.

Un projet existant garde ses réglages : rien n’est fermé d’office. S’il laisse la connexion anonyme ouverte, ou (hébergé) l’inscription sans confirmation, l’Accueil et l’écran Utilisateurs › Sécurité l’avertissent et proposent de fermer d’un clic. Le même verdict est rendu au MCP (`auth_security_check`) et par `poad info`.

Une invitation reprend un compte dont personne n’a prouvé l’adresse (inscription jamais confirmée, ou confirmée d’office) : quelqu’un a pu réserver l’adresse avant toi, seul le vrai titulaire reçoit le lien. Un compte dont l’adresse est prouvée n’est jamais repris : l’invitation répond `email_exists`.

## E-mails en local

En développement, aucun e-mail ne part vraiment : ils arrivent dans Mailpit, dont l’adresse est donnée par `poad start`. Les textes des e-mails se modifient dans l’écran Modèles d’e-mail. Pour savoir sans hésiter si un e-mail part vraiment, lis `auth_emails` dans les réglages de l’authentification (`reach_recipients` : oui ou non, et la raison) ; une invitation par l’administration ou le MCP rend `email_delivery` (`captured` via `mailpit` en local). La première ligne de l’écran E-mails le dit aussi, et le puits de logs porte `event=email_captured` quand rien n’est parti.

## Keycloak en local

Pour essayer la connexion par un fournisseur OpenID Connect sans compte externe, poad lance un Keycloak de test sur ton poste, avec ses comptes (`alice`, `bob`, dans `poad/keycloak.json`). Il est éteint par défaut et démarre à la demande : dans la console, Utilisateurs › Fournisseurs › **Keycloak local** › Activer. Le prochain `poad start` le démarre (première fois : une vingtaine de secondes) et y déclare le fournisseur `keycloak` ; `poad run kc` le démarre tout de suite, sans relancer le projet.

```bash
poad start          # le fournisseur Keycloak est activé : Keycloak démarre
poad run kc         # tout de suite, projet lancé
poad stop kc        # l’arrête et retire le fournisseur
poad logs cli event=keycloak_on_demand
```

`autostart` dans la section `[keycloak]` de `poad/config.toml` l’emporte : `true` le lance à chaque démarrage, `false` jamais, même fournisseur activé.

## E-mails d’un projet hébergé

Un projet hébergé sur poad.io envoie les e-mails de son authentification sans rien régler : ils partent par le service d’envoi de poad.io, avec tes modèles d’e-mail, depuis une adresse de poad.io qui porte le nom du projet. E-mails › Envoi affiche « Envoyés par poad.io (quota : N/jour) ».

- **Quota par jour** : un nombre d’e-mails de l’authentification sur 24 heures glissantes, selon l’offre du projet (100 en Départ). Au-delà, l’API répond 429 `email_quota_exceeded` et la console l’affiche.
- **Contre l’abus** : 3 e-mails par heure au plus vers une même adresse, et 10 par heure depuis une même connexion (sauf l’administration, pour les invitations) : 429 `over_email_send_rate_limit`.
- **Adresse de réponse** : réglage Utilisateurs › Sécurité › Adresse de réponse (`mailer_reply_to`).
- **Adresses d’essai** (`example.com`, `.test`, `.invalid`…) : gardées dans la boîte de test, jamais envoyées.
- **Les autres e-mails** (`poad.mail.send` d’une fonction, étape d’un flow) ne changent pas : boîte de test, ou ton adresse seulement.

Chaque envoi laisse une ligne dans les journaux (`poad logs auth event=auth_mail_sent`), sans l’adresse en clair ni le lien ; un envoi refusé par le quota laisse `auth_mail_quota_reached`. Le MCP donne le même état dans `auth_get_settings` et `auth_security_check`.

## Les secrets de l’authentification

Le secret des hooks, la clé du CAPTCHA (**Utilisateurs › Sécurité**) et les secrets des fournisseurs de connexion (**Utilisateurs › Fournisseurs**) sont des variables secrètes de **Réglages › Variables**, référencées `{{ vars.NOM }}`. Une valeur écrite en clair est refusée : **Ranger** crée la variable et met la référence à sa place. Lors d’une montée de version, poad range de lui-même les anciens secrets dans `AUTH_HOOK_SECRET`, `AUTH_CAPTCHA_SECRET` et `AUTH_<FOURNISSEUR>_<CLÉ>`.

Le mot de passe SMTP passe par une connexion. En ligne de commande, `poad setup` le demande masqué, ou le lit sur l’entrée standard avec `--smtp-pass-stdin` ; jamais en argument. Voir [Variables et connexions](https://docs.poad.io/0.93/fr/variables-et-credentials/).

## Dans la console

- Utilisateurs › Comptes
- Utilisateurs › Fournisseurs
- E-mails › Modèles
- Utilisateurs › Sécurité
