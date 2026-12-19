# Storage

> Your application’s files (documents, images, exports) are stored in buckets. As with tables, rules decide who can read or upload a file.

*A public bucket is read through a plain URL. A private bucket requires the token, or a signed URL.*

- File — from the application
- Bucket — documents, avatars…
- Rules — who reads, who uploads
- URL — public or signed

## Upload and read

```typescript
const docs = poad.storage.from('documents');

await docs.upload(`${uid}/note.pdf`, file, { upsert: true });
const { data: fichiers } = await docs.list(`${uid}/`);
const { data: blob } = await docs.download(`${uid}/note.pdf`);
await docs.remove([`${uid}/note.pdf`]);
```

Without `upsert`, uploading a file that already exists is refused. Storing files under the user’s ID (`uid/…`) keeps the rules simple to write: one folder per user.

## Share a file

```typescript
// Private bucket: a URL valid for 60 seconds, readable without a token
const { data } = await docs.createSignedUrl(`${uid}/note.pdf`, 60);

// Public bucket: a fixed URL, no network call
poad.storage.from('avatars').getPublicUrl(`${uid}/avatar.png`).data.publicUrl;
```

## Set permissions

Permissions are RLS policies on `storage.objects` and `storage.buckets`, written like those of your tables. You create a bucket and make it public or private from the Files screen.

> **Public means readable by everyone**
> In a public bucket, anyone who knows a file’s URL can read it. Uploading and deleting are still subject to the rules.

## In the console

- Storage › Files
