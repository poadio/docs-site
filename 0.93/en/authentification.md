# Authentication

> Your users sign up and sign in with a password, a magic link, or a provider such as Keycloak or GitHub. Once signed in, each of their calls carries their identity.

*Signing in gives a token. The client attaches it to every call and renews it on its own.*

- Sign-in — password, link, OAuth
- Auth service — checks, creates the session
- Token — ID, role, application roles
- Your data — auth.uid() in the rules

## Sign up and sign in

```typescript
await poad.auth.signUp({ email, password });
const { data, error } = await poad.auth.signInWithPassword({ email, password });
if (error) console.log(error.code);          // invalid_credentials, weak_password…

await poad.auth.signInWithOtp({ email });    // magic link or code
await poad.auth.signInWithOAuth({ provider: 'keycloak' });
await poad.auth.signOut();
```

After sign-up, the session stays empty until the email address is confirmed. A rejected password gives `weak_password`, with the reason in `error.reasons`.

## Track the session

```typescript
poad.auth.onChange((event, session) => {
  // INITIAL_SESSION, SIGNED_IN, SIGNED_OUT, TOKEN_REFRESHED, PASSWORD_RECOVERY…
});
await poad.auth.ready();        // session restored, link return handled
poad.auth.user;                 // the current user, or null
```

- The token is renewed one minute before it expires, and when you come back to the tab.
- The session is shared across browser tabs.
- A network outage doesn’t sign you out: the client retries.
- `signOut()` closes only the current session. `signOut({ scope: 'global' })` closes all of them.

## Sessions and branches

A token is only valid for the branch that issued it: anywhere else, it gets a 401 error `token_other_branch`. After a branch change, the poad client renews the session once, on its own, then replays the request.

If the session does not exist in this branch, it is closed: `poad.auth.onChange((event, session, info) => …)` receives `SIGNED_OUT` with `info.reason === 'other_branch'`. Then show “Sign in again”.

```typescript
poad.auth.onChange((event, session, info) => {
  if (event === 'SIGNED_OUT' && info?.reason === 'other_branch') {
    alert('Sign in again');   // the session does not exist in this branch
  }
});
```

The anon and service keys do not change.

## Roles

A token carries a technical role, `authenticated` for a signed-in user, and possibly your application’s roles, copied from your identity provider into `app_metadata.roles`.

```sql
-- In an RLS policy or a SQL function: admins only
(auth.jwt() -> 'app_metadata' -> 'roles') ? 'admin'
```

The same roles decide who can start a flow from an application.

## Two-factor authentication

```typescript
await poad.auth.mfa.enroll();                                 // returns what you need to display the QR code
await poad.auth.mfa.challengeAndVerify({ factorId, code });   // the user's six-digit code
await poad.auth.mfa.listFactors();
```

To require two-factor authentication on a table, a policy tests `(auth.jwt() ->> 'aal') = 'aal2'`.

## Default sign-up settings

A new project is born closed: anonymous sign-in off, the address must be confirmed before the first session. Sign-up stays open: that is the application’s choice (Users › Security).

|  | Local (`poad start`) | Hosted project |
| --- | --- | --- |
| Anonymous sign-in | off | off |
| Address confirmation | required; the message arrives in Mailpit (confirmed automatically only when the engine has no way to send) | required |
| Console warning | anonymous sign-in on | anonymous sign-in on, automatic confirmation |

> **Hosted project: authentication emails go out**
> Without your own SMTP server, sign-up confirmation, invitation, password recovery, magic link and address change go out through poad.io to any address, under a daily quota (see below). For your own domain or more volume, connect your SMTP server (Automation › External services, usage `auth.smtp`): it keeps priority.

An existing project keeps its settings: nothing is closed automatically. If it leaves anonymous sign-in on, or (hosted) sign-up without confirmation, Home and the Users › Security screen warn about it and offer to close it in one click. The same verdict is given to the MCP (`auth_security_check`) and by `poad info`.

An invitation takes over an account whose address nobody has proven (sign-up never confirmed, or confirmed automatically): someone may have reserved the address before you, and only the real owner receives the link. An account whose address is proven is never taken over: the invitation answers `email_exists`.

## Emails in local development

In development, no email is actually sent: they arrive in Mailpit, whose address is shown by `poad start`. You edit the email texts in the Email templates screen. To know for sure whether an email really leaves, read `auth_emails` in the authentication settings (`reach_recipients`: yes or no, and the reason); an invitation sent by the administration or the MCP returns `email_delivery` (`captured` via `mailpit` locally). The first line of the Emails screen says it too, and the log sink carries `event=email_captured` when nothing left.

## Keycloak in local development

To try signing in through an OpenID Connect provider without an external account, poad runs a test Keycloak on your machine, with its accounts (`alice`, `bob`, in `poad/keycloak.json`). It is off by default and starts on demand: in the console, Users › Providers › **Local Keycloak** › Enable. The next `poad start` starts it (first time: about twenty seconds) and registers the `keycloak` provider; `poad run kc` starts it right away, without restarting the project.

```bash
poad start          # the Keycloak provider is enabled: Keycloak starts
poad run kc         # right away, project running
poad stop kc        # stops it and removes the provider
poad logs cli event=keycloak_on_demand
```

`autostart` in the `[keycloak]` section of `poad/config.toml` wins: `true` starts it at every start, `false` never, even with the provider enabled.

## Emails of a hosted project

A project hosted on poad.io sends its authentication emails with nothing to set up: they go out through the poad.io sending service, with your email templates, from a poad.io address that carries the project name. Emails › Sending shows “Sent by poad.io (quota: N/day)”.

- **Daily quota**: a number of authentication emails over a rolling 24 hours, depending on the project plan (100 on Starter). Beyond it, the API answers 429 `email_quota_exceeded` and the console shows it.
- **Against abuse**: at most 3 emails per hour to the same address, and 10 per hour from the same connection (except administration, for invitations): 429 `over_email_send_rate_limit`.
- **Reply-to address**: setting Users › Security › Reply-to address (`mailer_reply_to`).
- **Test addresses** (`example.com`, `.test`, `.invalid`…): kept in the test inbox, never sent.
- **Other emails** (`poad.mail.send` from a function, a flow step) do not change: test inbox, or your address only.

Each send leaves a line in the logs (`poad logs auth event=auth_mail_sent`), without the address in clear nor the link; a send refused by the quota leaves `auth_mail_quota_reached`. The MCP gives the same state in `auth_get_settings` and `auth_security_check`.

## Authentication secrets

The hooks secret, the CAPTCHA key (**Users › Security**) and the secrets of sign-in providers (**Users › Providers**) are secret variables of **Settings › Variables**, referenced as `{{ vars.NAME }}`. A value written in clear is refused: **Store** creates the variable and puts the reference in its place. On a version upgrade, poad moves the former secrets on its own into `AUTH_HOOK_SECRET`, `AUTH_CAPTCHA_SECRET` and `AUTH_<PROVIDER>_<KEY>`.

The SMTP password goes through a connection. On the command line, `poad setup` asks for it hidden, or reads it from standard input with `--smtp-pass-stdin`; never as an argument. See [Variables and connections](https://docs.poad.io/0.93/en/variables-et-credentials/).

## In the console

- Users › Accounts
- Users › Providers
- Emails › Templates
- Users › Security
