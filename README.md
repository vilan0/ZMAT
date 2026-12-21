# ZMAT

A marketplace where independent sellers open a free shop, list real products, and take orders from buyers.

Built with Next.js (App Router), PostgreSQL, and Drizzle ORM. No demo or seed data — the catalogue starts empty and fills only with what real sellers upload.

## What's implemented

**For buyers**
- Marketplace with category filters, search, sorting, and pagination
- Product detail pages, per-seller themed storefronts (Studio / Clay / Coast)
- Persistent shopping bag, saved finds, multi-currency subtotals
- Checkout via Paystack (when enabled) or direct arrangement with the seller
- Bookmarkable order confirmation and payment-status pages

**For sellers**
- Free shop creation with name, story, policies, currency, and theme
- Product management with photo upload, pricing, inventory, and draft/active status
- Order management, payment verification, and test-mode safety guards
- Payout onboarding: bank verification and Paystack subaccount connection
- Shareable shop link and per-shop SEO metadata

## Documentation

| File | Purpose |
| --- | --- |
| [`DEPLOY.md`](./DEPLOY.md) | How to deploy, and current deployment status |
| [`PAYSTACK_SETUP.md`](./PAYSTACK_SETUP.md) | Enabling online payments |
| [`.env.example`](./.env.example) | Environment variables |

## Local development

```bash
npm install
cp .env.example .env        # then set DATABASE_URL
npx drizzle-kit push        # create tables
npm run dev
```

Health check: `GET /api/health` returns `{"ok":true}`.

## Database

Postgres is accessed through Drizzle ORM (`src/db/schema.ts`). Apply schema changes with `npx drizzle-kit push`.

## Known limitations

See [`DEPLOY.md`](./DEPLOY.md) for the full list before launching publicly.
