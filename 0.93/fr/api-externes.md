# API externes

> Appelle un service web par son nom depuis ton application, une fonction, un flow ou ton assistant, sans écrire de code serveur. La clé reste sur le serveur, jamais dans le navigateur.

*Ton application appelle meteo.previsions ; le serveur ajoute la clé et interroge le service.*

- call('meteo.previsions') — depuis l’application
- /functions/v1/_call — rôle et arguments vérifiés
- Sortie du projet — la clé est ajoutée ici
- Service web — réponse gardée

## Déclarer une API

1. Ouvre **API externes**, puis **Nouvelle**. Donne un espace (`meteo`) et l’adresse du service.
2. Dans **Réglages**, choisis la sécurité (jeton, en-tête, paramètre d’adresse, identifiant et mot de passe, ou aucune), puis saisis la clé : elle est gardée à l’abri et jamais relue. Choisis qui peut appeler : Membres (par défaut), Tous, ou des rôles.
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

Chaque API est un fichier `poad/apis/<espace>.ts`, versionné avec ton projet. L’écran l’écrit pour toi ; tu peux aussi l’écrire à la main dans **Code**. Il ne contient que le nom des secrets, jamais leur valeur.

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

> Chaque appel laisse une ligne dans les journaux (fonction, statut, durée, qui a appelé), jamais un argument, une réponse ni une clé : `poad logs api=meteo`.
