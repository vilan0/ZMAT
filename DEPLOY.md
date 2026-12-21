# Deploying ZMAT

## Current status

**ZMAT is not deployed.** There is no public URL.

What exists today is a development sandbox: the app is built and run on demand inside this environment and served through a preview link that is gated by a traffic-access token. That link is ephemeral — it changes when the sandbox restarts — and is not suitable for sharing with sellers or buyers. Nothing has been pushed to Vercel, Render, Fly, Railway, or any other host, and no domain is configured.

This document covers what is required to make it publicly available.

---

## 1. What you need before deploying

| Requirement | Notes |
| --- | --- |
| Managed PostgreSQL | Neon, Supabase, RDS, or similar. Provides the connection string for `DATABASE_URL`. |
| Public HTTPS origin | Set as `APP_URL`. Used for the Paystack callback and social-sharing metadata. |
| Paystack account | Only if you want online payments. Not required to launch with direct-arrangement checkout. |
| Domain (optional) | Point it at your host; then set `APP_URL` to it. |

## 2. Environment variables

| Variable | Required | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | Yes | Postgres connection string. |
| `APP_URL` | For payments | Public origin, e.g. `https://zmat.example`. Enables Paystack checkout and Open Graph/Twitter metadata. |
| `PAYSTACK_SECRET_KEY` | For payments | Server-only Paystack secret key (`sk_test_…` or `sk_live_…`). |
| `PAYSTACK_WEBHOOK_SECRET` | Recommended | Paystack webhook signing secret (`whsec_…`). |
| `PAYSTACK_WEBHOOK_SECRET_PREVIOUS` | Optional | Only during webhook secret rotation. |
| `PGPOOL_MAX` | Optional | Max Postgres connections per server instance. Defaults to `1` on serverless hosts and `10` elsewhere. |
| `S3_BUCKET_NAME` | For images | Neon Object Storage bucket. The only non-standard `AWS_*` name Neon does not set for you. |

Never commit real secrets. `.env` is excluded from the Docker build by `.dockerignore`.

## 2b. Free tiers — what is actually free for a marketplace

Researched December 2026. Verify before committing; providers change terms often.

**The uncomfortable finding first: Vercel's free tier does not permit ZMAT.**

Vercel's Hobby plan is free but restricted to **non-commercial personal use**. Its fair-use guidelines name "any method of requesting or processing payment from visitors of the site" and "advertising the sale of a product or service" as commercial — an online marketplace with checkout is squarely in that category. Vercel's terms let them disable Hobby deployments "with or without notice", and breaches surface to visitors as `503 DEPLOYMENT_PAUSED`. ZMAT on Hobby would be a terms violation, not a loophole. Commercial use requires Vercel Pro at **$20/month**.

**Options that are genuinely free and permit commercial use:**

| | Host (free) | Database (free) | Caveats |
| --- | --- | --- | --- |
| **Recommended** | Netlify | Neon | Netlify's free tier permits commercial sites; 100 GB bandwidth/mo, 300 build minutes. Neon Free: no credit card, permanent. |
| Truly free forever | Oracle Cloud "Always Free" (ARM VM, 4 OCPU / 24 GB RAM) | Neon, or Postgres in the same VM | Commercial use allowed, no usage caps, runs the included `Dockerfile`. Needs a credit card and the most setup. |
| Avoid for ZMAT | Vercel Hobby | Neon | Commercial use not permitted. Only correct if you pay for Pro. |
| Avoid | Render | Render | Web service sleeps after ~15 min idle (slow first request); free Postgres expires after ~30 days. |
| Avoid | Railway | Railway | Trial credit only; no permanent free tier. |
| Avoid | Fly.io | — | No longer free for new accounts; requires a payment method. |

**The blocker that matters more than the host: database storage.**

Neon Free gives **1 GB of Postgres storage per project**. ZMAT currently stores product photos as base64 text inside Postgres, and base64 inflates each file by ~33% — a 3 MB photo becomes ~4 MB of row data. That means roughly **250 photos before inserts start failing**. Exceeding the cap does not delete data, but every write (new products, orders, inventory updates) errors out until space is freed. For a marketplace, that is a few weeks of real use, not a scaling concern for later.

This is now handled: ZMAT stores product photos in **Neon Object Storage** (5 GB per project on Free, S3-compatible, included on every plan) and keeps only a short object reference in Postgres. Set `S3_BUCKET_NAME` plus the four `AWS_*` variables from `SETUP.md` and uploads go to object storage. If those variables are absent, ZMAT falls back to storing images in Postgres, so set them before launch.

Note that Neon Object Storage has no CDN or edge cache, and on the Free plan it shares the project's 5 GB monthly transfer allowance with Postgres. That is roughly 25,000 image views per month at a typical photo size — fine to launch, but the first thing to move off free tiers if traffic grows.

## 3. Option A — Vercel (paid for ZMAT)

Vercel detects Next.js automatically, so no `vercel.json` is needed and the default build (`npm run build`) and start (`npm start`) commands work as-is. Adding a hand-written `vercel.json` risks breaking that zero-config detection, so none is included.

