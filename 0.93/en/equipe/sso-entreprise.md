# Enterprise SSO

> Sign in to poad.io with the company account: verified domain, OpenID Connect or SAML 2.0 provider, required SSO.

With **Enterprise SSO**, the people in your organization sign in to poad.io with their company account (Microsoft Entra ID, Okta, Google Workspace, Keycloak or any OpenID Connect provider). When someone leaves, their access leaves with them: disabling the account at the provider is enough.

> Team organizations only. Screen: Organization settings › SSO. Owner and Admin only.

## At a glance

1. **Domain**: prove that `client.fr` is yours (DNS record).
2. **Connection**: declare your OpenID Connect provider, then **Test**.
3. **Enable**: the “Enterprise SSO” button on poad.io/login leads to your provider.

## 1. Verify a domain

1. SSO › Domains › Add: enter the domain, for example `client.fr`.
2. poad.io shows a token. At your DNS host, publish a TXT record named `_poad-verification.client.fr` with the value `poad-verification=<token>`.
3. Click **Verify**. If the record is not visible yet, try again later: DNS propagation can take from a few minutes to a few hours.

```text
_poad-verification.client.fr.  TXT  "poad-verification=<token>"
```

- **Checked again every day.** Keep the record in place: after three misses in a row, the domain is lost and removed from SSO.
- **Only one organization** can verify a given domain.
- **Public mail domains refused**: gmail.com, outlook.com and other consumer mail domains cannot be verified.

## 2. Declare the OpenID Connect connection

In SSO › Connection, fill in:

| Field | What to enter |
| --- | --- |
| Issuer | Your provider’s `https://` address. poad.io reads its configuration at `<issuer>/.well-known/openid-configuration`. |
| Client ID | Given by the provider when you create the application there. |
| Client secret | Given by the provider. Write-only: poad.io never shows it again. To change it, enter a new one. |
| Callback URL | Shown by poad.io on the screen (read-only). Copy it as is into the application’s list of redirect URIs at the provider. |

poad.io requests the scopes `openid email profile`. The provider must return a **verified** email address: the `email_verified` claim set to true or, for Microsoft Entra ID, the optional claim `xms_edov`. That address must belong to one of the organization’s verified domains.

**Test** reads the issuer’s configuration and checks that the provider accepts the client ID and secret. Nobody is signed in during the test.

## 2 bis. Or a SAML 2.0 connection

Your provider only speaks SAML (ADFS, Shibboleth, an older Okta…)? In SSO › Connection, choose **SAML 2.0** instead of OpenID Connect. The rules stay the same: verified domain, **Require SSO**, arrival as a Member without projects, leaving, bounded CLI token.

| To declare at the provider | Value |
| --- | --- |
| ACS (Assertion Consumer Service) | The **ACS (return)** address shown, HTTP-POST binding |
| Entity ID (or Audience) | The **Entity ID** shown; it is also the address of poad.io’s metadata |
| Identifier (NameID) | The e-mail address; otherwise an `email` (or `mail`) attribute |
| Signature | Assertions (or response) signed with RSA-SHA256; no encryption |

- **IdP metadata**: give their URL (read again at each test: a renewed certificate is picked up) or paste the XML.
- **Clock tolerance**: 0 to 600 seconds (120 by default) between the IdP clock and poad.io’s.
- poad.io checks every response: signature by a certificate of the metadata (SHA-1 refused), issuer, audience, recipient, original request, validity; a response already received is refused (replay).
- Sign-in always starts from poad.io (no sign-in started from the IdP portal).

**Test** reads the metadata again and checks that a signing certificate is valid. Switching from OIDC to SAML (or back) replaces the connection: SSO stays off until the next successful test.

## 3. Enable and enforce

**Enable** requires a verified domain and a successful test. The **Require SSO** option is checked by default:

- Addresses in the verified domains can only sign in through SSO. Password, Google, GitHub and magic link are refused, with a pointer to SSO.
- `poad login` (CLI) goes through the poad.io sign-in page, and therefore through SSO.
- On enabling, the sessions and CLI tokens of these addresses are revoked, except those of the person who enables it.

> **Break glass**: if the provider is down, an Owner can still sign in with a password. poad.io then sends them a link or a code by email. Every break-glass sign-in is recorded in the log.

**Session length**: 1, 4, 8, 12 (default), 24, 72 or 168 hours. After that, poad.io sends the person back to the provider to be checked again.

## 4. Sign in

1. On poad.io/login, choose **Enterprise SSO**.
2. Enter your work address.
3. You are sent to your provider, then come back signed in.

