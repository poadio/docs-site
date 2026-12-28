# Tests

> Tester la base, les fonctions et les flows du projet, en local comme sur poad.io, sans rien laisser derrière soi.

Les tests vivent dans `poad/tests`, à côté du reste du projet, et se lancent partout de la même façon : `poad test`, l’écran Tests de la console, l’outil `test_run` du MCP, la CI. Quatre sortes, qu’on mélange librement.

| Fichier | Sorte | Ce qu’il teste |
| --- | --- | --- |
| `*.steps.json` | steps | les droits et les données, étape par étape, sans code |
| `*.sql` | sql | la base : RLS, contraintes, fonctions SQL (pgTAP), dans une transaction annulée |
| `*.test.ts` | function | une fonction, dans son vrai moteur, avec `@poadio/test` |
| `*.flow.test.ts` | flow | le graphe d’un flow, déroulé à blanc |

## Tests en étapes

Dans la console, Tests › Nouveau test › **Étapes** : le test se construit comme un flow, de haut en bas. On prépare (un utilisateur), on fait (ajouter, modifier ou supprimer une ligne, appeler une fonction SQL), puis on vérifie (accepté ou refusé, lignes visibles, une valeur). Le départ « Droits d’une table » écrit tout seul un premier test : Alice ajoute une ligne, Bob et un visiteur ne la voient pas.

- Une valeur se reprend d’une étape précédente d’un clic : l’identifiant de la ligne ajoutée, celui de l’utilisateur, une date.
- Au lancement, chaque étape dit si elle a réussi ; celle qui échoue montre l’attendu et l’obtenu.
- Les lignes et les utilisateurs du test sont retirés à la fin.
- L’onglet Code montre la traduction. « Passer en code » transforme le test en `.test.ts` ; il ne s’ouvre plus en étapes ensuite.

```json
{
  "version": 1,
  "title": "Un objet déjà prêté est refusé",
  "steps": [
    {
      "id": "u_alice",
      "do": "user",
      "name": "alice"
    },
    {
      "id": "perceuse",
      "do": "insert",
      "as": "admin",
      "table": "objets",
      "values": {
        "nom": "Perceuse",
        "statut": "prêté"
      }
    },
    {
      "id": "pret",
      "do": "insert",
      "as": "alice",
      "table": "prets",
      "values": {
        "objet_id": "{{ steps.perceuse.id }}"
      }
    },
    {
      "id": "refus",
      "do": "outcome",
      "step": "pret",
      "expect": "refused",
      "message": "déjà prêté"
    }
  ]
}
```

> Un test en étapes qui écrit ne se lance jamais en production : joue-le en local ou sur un autre environnement.

## Tests SQL

Chaque fichier tourne dans une transaction annulée à la fin : rien n’est écrit. Les aides de poad créent des utilisateurs et changent de rôle : `create_user`, `act_as`, `act_as_anon`, `act_as_service`, `table_has_rls`, `function_not_exposed`…

```sql
-- poad/tests/rls/notes.sql
select create_user('alice');
select create_user('bob');
insert into public.notes (owner, body) values (user_id('alice'), 'note d''Alice');
select act_as('bob');
select is_empty('select * from public.notes', 'Bob ne voit pas la note d''Alice');
```

## Tests de fonctions

La fonction tourne pour de vrai, avec son middleware, ses variables et ses connexions. Tout appel sortant doit être simulé par `mock()` : sinon il est refusé et le cas échoue. Seule l’API du projet est jointe pour de vrai.

```typescript
// poad/tests/functions/fiche.test.ts
import { test, invoke, mock, expect, sql, db } from '@poadio/test';

test('la fiche vient de la base et de la météo simulée', async () => {
  const [a] = await sql`insert into public.auteur (nom) values (${'Alice'}) returning id`;
  await db.insert('public.livre', [{ titre: 'Un', auteur: a.id }]);
  mock('https://api.meteo.example/v1/*', { json: { temp: 12 } });
  const res = await invoke('fiche', { as: 'alice', query: { id: a.id } });
  expect(res).toHaveStatus(200);
});
```

- `sql`…`` prépare des données en `service_role` : chaque `${…}` devient un paramètre lié, jamais du texte collé.
- `db.insert`, `db.select`, `db.update`, `db.delete` (toujours avec un filtre) et `db.rpc` font la même chose sans SQL.
- Une option inconnue d’`invoke`, `runFlow`, `mock` ou `createUser` lève l’erreur « option inconnue », au lieu d’être ignorée.

> **Rien ne reste en base**
> Tout ce qu’un fichier de fonction ou de flow écrit est défait à sa fin : lignes écrites par l’API, par `sql` et `db`, utilisateurs de test, et les lignes que tes déclencheurs ont créées pour eux. Une ligne qui existait avant et que le test a modifiée n’est ni supprimée ni restaurée : elle est comptée. Ce qui ne peut pas être défait est listé dans les notes du résultat, table par table. Les fichiers du Stockage aussi : une ligne de `storage.objects` écrite par le test, ou un fichier envoyé par un utilisateur de test, est supprimée et son contenu retiré. Un fichier envoyé pendant le test avec la clé service n’est pas supprimé : il est signalé dans les notes (`RESTÉ en base : storage.objects`).

Les utilisateurs de test des fonctions ont une adresse à part (`alice@fn.test.poad.invalid`), distincte de celle des tests SQL.

### Une fonction comme étape de flow

