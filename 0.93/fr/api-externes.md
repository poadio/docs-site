# API externes

> Appelle un service web par son nom depuis ton application, une fonction, un flow ou ton assistant, sans écrire de code serveur. La clé est une variable secrète ou une connexion, posée par le serveur, jamais dans le navigateur.

*Ton application appelle meteo.previsions ; le serveur ajoute la clé et interroge le service.*

- call('meteo.previsions') — depuis l’application
- /functions/v1/_call — rôle et arguments vérifiés
- Sortie du projet — la clé est ajoutée ici
- Service web — réponse gardée

## Déclarer une API

1. Ouvre **API › API externes**, puis **Nouvelle**. Donne un espace (`meteo`) et l’adresse du service.
2. Dans **Réglages**, choisis la sécurité : **Jeton**, **En-tête**, **Paramètre**, **Identifiant** (utilisateur et mot de passe), **Login**, **Connexion** ou **Aucune**. La clé est une variable du projet, choisie dans la liste (**Créer** si elle n’existe pas) : jamais écrite dans l’API. Choisis qui peut appeler : Membres (par défaut), Tous, ou des rôles.
3. Dans **Fonctions**, ajoute ce que tu veux appeler : méthode, route (`/alerts/{zone}` crée l’argument `zone`), arguments, partie de la réponse à garder, cache.
4. **Tester** fait un vrai appel et montre la réponse et la durée.
5. **Appeler** te donne le code prêt à copier.

## L’appeler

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

Une fonction ou un flow l’appelle de la même façon, par son nom. Les arguments sont vérifiés avant de partir : un argument manquant ou du mauvais type est refusé avec son nom.

## Le fichier

Chaque API est un fichier `poad/apis/<espace>.ts`, versionné avec ton projet. L’écran l’écrit pour toi ; tu peux aussi l’écrire à la main dans **Code**. Il ne contient que le nom des variables, jamais leur valeur.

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

## La clé du service

Si le service a un connecteur au catalogue (OVH, Todoist…), crée une connexion dans **Automatisation › Services externes**, puis choisis la sécurité **Connexion** : l’API prend l’authentification de cette connexion, si elle donne sa clé à l’hôte de l’adresse de base. Sinon, range chaque clé dans une variable **Secret** de **Réglages › Variables** (voir [Variables et connexions](https://docs.poad.io/0.93/fr/variables-et-credentials/)), et la sécurité de l’API nomme cette variable.

- `{{ vars.NOM }}` s’écrit dans l’adresse de base, les valeurs par défaut des arguments, les en-têtes et le corps du login. Le serveur le remplace à l’appel ; la valeur ne va jamais au navigateur ni dans un journal. Une valeur donnée par l’appelant n’est jamais lue comme une référence.
- L’écran a un éditeur d’en-têtes : une ligne par en-tête, son nom et sa valeur. La valeur peut être `{{ vars.X }}` ; un secret écrit en clair y est refusé.
- Une variable absente : l’appel est refusé avant de partir (`egress_credential_empty`, avec le nom de la variable).
- Une clé écrite en clair (une valeur par défaut, un en-tête, un champ du login qui ressemble à une clé) est refusée à l’enregistrement (`api_plain_secret`), depuis la console, l’API ou le MCP. **Ranger** crée la variable secrète proposée, met `{{ vars.NOM }}` à la place et réenregistre.
- Les anciennes clés d’une API sont devenues des variables secrètes du même nom que dans sa sécurité (`api_secret_migrated`). Un nom déjà pris par une autre variable n’est jamais écrasé.

### Mode Login

Certains services donnent un jeton en échange d’une clé. Avec la sécurité **Login**, poad appelle la route de login côté serveur, lit le jeton dans la réponse et l’envoie ensuite en `Authorization: Bearer`. Il refait le login à l’expiration (`expires`, facultatif), ou une fois si le service répond 401. Le jeton reste en mémoire du serveur, jamais rendu, jamais dans un journal.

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

> Chaque appel laisse une ligne dans les journaux (fonction, statut, durée, qui a appelé), jamais un argument, une réponse ni une clé : `poad logs api=meteo`. Un login laisse une ligne `api_login` (réussi ou non, statut, durée), jamais le jeton ; une variable se suit par `poad logs variable=METEO_KEY`.
