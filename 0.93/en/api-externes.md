# External APIs

> Call a web service by name from your app, a function, a flow or your assistant, without writing server code. The key stays on the server, never in the browser.

*Your app calls meteo.previsions; the server adds the key and queries the service.*

- call('meteo.previsions') — from the app
- /functions/v1/_call — role and arguments checked
- Project egress — the key is added here
- Web service — response kept

## Declare an API

1. Open **External APIs**, then **New**. Give a namespace (`meteo`) and the service address.
2. In **Settings**, pick the security (token, header, URL parameter, login and password, or none), then type the key: it is stored safely and never read back. Choose who can call: Members (default), Everyone, or roles.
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

Each API is a file `poad/apis/<namespace>.ts`, versioned with your project. The screen writes it for you; you can also write it by hand in **Code**. It only holds the names of the secrets, never their values.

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

> Every call leaves a line in the logs (function, status, duration, who called), never an argument, a response or a key: `poad logs api=meteo`.