`invoke(fn, { flow })` appelle la fonction comme une étape de flow : `flowStep()` n’est pas nul, et `files` sert les fichiers des étapes précédentes, sous la forme `étape/nom`. Les fichiers fournis ou déposés pendant un cas sont retirés à la fin de ce cas, même avec un `run` fixe : le cas suivant ne les voit pas. Pour partager des fichiers entre cas, dépose-les dans `beforeAll`.

```typescript
const res = await invoke('normaliser', {
  flow: { step: 'normaliser', files: { 'telecharger/source.csv': 'a;b\n1;2' } },
});
expect(flowFiles()['normaliser/resume.json']).toBeDefined();
```

## Tests de flows

`runFlow(nom, { input, mocks })` déroule le vrai graphe du flow, avec le code du moteur, à blanc : rien n’est enregistré, rien ne sort. Le résultat donne le chemin pris, l’entrée et la sortie de chaque étape, et les branches suivies (`if`, `onError`, `when: failed`). En cas d’échec, `r.error` désigne l’étape qui a arrêté le flow ; les échecs dépassés grâce à `onError: "continue"` sont listés à part dans `r.continued_errors` (`{ step, code, message }`), comme dans une vraie exécution (`continued_errors` de l’exécution, outil MCP `flow_get_run`).

```typescript
// poad/tests/flows/import-communes.flow.test.ts
import { test, runFlow, ok, fail, expect } from '@poadio/test';

test('le téléchargement échoue : on prévient', async () => {
  const r = await runFlow('import-communes', {
    input: { n: 42 },
    mocks: { telecharger: fail('HTTP 503', { code: 'http_error' }), prevenir: { sent: true } },
  });
  expect(r.status).toBe('failed');
  expect(r.path).toEqual(['recu', 'gros', 'telecharger', 'prevenir']);
  expect(r.step('prevenir').input).toMatchObject({ subject: 'Échec : telecharger' });
});
```

| Étape | À blanc |
| --- | --- |
| `if`, `switch`, `set`, `merge` | le code du moteur, tel quel |
| `function` | tourne dans le bac à sable du test, sauf si elle est simulée ; ses écritures sont défaites |
| `connector`, `action`, `email` | doit être simulée, sinon l’étape échoue (`not_mocked`) : rien ne part pendant un test |

Une simulation : une sortie, `ok(sortie, { files })`, `fail('message', { code })`, ou une fonction qui rend l’un d’eux.

### Qui lance le flow, quelle ligne le déclenche

Un flow lancé par une application lit `{{ trigger.caller.id }}`, un flow sur une table lit `{{ trigger.record.id }}`. À blanc, ce contexte se simule, avec la forme exacte que le moteur lui donne : `as` (qui lance le flow : un utilisateur de `createUser()`, `{ id, email, role, roles, claims }` ou `'anon'`), `record` et `old_record` (la ligne d’un déclencheur base, l’objet d’un déclencheur stockage), `event`, et `context` pour toute autre clé (en-têtes d’un webhook…).

```typescript
// Lancé par une application : qui lance le flow
const agent = await createUser('agent');
const r = await runFlow('evenement-export', { as: agent, input: { evenement_id: 12 }, mocks: { … } });
expect(r.step('controler').input).toMatchObject({ user: agent.id });

// Lancé par une ligne de table : la ligne
const d = await runFlow('televersement-decoder', { record: { id: 42 }, mocks: { decoder: { gis: false } } });
expect(d.simulated).toEqual({ user: false, record: true });
```

Sans rien donner, tu as un utilisateur connecté simulé et une ligne vide : une étape simulée n’échoue jamais faute de contexte (une référence absente y vaut `null`, et `step(nom).unresolved` la nomme). Comme en vrai, un déclencheur client refuse l’appelant que son `allow` ne couvre pas (`caller_refused`). Le résultat dit ce qui a été simulé (`simulated: { user, record }`), et le journal aussi (`test_flow_run` : `simulated_user`, `simulated_record`), sans jamais l’utilisateur ni la ligne.

## Lancer les tests

```bash
poad test                       # tout
poad test rls/*                 # un dossier, un motif
poad test --kind flow           # sql | function | flow | surface
poad test new flows/import-communes --kind flow
poad test --env recette --junit tests.xml
```

Dans la console, l’écran Tests filtre par sorte (SQL, Fonctions, Flows, Surface) et « Nouveau test » crée un fichier commenté de chaque sorte.

### Cas lents

Un cas (ou un fichier) au-delà du seuil `slow_ms` (réglage `[tests] slow_ms`, 1 000 ms par défaut) est signalé dans `slow`, sans jamais faire échouer le test. Seul compte le temps du code testé et de ses requêtes (`own_ms`) : la création des utilisateurs de test, le démarrage du bac à sable et le défaire des écritures sont exclus et détaillés dans `excluded`. Un cas lent reçoit le conseil sur les politiques RLS ; un fichier lent sans cas lent dit seulement où le temps se répartit (cas les plus longs, ou `beforeAll` / `afterAll`), sans accuser le RLS.

### Avec un assistant

- `test_run` lance les tests ; `background: true` rend un identifiant tout de suite, puis `test_run { id }` lit l’avancement et le résultat (utile depuis `run_code`).
- `test_file { skeleton: "function" | "flow" | "sql" }` donne le squelette commenté d’un nouveau fichier.
- La ressource `poad://types/poadio-test.d.ts` donne les types de `@poadio/test`.

## Journaux

Chaque exécution, fichier, cas en échec, préparation de données (`test_sql`), nettoyage (`test_writes_undone`) et flow déroulé (`test_flow_run`) a sa ligne, sans jamais une valeur : `poad logs test=functions/fiche.test.ts`. Vois [Journaux](https://docs.poad.io/0.94/fr/journaux/).