- **First sign-in**: the account is created and joins the organization with the Member role, with no project. An Admin then gives access (see [Team](https://docs.poad.io/0.93/en/equipe/)).
- **Existing account** with the same address: it is linked, nothing is duplicated.

## 5. Leavers

An account disabled at the provider can no longer get in: access ends at the latest when the session length runs out. To cut access right away, also remove the person in Members: the removal sticks, SSO does not bring them back (only a new invitation does). When SSO is required, a CLI token (`poad login`) expires after the SSO session length. SCIM provisioning is not available yet.

## 6. Log

Everything goes to the [log](https://docs.poad.io/0.93/en/journaux/): domain added, verified or lost; SSO configured, tested, enabled, required; successful or refused sign-ins; new arrivals; break-glass sign-ins. No secret ever appears there.

## 7. MCP

The `team_sso` tool returns the organization’s SSO state: domains, connection, enabled, required. Read-only.

## Provider guides

In every case, the redirect URI to declare is the callback URL shown on the SSO › Connection screen.

### Microsoft Entra ID

1. Microsoft Entra admin center › App registrations › New registration.
2. Redirect URI: **Web** platform, paste the callback URL.
3. Certificates & secrets › New client secret: copy the value (it is shown only once).
4. Token configuration › Add optional claim, ID token: add `email` and `xms_edov`.
5. In poad.io: issuer `https://login.microsoftonline.com/<tenant-id>/v2.0`, client ID = Application (client) ID.

### Okta

1. Okta Admin Console › Applications › Create App Integration: **OIDC - OpenID Connect**, type **Web Application**.
2. Sign-in redirect URIs: paste the callback URL. Assign the application to the relevant people or groups.
3. Copy the Client ID and the Client secret.
4. In poad.io: issuer `https://<domain>.okta.com`, or your authorization server’s address (for example `https://<domain>.okta.com/oauth2/default`).

### Google Workspace

1. In Google Cloud, in a project of your Workspace organization: set up the OAuth consent screen with the **Internal** user type.
2. Credentials › Create credentials › OAuth client ID, type **Web application**.
3. Authorized redirect URIs: paste the callback URL. Copy the client ID and client secret.
4. In poad.io: issuer `https://accounts.google.com`.

### Keycloak

1. In the realm: Clients › Create client, type **OpenID Connect**. **Client authentication** on (confidential client); in Authentication flow, **Standard flow** only.
2. Valid redirect URIs: paste the callback URL shown by poad.io. Web origins: `https://poad.io`.
3. Credentials tab: copy the Client secret.
4. In poad.io: issuer `https://<host>/realms/<realm>`, or `https://<host>/auth/realms/<realm>` on older hosts.
5. The user who tries has **Email verified** on and an address on a verified domain of the organization; otherwise their sign-in is refused.
6. **Test**, then **Enable**. On the first try, uncheck **Require SSO**: passwords keep working until everything is checked.

### Keycloak (SAML)

1. In the realm: Clients › Create client, type **SAML**; Client ID = poad.io’s **Entity ID**.
2. Valid redirect URIs and “Assertion Consumer Service POST Binding URL” = the **ACS** address.
3. Name ID format **email** (Force name ID format); Sign assertions on, Encrypt assertions off.
4. Metadata: `https://<host>/realms/<realm>/protocol/saml/descriptor`.

## Common errors

| Situation | Cause and fix |
| --- | --- |
| Domain not verified | The TXT record is not visible yet (DNS propagation) or its name or value differs. Check it, wait, then Verify again. |
| Address not verified at the provider | The provider does not vouch for the address (`email_verified` missing or false). Entra: add `xms_edov`; Keycloak: turn on Email verified. |
| Address outside the verified domains | The address returned by the provider is not in one of the organization’s verified domains. Verify that domain, or fix the address at the provider. |
| Test refused | The provider rejects the client ID or secret: expired, miscopied, or from another application. Enter a new one and test. |
| SAML: invalid signature | The IdP certificate changed: run **Test** again (URL) or paste the XML again. |
| SAML: assertion not yet valid / expired | Clocks drift: raise the clock tolerance. |
| SAML: unexpected audience or recipient | The Entity ID or ACS declared at the IdP are not the ones poad.io shows. |
| SAML: encrypted assertion | Turn off assertion encryption at the IdP (the signature is enough over HTTPS). |
| Another account than the one entered | You were already signed in at your provider with another account, which it returned without asking (refusal sso_account_mismatch). poad.io does send the address you entered (login_hint). Sign out of your provider or use a private window. |
