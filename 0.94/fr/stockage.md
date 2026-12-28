# Stockage

> Les fichiers de ton application (documents, images, exports) sont rangés dans des buckets. Comme pour les tables, ce sont des règles qui disent qui peut lire ou déposer un fichier.

*Un bucket public se lit par une simple adresse. Un bucket privé demande le jeton, ou une adresse signée.*

- Fichier — depuis l’application
- Bucket — documents, avatars…
- Règles — qui lit, qui dépose
- Adresse — publique ou signée

## Déposer et lire

```typescript
const docs = poad.storage.from('documents');

await docs.upload(`${uid}/note.pdf`, file, { upsert: true });
const { data: fichiers } = await docs.list(`${uid}/`);
const { data: blob } = await docs.download(`${uid}/note.pdf`);
await docs.remove([`${uid}/note.pdf`]);
```

Sans `upsert`, déposer un fichier qui existe déjà est refusé. Ranger les fichiers sous l’identifiant de l’utilisateur (`uid/…`) rend les règles simples à écrire : chacun son dossier.

## Partager un fichier

```typescript
// Bucket privé : une adresse valable 60 secondes, lisible sans jeton
const { data } = await docs.createSignedUrl(`${uid}/note.pdf`, 60);

// Bucket public : une adresse fixe, sans appel réseau
poad.storage.from('avatars').getPublicUrl(`${uid}/avatar.png`).data.publicUrl;
```

## Régler les droits

Les droits sont des politiques RLS sur `storage.objects` et `storage.buckets`, écrites comme celles de tes tables. Un bucket se crée et se rend public ou privé depuis l’écran Fichiers.

> **Public veut dire lisible par tous**
> Dans un bucket public, toute personne qui connaît l’adresse d’un fichier peut le lire. Déposer ou supprimer reste soumis aux règles.

## Dans la console

- Stockage › Fichiers
