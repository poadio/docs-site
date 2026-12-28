# OAuth: authorizations and tokens

> Background token refresh, state and alerts, machine-to-machine connections (client_credentials).

An OAuth 2 connection keeps its tokens in the environment vault: poad refreshes them itself, never shows them, and warns you when an authorization is lost.

## Background refresh

Tokens are no longer refreshed only when a call goes out: every minute, poad refreshes in advance the project token that expires within 10 minutes, and any refresh token nearing its end of life when the provider renews it on each use (Airtable, Xero: 60 days). A connection left unused for weeks stays connected.

- **One refresh at a time**, even with several engine instances: the lock is in the database. A provider with rotating tokens (the old token is invalidated as soon as a new one is issued) never sees the same token twice.
- **Known end of life**: the one the provider returns (`refresh_expires_in`, `refresh_token_expires_in`), otherwise the one the connection type declares (`auth.refresh_token_ttl`, in seconds).
- **Fixed end of life** (Google with a consent screen in “Testing” mode: 7 days): a refresh does not extend it; the connection becomes “reauthorize soon” with the date.

## State of an authorization

| State | What happens | To do |
| --- | --- | --- |
| `ok` | Valid tokens, refreshed on their own. | Nothing. |
| `retrying` | The provider did not answer (outage, rate limit): retry in 1, 2, 4… minutes, one hour at most. The current token is still used. | Nothing, unless it lasts. |
| `expiring` | The provider does not extend the authorization. | Reauthorize before the date shown. |
| `dead` | The provider refuses (authorization withdrawn, `invalid_grant`): no call goes out any more, each call returns `egress_oauth_dead`. | Reauthorize the connection. |

In the console, External services shows at the top a banner for each dead or soon-expiring connection, with a link to it; the connection’s “OAuth 2 authorization” card gives the state, the date of the last refresh and the end of validity. Per user, the console counts the users who must reconnect their account.

For assistants, the MCP tool `connection_list` returns `alerts` (dead or soon-expiring connections) and, per connection, `oauth.health` or `mcp.health`; never a token.

## In the logs

```bash
poad logs meta event=oauth_refreshed        # trigger: background ou use, rotated
poad logs meta event=oauth_refresh_failed   # reason, dead, retry_at
poad logs meta event=oauth_connection_dead  # une seule fois par autorisation perdue
```

> No line contains a token, a code or a secret: only the connection name, the provider’s error code and dates.

## Machine to machine (client_credentials)

Some services do not ask a user for consent: the application identifies itself. The connection then has no “Authorize” button and no callback address; poad asks the provider for the token with the connection values, keeps it in the vault and asks for a new one before it ends, once for all instances. “Test” gets one right away.

| Service | Type and mode | Specifics |
| --- | --- | --- |
| PISTE (Légifrance, Judilibre…) | `piste`, Production and Sandbox modes | “Test” gets a token. |
| Microsoft Graph, application permissions | `microsoft365`, Application (no user) mode | Specific tenant, admin consent; checked products do not apply. |
| Sellsy | `sellsy` | “Personal” API client, JSON request. |
| Zoom | `zoom` | Server-to-Server OAuth app, account ID. |

For another service, a project connection type (`poad/connections/types`) describes the request:

```yaml
auth:
  type: oauth2
  grant: client_credentials      # ou jwt_bearer
  token_url: https://login.example.com/oauth/token
  client_auth: basic             # body (défaut), basic, private_key_jwt
  grant_type: account_credentials  # si ce n'est pas client_credentials
  token_params: { account_id: '{{account_id}}' }
  token_format: json             # form (défaut) ou json
  scopes: [read]
```

With `client_auth: private_key_jwt`, poad signs a JWT assertion (RS256 or ES256, 5 minutes) with the private key of the secret field `private_key`; `key_id` and `x5t` give the headers the provider expects (Microsoft: certificate thumbprint). A refusal by the provider returns `egress_oauth_token_refused`: fix the values, the connection is never “dead”.

```bash
poad logs meta event=oauth_token_issued
poad logs meta event=oauth_token_failed
```

## Token or OAuth, your choice

Asana, Typeform, Webflow, Acuity Scheduling, MeisterTask, SurveyMonkey, TickTick and Webex (bot token) also accept a personal token: when creating the connection, choose “Token” to paste it without declaring an OAuth application. Airtable, Linear, Jira and Confluence also offer their official MCP server (“Connect with …”), like Notion.

> Before going to production: a connection on poad’s development OAuth keys blocks the deployment; the production checks say so when you merge, approve or push (Delivery › Git).
