# ZMAT setup: Neon database and object storage

This covers the two credentials ZMAT needs to run on a free tier, and how to give them to the app without exposing them in chat.

## Part 1 — Neon database URL

Neon requires **no credit card** for the Free plan and allows commercial use.

### Steps

1. Go to **neon.com** and sign up (GitHub or Google sign-in is fastest).
2. Create a project. Name it `zmat`. Region: pick the one nearest your buyers (Neon free tiers are not region-locked, unlike Google's).
3. In the project dashboard, click **Connect** in the left nav.
4. In the **Connect to your branch** modal, leave **Connection pooling ON** (it is on by default).
5. Copy the connection string. It will look like:

```
postgresql://alex:AbC123dEf@ep-cool-darkness-a1b2c3d4-pooler.us-east-2.aws.neon.tech/neondb?sslmode=require&channel_binding=require
```

### Which string to use where

| Use | Hostname | Why |
| --- | --- | --- |
| App runtime → `DATABASE_URL` | contains `-pooler` | Routes through Neon's PgBouncer. Serverless platforms open many short-lived connections; the pooler absorbs them. |
| Migrations → `DATABASE_URL_UNPOOLED` | no `-pooler` | `drizzle-kit push` and `pg_dump` need session-level features the pooler does not support. |

You need **two** env vars. Copy the string once with pooling on, then toggle pooling off and copy again.

### Two things that will silently break the app

- **Using the direct string for the app.** On a 0.25 CU compute, direct connections cap at 112. A burst of traffic gets "too many connections" errors. Always use `-pooler` for `DATABASE_URL`.
- **Running migrations through the pooler.** PgBouncer runs in transaction mode, so `SET`, `LISTEN/NOTIFY`, and session-level state do not work. Use the unpooled string for `drizzle-kit push`.

ZMAT already caps its client pool at 1 connection per instance on serverless platforms (`src/db/index.ts`), which is what Neon's serverless guide recommends.

## Part 2 — Neon Object Storage for product images

ZMAT stores product photos in Neon Object Storage rather than in Postgres, so they do not consume the 1 GB Postgres allowance. Object Storage is included with every Neon project on the Free plan (5 GB per project) and needs no AWS account, no IAM setup, and no credit card.

### What the credential gives you

Neon credentials carry scopes. A credential with `storage:write` can read, upload, and delete objects; one with only `storage:read` can never upload. ZMAT needs `storage:write`.

### Steps

1. Install the Neon CLI if you do not have it: `npm i -g neonctl`, then `neon auth`.
2. Link the project: `neon link` (run it in the repository root).
3. Create a bucket: `neon buckets create zmat-product-images`
4. Create a scoped credential: `neon credentials create --scope storage:read --scope storage:write --name zmat-app`
5. Pull the values into `.env`: `neon env pull`

`neon env pull` writes `AWS_ENDPOINT_URL_S3`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and `AWS_REGION`. ZMAT reads `S3_BUCKET_NAME` separately, so add that one yourself.

You can do all of this in the **Neon Console** instead: open the project, select a branch, open the **Object storage** tab, create a bucket, then create a credential under the credential settings. The Console shows the four AWS values to copy.

### Environment variables

| Variable | Value | Notes |
| --- | --- | --- |
| `S3_BUCKET_NAME` | `zmat-product-images` | Not written by `neon env pull`; add it. |
| `AWS_ENDPOINT_URL_S3` | your branch storage endpoint | Host looks like `br-....storage.c-10.us-east-1.aws.neon.tech`. |
| `AWS_ACCESS_KEY_ID` | the credential's `token_id` | Begins `nak_live_`. |
| `AWS_SECRET_ACCESS_KEY` | the credential's `s3_secret_access_key` | Begins `nsk_live_`. |
| `AWS_REGION` | `us-east-1` | Neon returns a region string; buckets are branch-scoped, not region-scoped. |

### Why ZMAT uses presigned URLs instead of a public bucket

A bucket created through the S3 API is **always private**, and bucket access level can only be set in the Neon Console or API — `PutBucketAcl` returns 501. ZMAT therefore serves every image through a short-lived presigned GET URL (one hour) issued by the product-image route, after checking that the product is active or that the viewer owns it.

This has a useful consequence: **draft products stay hidden**, which a public bucket could not guarantee. The trade-off is that image bytes come from your server as a 302 redirect rather than a permanent CDN URL. The redirect is cached for five minutes and the signed URL is valid for an hour, which is ample for a marketplace listing page.

If you want plain public URLs and better caching, create the bucket as `public_read` in the Console. ZMAT's presigned approach keeps working unchanged against a public bucket.

### Limits worth knowing

| Limit | Value |
| --- | --- |
| Free plan storage | 5 GB per project |
| Max object size, single request | 5 GiB |
| Egress | Counts toward the project's public network transfer allowance (5 GB/month on Free) |
| Regions | us-east-1, us-east-2, eu-central-1, ap-southeast-1 |
| CDN / edge caching | None — single region, no edge cache |

Postgres and Object Storage share the 5 GB monthly transfer allowance on Free. At roughly 200 KB per product photo, 5 GB is about 25,000 image views per month before you approach the transfer cap.

## How to supply credentials without pasting them into chat

Add environment variables in your host's dashboard, which keeps secrets out of this conversation entirely:

**Netlify:** Site configuration → Environment variables → Add a variable → paste value → scope to Production.

**Vercel:** Project → Settings → Environment Variables → paste key and value → select Environment → Save.

Add all of these yourself:

- `DATABASE_URL` (pooled Neon string)
- `APP_URL` (public origin)
- `S3_BUCKET_NAME`, `AWS_ENDPOINT_URL_S3`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`
- Optionally `DATABASE_URL_UNPOOLED` for reference during migrations

Then redeploy. I never need to see any of these values.

## Applying the schema

After `DATABASE_URL` is set, create ZMAT's tables once. Use the **direct (non-pooled)** string, because the pooled endpoint runs PgBouncer in transaction mode and does not support session-level features migrations need:

```bash
DATABASE_URL="postgresql://...@ep-....aws.neon.tech/zmat?sslmode=require" npx drizzle-kit push
```

`drizzle.config.ts` reads `DATABASE_URL` at runtime, so no file editing is needed.

### Important: use a dedicated database for ZMAT

Do **not** point ZMAT at a database that already contains other data. Drizzle Kit compares ZMAT's schema against whatever it finds and will propose changes to tables it does not recognise — against another application's tables that means data loss.

If your Neon project already has a database in use, create a separate one and use its name in the connection string. Neon's role has `CREATEDB` by default, so this can be done from any session:

```sql
CREATE DATABASE zmat;
```

Then use `.../zmat?sslmode=require` as `DATABASE_URL` for the app and migrations.

### Pooled vs direct — which is which

| | Hostname | Use for |
| --- | --- | --- |
| Pooled | contains `-pooler` | `DATABASE_URL` (app runtime) |
| Direct | no `-pooler` | migrations and `pg_dump` |
## Verifying it works

```bash
curl -s https://YOUR-DOMAIN/api/health      # expect {"ok":true}
```

Then, as a real test: create a shop, add a product with a photo, and confirm the photo renders. If it renders, the object storage variables are correct.

Reading the symptoms:

- **Site works, image request returns 404** — the object was never uploaded. Check that all four AWS variables plus `S3_BUCKET_NAME` are set on the running deployment.
- **403 `InvalidAccessKeyId`** — `AWS_ACCESS_KEY_ID` is wrong, revoked, or was created on a different branch.
- **403 `SignatureDoesNotMatch`** — `AWS_SECRET_ACCESS_KEY` is wrong. Rotate and re-set it.
- **403 `AccessDenied`** — the credential lacks `storage:write`.
- **Bucket not found** — the bucket does not exist on the branch the endpoint points at, or `S3_BUCKET_NAME` does not match.

If object storage is unreachable, ZMAT falls back to storing images in Postgres, so a working site with images that disappear after a deploy usually means the bucket variables are missing rather than broken.

## Rotating the storage credential

```bash
neon credentials rotate <token_id>
```

This mints a new secret while keeping the same `AWS_ACCESS_KEY_ID`, so only `AWS_SECRET_ACCESS_KEY` needs updating in your host. Alternatively create a new credential, update the variables, then revoke the old one with `neon credentials revoke <token_id>`. ZMAT reads credentials when a server instance starts, so a redeploy picks up the new value.
