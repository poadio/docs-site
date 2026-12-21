# External APIs

> Call a web service by name from your app, a function, a flow or your assistant, without writing server code. The key is a secret variable or a connection, set by the server, never in the browser.

*Your app calls meteo.previsions; the server adds the key and queries the service.*

- call('meteo.previsions') — from the app
- /functions/v1/_call — role and arguments checked
- Project egress — the key is added here
- Web service — response kept

## Declare an API

1. Open **API › External APIs**, then **New**. Give a namespace (`meteo`) and the service address.
2. In **Settings**, pick the security: **Token**, **Header**, **Parameter**, **ID** (user and password), **Login**, **Connection** or **None**. The key is a project variable, picked from the list (**Create** if it does not exist): never written in the API. Choose who can call: Members (default), All, or roles.
3. In **Functions**, add what you want to call: method, route (`/alerts/{zone}` creates the `zone` argument), arguments, the part of the response to keep, cache.
4. **Test** makes a real call and shows the response and how long it took.
5. **Call** gives you the code, ready to copy.

## Call it

```typescript
const r = await call('meteo.previsions', { q: 'Lyon' });
```

```json
{
  "call": "meteo.previsions",
  "args": { "q": "Lyon" },
  "result": "meteo.liste"
}
```

```shell
poad callable call meteo.previsions '{"q":"Lyon"}'
poad logs api=meteo
```

A function or a flow calls it the same way, by name. The arguments are checked before leaving: a missing argument or one of the wrong type is refused, with its name.

## The file

Each API is a file `poad/apis/<namespace>.ts`, versioned with your project. The screen writes it for you; you can also write it by hand in **Code**. It only holds the names of the variables, never their values.

```typescript
import { api, bearer, get, post, t } from 'poad:api';

export default api({
  namespace: 'meteo',
  baseUrl: 'https://api.openweathermap.org/data/2.5',
  security: bearer('METEO_KEY'),
  functions: {
    previsions: get('/forecast', {
      query: { q: t.string(), units: t.string().default('metric') },
      result: 'list',
    }),
    creerAlerte: post('/alerts/{zone}', {
      params: { zone: t.string() },
      body: { seuil: t.number() },
      access: ['admin'],
    }),
  },
});
```

## The service key

If the service has a connector in the catalog (OVH, Todoist…), create a connection in **Automation › External services**, then pick the **Connection** security: the API takes that connection’s authentication, if it gives its key to the host of the base address. Otherwise, put each key in a **Secret** variable of **Settings › Variables** (see [Variables and connections](https://docs.poad.io/0.93/en/variables-et-credentials/)), and the API security names that variable.

- `{{ vars.NAME }}` can be written in the base address, the default values of arguments, the headers and the login body. The server replaces it at call time; the value never goes to the browser or into a log. A value given by the caller is never read as a reference.
- The screen has a headers editor: one row per header, its name and its value. The value can be `{{ vars.X }}`; a secret written in clear there is refused.
- A missing variable: the call is refused before it leaves (`egress_credential_empty`, with the variable’s name).
- A key written in clear (a default value, a header, a login field that looks like a key) is refused on save (`api_plain_secret`), from the console, the API or the MCP. **Store** creates the suggested secret variable, puts `{{ vars.NAME }}` in its place and saves again.
- The former keys of an API became secret variables with the same name as in its security (`api_secret_migrated`). A name already taken by another variable is never overwritten.

### Login mode

Some services give a token in exchange for a key. With the **Login** security, poad calls the login route on the server, reads the token in the response and then sends it as `Authorization: Bearer`. It logs in again on expiry (`expires`, optional), or once if the service answers 401. The token stays in the server’s memory, never returned, never in a log.

```typescript
import { api, login, get, t } from 'poad:api';

export default api({
  namespace: 'tvdb',
  baseUrl: 'https://api4.thetvdb.com/v4',
  security: login({ route: '/login', method: 'POST', body: { apikey: '{{ vars.TVDB_KEY }}' }, token: 'data.token', expires: '30d' }),
  functions: {
    serie: get('/series/{id}', { params: { id: t.string() }, result: 'data' }),
  },
});
```

> Every call leaves a line in the logs (function, status, duration, who called), never an argument, a response or a key: `poad logs api=meteo`. A login leaves an `api_login` line (success or not, status, duration), never the token; a variable is followed with `poad logs variable=METEO_KEY`.