### 3a. Create the database first

Vercel does not include Postgres. Use Neon, Supabase, or Vercel Postgres and copy the **pooled** connection string (Neon's host contains `-pooler`). The pooled endpoint matters here, because each serverless function instance holds its own Postgres connection and ZMAT caps its pool at 1 on Vercel.

```bash
DATABASE_URL="<pooled connection string>"
APP_URL="<public origin, e.g. https://zmat.vercel.app>"
```

### 3b. Push to GitHub

Vercel's git integration is the recommended flow because every push gets a preview deployment.

```bash
git init && git add -A && git commit -m "ZMAT marketplace"
git remote add origin git@github.com:<you>/zmat.git
git push -u origin main
```

`.gitignore` is in place and excludes `.env`, so real secrets cannot reach GitHub. Commit `.env.example` as the template.

### 3c. Deploy

Either import the repo at vercel.com/new, or use the CLI:

```bash
npx vercel login          # opens a browser; requires your own Vercel account
npx vercel link           # associate the repo with a Vercel project
npx vercel env add DATABASE_URL production
npx vercel env add APP_URL production
# only if enabling online payments:
npx vercel env add PAYSTACK_SECRET_KEY production
npx vercel env add PAYSTACK_WEBHOOK_SECRET production
npx vercel deploy --prod
```

Run `npx drizzle-kit push` once against the production `DATABASE_URL` (section 5), then register the webhook from section 6.

### 3d. Why this cannot be done on your behalf

A deployment needs a Vercel account, and creating one requires an email or GitHub login that only you control. There is no authenticated session here — the CLI is logged out, no `VERCEL_TOKEN` is set, and this sandbox is not a git repository. Once you have run `npx vercel login` (or supplied a token), the commands above take about a minute.

## 4. Option B — Docker (Render, Fly, Railway, or a VPS)

```bash
docker build -t zmat .
docker run -d -p 3000:3000 --env-file .env.production zmat
```

The image runs as a non-root user, listens on `PORT` (default `3000`), and ships a built-in `HEALTHCHECK` against `/api/health`. On platforms that manage TLS and routing for you, publish port 3000 and let the platform terminate HTTPS.

## 5. One-time database setup

After the first deploy, create the tables:

```bash
# Use the DIRECT (non-pooled) string: its hostname has no "-pooler".
DATABASE_URL="<direct-connection-string>" npx drizzle-kit push
```

This is idempotent for an existing schema. There are no seed or demo records — shops and products are created only through the app.

## 6. Post-deploy checklist

- [ ] `GET /api/health` returns `{"ok":true}`
- [ ] `npx drizzle-kit push` completed against production
- [ ] `DATABASE_URL` points at a database dedicated to ZMAT, not one holding other apps' data
- [ ] `S3_BUCKET_NAME` and the four `AWS_*` variables are set, so images go to object storage
- [ ] A seller account can be created and a product with a photo published
- [ ] `APP_URL` is the real public origin (so Paystack redirects and share previews work)
- [ ] Paystack webhook URL registered: `https://<your-domain>/api/paystack/webhook`
- [ ] A test-mode payment completes and the order is marked paid
- [ ] `PAYSTACK_SETUP.md` reviewed end to end

## 7. Known limitations — resolve these before a public launch

Be upfront with sellers about these; several are material at scale.

1. **Images fall back to Postgres when object storage is unset.** With `S3_BUCKET_NAME` and the `AWS_*` variables configured, photos go to Neon Object Storage and Postgres holds only a reference. Without them, uploads are stored as base64 `text` on the product row, which bloats the database — roughly 250 photos before a 1 GB Postgres allowance fills. Set the variables before launch.
2. **No transactional email.** Order confirmations, shipping notices, and payout receipts are not sent. Sellers and buyers must rely on the in-app dashboard.
3. **No refunds or cancellation automation.** Paystack orders cannot be refunded or cancelled from ZMAT; refunds must be issued in the Paystack dashboard. Direct-arrangement orders can be cancelled manually with stock restored.
4. **Shipping and taxes are not calculated.** Order totals are item subtotals only. Sellers state shipping in their shop policies and settle it directly with buyers.
5. **Limited abuse protection.** Sign-in throttling exists, but there is no general rate limiting, CAPTCHA, image moderation, or seller verification. Add these before open registration.
6. **No backups or observability configured.** Set up database backups, error tracking, and uptime monitoring at the host.
7. **Test-mode orders are real rows.** Test payments create genuine orders and reserve inventory, and are labelled `TEST ·`. Never fulfil them; use a separate database for testing.
8. **Single currency per bag.** Paystack checkout requires every shop in a bag to share one supported currency (NGN or GHS). Mixed-currency bags must use direct arrangement.

## 8. Cost reality check

ZMAT charges sellers nothing to open a shop and takes no commission. The only payment cost is Paystack's own processing fee, which Paystack allocates proportionally to sellers. Hosting, database, bandwidth, and object storage are your operating costs.
