# ZMAT — Complete Source Code

_Generated 2026-12-21 · Next.js 16 / React 19 / TypeScript / PostgreSQL 18 + Drizzle ORM / Neon Object Storage_


---


## 1. DATABASE — PostgreSQL schema (DDL)

Dumped from the live database with `pg_dump`. Maintained in TypeScript (§5) and applied with `drizzle-kit push`.


```sql
CREATE TABLE public.auth_throttle (
    identifier text NOT NULL,
    attempts integer DEFAULT 0 NOT NULL,
    expires_at timestamp with time zone NOT NULL
);



CREATE TABLE public.order_items (
    id uuid DEFAULT gen_random_uuid() NOT NULL,
    order_id uuid NOT NULL,
    product_id uuid,
    product_name text NOT NULL,
    unit_price_cents integer NOT NULL,
    quantity integer NOT NULL
);



CREATE TABLE public.orders (
    id uuid DEFAULT gen_random_uuid() NOT NULL,
    store_id uuid NOT NULL,
    buyer_name text NOT NULL,
    buyer_email text NOT NULL,
    address text NOT NULL,
    city text NOT NULL,
    postal_code text NOT NULL,
    country text NOT NULL,
    note text DEFAULT ''::text NOT NULL,
    subtotal_cents bigint NOT NULL,
    status text DEFAULT 'pending'::text NOT NULL,
    payment_status text DEFAULT 'unpaid'::text NOT NULL,
    created_at timestamp with time zone DEFAULT now() NOT NULL,
    currency text DEFAULT 'USD'::text NOT NULL,
    payment_provider text DEFAULT 'manual'::text NOT NULL,
    payment_id uuid
);



CREATE TABLE public.payments (
    id uuid DEFAULT gen_random_uuid() NOT NULL,
    reference text NOT NULL,
    amount_cents bigint NOT NULL,
    currency text NOT NULL,
    mode text NOT NULL,
    status text DEFAULT 'initializing'::text NOT NULL,
    created_at timestamp with time zone DEFAULT now() NOT NULL,
    updated_at timestamp with time zone DEFAULT now() NOT NULL
);



CREATE TABLE public.products (
    id uuid DEFAULT gen_random_uuid() NOT NULL,
    store_id uuid NOT NULL,
    name text NOT NULL,
    description text DEFAULT ''::text NOT NULL,
    category text NOT NULL,
    price_cents integer NOT NULL,
    inventory integer DEFAULT 0 NOT NULL,
    image text,
    status text DEFAULT 'active'::text NOT NULL,
    created_at timestamp with time zone DEFAULT now() NOT NULL,
    updated_at timestamp with time zone DEFAULT now() NOT NULL
);



CREATE TABLE public.sessions (
    id uuid DEFAULT gen_random_uuid() NOT NULL,
    user_id uuid NOT NULL,
    token_hash text NOT NULL,
    expires_at timestamp with time zone NOT NULL,
    created_at timestamp with time zone DEFAULT now() NOT NULL
);



CREATE TABLE public.stores (
    id uuid DEFAULT gen_random_uuid() NOT NULL,
    owner_id uuid NOT NULL,
    name text NOT NULL,
    slug text NOT NULL,
    description text DEFAULT ''::text NOT NULL,
    location text DEFAULT ''::text NOT NULL,
    contact_email text NOT NULL,
    theme text DEFAULT 'studio'::text NOT NULL,
    created_at timestamp with time zone DEFAULT now() NOT NULL,
    updated_at timestamp with time zone DEFAULT now() NOT NULL,
    shipping_policy text DEFAULT ''::text NOT NULL,
    return_policy text DEFAULT ''::text NOT NULL,
    currency text DEFAULT 'USD'::text NOT NULL,
    paystack_subaccount text,
    paystack_mode text,
    payout_bank_name text,
    payout_account_name text,
    payout_last4 text
);



CREATE TABLE public.users (
    id uuid DEFAULT gen_random_uuid() NOT NULL,
    name text NOT NULL,
    email text NOT NULL,
    password_hash text NOT NULL,
    created_at timestamp with time zone DEFAULT now() NOT NULL
);



ALTER TABLE ONLY public.auth_throttle
    ADD CONSTRAINT auth_throttle_pkey PRIMARY KEY (identifier);



ALTER TABLE ONLY public.order_items
    ADD CONSTRAINT order_items_pkey PRIMARY KEY (id);



ALTER TABLE ONLY public.orders
    ADD CONSTRAINT orders_pkey PRIMARY KEY (id);



ALTER TABLE ONLY public.payments
    ADD CONSTRAINT payments_pkey PRIMARY KEY (id);



ALTER TABLE ONLY public.payments
    ADD CONSTRAINT payments_reference_unique UNIQUE (reference);



ALTER TABLE ONLY public.products
    ADD CONSTRAINT products_pkey PRIMARY KEY (id);



ALTER TABLE ONLY public.sessions
    ADD CONSTRAINT sessions_pkey PRIMARY KEY (id);



ALTER TABLE ONLY public.sessions
    ADD CONSTRAINT sessions_token_hash_unique UNIQUE (token_hash);



ALTER TABLE ONLY public.stores
    ADD CONSTRAINT stores_owner_id_unique UNIQUE (owner_id);



ALTER TABLE ONLY public.stores
    ADD CONSTRAINT stores_pkey PRIMARY KEY (id);



ALTER TABLE ONLY public.stores
    ADD CONSTRAINT stores_slug_unique UNIQUE (slug);



ALTER TABLE ONLY public.users
    ADD CONSTRAINT users_email_unique UNIQUE (email);



ALTER TABLE ONLY public.users
    ADD CONSTRAINT users_pkey PRIMARY KEY (id);



CREATE INDEX auth_throttle_expiry_idx ON public.auth_throttle USING btree (expires_at);



CREATE INDEX order_items_order_idx ON public.order_items USING btree (order_id);



CREATE INDEX orders_payment_idx ON public.orders USING btree (payment_id);



CREATE INDEX orders_store_idx ON public.orders USING btree (store_id);



CREATE INDEX products_category_idx ON public.products USING btree (category);



CREATE INDEX products_store_idx ON public.products USING btree (store_id);



CREATE INDEX sessions_user_idx ON public.sessions USING btree (user_id);



ALTER TABLE ONLY public.order_items
    ADD CONSTRAINT order_items_order_id_orders_id_fk FOREIGN KEY (order_id) REFERENCES public.orders(id) ON DELETE CASCADE;



ALTER TABLE ONLY public.order_items
    ADD CONSTRAINT order_items_product_id_products_id_fk FOREIGN KEY (product_id) REFERENCES public.products(id) ON DELETE SET NULL;



ALTER TABLE ONLY public.orders
    ADD CONSTRAINT orders_payment_id_payments_id_fk FOREIGN KEY (payment_id) REFERENCES public.payments(id) ON DELETE SET NULL;



ALTER TABLE ONLY public.orders
    ADD CONSTRAINT orders_store_id_stores_id_fk FOREIGN KEY (store_id) REFERENCES public.stores(id) ON DELETE CASCADE;



ALTER TABLE ONLY public.products
    ADD CONSTRAINT products_store_id_stores_id_fk FOREIGN KEY (store_id) REFERENCES public.stores(id) ON DELETE CASCADE;



ALTER TABLE ONLY public.sessions
    ADD CONSTRAINT sessions_user_id_users_id_fk FOREIGN KEY (user_id) REFERENCES public.users(id) ON DELETE CASCADE;



ALTER TABLE ONLY public.stores
    ADD CONSTRAINT stores_owner_id_users_id_fk FOREIGN KEY (owner_id) REFERENCES public.users(id) ON DELETE CASCADE;
```


Apply with:
```bash
DATABASE_URL="<direct, non-pooled connection string>" npx drizzle-kit push
```


## 2. CONFIGURATION & INFRASTRUCTURE

### `package.json`

```json
{
  "name": "nextjs-postgresql-template",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint .",
    "typecheck": "tsc --noEmit"
  },
  "dependencies": {
    "@aws-sdk/client-s3": "^3.1194.0",
    "@aws-sdk/s3-request-presigner": "^3.1194.0",
    "bcryptjs": "^3.0.3",
    "dotenv": "17.3.1",
    "drizzle-orm": "0.45.2",
    "lucide-react": "^1.94.0",
    "next": "16.4.6",
    "pdfkit": "^0.21.0",
    "pg": "8.20.0",
    "react": "19.2.6",
    "react-dom": "19.2.6",
    "zod": "^4.6.7"
  },
  "devDependencies": {
    "@tailwindcss/postcss": "4.1.17",
    "@types/node": "22.19.15",
    "@types/pg": "8.18.0",
    "@types/react": "19.2.14",
    "@types/react-dom": "19.2.3",
    "drizzle-kit": "0.31.10",
    "eslint": "9.39.4",
    "eslint-config-next": "16.4.6",
    "postcss": "8.5.23",
    "tailwindcss": "4.1.17",
    "typescript": "5.9.3"
  }
}
```

### `next.config.ts`

```typescript
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  experimental: {
    serverActions: { bodySizeLimit: "4mb" },
  },
};

export default nextConfig;
```

### `drizzle.config.ts`

```typescript
import "dotenv/config";
import { defineConfig } from "drizzle-kit";

// Reads DATABASE_URL at runtime so the same command works against local
// Postgres and a production Neon database. Neon's pooled endpoint runs
// PgBouncer in transaction mode, which does not support the session-level
// features migrations rely on — use the direct (non-pooled) string here.
const url = process.env.DATABASE_URL;

if (!url) {
  throw new Error(
    "DATABASE_URL is not set. Provide it when running drizzle-kit, e.g.\n" +
    '  DATABASE_URL="postgresql://..." npx drizzle-kit push',
  );
}

export default defineConfig({
  dialect: "postgresql",
  schema: "./src/db/schema.ts",
  dbCredentials: { url },
});
```

### `postcss.config.mjs`

```javascript
const postcssConfig = {
  plugins: {
    "@tailwindcss/postcss": {},
  },
};

export default postcssConfig;
```

### `netlify.toml`

```toml
# Netlify build configuration for ZMAT (Next.js App Router).
# Netlify installs its Next.js runtime automatically, which enables
# server-side rendering, server actions, and route handlers.
# `publish` points at the Next.js build output; the runtime plugin
# converts it into Netlify functions during the build.

[build]
  command = "npm run build"
  publish = ".next"

[build.environment]
  NODE_VERSION = "22"
  NEXT_TELEMETRY_DISABLED = "1"

# Long-lived caching for product images. The image route answers with a
# 302 redirect to a presigned storage URL, so only the redirect is cached.
[[headers]]
  for = "/api/product-image/*"
  [headers.values]
    Cache-Control = "public, max-age=300"

# ZMAT has no client-side routing fallback that should swallow missing
# pages; let Next.js own 404s.
[[redirects]]
  from = "/favicon.ico"
  to = "/favicon.svg"
  status = 200
```

### `Dockerfile`

```text
# ZMAT production image.
# Build:  docker build -t zmat .
# Run:    docker run -p 3000:3000 --env-file .env.production zmat

FROM node:22-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci

FROM node:22-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
ENV NEXT_TELEMETRY_DISABLED=1
# DATABASE_URL is needed at build time only if a page were statically prerendered with DB access;
# ZMAT keeps every DB page dynamic, so no secrets are required here.
RUN npm run build

FROM node:22-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production NEXT_TELEMETRY_DISABLED=1 PORT=3000
RUN addgroup -g 1001 -S nodejs && adduser -S zmat -u 1001
COPY --from=builder /app/package.json ./package.json
COPY --from=builder /app/package-lock.json ./package-lock.json
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/public ./public
COPY --from=builder /app/next.config.ts ./next.config.ts
COPY --from=builder /app/drizzle.config.ts ./drizzle.config.ts
COPY --from=builder /app/src/db ./src/db
USER zmat
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:3000/api/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"
CMD ["npm", "run", "start"]
```

### `.dockerignore`

```text
node_modules
.next
.git
.gitignore
.env
.env.*
!.env.example
npm-debug.log*
Dockerfile
.dockerignore
README.md
DEPLOY.md
PAYSTACK_SETUP.md
```

### `.gitignore`

```text
# Dependencies
node_modules/

# Build output
.next/
out/
build/
dist/

# Environment variables — never commit these. They contain database
# credentials and the Paystack secret key.
.env
.env.*
!.env.example

# Hosting-provider CLI link files (contain site ids, never secrets)
.vercel/
.netlify/

# Logs
npm-debug.log*
yarn-error.log*
*.log

# OS / editor noise
.DS_Store
Thumbs.db
.idea/
.vscode/
*.swp

# TypeScript build info
*.tsbuildinfo
next-env.d.ts

# Local test artifacts
*.pem
coverage/
```

### `.env.example`

```text
# Copy these names into your deployment's environment settings.
# Do not commit real secrets. DATABASE_URL is provided by the hosting environment.
# Pooled Neon connection string for app runtime (hostname contains -pooler).
DATABASE_URL=
# Direct Neon connection string (no -pooler) for `drizzle-kit push` and pg_dump.
DATABASE_URL_UNPOOLED=
APP_URL=https://your-domain.example
PAYSTACK_SECRET_KEY=
PAYSTACK_WEBHOOK_SECRET=
# Optional, only while rotating a webhook signing secret:
PAYSTACK_WEBHOOK_SECRET_PREVIOUS=

# ---- Object storage for product images (Neon Object Storage) ----
# S3-compatible storage included with every Neon project (5 GB on Free).
# Leave these blank and ZMAT stores images in Postgres instead.
# S3_BUCKET_NAME is the one non-standard name; Neon does not set it for you.
S3_BUCKET_NAME=
AWS_ENDPOINT_URL_S3=
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=us-east-1
```


## 3. SERVER-SIDE TYPESCRIPT — data layer, auth, storage, payments

### `src/db/schema.ts`

```typescript
import { bigint, index, integer, pgTable, text, timestamp, uuid } from "drizzle-orm/pg-core";

export const users = pgTable("users", {
  id: uuid("id").defaultRandom().primaryKey(), name: text("name").notNull(), email: text("email").notNull().unique(),
  passwordHash: text("password_hash").notNull(), createdAt: timestamp("created_at", { withTimezone: true }).defaultNow().notNull(),
});
export const authThrottle = pgTable("auth_throttle", {
  identifier: text("identifier").primaryKey(), attempts: integer("attempts").notNull().default(0), expiresAt: timestamp("expires_at", { withTimezone: true }).notNull(),
}, (table) => [index("auth_throttle_expiry_idx").on(table.expiresAt)]);
export const sessions = pgTable("sessions", {
  id: uuid("id").defaultRandom().primaryKey(), userId: uuid("user_id").notNull().references(() => users.id, { onDelete: "cascade" }),
  tokenHash: text("token_hash").notNull().unique(), expiresAt: timestamp("expires_at", { withTimezone: true }).notNull(),
  createdAt: timestamp("created_at", { withTimezone: true }).defaultNow().notNull(),
}, (table) => [index("sessions_user_idx").on(table.userId)]);
export const stores = pgTable("stores", {
  id: uuid("id").defaultRandom().primaryKey(), ownerId: uuid("owner_id").notNull().references(() => users.id, { onDelete: "cascade" }).unique(),
  name: text("name").notNull(), slug: text("slug").notNull().unique(), description: text("description").notNull().default(""),
  location: text("location").notNull().default(""), contactEmail: text("contact_email").notNull(),
  shippingPolicy: text("shipping_policy").notNull().default(""), returnPolicy: text("return_policy").notNull().default(""),
  theme: text("theme").notNull().default("studio"), currency: text("currency").notNull().default("USD"),
  paystackSubaccount: text("paystack_subaccount"), paystackMode: text("paystack_mode"),
  payoutBankName: text("payout_bank_name"), payoutAccountName: text("payout_account_name"), payoutLast4: text("payout_last4"),
  createdAt: timestamp("created_at", { withTimezone: true }).defaultNow().notNull(), updatedAt: timestamp("updated_at", { withTimezone: true }).defaultNow().notNull(),
});
export const products = pgTable("products", {
  id: uuid("id").defaultRandom().primaryKey(), storeId: uuid("store_id").notNull().references(() => stores.id, { onDelete: "cascade" }),
  name: text("name").notNull(), description: text("description").notNull().default(""), category: text("category").notNull(),
  priceCents: integer("price_cents").notNull(), inventory: integer("inventory").notNull().default(0), image: text("image"), status: text("status").notNull().default("active"),
  createdAt: timestamp("created_at", { withTimezone: true }).defaultNow().notNull(), updatedAt: timestamp("updated_at", { withTimezone: true }).defaultNow().notNull(),
}, (table) => [index("products_store_idx").on(table.storeId), index("products_category_idx").on(table.category)]);
export const payments = pgTable("payments", {
  id: uuid("id").defaultRandom().primaryKey(), reference: text("reference").notNull().unique(),
  amountCents: bigint("amount_cents", { mode: "number" }).notNull(), currency: text("currency").notNull(), mode: text("mode").notNull(),
  status: text("status").notNull().default("initializing"),
  createdAt: timestamp("created_at", { withTimezone: true }).defaultNow().notNull(), updatedAt: timestamp("updated_at", { withTimezone: true }).defaultNow().notNull(),
});
export const orders = pgTable("orders", {
  id: uuid("id").defaultRandom().primaryKey(), storeId: uuid("store_id").notNull().references(() => stores.id, { onDelete: "cascade" }),
  buyerName: text("buyer_name").notNull(), buyerEmail: text("buyer_email").notNull(), address: text("address").notNull(), city: text("city").notNull(),
  postalCode: text("postal_code").notNull(), country: text("country").notNull(), note: text("note").notNull().default(""),
  subtotalCents: bigint("subtotal_cents", { mode: "number" }).notNull(), currency: text("currency").notNull().default("USD"),
  status: text("status").notNull().default("pending"), paymentStatus: text("payment_status").notNull().default("unpaid"),
  paymentProvider: text("payment_provider").notNull().default("manual"), paymentId: uuid("payment_id").references(() => payments.id, { onDelete: "set null" }),
  createdAt: timestamp("created_at", { withTimezone: true }).defaultNow().notNull(),
}, (table) => [index("orders_store_idx").on(table.storeId), index("orders_payment_idx").on(table.paymentId)]);
export const orderItems = pgTable("order_items", {
  id: uuid("id").defaultRandom().primaryKey(), orderId: uuid("order_id").notNull().references(() => orders.id, { onDelete: "cascade" }),
  productId: uuid("product_id").references(() => products.id, { onDelete: "set null" }), productName: text("product_name").notNull(),
  unitPriceCents: integer("unit_price_cents").notNull(), quantity: integer("quantity").notNull(),
}, (table) => [index("order_items_order_idx").on(table.orderId)]);
```

### `src/db/index.ts`

```typescript
import { drizzle } from "drizzle-orm/node-postgres";
import { Pool, type PoolConfig } from "pg";

const databaseUrl = process.env.DATABASE_URL;

if (!databaseUrl) {
  throw new Error("DATABASE_URL is required");
}

// TLS is required by managed providers (Neon, Supabase, RDS) but not by local
// Postgres. sslmode is honoured the way PostgreSQL defines it: "require" and
// "prefer" encrypt without verifying the certificate, "verify-ca" and
// "verify-full" verify it, and "disable" connects in plain text.
function tlsFor(rawUrl: string): boolean | { rejectUnauthorized: boolean } | undefined {
  try {
    const url = new URL(rawUrl);
    const sslmode = url.searchParams.get("sslmode")?.toLowerCase();
    if (sslmode === "disable") return false;
    if (sslmode === "verify-ca" || sslmode === "verify-full") return true;
    if (sslmode === "require" || sslmode === "prefer") return { rejectUnauthorized: false };
    const isLoopback = ["localhost", "127.0.0.1", "::1"].includes(url.hostname);
    return !isLoopback;
  } catch {
    return undefined;
  }
}

// Serverless platforms (Vercel, Netlify, Lambda) run every function instance in
// its own container, so a generous pool here multiplies into hundreds of open
// Postgres connections and exhausts the provider's connection limit. Keep it at
// 1 per instance in that case; long-running hosts can raise it with PGPOOL_MAX.
//
// Disciplines that make a pool of 1 safe: never query `pool` or `db` inside a
// `db.transaction(...)` callback, and always use the `tx` client passed to it.
const isServerless = !!process.env.VERCEL;
const configuredMax = Number.parseInt(process.env.PGPOOL_MAX ?? "", 10);
const poolConfig: PoolConfig = {
  connectionString: databaseUrl,
  ssl: tlsFor(databaseUrl),
  max: Number.isFinite(configuredMax) && configuredMax > 0 ? configuredMax : isServerless ? 1 : 10,
  idleTimeoutMillis: 30_000,
  connectionTimeoutMillis: 10_000,
  application_name: "zmat",
};

const globalForDb = globalThis as typeof globalThis & {
  __zmatPool?: Pool;
};

export const pool = globalForDb.__zmatPool ?? new Pool(poolConfig);

if (process.env.NODE_ENV !== "production") {
  globalForDb.__zmatPool = pool;
}

export const db = drizzle(pool);
```

### `src/lib/catalog.ts`

```typescript
export const CATEGORIES = [
  "Home & living",
  "Art & collectibles",
  "Jewelry & accessories",
  "Clothing",
  "Beauty & wellness",
  "Food & drink",
  "Other",
] as const;

export const THEMES = [
  { value: "studio", label: "Studio", description: "Clean, timeless, and a little editorial.", color: "#eee9dd", accent: "#243f33" },
  { value: "clay", label: "Clay", description: "Warm, expressive, and full of character.", color: "#f3d7c8", accent: "#9f4e34" },
  { value: "coast", label: "Coast", description: "Fresh, calm, and effortlessly modern.", color: "#dce8e5", accent: "#355a64" },
] as const;

export const CURRENCIES = [
  { code: "NGN", label: "Nigerian naira (NGN)", symbol: "₦" },
  { code: "GHS", label: "Ghanaian cedi (GHS)", symbol: "GH₵" },
  { code: "KES", label: "Kenyan shilling (KES)", symbol: "KSh" },
  { code: "ZAR", label: "South African rand (ZAR)", symbol: "R" },
  { code: "USD", label: "US dollar (USD)", symbol: "$" },
] as const;
export const CURRENCY_CODES = ["NGN", "GHS", "KES", "ZAR", "USD"] as const;
export function formatMoney(cents: number, currency = "USD") {
  const safeCurrency = CURRENCY_CODES.includes(currency as typeof CURRENCY_CODES[number]) ? currency : "USD";
  return new Intl.NumberFormat("en-US", { style: "currency", currency: safeCurrency, currencyDisplay: "narrowSymbol" }).format(cents / 100);
}

export function slugify(value: string) {
  return value.toLowerCase().normalize("NFKD").replace(/[\u0300-\u036f]/g, "").replace(/[^a-z0-9]+/g, "-").replace(/^-+|-+$/g, "").slice(0, 48) || "shop";
}

export function shortOrderId(id: string) {
  return id.slice(0, 8).toUpperCase();
}
```

### `src/lib/auth.ts`

```typescript
import "server-only";
import { createHash, randomBytes } from "crypto";
import { cookies } from "next/headers";
import { and, eq, gt } from "drizzle-orm";
import { db } from "@/db";
import { sessions, users } from "@/db/schema";

const COOKIE_NAME = "zmat_session";
const SESSION_SECONDS = 60 * 60 * 24 * 30;

function tokenHash(token: string) {
  return createHash("sha256").update(token).digest("hex");
}

export async function createSession(userId: string) {
  const token = randomBytes(32).toString("base64url");
  await db.insert(sessions).values({ userId, tokenHash: tokenHash(token), expiresAt: new Date(Date.now() + SESSION_SECONDS * 1000) });
  (await cookies()).set(COOKIE_NAME, token, {
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "lax",
    path: "/",
    maxAge: SESSION_SECONDS,
  });
}

export async function getUser() {
  const token = (await cookies()).get(COOKIE_NAME)?.value;
  if (!token) return null;
  const [row] = await db.select({ id: users.id, name: users.name, email: users.email })
    .from(sessions).innerJoin(users, eq(sessions.userId, users.id))
    .where(and(eq(sessions.tokenHash, tokenHash(token)), gt(sessions.expiresAt, new Date())))
    .limit(1);
  return row ?? null;
}

export async function destroySession() {
  const cookieStore = await cookies();
  const token = cookieStore.get(COOKIE_NAME)?.value;
  if (token) await db.delete(sessions).where(eq(sessions.tokenHash, tokenHash(token)));
  cookieStore.delete(COOKIE_NAME);
}
```

### `src/lib/seller.ts`

```typescript
import "server-only";
import { eq } from "drizzle-orm";
import { db } from "@/db";
import { stores } from "@/db/schema";
import { getUser } from "@/lib/auth";

export async function getSellerStore() {
  const user = await getUser();
  if (!user) return null;
  const [store] = await db.select().from(stores).where(eq(stores.ownerId, user.id)).limit(1);
  return store ?? null;
}
```

### `src/lib/login-throttle.ts`

```typescript
import "server-only";
import { createHash } from "crypto";
import { eq, lt, sql } from "drizzle-orm";
import { db } from "@/db";
import { authThrottle } from "@/db/schema";

function identifier(email: string) {
  return createHash("sha256").update(email).digest("hex");
}

export async function allowLoginAttempt(email: string) {
  if (Math.random() < 0.01) await db.delete(authThrottle).where(lt(authThrottle.expiresAt, new Date()));
  const [entry] = await db.insert(authThrottle).values({ identifier: identifier(email), attempts: 1, expiresAt: new Date(Date.now() + 15 * 60 * 1000) }).onConflictDoUpdate({
    target: authThrottle.identifier,
    set: {
      attempts: sql`case when ${authThrottle.expiresAt} <= now() then 1 else ${authThrottle.attempts} + 1 end`,
      expiresAt: sql`case when ${authThrottle.expiresAt} <= now() then now() + interval '15 minutes' else ${authThrottle.expiresAt} end`,
    },
  }).returning({ attempts: authThrottle.attempts });
  return entry.attempts <= 8;
}

export async function clearLoginAttempts(email: string) {
  await db.delete(authThrottle).where(eq(authThrottle.identifier, identifier(email)));
}
```

### `src/lib/storage.ts`

```typescript
import "server-only";
import { DeleteObjectCommand, GetObjectCommand, PutObjectCommand, S3Client } from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";

/**
 * Object storage for product images.
 *
 * Built for Neon Object Storage, which speaks the S3 API without an AWS account.
 * Three Neon-specific requirements are handled here:
 *  - path-style addressing only (forcePathStyle); virtual-hosted style is unsupported
 *  - Signature Version 4 (the default for AWS SDK v3)
 *  - requestChecksumCalculation: WHEN_REQUIRED, because recent SDK versions
 *    otherwise embed a checksum in presigned URLs that rejects real uploads
 *
 * Reads are served through short-lived presigned GET URLs rather than public
 * object URLs. This works whether the bucket is private (the default for any
 * bucket created through the S3 API) or public_read, and it lets the
 * product-image route enforce that draft products stay hidden.
 *
 * When these variables are absent the module reports null and ZMAT falls back
 * to storing images in Postgres, so a shop can start selling before storage is
 * configured.
 */

const REFERENCE_PREFIX = "s3://";
const ALLOWED_EXTENSIONS: Record<string, string> = { "image/jpeg": "jpg", "image/png": "png", "image/webp": "webp" };
const PRESIGN_EXPIRY_SECONDS = 3600;

type ObjectStorage = { client: S3Client; bucket: string };

let cached: ObjectStorage | null | undefined;

export function objectStorage(): ObjectStorage | null {
  if (cached !== undefined) return cached;
  const bucket = process.env.S3_BUCKET_NAME?.trim();
  const endpoint = process.env.AWS_ENDPOINT_URL_S3?.trim();
  const accessKeyId = process.env.AWS_ACCESS_KEY_ID?.trim();
  const secretAccessKey = process.env.AWS_SECRET_ACCESS_KEY?.trim();
  if (!bucket || !endpoint || !accessKeyId || !secretAccessKey) { cached = null; return cached; }
  try {
    const url = new URL(endpoint);
    if (url.protocol !== "https:") throw new Error("Object storage endpoint must use HTTPS");
    cached = {
      client: new S3Client({
        region: process.env.AWS_REGION?.trim() || "us-east-1",
        endpoint: url.origin,
        credentials: { accessKeyId, secretAccessKey },
        forcePathStyle: true,
        requestChecksumCalculation: "WHEN_REQUIRED",
      }),
      bucket,
    };
  } catch {
    cached = null;
  }
  return cached;
}

export function objectStorageReady() {
  return objectStorage() !== null;
}

export function extensionFor(contentType: string) {
  return ALLOWED_EXTENSIONS[contentType] ?? null;
}

function objectKey(reference: string) {
  const key = reference.slice(REFERENCE_PREFIX.length);
  // Reject traversal and unexpected characters before the key reaches S3.
  if (!key || !/^[\w][\w./-]*$/.test(key) || key.includes("..")) return null;
  return key;
}

/** Uploads an image and returns a compact `s3://<key>` reference, or null when object storage is unavailable. */
export async function putProductImage(data: Buffer, contentType: string, productId: string): Promise<string | null> {
  const target = objectStorage();
  const extension = extensionFor(contentType);
  if (!target || !extension) return null;
  const key = `products/${productId}.${extension}`;
  try {
    await target.client.send(new PutObjectCommand({
      Bucket: target.bucket,
      Key: key,
      Body: data,
      ContentType: contentType,
      ContentLength: data.byteLength,
      CacheControl: "public, max-age=300",
    }));
    return `${REFERENCE_PREFIX}${key}`;
  } catch (error) {
    console.error("Object storage upload failed", error instanceof Error ? error.message : "unknown error");
    return null;
  }
}

/** Returns a short-lived read URL for an image reference, or null if it cannot be served. */
export async function productImageUrl(reference: string): Promise<string | null> {
  if (!reference.startsWith(REFERENCE_PREFIX)) return null;
  const target = objectStorage();
  const key = objectKey(reference);
  if (!target || !key) return null;
  try {
    return await getSignedUrl(
      target.client,
      new GetObjectCommand({ Bucket: target.bucket, Key: key }),
      { expiresIn: PRESIGN_EXPIRY_SECONDS },
    );
  } catch (error) {
    console.error("Object storage presign failed", error instanceof Error ? error.message : "unknown error");
    return null;
  }
}

/** Best-effort cleanup so removed or replaced products stop consuming free storage. */
export async function deleteProductImage(reference: string | null | undefined) {
  if (!reference?.startsWith(REFERENCE_PREFIX)) return;
  const target = objectStorage();
  const key = objectKey(reference);
  if (!target || !key) return;
  try {
    await target.client.send(new DeleteObjectCommand({ Bucket: target.bucket, Key: key }));
  } catch (error) {
    console.error("Object storage cleanup failed", error instanceof Error ? error.message : "unknown error");
  }
}
```

### `src/lib/paystack.ts`

```typescript
import "server-only";
import { and, eq, inArray } from "drizzle-orm";
import { db } from "@/db";
import { orders, payments } from "@/db/schema";

type PaystackConfig = { secret: string; origin: string; mode: "test" | "live" };
export function getPaystackConfig(): PaystackConfig | null {
  const secret = process.env.PAYSTACK_SECRET_KEY || "";
  const mode = secret.startsWith("sk_test_") ? "test" : secret.startsWith("sk_live_") ? "live" : null;
  if (!mode || !process.env.APP_URL) return null;
  try {
    const url = new URL(process.env.APP_URL);
    if (url.username || url.password || (url.protocol !== "https:" && !(url.protocol === "http:" && ["localhost", "127.0.0.1"].includes(url.hostname)))) return null;
    return { secret, origin: url.origin, mode };
  } catch { return null; }
}

type PaystackResponse<T> = { status: boolean; message?: string; data: T; meta?: { next?: string | null } };
export class PaystackError extends Error {}
export async function paystackRequest<T>(path: string, init: RequestInit = {}): Promise<PaystackResponse<T>> {
  const config = getPaystackConfig();
  if (!config) throw new PaystackError("Paystack is not configured yet.");
  const response = await fetch(`https://api.paystack.co${path}`, { ...init, headers: { Authorization: `Bearer ${config.secret}`, "Content-Type": "application/json", ...(init.headers || {}) }, cache: "no-store", signal: AbortSignal.timeout(15000) });
  const result = await response.json().catch(() => null) as PaystackResponse<T> | null;
  if (!response.ok || !result?.status) throw new PaystackError(result?.message?.slice(0, 180) || "Paystack could not complete the request. Please try again.");
  return result;
}

export type PaystackBank = { name: string; code: string; active: boolean; currency: string };
export async function listPayoutBanks(currency: string) {
  if (!["NGN", "GHS"].includes(currency)) return [];
  const banks: PaystackBank[] = [];
  let next = "";
  for (let page = 0; page < 10; page++) {
    const params = new URLSearchParams({ currency, type: currency === "NGN" ? "nuban" : "ghipss", perPage: "100", use_cursor: "true" });
    if (next) params.set("next", next);
    const result = await paystackRequest<PaystackBank[]>(`/bank?${params}`);
    if (!Array.isArray(result.data)) throw new PaystackError("The bank list is temporarily unavailable.");
    banks.push(...result.data.filter((bank) => bank.active && bank.code && bank.name && bank.currency === currency));
    if (!result.meta?.next || result.meta.next === next) break;
    next = result.meta.next;
  }
  return banks.sort((a, b) => a.name.localeCompare(b.name));
}

export async function resolvePayoutAccount(bankCode: string, accountNumber: string) {
  const params = new URLSearchParams({ bank_code: bankCode, account_number: accountNumber });
  const result = await paystackRequest<{ account_name: string; account_number: string }>(`/bank/resolve?${params}`);
  if (!result.data?.account_name) throw new PaystackError("The account could not be verified.");
  return result.data.account_name.trim();
}

type VerifiedTransaction = { reference: string; status: string; amount: number; currency: string; domain?: string };
export async function verifyPaystackPayment(reference: string) {
  const [payment] = await db.select().from(payments).where(eq(payments.reference, reference)).limit(1);
  if (!payment) return null;
  if (payment.status === "paid") {
    const rows = await db.select({ id: orders.id }).from(orders).where(eq(orders.paymentId, payment.id));
    return { status: "success", orderIds: rows.map((row) => row.id) };
  }
  const config = getPaystackConfig();
  if (!config || config.mode !== payment.mode) throw new PaystackError("Payment verification is temporarily unavailable.");
  const result = await paystackRequest<VerifiedTransaction>(`/transaction/verify/${encodeURIComponent(reference)}`);
  const data = result.data;
  if (!data || data.reference !== reference || data.amount !== payment.amountCents || data.currency !== payment.currency || (data.domain && data.domain !== payment.mode)) throw new PaystackError("Payment details could not be verified.");
  if (data.status === "success") {
    await db.transaction(async (tx) => {
      const [updated] = await tx.update(payments).set({ status: "paid", updatedAt: new Date() }).where(and(eq(payments.id, payment.id), inArray(payments.status, ["initializing", "pending"]))).returning({ id: payments.id });
      if (updated) await tx.update(orders).set({ paymentStatus: "paid" }).where(eq(orders.paymentId, payment.id));
    });
  }
  const current = (await db.select({ status: payments.status }).from(payments).where(eq(payments.id, payment.id)).limit(1))[0];
  if (data.status === "success" && current?.status !== "paid") throw new PaystackError("This payment requires manual reconciliation.");
  const rows = await db.select({ id: orders.id }).from(orders).where(eq(orders.paymentId, payment.id));
  return { status: current?.status === "paid" ? "success" : data.status, orderIds: rows.map((row) => row.id) };
}
```

### `src/app/actions.ts`

```typescript
"use server";

import bcrypt from "bcryptjs";
import { randomUUID } from "crypto";
import { and, eq, sql } from "drizzle-orm";
import { revalidatePath } from "next/cache";
import { redirect } from "next/navigation";
import { z } from "zod";
import { db } from "@/db";
import { orderItems, orders, payments, products, stores, users } from "@/db/schema";
import { createSession, destroySession, getUser } from "@/lib/auth";
import { deleteProductImage, putProductImage } from "@/lib/storage";
import { CATEGORIES, CURRENCY_CODES, slugify, THEMES } from "@/lib/catalog";
import { allowLoginAttempt, clearLoginAttempts } from "@/lib/login-throttle";

export type ActionState = { error?: string; success?: string };

const registrationSchema = z.object({
  name: z.string().trim().min(2, "Please enter your name.").max(80),
  shopName: z.string().trim().min(2, "Your shop name needs at least 2 characters.").max(80),
  currency: z.enum(CURRENCY_CODES).default("USD"),
  email: z.string().trim().email("Please enter a valid email address.").max(254),
  password: z.string().min(8, "Your password must be at least 8 characters.").max(72),
});

export async function registerAction(_previous: ActionState, formData: FormData): Promise<ActionState> {
  const parsed = registrationSchema.safeParse(Object.fromEntries(formData));
  if (!parsed.success) return { error: parsed.error.issues[0]?.message || "Please check your details." };
  const { name, shopName, password } = parsed.data;
  const email = parsed.data.email.toLowerCase();
  if (Buffer.byteLength(password, "utf8") > 72) return { error: "Please use a password under 72 bytes." };
  const [existing] = await db.select({ id: users.id }).from(users).where(eq(users.email, email)).limit(1);
  if (existing) return { error: "An account with this email already exists. Try signing in instead." };
  const passwordHash = await bcrypt.hash(password, 12);
  const base = slugify(shopName);
  let slug = base;
  for (let i = 0; i < 10; i++) {
    const [taken] = await db.select({ id: stores.id }).from(stores).where(eq(stores.slug, slug)).limit(1);
    if (!taken) break;
    slug = `${base}-${Math.random().toString(36).slice(2, 7)}`;
  }
  let userId: string;
  try {
    userId = await db.transaction(async (tx) => {
      const [user] = await tx.insert(users).values({ name, email, passwordHash }).returning({ id: users.id });
      await tx.insert(stores).values({ ownerId: user.id, name: shopName, slug, contactEmail: email, currency: parsed.data.currency });
      return user.id;
    });
  } catch (error) {
    console.error("Registration failed", error);
    return { error: "We couldn't create your shop. Please try again, or sign in if you already have an account." };
  }
  await createSession(userId);
  redirect("/dashboard?welcome=1");
}

export async function loginAction(_previous: ActionState, formData: FormData): Promise<ActionState> {
  const email = String(formData.get("email") || "").trim().toLowerCase();
  const password = String(formData.get("password") || "");
  if (!email || email.length > 254 || !password || Buffer.byteLength(password, "utf8") > 72) return { error: "Please enter your email and password." };
  if (!(await allowLoginAttempt(email))) return { error: "Too many sign-in attempts. Please try again in 15 minutes." };
  const [user] = await db.select().from(users).where(eq(users.email, email)).limit(1);
  const passwordMatches = await bcrypt.compare(password, user?.passwordHash || "$2b$12$TunYeiiY2ecc4BB.z/78I.vQ5sDS/0lkiV3Zs/0.9l.L0RLvq9q7G");
  if (!user || !passwordMatches) return { error: "That email and password don't match." };
  await clearLoginAttempts(email);
  await createSession(user.id);
  redirect("/dashboard");
}

export async function signOutAction() {
  await destroySession();
  redirect("/");
}

async function requireStore() {
  const user = await getUser();
  if (!user) redirect("/login");
  const [store] = await db.select().from(stores).where(eq(stores.ownerId, user.id)).limit(1);
  if (!store) redirect("/signup");
  return store;
}

const productSchema = z.object({
  name: z.string().trim().min(2, "Please give your product a name.").max(120),
  description: z.string().trim().max(5000),
  category: z.enum(CATEGORIES),
  price: z.string().regex(/^\d{1,7}(\.\d{1,2})?$/, "Enter a valid price with up to two decimal places."),
  inventory: z.coerce.number().int().min(0).max(999999),
  status: z.enum(["active", "draft"]),
});

export async function saveProductAction(_previous: ActionState, formData: FormData): Promise<ActionState> {
  const store = await requireStore();
  const parsed = productSchema.safeParse({
    name: formData.get("name"), description: formData.get("description") || "", category: formData.get("category"),
    price: formData.get("price"), inventory: formData.get("inventory"), status: formData.get("status"),
  });
  if (!parsed.success) return { error: parsed.error.issues[0]?.message || "Please check the product details." };
  const priceCents = Math.round(Number(parsed.data.price) * 100);
  if (priceCents < 1 || priceCents > 100000000) return { error: "Please enter a price between 0.01 and 1,000,000 in your shop currency." };
  const productId = String(formData.get("productId") || "");
  let currentImage: string | null = null;
  let previousImage: string | null = null;
  if (productId) {
    if (!z.string().uuid().safeParse(productId).success) return { error: "Product not found." };
    const [existing] = await db.select().from(products).where(and(eq(products.id, productId), eq(products.storeId, store.id))).limit(1);
    if (!existing) return { error: "Product not found." };
    currentImage = existing.image;
    previousImage = existing.image;
  }
  const file = formData.get("image");
  if (file instanceof File && file.size > 0) {
    if (!['image/jpeg', 'image/png', 'image/webp'].includes(file.type)) return { error: "Please upload a JPG, PNG, or WebP image." };
    if (file.size > 3 * 1024 * 1024) return { error: "Images must be smaller than 3 MB." };
    const bytes = Buffer.from(await file.arrayBuffer());
    const targetId = productId || randomUUID();
    // Prefer object storage. Falls back to the database when it is not
    // configured, so shops can start selling before credentials are added.
    currentImage = await putProductImage(bytes, file.type, targetId)
      ?? `data:${file.type};base64,${bytes.toString("base64")}`;
  }
  if (formData.get("removeImage") === "on") currentImage = null;
  const formCurrency = String(formData.get("currency") || "USD");
  if (formCurrency !== store.currency) return { error: "Your shop currency changed. Please reload this page before saving." };
  const originalInventory = productId ? z.coerce.number().int().min(0).safeParse(formData.get("originalInventory")) : null;
  if (productId && !originalInventory?.success) return { error: "Please reload this product before saving." };
  const data = { name: parsed.data.name, description: parsed.data.description, category: parsed.data.category, priceCents, inventory: parsed.data.inventory, status: parsed.data.status, image: currentImage, updatedAt: new Date() };
  const saved = await db.transaction(async (tx) => {
    const [lockedStore] = await tx.select({ currency: stores.currency }).from(stores).where(eq(stores.id, store.id)).for("update");
    if (!lockedStore || lockedStore.currency !== formCurrency) return false;
    if (productId) {
      const [lockedProduct] = await tx.select({ inventory: products.inventory }).from(products).where(and(eq(products.id, productId), eq(products.storeId, store.id))).for("update");
      if (!lockedProduct || !originalInventory?.success || lockedProduct.inventory !== originalInventory.data) return false;
      await tx.update(products).set(data).where(and(eq(products.id, productId), eq(products.storeId, store.id)));
    } else {
      await tx.insert(products).values({ ...data, storeId: store.id });
    }
    return true;
  });
  if (!saved) return { error: "Your currency or inventory changed while you were editing. Please reload and try again." };
  // Clean up the replaced object so replaced photos stop consuming storage.
  if (productId && previousImage && previousImage !== currentImage) await deleteProductImage(previousImage);
  revalidatePath("/marketplace");
  revalidatePath(`/shop/${store.slug}`);
  redirect("/dashboard?tab=products");
}

export async function deleteProductAction(formData: FormData) {
  const store = await requireStore();
  const id = String(formData.get("productId") || "");
  if (z.string().uuid().safeParse(id).success) {
    const [removed] = await db.delete(products).where(and(eq(products.id, id), eq(products.storeId, store.id))).returning({ image: products.image });
    if (removed?.image) await deleteProductImage(removed.image);
  }
  revalidatePath("/marketplace");
  revalidatePath(`/shop/${store.slug}`);
  redirect("/dashboard?tab=products");
}

export async function updateStoreAction(_previous: ActionState, formData: FormData): Promise<ActionState> {
  const store = await requireStore();
  const parsed = z.object({
    name: z.string().trim().min(2, "Please enter a shop name.").max(80),
    description: z.string().trim().max(1000),
    location: z.string().trim().max(100),
    contactEmail: z.string().trim().email("Please enter a valid contact email.").max(254),
    shippingPolicy: z.string().trim().max(2000),
    returnPolicy: z.string().trim().max(2000),
    theme: z.string().refine((value) => THEMES.some((theme) => theme.value === value), "Please select a theme."),
  }).safeParse({ name: formData.get("name"), description: formData.get("description") || "", location: formData.get("location") || "", contactEmail: formData.get("contactEmail"), shippingPolicy: formData.get("shippingPolicy") || "", returnPolicy: formData.get("returnPolicy") || "", theme: formData.get("theme") });
  if (!parsed.success) return { error: parsed.error.issues[0]?.message || "Please check your details." };
  await db.update(stores).set({ ...parsed.data, contactEmail: parsed.data.contactEmail.toLowerCase(), updatedAt: new Date() }).where(eq(stores.id, store.id));
  revalidatePath(`/shop/${store.slug}`);
  revalidatePath("/dashboard");
  return { success: "Your shop settings have been saved." };
}

export async function updateOrderAction(formData: FormData) {
  const store = await requireStore();
  const id = String(formData.get("orderId") || "");
  const nextStatus = String(formData.get("status") || "");
  const paymentStatus = String(formData.get("paymentStatus") || "");
  if (!z.string().uuid().safeParse(id).success) return;
  await db.transaction(async (tx) => {
    const [order] = await tx.select().from(orders).where(and(eq(orders.id, id), eq(orders.storeId, store.id))).limit(1);
    if (!order) return;
    if (order.paymentProvider === "paystack") {
      if (paymentStatus || nextStatus === "cancelled" || order.paymentStatus !== "paid" || !order.paymentId) return;
      const [payment] = await tx.select({ mode: payments.mode }).from(payments).where(eq(payments.id, order.paymentId)).limit(1);
      if (!payment || payment.mode !== "live") return;
    }
    if (paymentStatus === "paid" || paymentStatus === "unpaid") {
      await tx.update(orders).set({ paymentStatus }).where(and(eq(orders.id, id), eq(orders.storeId, store.id)));
      return;
    }
    if (!["pending", "accepted", "shipped", "completed", "cancelled"].includes(nextStatus) || order.status === "cancelled" || order.status === "completed") return;
    const [updated] = await tx.update(orders).set({ status: nextStatus }).where(and(eq(orders.id, id), eq(orders.storeId, store.id), eq(orders.status, order.status))).returning({ id: orders.id });
    if (updated && nextStatus === "cancelled") {
      const items = await tx.select().from(orderItems).where(eq(orderItems.orderId, id));
      for (const item of items) if (item.productId) await tx.update(products).set({ inventory: sql`${products.inventory} + ${item.quantity}` }).where(and(eq(products.id, item.productId), eq(products.storeId, store.id)));
    }
  });
  revalidatePath("/dashboard");
  revalidatePath(`/shop/${store.slug}`);
}
```

### `src/app/payment-actions.ts`

```typescript
"use server";

import { and, eq } from "drizzle-orm";
import { revalidatePath } from "next/cache";
import { z } from "zod";
import { db } from "@/db";
import { orders, payments, products, stores } from "@/db/schema";
import { getSellerStore } from "@/lib/seller";
import { CURRENCY_CODES } from "@/lib/catalog";
import { verifyPaystackPayment } from "@/lib/paystack";
import type { ActionState } from "@/app/actions";

export async function updateCurrencyAction(_previous: ActionState, formData: FormData): Promise<ActionState> {
  const store = await getSellerStore();
  if (!store) return { error: "Please sign in again." };
  const parsed = z.enum(CURRENCY_CODES).safeParse(formData.get("currency"));
  if (!parsed.success) return { error: "Please choose a supported currency." };
  if (parsed.data === store.currency) return { success: "Your shop currency is already set to " + parsed.data + "." };
  const updated = await db.transaction(async (tx) => {
    const [locked] = await tx.select().from(stores).where(eq(stores.id, store.id)).for("update");
    const [product] = await tx.select({ id: products.id }).from(products).where(eq(products.storeId, store.id)).limit(1);
    const [order] = await tx.select({ id: orders.id }).from(orders).where(eq(orders.storeId, store.id)).limit(1);
    if (!locked || product || order || locked.paystackSubaccount) return false;
    await tx.update(stores).set({ currency: parsed.data, updatedAt: new Date() }).where(eq(stores.id, store.id));
    return true;
  });
  if (!updated) return { error: "Currency can only be changed before adding products, receiving orders, or connecting a payout account." };
  revalidatePath("/dashboard");
  revalidatePath(`/shop/${store.slug}`);
  return { success: `Your shop currency is now ${parsed.data}.` };
}

export async function refreshPaymentAction(formData: FormData) {
  const store = await getSellerStore();
  if (!store) return;
  const orderId = String(formData.get("orderId") || "");
  if (!z.string().uuid().safeParse(orderId).success) return;
  const [row] = await db.select({ reference: payments.reference }).from(orders).innerJoin(payments, eq(orders.paymentId, payments.id)).where(and(eq(orders.id, orderId), eq(orders.storeId, store.id))).limit(1);
  if (row) {
    try { await verifyPaystackPayment(row.reference); } catch (error) { console.error("Payment verification unavailable", error instanceof Error ? error.message : "unknown error"); }
  }
  revalidatePath("/dashboard");
}
```


## 4. API ROUTES

### `src/app/api/checkout/options/route.ts`

```typescript
import { eq, inArray } from "drizzle-orm";
import { z } from "zod";
import { db } from "@/db";
import { products, stores } from "@/db/schema";
import { getPaystackConfig } from "@/lib/paystack";

export async function POST(request: Request) {
  const parsed = z.object({ ids: z.array(z.string().uuid()).min(1).max(50) }).safeParse(await request.json().catch(() => null));
  if (!parsed.success) return Response.json({ available: false, reason: "Your bag needs to be refreshed." });
  const config = getPaystackConfig();
  if (!config) return Response.json({ available: false, reason: "Paystack checkout is not enabled by the platform yet." });
  const ids = [...new Set(parsed.data.ids)];
  const rows = await db.select({ status: products.status, currency: stores.currency, subaccount: stores.paystackSubaccount, mode: stores.paystackMode }).from(products).innerJoin(stores, eq(products.storeId, stores.id)).where(inArray(products.id, ids));
  if (rows.length !== ids.length || rows.some((row) => row.status !== "active")) return Response.json({ available: false, reason: "An item is no longer available." });
  if (new Set(rows.map((row) => row.currency)).size !== 1 || !["NGN", "GHS"].includes(rows[0].currency)) return Response.json({ available: false, reason: "Paystack checkout supports one currency per bag, currently NGN or GHS." });
  if (rows.some((row) => !row.subaccount || row.mode !== config.mode)) return Response.json({ available: false, reason: "Every shop in the bag must connect Paystack before online checkout is available." });
  return Response.json({ available: true, mode: config.mode });
}
```

### `src/app/api/checkout/route.ts`

```typescript
import { randomUUID } from "crypto";
import { and, eq, gte, inArray, sql } from "drizzle-orm";
import { z } from "zod";
import { db } from "@/db";
import { orderItems, orders, payments, products, stores } from "@/db/schema";
import { CURRENCY_CODES } from "@/lib/catalog";
import { getPaystackConfig, paystackRequest } from "@/lib/paystack";

const checkoutSchema = z.object({
  name: z.string().trim().min(2).max(100), email: z.string().trim().email().max(254), address: z.string().trim().min(3).max(200),
  city: z.string().trim().min(2).max(100), postalCode: z.string().trim().min(2).max(30), country: z.string().trim().min(2).max(100), note: z.string().trim().max(1000).default(""),
  paymentMethod: z.enum(["manual", "paystack"]).default("manual"),
  items: z.array(z.object({ id: z.string().uuid(), quantity: z.number().int().min(1).max(99), priceCents: z.number().int().min(1).max(100000000), currency: z.enum(CURRENCY_CODES).default("USD") })).min(1).max(50),
});
class CheckoutError extends Error {}

export async function POST(request: Request) {
  const parsed = checkoutSchema.safeParse(await request.json().catch(() => null));
  if (!parsed.success) return Response.json({ error: "Please complete all required fields and check your email address." }, { status: 400 });
  const input = parsed.data;
  const config = input.paymentMethod === "paystack" ? getPaystackConfig() : null;
  if (input.paymentMethod === "paystack" && !config) return Response.json({ error: "Paystack checkout is not available yet. Please choose direct arrangement." }, { status: 400 });
  const quantities = new Map<string, number>();
  const expected = new Map<string, { price: number; currency: string }>();
  for (const item of input.items) {
    const previous = expected.get(item.id);
    if (previous && (previous.price !== item.priceCents || previous.currency !== item.currency)) return Response.json({ error: "Please refresh the items in your bag." }, { status: 400 });
    expected.set(item.id, { price: item.priceCents, currency: item.currency });
    quantities.set(item.id, (quantities.get(item.id) || 0) + item.quantity);
  }
  if ([...quantities.values()].some((quantity) => quantity > 99)) return Response.json({ error: "A product quantity is too high." }, { status: 400 });
  const reference = input.paymentMethod === "paystack" ? `zmat-${randomUUID()}` : null;
  try {
    const checkout = await db.transaction(async (tx) => {
      const rows = await tx.select({ product: products, store: stores }).from(products).innerJoin(stores, eq(products.storeId, stores.id)).where(inArray(products.id, [...quantities.keys()])).orderBy(products.id);
      if (rows.length !== quantities.size) throw new CheckoutError("One of your items is no longer available. Please update your bag.");
      const currencies = new Set(rows.map((row) => row.store.currency));
      if (config && (currencies.size !== 1 || !["NGN", "GHS"].includes(rows[0].store.currency))) throw new CheckoutError("Paystack checkout requires all items to use the same NGN or GHS currency. You can place a direct order instead.");
      if (config && rows.some((row) => !row.store.paystackSubaccount || row.store.paystackMode !== config.mode)) throw new CheckoutError("At least one shop has not connected Paystack for this mode. Please use direct arrangement or remove that item.");
      const grouped = new Map<string, typeof rows>();
      for (const row of rows) {
        const quantity = quantities.get(row.product.id)!;
        const snapshot = expected.get(row.product.id)!;
        if (row.product.status !== "active") throw new CheckoutError(`${row.product.name} is no longer available.`);
        if (row.product.priceCents !== snapshot.price || row.store.currency !== snapshot.currency) throw new CheckoutError(`The price or currency of ${row.product.name} has changed. Remove it from your bag and add it again.`);
        const [reserved] = await tx.update(products).set({ inventory: sql`${products.inventory} - ${quantity}` }).where(and(eq(products.id, row.product.id), eq(products.status, "active"), eq(products.priceCents, row.product.priceCents), gte(products.inventory, quantity))).returning({ id: products.id });
        if (!reserved) throw new CheckoutError(`Stock or pricing for ${row.product.name} has changed. Please update your bag.`);
        grouped.set(row.store.id, [...(grouped.get(row.store.id) || []), row]);
      }
      const total = rows.reduce((sum, row) => sum + row.product.priceCents * quantities.get(row.product.id)!, 0);
      if (config && ((rows[0].store.currency === "NGN" && total < 5000) || (rows[0].store.currency === "GHS" && total < 10))) throw new CheckoutError("This order is below Paystack’s minimum amount. Please use direct arrangement or add more items.");
      let paymentId: string | null = null;
      if (config && reference) {
        const [payment] = await tx.insert(payments).values({ reference, amountCents: total, currency: rows[0].store.currency, mode: config.mode }).returning({ id: payments.id });
        paymentId = payment.id;
      }
      const receipts: { id: string; storeName: string; contactEmail: string; totalCents: number; currency: string }[] = [];
      const shares = new Map<string, number>();
      for (const [storeId, entries] of grouped) {
        const subtotal = entries.reduce((sum, entry) => sum + entry.product.priceCents * quantities.get(entry.product.id)!, 0);
        const store = entries[0].store;
        const [order] = await tx.insert(orders).values({ storeId, buyerName: input.name, buyerEmail: input.email.toLowerCase(), address: input.address, city: input.city, postalCode: input.postalCode, country: input.country, note: input.note, subtotalCents: subtotal, currency: store.currency, paymentProvider: config ? "paystack" : "manual", paymentStatus: config ? "pending" : "unpaid", paymentId }).returning({ id: orders.id });
        await tx.insert(orderItems).values(entries.map((entry) => ({ orderId: order.id, productId: entry.product.id, productName: entry.product.name, unitPriceCents: entry.product.priceCents, quantity: quantities.get(entry.product.id)! })));
        receipts.push({ id: order.id, storeName: store.name, contactEmail: store.contactEmail, totalCents: subtotal, currency: store.currency });
        if (config && store.paystackSubaccount) shares.set(store.paystackSubaccount, (shares.get(store.paystackSubaccount) || 0) + subtotal);
      }
      return { receipts, paymentId, total, currency: rows[0].store.currency, shares: [...shares].map(([subaccount, share]) => ({ subaccount, share })) };
    });
    if (!config || !reference || !checkout.paymentId) return Response.json({ orders: checkout.receipts });
    try {
      const result = await paystackRequest<{ authorization_url: string; reference: string }>("/transaction/initialize", { method: "POST", body: JSON.stringify({ email: input.email.toLowerCase(), amount: checkout.total, currency: checkout.currency, reference, callback_url: `${config.origin}/api/paystack/callback`, split: { name: `ZMAT ${reference}`, type: "flat", currency: checkout.currency, bearer_type: "all-proportional", subaccounts: checkout.shares } }) });
      const url = new URL(result.data.authorization_url);
      if (url.protocol !== "https:" || url.hostname !== "checkout.paystack.com" || url.username || url.password || result.data.reference !== reference) throw new Error("Invalid Paystack checkout response");
      await db.update(payments).set({ status: "pending", updatedAt: new Date() }).where(and(eq(payments.id, checkout.paymentId), eq(payments.status, "initializing")));
      return Response.json({ orders: checkout.receipts, reference, paymentUrl: url.toString() });
    } catch (error) {
      console.error("Paystack initialization failed", error instanceof Error ? error.message : "unknown error");
      const released = await db.transaction(async (tx) => {
        const [failed] = await tx.update(payments).set({ status: "failed", updatedAt: new Date() }).where(and(eq(payments.id, checkout.paymentId!), eq(payments.status, "initializing"))).returning({ id: payments.id });
        if (!failed) return false;
        const reservedItems = await tx.select({ productId: orderItems.productId, quantity: orderItems.quantity }).from(orderItems).innerJoin(orders, eq(orderItems.orderId, orders.id)).where(eq(orders.paymentId, failed.id));
        for (const item of reservedItems) if (item.productId) await tx.update(products).set({ inventory: sql`${products.inventory} + ${item.quantity}` }).where(eq(products.id, item.productId));
        await tx.update(orders).set({ status: "cancelled", paymentStatus: "failed" }).where(eq(orders.paymentId, failed.id));
        return true;
      });
      return Response.json({ error: released ? "Paystack checkout could not be started. No payment was taken and the stock reservation was released." : "Payment status is uncertain. Please check the payment reference before ordering again.", reference: released ? undefined : reference }, { status: 502 });
    }
  } catch (error) {
    if (error instanceof CheckoutError) return Response.json({ error: error.message }, { status: 400 });
    console.error("Checkout error", error instanceof Error ? error.message : "unknown error");
    return Response.json({ error: "We couldn't place your order just now. Please try again." }, { status: 500 });
  }
}
```

### `src/app/api/health/route.ts`

```typescript
import { db } from "@/db";
import { sql } from "drizzle-orm";

export const dynamic = "force-dynamic";

export async function GET() {
  try {
    await db.execute(sql`select 1`);
    return Response.json({ ok: true });
  } catch {
    return Response.json({ ok: false }, { status: 500 });
  }
}
```

### `src/app/api/paystack/banks/route.ts`

```typescript
import { getSellerStore } from "@/lib/seller";
import { getPaystackConfig, listPayoutBanks, PaystackError } from "@/lib/paystack";

export const dynamic = "force-dynamic";
export async function GET() {
  const store = await getSellerStore();
  if (!store) return Response.json({ error: "Please sign in to manage payouts." }, { status: 401 });
  if (!getPaystackConfig()) return Response.json({ error: "The platform has not enabled Paystack yet." }, { status: 503 });
  if (!["NGN", "GHS"].includes(store.currency)) return Response.json({ error: "Bank setup is currently available for NGN and GHS shops." }, { status: 400 });
  try {
    const banks = await listPayoutBanks(store.currency);
    return Response.json({ banks: banks.map(({ name, code }) => ({ name, code })) });
  } catch (error) {
    return Response.json({ error: error instanceof PaystackError ? error.message : "Could not load banks. Please try again." }, { status: 502 });
  }
}
```

### `src/app/api/paystack/callback/route.ts`

```typescript
import { NextResponse } from "next/server";
import { getPaystackConfig, verifyPaystackPayment } from "@/lib/paystack";

export async function GET(request: Request) {
  const url = new URL(request.url);
  const reference = url.searchParams.get("reference") || "";
  const origin = getPaystackConfig()?.origin || url.origin;
  if (!/^[A-Za-z0-9.=-]{1,100}$/.test(reference)) return NextResponse.redirect(new URL("/marketplace", origin));
  try {
    const result = await verifyPaystackPayment(reference);
    if (result?.status === "success" && result.orderIds.length) return NextResponse.redirect(new URL(`/order/confirmation?orders=${encodeURIComponent(result.orderIds.join(","))}&reference=${encodeURIComponent(reference)}`, origin));
  } catch (error) { console.error("Paystack callback verification unavailable", error instanceof Error ? error.message : "unknown error"); }
  return NextResponse.redirect(new URL(`/payment/status?reference=${encodeURIComponent(reference)}`, origin));
}
```

### `src/app/api/paystack/connect/route.ts`

```typescript
import { and, eq, isNull } from "drizzle-orm";
import { z } from "zod";
import { db } from "@/db";
import { stores } from "@/db/schema";
import { getSellerStore } from "@/lib/seller";
import { getPaystackConfig, listPayoutBanks, paystackRequest, PaystackError, resolvePayoutAccount } from "@/lib/paystack";

const input = z.object({ bankCode: z.string().regex(/^[A-Za-z0-9_-]{1,30}$/), accountNumber: z.string().regex(/^\d{6,20}$/), accountName: z.string().trim().min(2).max(150), confirmed: z.literal(true) });
export async function POST(request: Request) {
  const store = await getSellerStore();
  if (!store) return Response.json({ error: "Please sign in to manage payouts." }, { status: 401 });
  const config = getPaystackConfig();
  if (!config) return Response.json({ error: "The platform has not enabled Paystack yet." }, { status: 503 });
  if (!["NGN", "GHS"].includes(store.currency)) return Response.json({ error: "Bank setup is currently available for NGN and GHS shops." }, { status: 400 });
  if (store.paystackSubaccount && store.paystackMode === config.mode) return Response.json({ error: "A payout account is already connected. Contact the platform to change it safely." }, { status: 409 });
  const parsed = input.safeParse(await request.json().catch(() => null));
  if (!parsed.success) return Response.json({ error: "Verify your bank account and confirm the account name first." }, { status: 400 });
  try {
    const banks = await listPayoutBanks(store.currency);
    const bank = banks.find((item) => item.code === parsed.data.bankCode);
    if (!bank) return Response.json({ error: "Select a supported bank from the list." }, { status: 400 });
    const verifiedName = await resolvePayoutAccount(bank.code, parsed.data.accountNumber);
    if (verifiedName.toLocaleLowerCase() !== parsed.data.accountName.trim().toLocaleLowerCase()) return Response.json({ error: "The account name changed. Please verify it again." }, { status: 400 });
    const result = await paystackRequest<{ subaccount_code: string; currency?: string }>("/subaccount", { method: "POST", body: JSON.stringify({ business_name: store.name, bank_code: bank.code, settlement_bank: bank.code, account_number: parsed.data.accountNumber, percentage_charge: 0, primary_contact_email: store.contactEmail }) });
    if (!/^ACCT_[A-Za-z0-9]+$/.test(result.data?.subaccount_code || "") || (result.data.currency && result.data.currency !== store.currency)) throw new PaystackError("Paystack returned an incompatible payout account. Please contact support.");
    const previous = store.paystackSubaccount ? eq(stores.paystackSubaccount, store.paystackSubaccount) : isNull(stores.paystackSubaccount);
    const [updated] = await db.update(stores).set({ paystackSubaccount: result.data.subaccount_code, paystackMode: config.mode, payoutBankName: bank.name, payoutAccountName: verifiedName, payoutLast4: parsed.data.accountNumber.slice(-4), updatedAt: new Date() }).where(and(eq(stores.id, store.id), eq(stores.currency, store.currency), previous)).returning({ id: stores.id });
    if (!updated) return Response.json({ error: "Your shop settings changed. Please reload and try again." }, { status: 409 });
    return Response.json({ ok: true });
  } catch (error) {
    return Response.json({ error: error instanceof PaystackError ? error.message : "Could not connect the payout account. Please try again." }, { status: 502 });
  }
}
```

### `src/app/api/paystack/resolve/route.ts`

```typescript
import { z } from "zod";
import { getSellerStore } from "@/lib/seller";
import { getPaystackConfig, PaystackError, resolvePayoutAccount } from "@/lib/paystack";

const input = z.object({ bankCode: z.string().regex(/^[A-Za-z0-9_-]{1,30}$/), accountNumber: z.string().regex(/^\d{6,20}$/) });
export async function POST(request: Request) {
  const store = await getSellerStore();
  if (!store) return Response.json({ error: "Please sign in to manage payouts." }, { status: 401 });
  if (!getPaystackConfig()) return Response.json({ error: "The platform has not enabled Paystack yet." }, { status: 503 });
  if (!["NGN", "GHS"].includes(store.currency)) return Response.json({ error: "Bank setup is currently available for NGN and GHS shops." }, { status: 400 });
  const parsed = input.safeParse(await request.json().catch(() => null));
  if (!parsed.success) return Response.json({ error: "Enter a valid bank and account number." }, { status: 400 });
  try {
    const accountName = await resolvePayoutAccount(parsed.data.bankCode, parsed.data.accountNumber);
    return Response.json({ accountName });
  } catch (error) {
    return Response.json({ error: error instanceof PaystackError ? error.message : "Could not verify this account. Please try again." }, { status: 502 });
  }
}
```

### `src/app/api/paystack/webhook/route.ts`

```typescript
import { createHmac, timingSafeEqual } from "crypto";
import { getPaystackConfig, verifyPaystackPayment } from "@/lib/paystack";

function equalHex(expected: Buffer, value: string) {
  return /^[a-f0-9]{128}$/i.test(value) && timingSafeEqual(expected, Buffer.from(value, "hex"));
}
function validSignature(raw: Buffer, headers: Headers, apiSecret: string) {
  const modern = headers.get("paystack-signature");
  const secrets = [process.env.PAYSTACK_WEBHOOK_SECRET, process.env.PAYSTACK_WEBHOOK_SECRET_PREVIOUS].filter((value): value is string => !!value);
  if (modern && secrets.length) {
    const parts = modern.split(",").map((part) => part.trim());
    const timestamp = parts.find((part) => part.startsWith("t="))?.slice(2) || "";
    if (!/^\d{1,12}$/.test(timestamp) || Math.abs(Date.now() / 1000 - Number(timestamp)) > 300) return false;
    const signatures = parts.filter((part) => part.startsWith("v1=")).map((part) => part.slice(3).split(":", 2)[1] || "");
    return secrets.some((secret) => { const expected = createHmac("sha512", secret).update(`${timestamp}.`).update(raw).digest(); return signatures.some((signature) => equalHex(expected, signature)); });
  }
  if (secrets.length) return false;
  const signature = headers.get("x-paystack-signature") || "";
  return equalHex(createHmac("sha512", apiSecret).update(raw).digest(), signature);
}
export async function POST(request: Request) {
  const config = getPaystackConfig();
  if (!config) return new Response("Not configured", { status: 503 });
  if (Number(request.headers.get("content-length") || 0) > 1024 * 1024) return new Response("Too large", { status: 413 });
  const raw = Buffer.from(await request.arrayBuffer());
  if (raw.length > 1024 * 1024) return new Response("Too large", { status: 413 });
  if (!validSignature(raw, request.headers, config.secret)) return new Response("Invalid signature", { status: 401 });
  let event: { event?: string; data?: { reference?: string } };
  try { event = JSON.parse(raw.toString("utf8")); } catch { return new Response("Invalid JSON", { status: 400 }); }
  if (event.event === "charge.success" && event.data?.reference && /^[A-Za-z0-9.=-]{1,100}$/.test(event.data.reference)) {
    try { await verifyPaystackPayment(event.data.reference); } catch (error) { console.error("Paystack webhook verification failed", error instanceof Error ? error.message : "unknown error"); return new Response("Retry", { status: 500 }); }
  }
  return new Response("OK", { status: 200 });
}
```

### `src/app/api/product-image/[id]/route.ts`

```typescript
import { eq } from "drizzle-orm";
import { z } from "zod";
import { db } from "@/db";
import { products, stores } from "@/db/schema";
import { getUser } from "@/lib/auth";
import { productImageUrl } from "@/lib/storage";

const REFERENCE_PREFIX = "s3://";

export async function GET(_request: Request, { params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  if (!z.string().uuid().safeParse(id).success) return new Response(null, { status: 404 });
  const [product] = await db.select({ image: products.image, status: products.status, ownerId: stores.ownerId }).from(products).innerJoin(stores, eq(products.storeId, stores.id)).where(eq(products.id, id)).limit(1);
  if (!product) return new Response(null, { status: 404 });
  // Draft products are only visible to their owner, images included.
  if (product.status !== "active") {
    const user = await getUser();
    if (!user || user.id !== product.ownerId) return new Response(null, { status: 404 });
  }
  const reference = product.image;
  if (!reference) return new Response(null, { status: 404 });

  // Object storage: redirect the browser to a short-lived signed URL so image
  // bytes flow from Neon directly, keeping bandwidth off the server and the
  // database. The redirect is cached briefly; the signed URL itself lives an hour.
  if (reference.startsWith(REFERENCE_PREFIX)) {
    const url = await productImageUrl(reference);
    if (!url) return new Response(null, { status: 404 });
    return new Response(null, { status: 302, headers: { Location: url, "Cache-Control": "public, max-age=300", "X-Content-Type-Options": "nosniff" } });
  }

  // Fallback: image stored inline in Postgres before object storage was configured.
  const match = reference.match(/^data:(image\/(?:jpeg|png|webp));base64,([A-Za-z0-9+/=]+)$/);
  if (!match) return new Response(null, { status: 404 });
  return new Response(new Uint8Array(Buffer.from(match[2], "base64")), { headers: { "Content-Type": match[1], "Cache-Control": "private, no-store", "X-Content-Type-Options": "nosniff" } });
}
```

### `src/app/api/saved/route.ts`

```typescript
import { and, eq, inArray, sql } from "drizzle-orm";
import { z } from "zod";
import { db } from "@/db";
import { products, stores } from "@/db/schema";

export async function GET(request: Request) {
  const ids = [...new Set((new URL(request.url).searchParams.get("ids") || "").split(",").filter(Boolean))].slice(0, 100);
  if (!ids.length) return Response.json({ products: [] });
  if (!ids.every((id) => z.string().uuid().safeParse(id).success)) return Response.json({ error: "Invalid saved items." }, { status: 400 });
  const rows = await db.select({ id: products.id, name: products.name, priceCents: products.priceCents, inventory: products.inventory, category: products.category, hasImage: sql<boolean>`${products.image} is not null`, storeName: stores.name, storeSlug: stores.slug, currency: stores.currency }).from(products).innerJoin(stores, eq(products.storeId, stores.id)).where(and(inArray(products.id, ids), eq(products.status, "active")));
  const order = new Map(ids.map((id, index) => [id, index]));
  rows.sort((a, b) => (order.get(a.id) || 0) - (order.get(b.id) || 0));
  return Response.json({ products: rows });
}
```


## 5. PAGES — Next.js App Router

### `src/app/cart/page.tsx`

```tsx
"use client";

import Link from "next/link";
import { useRouter } from "next/navigation";
import { useEffect, useState, type FormEvent } from "react";
import { ArrowLeft, ArrowRight, CreditCard, Flower2, Info, Minus, Plus, ShieldCheck, ShoppingBag, Trash2 } from "lucide-react";
import { useCart } from "@/components/cart-provider";
import { formatMoney } from "@/lib/catalog";

type PaymentOptions = { available: boolean; reason?: string; mode?: string };
export default function CartPage() {
  const { items, ready, setQuantity, removeItem, clearCart } = useCart();
  const [error, setError] = useState(""); const [pending, setPending] = useState(false);
  const [method, setMethod] = useState<"manual" | "paystack">("manual");
  const [options, setOptions] = useState<PaymentOptions>({ available: false, reason: "Checking checkout options..." });
  const [pendingReference, setPendingReference] = useState("");
  const router = useRouter();
  const idsKey = items.map((item) => item.id).sort().join(",");
  useEffect(() => { try { const stored = JSON.parse(localStorage.getItem("zmat-pending-payment") || sessionStorage.getItem("zmat-pending-payment") || "null"); if (stored?.reference) setPendingReference(stored.reference); } catch {} }, []);
  useEffect(() => {
    if (!ready || !idsKey) return;
    setOptions({ available: false, reason: "Checking checkout options..." });
    setMethod("manual");
    const controller = new AbortController();
    fetch("/api/checkout/options", { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ ids: idsKey.split(",") }), signal: controller.signal }).then((res) => res.json()).then((result: PaymentOptions) => { setOptions(result); if (!result.available) setMethod("manual"); }).catch((err) => { if (err.name !== "AbortError") { setOptions({ available: false, reason: "Online checkout is temporarily unavailable." }); setMethod("manual"); } });
    return () => controller.abort();
  }, [idsKey, ready]);
  const totals = items.reduce<Record<string, number>>((result, item) => { const currency = item.currency || "USD"; result[currency] = (result[currency] || 0) + item.priceCents * item.quantity; return result; }, {});
  async function submitOrder(event: FormEvent<HTMLFormElement>) {
    event.preventDefault(); setError(""); setPending(true);
    const form = new FormData(event.currentTarget); const data = Object.fromEntries(form.entries());
    try {
      const response = await fetch("/api/checkout", { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ ...data, paymentMethod: method, items: items.map(({ id, quantity, priceCents, currency }) => ({ id, quantity, priceCents, currency })) }) });
      const result = await response.json();
      if (!response.ok) { if (result.reference) { const state = JSON.stringify({ reference: result.reference, itemIds: items.map((item) => item.id) }); try { localStorage.setItem("zmat-pending-payment", state); } catch {} setPendingReference(result.reference); } setError(result.error || "Something went wrong. Please try again."); setPending(false); return; }
      if (result.paymentUrl && result.reference) {
        const state = JSON.stringify({ reference: result.reference, itemIds: items.map((item) => item.id) });
        try { localStorage.setItem("zmat-pending-payment", state); } catch { try { sessionStorage.setItem("zmat-pending-payment", state); } catch {} }
        window.location.assign(result.paymentUrl); return;
      }
      const receiptIds = (result.orders as { id: string }[]).map((order) => order.id).join(",");
      clearCart(); router.push(`/order/confirmation?orders=${encodeURIComponent(receiptIds)}`);
    } catch { setError("We couldn't connect. Please check your connection and try again."); setPending(false); }
  }
  return <main className="wrap cart-page"><Link href="/marketplace" className="back-link"><ArrowLeft size={15}/> Keep exploring</Link><div className="cart-heading"><span className="section-kicker"><span>✳</span> GOOD CHOICES LIVE HERE</span><h1>Your shopping <em>bag.</em></h1><p>A little closer to something wonderful.</p></div>{pendingReference && <div className="pending-payment-banner"><ClockIcon/><div><strong>A payment is still in progress.</strong><span>Check its status before placing the same order again.</span></div><Link href={`/payment/status?reference=${encodeURIComponent(pendingReference)}`}>Check status <ArrowRight size={15}/></Link></div>}{!ready ? <div className="cart-loading">Getting your bag ready...</div> : items.length === 0 ? <div className="browse-empty cart-empty"><div className="browse-empty-icon"><ShoppingBag size={48} strokeWidth={1.1}/><span>✳</span></div><h2>Nothing in here yet.</h2><p>There’s a whole lot of good waiting to be discovered.</p><Link href="/marketplace" className="button button-dark">Explore the market <ArrowRight size={17}/></Link></div> : <div className="cart-layout"><div><div className="cart-items-header"><strong>Your finds</strong><span>{items.length} {items.length === 1 ? "item" : "items"}</span></div><div className="cart-list">{items.map((item) => <div className="cart-item" key={item.id}><Link href={`/product/${item.id}`} className="cart-image">{item.hasImage ? <img src={`/api/product-image/${item.id}`} alt={item.name}/> : <Flower2 size={32} strokeWidth={1}/>}</Link><div className="cart-item-info"><Link href={`/shop/${item.storeSlug}`}>{item.storeName}</Link><Link href={`/product/${item.id}`} className="cart-item-name">{item.name}</Link><div className="quantity-control"><button type="button" aria-label={`Decrease quantity of ${item.name}`} disabled={item.quantity <= 1} onClick={() => setQuantity(item.id, item.quantity - 1)}><Minus size={13}/></button><span>{item.quantity}</span><button type="button" aria-label={`Increase quantity of ${item.name}`} disabled={item.quantity >= Math.min(item.inventory, 99)} onClick={() => setQuantity(item.id, item.quantity + 1)}><Plus size={13}/></button></div></div><div className="cart-item-end"><strong>{formatMoney(item.priceCents * item.quantity, item.currency)}</strong><button type="button" onClick={() => removeItem(item.id)} aria-label={`Remove ${item.name}`}><Trash2 size={16}/> Remove</button></div></div>)}</div><div className="cart-note"><Info size={18}/><p><strong>A note on your order</strong> Shipping and any applicable taxes are arranged with each seller and are not included in the item subtotal.</p></div></div><form className="checkout-card" onSubmit={submitOrder}><span className="section-kicker"><span>✳</span> NEARLY THERE</span><h2>Where’s it going?</h2><p>Enter your details so the shop can fulfill your order.</p><div className="checkout-fields"><label>Full name<input name="name" required minLength={2} maxLength={100} autoComplete="name" placeholder="Your name"/></label><label>Email address<input name="email" required type="email" maxLength={254} autoComplete="email" placeholder="you@example.com"/></label><label>Street address<input name="address" required minLength={3} maxLength={200} autoComplete="street-address" placeholder="Street and number"/></label><div className="field-row"><label>City<input name="city" required minLength={2} maxLength={100} autoComplete="address-level2"/></label><label>Postal code<input name="postalCode" required minLength={2} maxLength={30} autoComplete="postal-code"/></label></div><label>Country<input name="country" required minLength={2} maxLength={100} autoComplete="country-name" placeholder="Country"/></label><label>Note to seller <span>(optional)</span><textarea name="note" rows={2} maxLength={1000} placeholder="Anything the shop should know?"/></label></div><div className="checkout-methods"><strong>How would you like to pay?</strong><label className={`payment-choice ${method === "manual" ? "selected" : ""}`}><input type="radio" checked={method === "manual"} onChange={() => setMethod("manual")}/><span><b>Arrange directly with the shop</b><small>No payment is collected now.</small></span></label><label className={`payment-choice ${method === "paystack" ? "selected" : ""} ${!options.available ? "unavailable" : ""}`}><input type="radio" checked={method === "paystack"} disabled={!options.available} onChange={() => setMethod("paystack")}/><span><b><CreditCard size={15}/> Pay securely with Paystack</b><small>{options.available ? options.mode === "test" ? "Test mode · No real payment" : "Cards, bank transfer & more, where available" : options.reason}</small></span></label></div>{Object.entries(totals).map(([currency, total]) => <div className="checkout-total" key={currency}><span>Item subtotal ({currency})</span><strong>{formatMoney(total, currency)}</strong></div>)}<p className="checkout-fineprint">{method === "paystack" ? "Only item subtotals are charged now. Shipping and any taxes are arranged separately." : "Shipping, any taxes, and payment are arranged directly with each seller."}</p>{error && <div className="form-alert error" role="alert">{error}</div>}<button className="button button-dark checkout-button" disabled={pending} type="submit">{pending ? "Just a moment..." : method === "paystack" ? "Continue to Paystack" : "Place order"} <ArrowRight size={18}/></button><p className="checkout-privacy"><ShieldCheck size={13}/> Your details are shared with the relevant shop(s) to fulfill your order.</p></form></div>}</main>;
}
function ClockIcon() { return <span className="pending-payment-icon">✳</span>; }
```

### `src/app/dashboard/page.tsx`

```tsx
import Link from "next/link";
import { redirect } from "next/navigation";
import { desc, eq, inArray, sql } from "drizzle-orm";
import { ArrowRight, ArrowUpRight, Check, CircleDollarSign, ClipboardList, CreditCard, Flower2, LayoutDashboard, LogOut, Package, Plus, Settings, ShoppingBag, Store } from "lucide-react";
import { db } from "@/db";
import { orderItems, orders, payments, products, stores } from "@/db/schema";
import { getUser } from "@/lib/auth";
import { formatMoney, shortOrderId } from "@/lib/catalog";
import { signOutAction, updateOrderAction } from "@/app/actions";
import { StoreSettingsForm } from "@/components/store-settings-form";
import { PaymentSettings } from "@/components/payment-settings";
import { ShareShop } from "@/components/share-shop";
import { getPaystackConfig } from "@/lib/paystack";
import { refreshPaymentAction } from "@/app/payment-actions";

export const dynamic = "force-dynamic";
export default async function DashboardPage({ searchParams }: { searchParams: Promise<{ tab?: string; welcome?: string }> }) {
  const user = await getUser();
  if (!user) redirect("/login");
  const [store] = await db.select().from(stores).where(eq(stores.ownerId, user.id)).limit(1);
  if (!store) redirect("/signup");
  const params = await searchParams;
  const tab = ["products", "orders", "settings", "payments"].includes(params.tab || "") ? params.tab! : "overview";
  const [shopProducts, shopOrders] = await Promise.all([
    db.select({ id: products.id, name: products.name, category: products.category, priceCents: products.priceCents, inventory: products.inventory, status: products.status, hasImage: sql<boolean>`${products.image} is not null` }).from(products).where(eq(products.storeId, store.id)).orderBy(desc(products.createdAt)),
    db.select().from(orders).where(eq(orders.storeId, store.id)).orderBy(desc(orders.createdAt)),
  ]);
  const items = shopOrders.length ? await db.select().from(orderItems).where(inArray(orderItems.orderId, shopOrders.map((order) => order.id))) : [];
  const paymentIds = shopOrders.map((order) => order.paymentId).filter((id): id is string => !!id);
  const paymentRows = paymentIds.length ? await db.select({ id: payments.id, mode: payments.mode }).from(payments).where(inArray(payments.id, paymentIds)) : [];
  const paymentModes = new Map(paymentRows.map((payment) => [payment.id, payment.mode]));
  const config = getPaystackConfig();
  const paidTotal = shopOrders.filter((order) => order.paymentStatus === "paid" && order.status !== "cancelled" && (!order.paymentId || paymentModes.get(order.paymentId) !== "test")).reduce((sum, order) => sum + order.subtotalCents, 0);
  const links = [{ id: "overview", label: "Overview", icon: LayoutDashboard }, { id: "products", label: "Products", icon: Package }, { id: "orders", label: "Orders", icon: ClipboardList }, { id: "payments", label: "Payments & payouts", icon: CreditCard }, { id: "settings", label: "Shop settings", icon: Settings }];
  return <main className="dashboard-wrap wrap"><aside className="dashboard-sidebar"><div className="sidebar-shop"><div>{store.name.charAt(0).toUpperCase()}</div><span><small>YOUR SHOP</small><strong>{store.name}</strong></span></div><nav aria-label="Shop dashboard">{links.map(({id, label, icon: Icon}) => <Link href={id === "overview" ? "/dashboard" : `/dashboard?tab=${id}`} className={tab === id ? "active" : ""} key={id}><Icon size={18}/>{label}{id === "orders" && shopOrders.filter((order) => order.status === "pending").length > 0 && <span>{shopOrders.filter((order) => order.status === "pending").length}</span>}</Link>)}</nav><div className="sidebar-bottom"><Link href={`/shop/${store.slug}`} target="_blank"><Store size={18}/> View your shop <ArrowUpRight size={15}/></Link><form action={signOutAction}><button type="submit"><LogOut size={18}/> Sign out</button></form></div></aside><div className="dashboard-main"><div className="dashboard-top"><div><span className="section-kicker"><span>✳</span> YOUR LITTLE CORNER OF ZMAT</span><h1>{tab === "overview" ? `Hello, ${user.name.split(" ")[0]}.` : tab === "products" ? "Your products." : tab === "orders" ? "Your orders." : tab === "payments" ? "Payments & payouts." : "Your shop settings."}</h1><p>{tab === "overview" ? "Here’s what’s happening with your shop." : tab === "products" ? "All the wonderful things you have to share." : tab === "orders" ? "Manage the orders coming into your shop." : tab === "payments" ? "Get ready to accept payments your way." : "Make your shop feel like you."}</p></div>{tab !== "settings" && tab !== "payments" && <Link href="/dashboard/product/new" className="button button-dark dashboard-add"><Plus size={17}/> Add product</Link>}</div>
  {tab === "overview" && <><div className="dashboard-stats"><div><span><Package size={18}/> PRODUCTS</span><strong>{shopProducts.length}</strong><small>{shopProducts.filter((product) => product.status === "active").length} active in your shop</small></div><div><span><ShoppingBag size={18}/> ORDERS</span><strong>{shopOrders.length}</strong><small>{shopOrders.filter((order) => order.status === "pending").length} awaiting your attention</small></div><div><span><CircleDollarSign size={18}/> PAID SALES</span><strong>{formatMoney(paidTotal, store.currency)}</strong><small>Verified or manually marked paid</small></div></div><div className="dashboard-welcome"><div><span className="section-kicker"><span>✳</span> YOUR NEXT CHAPTER</span><h2>{shopProducts.length ? "Look at you, making things happen." : "Let’s bring your shop to life."}</h2><p>{shopProducts.length ? "Keep adding the things you love and sharing your unique shop with the world." : "A great shop starts with one good thing. Add your first product and make your space your own."}</p><div><Link href="/dashboard/product/new" className="button button-dark">Add a product <ArrowRight size={16}/></Link><Link href="/dashboard?tab=settings" className="text-link">Customize your shop <ArrowUpRight size={15}/></Link></div></div><Flower2 className="welcome-flower" size={120} strokeWidth={0.8}/></div><ShareShop slug={store.slug} name={store.name}/><div className="dashboard-card getting-started"><div className="card-title"><div><h3>Make yourself at home</h3><p>A few little steps to get your shop ready for the world.</p></div></div><Link href="/dashboard?tab=settings"><span className="check-circle"><Check size={15}/></span><div><strong>Create your shop</strong><small>You’re here — that’s the first step!</small></div><ArrowUpRight size={17}/></Link><Link href="/dashboard?tab=settings"><span className={`check-circle ${store.description ? "" : "unchecked"}`}>{store.description ? <Check size={15}/> : "2"}</span><div><strong>Tell your story</strong><small>Add a description and choose your shop theme.</small></div><ArrowUpRight size={17}/></Link><Link href="/dashboard/product/new"><span className={`check-circle ${shopProducts.length ? "" : "unchecked"}`}>{shopProducts.length ? <Check size={15}/> : "3"}</span><div><strong>Add your first product</strong><small>Share something wonderful with the world.</small></div><ArrowUpRight size={17}/></Link></div><div className="dashboard-card overview-orders"><div className="card-title"><div><h3>Recent orders</h3><p>The latest from the people who love your shop.</p></div><Link href="/dashboard?tab=orders">View all <ArrowRight size={15}/></Link></div>{shopOrders.length === 0 ? <div className="dash-empty"><ShoppingBag size={30} strokeWidth={1.2}/><strong>No orders just yet.</strong><span>When your first order arrives, you’ll see it here.</span></div> : shopOrders.slice(0, 3).map((order) => <div className="overview-order" key={order.id}><div><strong>#{shortOrderId(order.id)}</strong><small>{order.buyerName} · {order.createdAt.toLocaleDateString("en-US", { month: "short", day: "numeric", year: "numeric" })}</small></div><span className={`status-pill status-${order.status}`}>{order.status}</span><strong>{formatMoney(order.subtotalCents, order.currency)}</strong></div>)}</div></>}
  {tab === "products" && <div className="dashboard-card"><div className="card-title"><div><h3>All products</h3><p>{shopProducts.length} {shopProducts.length === 1 ? "product" : "products"} in your shop</p></div></div>{shopProducts.length === 0 ? <div className="dash-empty big"><Package size={36} strokeWidth={1.1}/><strong>Let’s fill those shelves.</strong><span>Your products will live here. Start by adding your first one.</span><Link href="/dashboard/product/new" className="button button-dark"><Plus size={16}/> Add your first product</Link></div> : <div className="dashboard-product-list">{shopProducts.map((product) => <div className="dashboard-product-row" key={product.id}><Link href={`/dashboard/product/${product.id}`} className="dash-product-image">{product.hasImage ? <img src={`/api/product-image/${product.id}`} alt=""/> : <Flower2 size={22}/>}</Link><div className="dash-product-name"><Link href={`/dashboard/product/${product.id}`}>{product.name}</Link><small>{product.category}</small></div><span className={`status-pill status-${product.status}`}>{product.status}</span><span className="dash-stock">{product.inventory} in stock</span><strong>{formatMoney(product.priceCents, store.currency)}</strong><Link href={`/dashboard/product/${product.id}`} className="dash-edit">Edit <ArrowUpRight size={14}/></Link></div>)}</div>}</div>}
  {tab === "orders" && <div className="dashboard-card"><div className="card-title"><div><h3>All orders</h3><p>Review direct orders and verified Paystack payments in one place.</p></div></div>{shopOrders.length === 0 ? <div className="dash-empty big"><ClipboardList size={36} strokeWidth={1.1}/><strong>No orders yet.</strong><span>When a customer places an order, all the details will appear here.</span><Link href={`/shop/${store.slug}`} className="text-link">Visit your shop <ArrowUpRight size={15}/></Link></div> : <div className="order-list">{shopOrders.map((order) => <details className="order-card" key={order.id}><summary><div><strong>#{shortOrderId(order.id)}</strong><small>{order.buyerName} · {order.createdAt.toLocaleDateString("en-US", { month: "short", day: "numeric", year: "numeric" })}</small></div><span className={`status-pill status-${order.status}`}>{order.status}</span><span className={`status-pill ${order.paymentStatus === "paid" ? "status-active" : "status-draft"}`}>{order.paymentProvider === "paystack" && order.paymentId && paymentModes.get(order.paymentId) === "test" ? "TEST · " : ""}{order.paymentStatus}</span><strong>{formatMoney(order.subtotalCents, order.currency)}</strong><span className="order-expand">View details +</span></summary><div className="order-detail"><div className="order-detail-grid"><div><h4>Customer</h4><strong>{order.buyerName}</strong><a href={`mailto:${order.buyerEmail}`}>{order.buyerEmail}</a><p>{order.address}<br/>{order.city}, {order.postalCode}<br/>{order.country}</p>{order.note && <p><strong>Note:</strong> {order.note}</p>}</div><div><h4>Items</h4>{items.filter((item) => item.orderId === order.id).map((item) => <div className="order-line" key={item.id}><span>{item.productName} × {item.quantity}</span><strong>{formatMoney(item.unitPriceCents * item.quantity, order.currency)}</strong></div>)}<div className="order-line order-line-total"><span>Item subtotal</span><strong>{formatMoney(order.subtotalCents, order.currency)}</strong></div><small>Shipping and any taxes are arranged directly with the customer.</small></div></div>{order.paymentProvider === "paystack" && <div className="order-payment-notice">{order.paymentId && paymentModes.get(order.paymentId) === "test" ? "TEST PAYMENT — no real money was charged. Do not fulfill this order." : order.paymentStatus === "paid" ? "Payment verified by Paystack. Refunds and cancellations must be handled in Paystack." : "Awaiting Paystack verification. Do not fulfill or collect payment again while this is pending."}</div>}<div className="order-actions">{order.paymentProvider === "paystack" && order.paymentStatus !== "paid" && <form action={refreshPaymentAction}><input type="hidden" name="orderId" value={order.id}/><button type="submit">Check payment status</button></form>}{!["cancelled", "completed"].includes(order.status) && (order.paymentProvider === "manual" || (order.paymentStatus === "paid" && (!order.paymentId || paymentModes.get(order.paymentId) !== "test"))) && <form action={updateOrderAction}><input type="hidden" name="orderId" value={order.id}/><select name="status" defaultValue={order.status} aria-label="Order status"><option value="pending">Pending</option><option value="accepted">Accepted</option><option value="shipped">Shipped</option><option value="completed">Completed</option>{order.paymentProvider === "manual" && <option value="cancelled">Cancelled (restore stock)</option>}</select><button type="submit">Update status</button></form>}{order.paymentProvider === "manual" && <form action={updateOrderAction}><input type="hidden" name="orderId" value={order.id}/><input type="hidden" name="paymentStatus" value={order.paymentStatus === "paid" ? "unpaid" : "paid"}/><button type="submit">Mark as {order.paymentStatus === "paid" ? "unpaid" : "paid"}</button></form>}</div></div></details>)}</div>}</div>}
  {tab === "payments" && <PaymentSettings currency={store.currency} locked={shopProducts.length > 0 || shopOrders.length > 0 || !!store.paystackSubaccount} configured={!!config} mode={config?.mode || null} connected={!!(config && store.paystackSubaccount && store.paystackMode === config.mode)} bankName={store.payoutBankName} accountName={store.payoutAccountName} last4={store.payoutLast4} needsReconnect={!!(config && store.paystackSubaccount && store.paystackMode !== config.mode)}/>}
  {tab === "settings" && <StoreSettingsForm store={store}/>}</div></main>;
}
```

### `src/app/dashboard/product/[id]/page.tsx`

```tsx
import Link from "next/link";
import { notFound, redirect } from "next/navigation";
import { and, eq } from "drizzle-orm";
import { z } from "zod";
import { ArrowLeft } from "lucide-react";
import { db } from "@/db";
import { products, stores } from "@/db/schema";
import { getUser } from "@/lib/auth";
import { ProductForm } from "@/components/product-form";

export const dynamic = "force-dynamic";
export default async function EditProductPage({ params }: { params: Promise<{ id: string }> }) {
  const user = await getUser();
  if (!user) redirect("/login");
  const [store] = await db.select().from(stores).where(eq(stores.ownerId, user.id)).limit(1);
  if (!store) redirect("/signup");
  const { id } = await params;
  let product = null;
  if (id !== "new") {
    if (!z.string().uuid().safeParse(id).success) notFound();
    const [found] = await db.select().from(products).where(and(eq(products.id, id), eq(products.storeId, store.id))).limit(1);
    if (!found) notFound();
    product = { id: found.id, name: found.name, description: found.description, category: found.category, priceCents: found.priceCents, inventory: found.inventory, status: found.status, hasImage: !!found.image };
  }
  return <main className="wrap editor-page"><Link href="/dashboard?tab=products" className="back-link"><ArrowLeft size={15}/> Back to products</Link><div className="editor-heading"><span className="section-kicker"><span>✳</span> {product ? "MAKE IT JUST RIGHT" : "SOMETHING GOOD IS COMING"}</span><h1>{product ? "Edit your product." : "Add a product."}</h1><p>{product ? "A few little changes can make a big difference." : "Tell us all about the thing you want to share with the world."}</p></div><ProductForm product={product} currency={store.currency}/></main>;
}
```

### `src/app/layout.tsx`

```tsx
import type { Metadata } from "next";
import type { ReactNode } from "react";
import { CartProvider } from "@/components/cart-provider";
import { SavedProvider } from "@/components/saved-provider";
import { Header } from "@/components/header";
import { Footer } from "@/components/footer";
import { getUser } from "@/lib/auth";
import "./globals.css";

const TITLE = "ZMAT — Good finds. Good people.";
const DESCRIPTION = "A marketplace for independent shops, thoughtful finds, and the people behind them. Open your shop for free.";

function appOrigin(): URL | null {
  try {
    if (!process.env.APP_URL) return null;
    const url = new URL(process.env.APP_URL);
    if (url.username || url.password || (url.protocol !== "https:" && url.hostname !== "localhost" && url.hostname !== "127.0.0.1")) return null;
    return url;
  } catch { return null; }
}

export const metadata: Metadata = {
  metadataBase: appOrigin() ?? undefined,
  title: TITLE,
  description: DESCRIPTION,
  applicationName: "ZMAT",
  keywords: ["ZMAT", "marketplace", "independent shops", "online store", "small business", "handmade"],
  alternates: { canonical: "/" },
  icons: { icon: "/favicon.svg" },
  ...(appOrigin()
    ? {
        openGraph: { type: "website", siteName: "ZMAT", title: TITLE, description: DESCRIPTION, url: "/", images: [{ url: "/images/marketplace-hero.jpg", width: 1600, height: 1200, alt: "A sunlit arrangement of flowers and handmade ceramics" }] },
        twitter: { card: "summary_large_image" as const, site: "@zmat", title: TITLE, description: DESCRIPTION },
      }
    : {}),
};

export default async function RootLayout({ children }: { children: ReactNode }) {
  const user = await getUser();
  return <html lang="en"><body><CartProvider><SavedProvider><Header signedIn={!!user}/>{children}<Footer/></SavedProvider></CartProvider></body></html>;
}
```

### `src/app/login/page.tsx`

```tsx
import Link from "next/link";
import { redirect } from "next/navigation";
import { ArrowLeft, Flower2 } from "lucide-react";
import { getUser } from "@/lib/auth";
import { AuthForm } from "@/components/auth-form";

export default async function LoginPage() {
  if (await getUser()) redirect("/dashboard");
  return <main className="auth-page auth-page-login wrap"><div className="auth-visual"><div className="auth-visual-top"><span>✳ GOOD TO SEE YOU AGAIN</span><Flower2 size={27}/></div><div><h1>Welcome back<br/>to your <em>little<br/>corner.</em></h1><p>Pick up where you left off. There are good things waiting for you.</p></div><span className="auth-visual-bottom">GOOD FINDS. GOOD PEOPLE. GOOD FOR YOU. ✳</span></div><div className="auth-panel"><Link href="/" className="back-link"><ArrowLeft size={15}/> Back to the market</Link><div className="auth-heading"><span className="section-kicker"><span>✳</span> HELLO AGAIN</span><h2>Welcome <em>back.</em></h2><p>Sign in to manage your shop and your orders.</p></div><AuthForm mode="login"/></div></main>;
}
```

### `src/app/manifest.ts`

```typescript
import type { MetadataRoute } from "next";

export default function manifest(): MetadataRoute.Manifest {
  return {
    name: "ZMAT — Good finds. Good people.",
    short_name: "ZMAT",
    description: "A marketplace for independent shops, thoughtful finds, and the people behind them. Open your shop for free.",
    start_url: "/",
    display: "standalone",
    background_color: "#fffefb",
    theme_color: "#1f4032",
    icons: [{ src: "/favicon.svg", sizes: "any", type: "image/svg+xml" }],
  };
}
```

### `src/app/marketplace/page.tsx`

```tsx
import Link from "next/link";
import { and, asc, desc, eq, ilike, or, sql } from "drizzle-orm";
import { ArrowLeft, ArrowRight, Flower2, Search, SlidersHorizontal, Store } from "lucide-react";
import { db } from "@/db";
import { products, stores } from "@/db/schema";
import { CATEGORIES } from "@/lib/catalog";
import { ProductCard } from "@/components/product-card";

export const dynamic = "force-dynamic";
const PAGE_SIZE = 24;

export default async function MarketplacePage({ searchParams }: { searchParams: Promise<{ q?: string; category?: string; sort?: string; page?: string }> }) {
  const params = await searchParams;
  const query = typeof params.q === "string" ? params.q.trim().slice(0, 100) : "";
  const category = typeof params.category === "string" && CATEGORIES.some((item) => item === params.category) ? params.category : "";
  const sort = typeof params.sort === "string" && ["newest", "price-low", "price-high"].includes(params.sort) ? params.sort : "newest";
  const requestedPage = typeof params.page === "string" ? Math.max(1, Math.min(100000, Number.parseInt(params.page, 10) || 1)) : 1;
  const conditions = [eq(products.status, "active")];
  if (category) conditions.push(eq(products.category, category));
  if (query) conditions.push(or(ilike(products.name, `%${query}%`), ilike(products.description, `%${query}%`), ilike(stores.name, `%${query}%`))!);
  const [count] = await db.select({ value: sql<number>`count(*)::int` }).from(products).innerJoin(stores, eq(products.storeId, stores.id)).where(and(...conditions));
  const total = count.value;
  const pages = Math.max(1, Math.ceil(total / PAGE_SIZE));
  const page = Math.min(requestedPage, pages);
  const listings = await db.select({ id: products.id, name: products.name, priceCents: products.priceCents, inventory: products.inventory, category: products.category, hasImage: sql<boolean>`${products.image} is not null`, storeName: stores.name, storeSlug: stores.slug, currency: stores.currency }).from(products).innerJoin(stores, eq(products.storeId, stores.id)).where(and(...conditions)).orderBy(sort === "newest" ? desc(products.createdAt) : asc(stores.currency), sort === "price-low" ? asc(products.priceCents) : sort === "price-high" ? desc(products.priceCents) : desc(products.createdAt)).limit(PAGE_SIZE).offset((page - 1) * PAGE_SIZE);
  function href(value: string, nextPage = 1) { const next = new URLSearchParams(); if (value) next.set("category", value); if (query) next.set("q", query); if (sort !== "newest") next.set("sort", sort); if (nextPage > 1) next.set("page", String(nextPage)); return `/marketplace${next.size ? `?${next}` : ""}`; }
  return <main className="marketplace-page"><section className="marketplace-intro"><div className="wrap marketplace-intro-inner"><div><span className="section-kicker"><span>✳</span> WELCOME TO THE MARKET</span><h1>Find something <em>good.</em></h1><p>Meet your next favorite thing, and the independent people behind it.</p></div><div className="intro-doodle"><Flower2 size={80} strokeWidth={0.8}/><span>GOOD FINDS<br/>LIVE HERE</span></div></div></section><section className="wrap market-browser"><div className="category-pills"><Link className={!category ? "active" : ""} href={href("")}>All finds</Link>{CATEGORIES.map((item) => <Link key={item} className={category === item ? "active" : ""} href={href(item)}>{item}</Link>)}</div><div className="browse-toolbar"><div><h2>{category || (query ? "Search results" : "All the good things")}</h2><p>{total} {total === 1 ? "find" : "finds"}{query ? ` for “${query}”` : ""}</p></div><form action="/marketplace" className="browse-form"><label className="browse-search"><Search size={17}/><input name="q" placeholder="Search the market" defaultValue={query} aria-label="Search the marketplace"/></label>{category && <input type="hidden" name="category" value={category}/>}<label className="sort-label"><SlidersHorizontal size={16}/><select name="sort" defaultValue={sort} aria-label="Sort products"><option value="newest">Newest first</option><option value="price-low">Price: low to high (by currency)</option><option value="price-high">Price: high to low (by currency)</option></select></label><button className="button-small" type="submit">Apply</button></form></div>{listings.length ? <><div className="product-grid market-product-grid">{listings.map((product) => <ProductCard key={product.id} product={product}/>)}</div>{pages > 1 && <nav className="pagination" aria-label="Marketplace pages">{page > 1 ? <Link href={href(category, page - 1)}><ArrowLeft size={15}/> Previous</Link> : <span/>}<strong>Page {page} of {pages}</strong>{page < pages ? <Link href={href(category, page + 1)}>Next <ArrowRight size={15}/></Link> : <span/>}</nav>}</> : <div className="browse-empty"><div className="browse-empty-icon"><Store size={48} strokeWidth={1.1}/><span>✳</span></div><span className="eyebrow-small">{query || category ? "NOTHING HERE JUST YET" : "A LITTLE SPACE FOR BIG IDEAS"}</span><h2>{query || category ? "No finds to show just yet." : "The shelves are waiting."}</h2><p>{query || category ? "Try another search or explore a different category. Wonderful things are on their way." : "We're making room for real shops and real products. Be part of the beginning and open your shop for free."}</p><div className="empty-actions">{(query || category) && <Link className="button button-dark" href="/marketplace">See all finds <ArrowRight size={17}/></Link>}<Link className={query || category ? "text-link" : "button button-dark"} href="/signup">Open your free shop <ArrowRight size={17}/></Link></div></div>}</section></main>;
}
```

### `src/app/not-found.tsx`

```tsx
import Link from "next/link";
import { ArrowRight, Flower2 } from "lucide-react";

export default function NotFound() {
  return <main className="not-found-page wrap"><div className="not-found-flower"><Flower2 size={50} strokeWidth={1}/></div><span className="section-kicker"><span>✳</span> A LITTLE OFF THE BEATEN PATH</span><h1>Well, this is <em>unexpected.</em></h1><p>We couldn’t find the page you were looking for. Let’s get you back to the good stuff.</p><Link className="button button-dark" href="/marketplace">Explore the marketplace <ArrowRight size={17}/></Link></main>;
}
```

### `src/app/order/confirmation/page.tsx`

```tsx
import type { Metadata } from "next";
import Link from "next/link";
import { eq, inArray } from "drizzle-orm";
import { z } from "zod";
import { ArrowRight, Check, Flower2, Mail } from "lucide-react";
import { db } from "@/db";
import { orders, payments, stores } from "@/db/schema";
import { formatMoney, shortOrderId } from "@/lib/catalog";
import { ClearPaidCart } from "@/components/clear-paid-cart";

export const dynamic = "force-dynamic";
export const metadata: Metadata = { title: "Your order | ZMAT", robots: { index: false, follow: false } };
export default async function ConfirmationPage({ searchParams }: { searchParams: Promise<{ orders?: string; reference?: string }> }) {
  const params = await searchParams;
  const ids = typeof params.orders === "string" ? [...new Set(params.orders.split(","))] : [];
  const valid = ids.length > 0 && ids.length <= 50 && ids.every((id) => z.string().uuid().safeParse(id).success);
  const receipts = valid ? await db.select({ id: orders.id, storeName: stores.name, contactEmail: stores.contactEmail, totalCents: orders.subtotalCents, currency: orders.currency, status: orders.status, paymentStatus: orders.paymentStatus, paymentProvider: orders.paymentProvider, reference: payments.reference, paymentMode: payments.mode }).from(orders).innerJoin(stores, eq(orders.storeId, stores.id)).leftJoin(payments, eq(orders.paymentId, payments.id)).where(inArray(orders.id, ids)) : [];
  if (!receipts.length) return <main className="wrap confirmation-page"><div className="confirmation-icon"><Flower2 size={32}/></div><span className="section-kicker"><span>✳</span> NOTHING TO SHOW JUST YET</span><h1>No order <em>found.</em></h1><p>This confirmation link is missing or no longer available. Head back to the marketplace to find something good.</p><Link href="/marketplace" className="button button-dark">Explore the market <ArrowRight size={17}/></Link></main>;
  const paidOnline = receipts.every((order) => order.paymentProvider === "paystack" && order.paymentStatus === "paid");
  const verifiedReference = typeof params.reference === "string" && paidOnline && receipts.every((order) => order.reference === params.reference) ? params.reference : "";
  const testPayment = paidOnline && receipts.some((order) => order.paymentMode === "test");
  const waitingOnline = receipts.some((order) => order.paymentProvider === "paystack" && order.paymentStatus !== "paid");
  return <main className="wrap confirmation-page">{verifiedReference && <ClearPaidCart reference={verifiedReference}/>}<div className="confirmation-icon"><Check size={32}/><Flower2 size={23}/></div><span className="section-kicker"><span>✳</span> THAT WAS A GOOD IDEA</span><h1>{waitingOnline ? <>Your order is <em>pending.</em></> : <>Your order is <em>in.</em></>}</h1><p>{paidOnline ? (testPayment ? "This is a test payment. No real money was charged and the order should not be fulfilled." : "Paystack has confirmed your payment. Your order has been sent to the shop; contact them to arrange delivery and any additional charges.") : waitingOnline ? "Payment has not been confirmed yet. Check the payment status before placing this order again." : `Your order has been sent to the ${receipts.length > 1 ? "shops" : "shop"}. No payment has been collected here; contact the seller directly to arrange payment and delivery.`}</p><div className="confirmation-orders">{receipts.map((order) => <div className="confirmation-order" key={order.id}><div><small>ORDER #{shortOrderId(order.id)}</small><strong>{order.storeName}</strong><a href={`mailto:${order.contactEmail}?subject=${encodeURIComponent(`Order ${shortOrderId(order.id)}`)}`}><Mail size={14}/> {order.contactEmail}</a><div className="receipt-status"><span className={`status-pill status-${order.status}`}>{order.status}</span><span className={`status-pill ${order.paymentStatus === "paid" ? "status-active" : "status-draft"}`}>{order.paymentMode === "test" ? "TEST · " : ""}{order.paymentStatus}</span></div></div><span>{formatMoney(order.totalCents, order.currency)}</span></div>)}</div><div className="confirmation-reminder"><strong>What happens next?</strong><span>The seller can see your order in their dashboard. Contact the shop to agree on delivery and any applicable taxes. Save this page to check your order status later.</span>{waitingOnline && receipts[0].reference && <Link href={`/payment/status?reference=${encodeURIComponent(receipts[0].reference)}`}>Check payment status <ArrowRight size={14}/></Link>}</div><Link href="/marketplace" className="button button-dark">Keep exploring <ArrowRight size={17}/></Link></main>;
}
```

### `src/app/page.tsx`

```tsx
import Link from "next/link";
import { desc, eq, sql } from "drizzle-orm";
import { ArrowDown, ArrowRight, ArrowUpRight, Check, Coffee, Flower2, Gem, Heart, House, Leaf, Palette, Shirt, ShoppingBag, Sparkles, Store } from "lucide-react";
import { db } from "@/db";
import { products, stores } from "@/db/schema";
import { ProductCard } from "@/components/product-card";
import { HeroArt } from "@/components/hero-art";

export const dynamic = "force-dynamic";

const categories = [
  { name: "Home & living", detail: "MAKE YOURSELF AT HOME", icon: House, color: "peach" },
  { name: "Art & collectibles", detail: "A LITTLE MORE YOU", icon: Palette, color: "lilac" },
  { name: "Jewelry & accessories", detail: "THE FINISHING TOUCH", icon: Gem, color: "yellow" },
  { name: "Clothing", detail: "WEAR IT YOUR WAY", icon: Shirt, color: "blue" },
  { name: "Beauty & wellness", detail: "A MOMENT FOR YOU", icon: Leaf, color: "sage" },
  { name: "Food & drink", detail: "MADE TO BE SAVORED", icon: Coffee, color: "rose" },
];

export default async function HomePage() {
  const latest = await db.select({ id: products.id, name: products.name, priceCents: products.priceCents, inventory: products.inventory, category: products.category, hasImage: sql<boolean>`${products.image} is not null`, storeName: stores.name, storeSlug: stores.slug, currency: stores.currency }).from(products).innerJoin(stores, eq(products.storeId, stores.id)).where(eq(products.status, "active")).orderBy(desc(products.createdAt)).limit(4);
  return <main>
    <section className="hero-shell"><div className="wrap hero-grid">
      <div className="hero-copy"><div className="hero-kicker"><span>✳</span> A MARKETPLACE FOR THE INDEPENDENT</div><h1>Good things<br/>have a <em>story.</em></h1><p>Discover thoughtful finds from independent shops, and the wonderfully real people behind them.</p><div className="hero-actions"><Link href="/marketplace" className="button button-dark">Explore the marketplace <ArrowRight size={18}/></Link><Link href="/sell" className="text-link">Have a shop? Start here <ArrowUpRight size={16}/></Link></div><div className="hero-footnote"><div className="little-stars"><Flower2 size={18}/><Flower2 size={18}/><Flower2 size={18}/></div><span>GOOD FINDS. GOOD PEOPLE. <strong>ALL ARE WELCOME.</strong></span></div></div>
      <HeroArt/>
    </div><a className="hero-scroll" href="#categories"><ArrowDown size={14}/> SCROLL TO EXPLORE</a></section>
    <div className="promise-bar"><div className="wrap promise-inner"><span><Flower2/> Independent by nature</span><i>✳</i><span><Heart/> Made with more meaning</span><i>✳</i><span><ShoppingBag/> A home for small businesses</span><i>✳</i><span><Sparkles/> Free to get started</span></div></div>
    <section className="section wrap categories-section" id="categories"><div className="section-heading"><div><span className="section-kicker"><span>✳</span> A LITTLE BIT OF EVERYTHING</span><h2>Find your kind of thing<span className="accent-dot">.</span></h2><p>Good taste comes in all shapes and sizes.</p></div><Link className="section-link" href="/marketplace">Explore all categories <ArrowRight size={17}/></Link></div><div className="category-grid">{categories.map(({name, detail, icon: Icon, color}, index) => <Link className={`category-card category-${color}`} href={`/marketplace?category=${encodeURIComponent(name)}`} key={name}><div className="category-card-top"><span>0{index + 1}</span><ArrowUpRight size={18}/></div><div className="category-icon"><Icon size={47} strokeWidth={1.1}/></div><div className="category-bottom"><small>{detail}</small><strong>{name}</strong></div></Link>)}</div></section>
    <section className="section market-section"><div className="wrap"><div className="section-heading"><div><span className="section-kicker"><span>✳</span> THE GOOD STUFF</span><h2>Fresh from the community<span className="accent-dot">.</span></h2><p>Thoughtful things, brought to life by independent people.</p></div><Link className="section-link" href="/marketplace">See the whole market <ArrowRight size={17}/></Link></div>{latest.length ? <div className="product-grid">{latest.map((product) => <ProductCard product={product} key={product.id}/>)}</div> : <div className="empty-market"><div className="empty-art"><span className="empty-spark one">✳</span><Store size={65} strokeWidth={1}/><span className="empty-spark two">✦</span></div><div className="empty-copy"><span className="eyebrow-small">A FRESH START LOOKS GOOD ON US</span><h3>Good things are on their way.</h3><p>Our marketplace is just getting started. No make-believe products here — just room for real people and the brilliant things they create.</p><Link href="/signup" className="inline-arrow">Be the first to open a shop <ArrowRight size={16}/></Link></div><div className="empty-side-note">MADE FOR<br/><em>new beginnings.</em> <Flower2 size={23}/></div></div>}</div></section>
    <section className="growth-section"><div className="wrap growth-inner"><div className="growth-copy"><span className="section-kicker"><span>✳</span> MADE FOR WHAT'S NEXT</span><h2>A little shop.<br/><em>A world of possibility.</em></h2><p>From your first listing to your next big chapter, bring your ideas, your customers, and your business together in one beautiful place.</p><div className="growth-points"><span><Check size={15}/> A storefront that feels like you</span><span><Check size={15}/> Smart tools for real growth</span><span><Check size={15}/> Payouts built for your next chapter</span></div><Link href="/sell" className="button button-dark">Explore seller tools <ArrowRight size={17}/></Link></div><div className="growth-stage" aria-hidden="true"><div className="growth-glow"></div><div className="growth-back-card"><span>✳ YOUR SPACE TO GROW</span><div></div><div></div><div></div></div><div className="growth-main-card"><div className="growth-card-top"><span>✳ ZMAT.</span><small>YOUR SHOP, YOUR WAY</small></div><div className="growth-card-flower"><Flower2 size={58} strokeWidth={1}/></div><strong>Made for<br/><em>your kind of magic.</em></strong><div className="growth-card-bottom"><span>STOREFRONT</span><span>PAYMENTS</span><span>COMMUNITY</span></div></div><div className="growth-chip"><Sparkles size={17}/> THE FUTURE IS YOURS</div><div className="growth-sphere">✳</div></div></div></section>
    <section className="section wrap story-section" id="about"><div className="story-image"><img src="/images/maker-story.jpg" alt="A maker carefully wrapping an order at their worktable"/><div className="story-image-tag"><span>✳</span> MADE BY PEOPLE, FOR PEOPLE</div></div><div className="story-copy"><span className="section-kicker"><span>✳</span> A PLACE TO BELONG</span><h2>Big ideas deserve<br/>a little <em>spotlight.</em></h2><p>Whether you make, curate, or dream up something wonderful, ZMAT is a place to share it with the world. Set up your own beautiful shop and make yourself at home.</p><div className="story-checks"><span><Check size={15}/> Your very own storefront</span><span><Check size={15}/> Easy-to-use selling tools</span><span><Check size={15}/> Free to open your shop</span></div><Link href="/signup" className="button button-dark">Open your free shop <ArrowRight size={18}/></Link><Link href="/sell" className="story-learn">See how it works <ArrowUpRight size={15}/></Link></div></section>
    <section className="manifesto"><div className="wrap manifesto-inner"><Flower2 className="manifesto-flower" size={44} strokeWidth={1.3}/><div><span>THE ZMAT WAY</span><h2>Good things grow when<br/><em>we grow together.</em></h2></div><p>More than a marketplace, we’re making space for the people, ideas, and little businesses that make life interesting.</p><Link href="/sell" className="round-arrow" aria-label="Learn more about selling"><ArrowUpRight size={22}/></Link></div></section>
  </main>;
}
```

### `src/app/payment/status/page.tsx`

```tsx
import type { Metadata } from "next";
import Link from "next/link";
import { eq } from "drizzle-orm";
import { ArrowRight, Clock3, Mail } from "lucide-react";
import { db } from "@/db";
import { orders, payments, stores } from "@/db/schema";
import { verifyPaystackPayment } from "@/lib/paystack";

export const dynamic = "force-dynamic";
export const metadata: Metadata = { title: "Payment status | ZMAT", robots: { index: false, follow: false } };
export default async function PaymentStatusPage({ searchParams }: { searchParams: Promise<{ reference?: string }> }) {
  const { reference = "" } = await searchParams;
  if (!/^[A-Za-z0-9.=-]{1,100}$/.test(reference)) return <main className="wrap confirmation-page"><h1>Payment not found.</h1><Link href="/marketplace" className="button button-dark">Explore the market <ArrowRight size={16}/></Link></main>;
  const [payment] = await db.select().from(payments).where(eq(payments.reference, reference)).limit(1);
  if (!payment) return <main className="wrap confirmation-page"><h1>Payment not found.</h1><Link href="/marketplace" className="button button-dark">Explore the market <ArrowRight size={16}/></Link></main>;
  let status = payment.status;
  try { const result = await verifyPaystackPayment(reference); if (result) status = result.status; } catch { /* A later refresh or webhook can verify it. */ }
  const shops = await db.select({ id: orders.id, name: stores.name, email: stores.contactEmail }).from(orders).innerJoin(stores, eq(orders.storeId, stores.id)).where(eq(orders.paymentId, payment.id));
  const receipt = `/order/confirmation?orders=${encodeURIComponent(shops.map((shop) => shop.id).join(","))}&reference=${encodeURIComponent(reference)}`;
  return <main className="wrap confirmation-page"><div className="confirmation-icon"><Clock3 size={32}/></div><span className="section-kicker"><span>✳</span> PAYMENT STATUS</span><h1>{status === "success" ? <>Payment <em>confirmed.</em></> : <>We’re checking <em>your payment.</em></>}</h1><p>{status === "success" ? (payment.mode === "test" ? "This is a test payment. No real money was charged, and the order should not be fulfilled." : "Paystack has confirmed your payment. Your shops can now see that your order is paid.") : "Your payment has not been confirmed yet. Please don’t place the same order again while it is being checked. Refresh this page or contact the shop if you need help."}</p><div className="confirmation-reminder"><strong>Reference: {reference}</strong><span>Stock is reserved while the payment is being reconciled. Shipping and any taxes are arranged with each shop separately.</span>{shops.map((shop) => <a key={shop.id} href={`mailto:${shop.email}?subject=${encodeURIComponent(`Payment ${reference}`)}`}><Mail size={14}/> Contact {shop.name}</a>)}</div>{status === "success" ? <Link href={receipt} className="button button-dark">View your order <ArrowRight size={17}/></Link> : <a href={`/payment/status?reference=${encodeURIComponent(reference)}`} className="button button-dark">Check again <ArrowRight size={17}/></a>}</main>;
}
```

### `src/app/product/[id]/page.tsx`

```tsx
import type { Metadata } from "next";
import Link from "next/link";
import { notFound } from "next/navigation";
import { and, eq } from "drizzle-orm";
import { z } from "zod";
import { ArrowLeft, ArrowUpRight, Flower2, Heart, PackageCheck, Store } from "lucide-react";
import { db } from "@/db";
import { products, stores } from "@/db/schema";
import { formatMoney } from "@/lib/catalog";
import { AddToCart } from "@/components/add-to-cart";
import { SaveButton } from "@/components/save-button";
import { getPaystackConfig } from "@/lib/paystack";

export const dynamic = "force-dynamic";
export async function generateMetadata({ params }: { params: Promise<{ id: string }> }): Promise<Metadata> {
  const { id } = await params;
  if (!z.string().uuid().safeParse(id).success) return { title: "Product not found | ZMAT" };
  const [item] = await db.select({ name: products.name, description: products.description, storeName: stores.name }).from(products).innerJoin(stores, eq(products.storeId, stores.id)).where(and(eq(products.id, id), eq(products.status, "active"))).limit(1);
  return item ? { title: `${item.name} · ${item.storeName} | ZMAT`, description: item.description.slice(0, 155) || `Discover ${item.name} from ${item.storeName} on ZMAT.` } : { title: "Product not found | ZMAT" };
}
export default async function ProductPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  if (!z.string().uuid().safeParse(id).success) notFound();
  const [row] = await db.select({ product: products, store: stores }).from(products).innerJoin(stores, eq(products.storeId, stores.id)).where(and(eq(products.id, id), eq(products.status, "active"))).limit(1);
  if (!row) notFound();
  const { product, store } = row;
  const config = getPaystackConfig();
  const onlinePayment = !!(config && store.paystackSubaccount && store.paystackMode === config.mode && ["NGN", "GHS"].includes(store.currency));
  const item = { id: product.id, name: product.name, priceCents: product.priceCents, inventory: product.inventory, hasImage: !!product.image, storeName: store.name, storeSlug: store.slug, currency: store.currency, onlinePayment };
  return <main className="wrap product-page"><Link href="/marketplace" className="back-link"><ArrowLeft size={15}/> Back to the market</Link><div className="product-detail-grid"><div className="product-detail-image">{product.image ? <img src={`/api/product-image/${product.id}`} alt={product.name}/> : <div className="product-placeholder"><Flower2 size={70} strokeWidth={0.8}/><span>Made with care</span></div>}</div><div className="product-detail-copy"><span className="section-kicker"><span>✳</span> {product.category.toUpperCase()}</span><h1>{product.name}</h1><Link className="detail-shop-link" href={`/shop/${store.slug}`}>From {store.name} <ArrowUpRight size={15}/></Link><div className="detail-price">{formatMoney(product.priceCents, store.currency)} <small>{store.currency}</small></div><p className="detail-description">{product.description || "Something special, brought to you by an independent shop."}</p><div className="stock-line"><span className={product.inventory > 0 ? "stock-dot" : "stock-dot sold"}></span>{product.inventory > 0 ? `${product.inventory} available` : "Currently sold out"}</div><AddToCart item={item}/><SaveButton productId={product.id} large/><div className="detail-notes"><div><PackageCheck size={19}/><span><strong>{onlinePayment ? "Secure checkout available" : "Made for real connections"}</strong>{onlinePayment ? "Paystack checkout is available for eligible bags. Delivery is arranged with the seller." : "Payment and delivery are arranged directly with the seller."}</span></div><div><Heart size={19}/><span><strong>Good things, good people</strong>You’re supporting an independent shop.</span></div></div>{(store.shippingPolicy || store.returnPolicy) && <Link className="product-policy-link" href={`/shop/${store.slug}#shop-policies`}>Read this shop’s shipping & return policies <ArrowUpRight size={14}/></Link>}<Link className="store-mini-card" href={`/shop/${store.slug}`}><span><Store size={20}/></span><div><small>MEET THE SHOP</small><strong>{store.name}</strong>{store.location && <em>{store.location}</em>}</div><ArrowUpRight size={18}/></Link></div></div></main>;
}
```

### `src/app/saved/page.tsx`

```tsx
"use client";

import Link from "next/link";
import { useEffect, useState } from "react";
import { ArrowRight, Heart } from "lucide-react";
import { useSaved } from "@/components/saved-provider";
import { ProductCard, type ProductCardData } from "@/components/product-card";

export default function SavedPage() {
  const { ids, ready, clear } = useSaved();
  const [products, setProducts] = useState<ProductCardData[]>([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState("");
  useEffect(() => {
    if (!ready || !ids.length) { setProducts([]); setLoading(false); return; }
    const controller = new AbortController(); setLoading(true); setError("");
    fetch(`/api/saved?ids=${encodeURIComponent(ids.join(","))}`, { signal: controller.signal }).then(async (res) => { if (!res.ok) throw new Error(); return res.json(); }).then((data) => setProducts(data.products)).catch((err) => { if (err.name !== "AbortError") setError("We couldn't load your saved finds. Please try again."); }).finally(() => { if (!controller.signal.aborted) setLoading(false); });
    return () => controller.abort();
  }, [ids, ready]);
  return <main className="wrap saved-page"><div className="saved-heading"><span className="section-kicker"><span>✳</span> YOUR LITTLE COLLECTION</span><h1>Keep the <em>good ones.</em></h1><p>All the things that caught your eye, saved in this browser.</p></div>{error && <div className="form-alert error" role="alert">{error}</div>}{!ready || loading ? <p className="cart-loading">Finding your saved things...</p> : products.length ? <><div className="browse-toolbar"><div><h2>Your saved finds</h2><p>{products.length} {products.length === 1 ? "find" : "finds"}</p></div><button className="clear-saved" onClick={clear}>Clear saved finds</button></div><div className="product-grid">{products.map((product) => <ProductCard key={product.id} product={product}/>)}</div></> : <div className="browse-empty"><div className="browse-empty-icon"><Heart size={46} strokeWidth={1.1}/><span>✳</span></div><h2>{ids.length ? "Those finds aren't available right now." : "A little room for your favorites."}</h2><p>{ids.length ? "Some saved products may no longer be available. Explore more independent shops." : "Tap the heart on anything you love, and it will be right here when you come back."}</p><Link href="/marketplace" className="button button-dark">Explore the market <ArrowRight size={17}/></Link>{ids.length > 0 && <button className="clear-saved" onClick={clear}>Clear unavailable finds</button>}</div>}</main>;
}
```

### `src/app/sell/page.tsx`

```tsx
import Link from "next/link";
import { ArrowRight, ArrowUpRight, Check, Flower2, Heart, LayoutTemplate, PackageCheck, Sparkles, Store } from "lucide-react";
import { THEMES } from "@/lib/catalog";

export default function SellPage() {
  return <main className="sell-page"><section className="sell-hero"><div className="wrap sell-hero-grid"><div><span className="section-kicker"><span>✳</span> FOR THE MAKERS, CURATORS & DREAMERS</span><h1>Your idea called.<br/><em>It wants a shop.</em></h1><p>Make a little space for your big idea. Create a beautiful storefront, share your products, and find your people — for free.</p><div className="hero-actions"><Link href="/signup" className="button button-dark">Start your free shop <ArrowRight size={18}/></Link><a href="#how-it-works" className="text-link">See how it works <ArrowRight size={16}/></a></div><div className="sell-footnote"><Check size={16}/> No subscription. No listing fees. No credit card needed.</div></div><div className="sell-hero-image"><img src="/images/maker-story.jpg" alt="A maker packing a handmade order"/><div className="sell-sticker"><Flower2 size={28}/><span>MADE FOR<br/>YOUR NEXT<br/>CHAPTER</span></div></div></div></section><section className="section wrap steps-section" id="how-it-works"><div className="section-heading centered"><div><span className="section-kicker"><span>✳</span> SIMPLE AS THAT</span><h2>From idea to open for business<span className="accent-dot">.</span></h2><p>Your shop, your story. We’ll help you bring it to life.</p></div></div><div className="steps-grid"><div className="step-card"><span className="step-number">01 / THE BEGINNING</span><div className="step-icon peach"><Store/></div><h3>Make yourself at home.</h3><p>Create your free account, name your shop, and choose a look that feels like you.</p></div><div className="step-card"><span className="step-number">02 / THE GOOD STUFF</span><div className="step-icon yellow"><LayoutTemplate/></div><h3>Add what you love.</h3><p>Upload your own product photos, tell their story, set your prices, and publish when you’re ready.</p></div><div className="step-card"><span className="step-number">03 / THE MAGIC</span><div className="step-icon sage"><PackageCheck/></div><h3>Find your people.</h3><p>Share your shop, receive real orders, and connect with customers directly to arrange payment and delivery.</p></div></div></section><section className="theme-showcase"><div className="wrap theme-showcase-inner"><div><span className="section-kicker"><span>✳</span> A SHOP THAT FEELS LIKE YOU</span><h2>Good looks,<br/><em>no design degree.</em></h2><p>Make a great first impression with a choice of thoughtfully designed storefront themes. Change your look whenever the mood strikes.</p><Link href="/signup" className="text-link">Make it yours <ArrowRight size={17}/></Link></div><div className="theme-previews">{THEMES.map((theme) => <div className="theme-preview" key={theme.value}><div className="theme-preview-window" style={{backgroundColor: theme.color, color: theme.accent}}><div className="preview-top"><span>✳</span><i></i><i></i></div><div className="preview-title">your story<br/><em>starts here.</em></div><div className="preview-blocks"><b></b><b></b><b></b></div></div><div><strong>{theme.label}</strong><span>{theme.description}</span></div></div>)}</div></div></section><section className="section wrap free-section"><div className="free-card"><span className="section-kicker"><span>✳</span> THE PRICE IS RIGHT</span><h2>Big possibility.<br/><em>Zero monthly cost.</em></h2><p>Starting something is hard enough. Opening your shop here is free, with no subscription or listing fees.</p><Link href="/signup" className="button button-light">Let’s get started <ArrowRight size={18}/></Link><Flower2 className="free-flower" size={130} strokeWidth={0.7}/></div><div className="free-benefits"><div><Sparkles/><h3>Make it yours</h3><p>A customizable storefront and your own shareable shop link.</p></div><div><Heart/><h3>Keep the connection</h3><p>Talk directly with the people who love what you do.</p></div><div><ArrowUpRight/><h3>Grow at your pace</h3><p>Manage products, inventory, and orders in one simple place.</p></div></div></section></main>;
}
```

### `src/app/shop/[slug]/page.tsx`

```tsx
import type { Metadata } from "next";
import Link from "next/link";
import { notFound } from "next/navigation";
import { and, desc, eq, sql } from "drizzle-orm";
import { ArrowLeft, ArrowUpRight, Flower2, Mail, MapPin, Store } from "lucide-react";
import { db } from "@/db";
import { products, stores } from "@/db/schema";
import { ProductCard } from "@/components/product-card";

export const dynamic = "force-dynamic";
export async function generateMetadata({ params }: { params: Promise<{ slug: string }> }): Promise<Metadata> {
  const { slug } = await params;
  const [store] = await db.select({ name: stores.name, description: stores.description }).from(stores).where(eq(stores.slug, slug)).limit(1);
  return store ? { title: `${store.name} | ZMAT`, description: store.description.slice(0, 155) || `Explore ${store.name}, an independent shop on ZMAT.` } : { title: "Shop not found | ZMAT" };
}
export default async function StorePage({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
  const [store] = await db.select().from(stores).where(eq(stores.slug, slug)).limit(1);
  if (!store) notFound();
  const listings = await db.select({ id: products.id, name: products.name, priceCents: products.priceCents, inventory: products.inventory, category: products.category, hasImage: sql<boolean>`${products.image} is not null`, storeName: sql<string>`${store.name}`, storeSlug: sql<string>`${store.slug}`, currency: sql<string>`${store.currency}` }).from(products).where(and(eq(products.storeId, store.id), eq(products.status, "active"))).orderBy(desc(products.createdAt));
  const theme = ["studio", "clay", "coast"].includes(store.theme) ? store.theme : "studio";
  return <main className={`storefront store-theme-${theme}`}><section className="store-hero"><div className="wrap"><Link href="/marketplace" className="back-link"><ArrowLeft size={15}/> Explore the market</Link><div className="store-hero-content"><div className="store-monogram">{store.name.charAt(0).toUpperCase()}<Flower2 size={22}/></div><div><span className="section-kicker"><span>✳</span> AN INDEPENDENT SHOP ON ZMAT</span><h1>{store.name}<span>.</span></h1><p>{store.description || "Welcome to our little corner of the market. Thanks for stopping by."}</p><div className="store-info">{store.location && <span><MapPin size={15}/>{store.location}</span>}<a href={`mailto:${store.contactEmail}`}><Mail size={15}/> Contact the shop <ArrowUpRight size={13}/></a></div></div><div className="store-hero-mark"><Flower2 size={90} strokeWidth={0.7}/></div></div></div></section><section className="wrap store-products section"><div className="section-heading"><div><span className="section-kicker"><span>✳</span> FROM OUR SHOP TO YOU</span><h2>Our collection<span className="accent-dot">.</span></h2><p>{listings.length} {listings.length === 1 ? "thoughtful find" : "thoughtful finds"}</p></div></div>{listings.length ? <div className="product-grid">{listings.map((product) => <ProductCard product={product} key={product.id}/>)}</div> : <div className="browse-empty store-empty"><div className="browse-empty-icon"><Store size={46} strokeWidth={1.1}/><span>✳</span></div><h2>A little something is coming.</h2><p>This shop is getting ready to share its first products. Check back soon.</p><Link href="/marketplace" className="text-link">Explore the market <ArrowUpRight size={16}/></Link></div>}
    {(store.shippingPolicy || store.returnPolicy) && <section className="store-policies" id="shop-policies"><span className="section-kicker"><span>✳</span> GOOD TO KNOW</span><h2>Shop policies<span className="accent-dot">.</span></h2><div className="store-policy-grid">{store.shippingPolicy && <div><h3>Shipping & delivery</h3><p>{store.shippingPolicy}</p></div>}{store.returnPolicy && <div><h3>Returns & exchanges</h3><p>{store.returnPolicy}</p></div>}</div></section>}
  </section></main>;
}
```

### `src/app/signup/page.tsx`

```tsx
import Link from "next/link";
import { redirect } from "next/navigation";
import { ArrowLeft, Check, Flower2 } from "lucide-react";
import { getUser } from "@/lib/auth";
import { AuthForm } from "@/components/auth-form";

export default async function SignupPage() {
  if (await getUser()) redirect("/dashboard");
  return <main className="auth-page wrap"><div className="auth-visual"><div className="auth-visual-top"><span>✳ THE START OF SOMETHING GOOD</span><Flower2 size={27}/></div><div><h1>There’s room<br/>for your <em>kind of<br/>wonderful.</em></h1><p>Every great little business starts somewhere. Let’s start yours here.</p><div className="auth-benefits"><span><Check size={15}/> Your own beautiful storefront</span><span><Check size={15}/> Simple tools to manage your shop</span><span><Check size={15}/> Free to open your shop</span></div></div><span className="auth-visual-bottom">GOOD FINDS. GOOD PEOPLE. GOOD FOR YOU. ✳</span></div><div className="auth-panel"><Link href="/" className="back-link"><ArrowLeft size={15}/> Back to the market</Link><div className="auth-heading"><span className="section-kicker"><span>✳</span> COME ON IN</span><h2>Let’s make it <em>official.</em></h2><p>Your very own shop is just a few details away.</p></div><AuthForm mode="signup"/></div></main>;
}
```


## 6. REACT COMPONENTS

### `src/components/add-to-cart.tsx`

```tsx
"use client";

import { useState } from "react";
import Link from "next/link";
import { ArrowRight, Check, ShoppingBag } from "lucide-react";
import { useCart, type CartItem } from "./cart-provider";

export function AddToCart({ item }: { item: Omit<CartItem, "quantity"> }) {
  const { addItem } = useCart();
  const [added, setAdded] = useState(false);
  return <div className="add-to-cart"><button className="button button-dark" disabled={item.inventory < 1} onClick={() => { addItem(item); setAdded(true); }}>{item.inventory < 1 ? "Sold out" : added ? <><Check size={18}/> Added to your bag</> : <><ShoppingBag size={18}/> Add to bag</>} {item.inventory > 0 && !added && <ArrowRight size={18}/>}</button>{added && <Link href="/cart">View your bag <ArrowRight size={15}/></Link>}</div>;
}
```

### `src/components/auth-form.tsx`

```tsx
"use client";

import Link from "next/link";
import { useActionState, useState } from "react";
import { ArrowRight, Eye, EyeOff, LockKeyhole } from "lucide-react";
import { loginAction, registerAction, type ActionState } from "@/app/actions";
import { CURRENCIES } from "@/lib/catalog";

const initialState: ActionState = {};
export function AuthForm({ mode }: { mode: "signup" | "login" }) {
  const isSignup = mode === "signup";
  const [state, action, pending] = useActionState(isSignup ? registerAction : loginAction, initialState);
  const [showPassword, setShowPassword] = useState(false);
  return <form action={action} className="auth-form">
    {state.error && <div className="form-alert error" role="alert">{state.error}</div>}
    {isSignup && <><label>Your name<input name="name" placeholder="The name behind the magic" required minLength={2} maxLength={80} autoComplete="name"/></label><label>Shop name<input name="shopName" placeholder="What will you call your shop?" required minLength={2} maxLength={80}/><small>You can always change this later.</small></label><label>Shop currency<select name="currency" defaultValue="NGN">{CURRENCIES.map((currency) => <option value={currency.code} key={currency.code}>{currency.label}</option>)}</select><small>Choose carefully: prices use this currency. It can be changed before adding products or orders.</small></label></>}
    <label>Email address<input name="email" type="email" placeholder="you@example.com" required maxLength={254} autoComplete="email"/></label>
    <label>Password<div className="password-input"><input name="password" type={showPassword ? "text" : "password"} placeholder={isSignup ? "At least 8 characters" : "Your password"} required minLength={8} maxLength={72} autoComplete={isSignup ? "new-password" : "current-password"}/><button type="button" aria-label={showPassword ? "Hide password" : "Show password"} onClick={() => setShowPassword(!showPassword)}>{showPassword ? <EyeOff size={18}/> : <Eye size={18}/>}</button></div></label>
    <button className="button button-dark auth-submit" disabled={pending} type="submit">{pending ? "Just a moment..." : isSignup ? "Create my free shop" : "Sign in to your shop"} <ArrowRight size={17}/></button>
    <p className="auth-secure"><LockKeyhole size={14}/> {isSignup ? "Free to start. No credit card required." : "Your shop is right where you left it."}</p>
    <p className="auth-switch">{isSignup ? "Already have a shop?" : "New around here?"} <Link href={isSignup ? "/login" : "/signup"}>{isSignup ? "Sign in" : "Open a free shop"} <ArrowRight size={14}/></Link></p>
  </form>;
}
```

### `src/components/cart-provider.tsx`

```tsx
"use client";

import { createContext, useCallback, useContext, useEffect, useMemo, useState } from "react";
import { CURRENCY_CODES } from "@/lib/catalog";

export type CartItem = { id: string; name: string; priceCents: number; inventory: number; hasImage: boolean; storeName: string; storeSlug: string; quantity: number; currency: string; onlinePayment: boolean };
type CartContextValue = { items: CartItem[]; ready: boolean; count: number; addItem: (item: Omit<CartItem, "quantity">) => void; setQuantity: (id: string, quantity: number) => void; removeItem: (id: string) => void; removeItems: (ids: string[]) => void; clearCart: () => void };
const CartContext = createContext<CartContextValue | null>(null);
const STORAGE_KEY = "zmat-market-bag-v1";
export function CartProvider({ children }: { children: React.ReactNode }) {
  const [items, setItems] = useState<CartItem[]>([]);
  const [ready, setReady] = useState(false);
  useEffect(() => {
    try {
      const saved = JSON.parse(localStorage.getItem(STORAGE_KEY) || "[]");
      if (Array.isArray(saved)) setItems(saved.filter((item) => item && typeof item.id === "string" && typeof item.name === "string" && typeof item.priceCents === "number" && typeof item.quantity === "number").slice(0, 50).map((item) => ({ ...item, currency: CURRENCY_CODES.includes(item.currency) ? item.currency : "USD", onlinePayment: item.onlinePayment === true })));
    } catch { /* A damaged or unavailable bag starts empty. */ }
    setReady(true);
  }, []);
  useEffect(() => { if (ready) try { localStorage.setItem(STORAGE_KEY, JSON.stringify(items)); } catch {} }, [items, ready]);
  const addItem = useCallback((item: Omit<CartItem, "quantity">) => setItems((current) => { const existing = current.find((entry) => entry.id === item.id); if (existing) return current.map((entry) => entry.id === item.id ? { ...item, quantity: Math.min(entry.quantity + 1, item.inventory, 99) } : entry); return [...current, { ...item, quantity: 1 }].slice(0, 50); }), []);
  const setQuantity = useCallback((id: string, quantity: number) => setItems((current) => current.map((item) => item.id === id ? { ...item, quantity: Math.max(1, Math.min(quantity, item.inventory, 99)) } : item)), []);
  const removeItem = useCallback((id: string) => setItems((current) => current.filter((item) => item.id !== id)), []);
  const removeItems = useCallback((ids: string[]) => setItems((current) => current.filter((item) => !ids.includes(item.id))), []);
  const clearCart = useCallback(() => setItems([]), []);
  const value = useMemo(() => ({ items, ready, count: items.reduce((sum, item) => sum + item.quantity, 0), addItem, setQuantity, removeItem, removeItems, clearCart }), [items, ready, addItem, setQuantity, removeItem, removeItems, clearCart]);
  return <CartContext.Provider value={value}>{children}</CartContext.Provider>;
}
export function useCart() { const context = useContext(CartContext); if (!context) throw new Error("useCart must be used within CartProvider"); return context; }
```

### `src/components/clear-paid-cart.tsx`

```tsx
"use client";

import { useEffect } from "react";
import { useCart } from "./cart-provider";
export function ClearPaidCart({ reference }: { reference: string }) {
  const { ready, removeItems } = useCart();
  useEffect(() => {
    if (!ready || !reference) return;
    try { const pending = JSON.parse(localStorage.getItem("zmat-pending-payment") || sessionStorage.getItem("zmat-pending-payment") || "null"); if (pending?.reference === reference && Array.isArray(pending.itemIds)) { removeItems(pending.itemIds.filter((id: unknown): id is string => typeof id === "string")); localStorage.removeItem("zmat-pending-payment"); sessionStorage.removeItem("zmat-pending-payment"); } } catch {}
  }, [ready, reference, removeItems]);
  return null;
}
```

### `src/components/footer.tsx`

```tsx
import Link from "next/link";
import { ArrowRight, Flower2 } from "lucide-react";

export function Footer() {
  return <footer className="site-footer">
    <div className="wrap footer-main">
      <div className="footer-brand-block"><Link href="/" className="brand footer-brand"><Flower2 size={30} strokeWidth={2.2}/><span>ZMAT<span className="brand-dot">.</span></span></Link><p>A little corner of the internet for good things and the people who make them.</p><span className="footer-note">INDEPENDENT BY NATURE <span>✳</span></span></div>
      <div className="footer-column"><h3>Come explore</h3><Link href="/marketplace">Shop the market</Link><Link href="/marketplace?category=Home+%26+living">Home & living</Link><Link href="/marketplace?category=Art+%26+collectibles">Art & collectibles</Link><Link href="/marketplace?category=Jewelry+%26+accessories">Jewelry & accessories</Link></div>
      <div className="footer-column"><h3>For the makers</h3><Link href="/sell">Why sell with ZMAT?</Link><Link href="/signup">Open a free shop</Link><Link href="/login">Seller sign in</Link><Link href="/dashboard">Your dashboard</Link></div>
      <div className="footer-column footer-cta"><h3>Good things start here.</h3><p>Have something to share with the world? We saved you a spot.</p><Link href="/signup">Let’s get started <ArrowRight size={16}/></Link></div>
    </div>
    <div className="wrap footer-bottom"><span>© {new Date().getFullYear()} ZMAT. Made for real people.</span><span>GOOD FINDS. GOOD PEOPLE. <span className="footer-spark">✳</span></span></div>
  </footer>;
}
```

### `src/components/header.tsx`

```tsx
"use client";

import Link from "next/link";
import { usePathname } from "next/navigation";
import { ArrowRight, Flower2, Heart, Menu, Search, ShoppingBag, UserRound, X } from "lucide-react";
import { useState } from "react";
import { useCart } from "./cart-provider";
import { useSaved } from "./saved-provider";

export function Header({ signedIn }: { signedIn: boolean }) {
  const [menuOpen, setMenuOpen] = useState(false);
  const [searchOpen, setSearchOpen] = useState(false);
  const pathname = usePathname();
  const { count, ready } = useCart();
  const saved = useSaved();
  return <>
    <div className="announcement"><span className="announcement-star">✳</span> A LITTLE MARKET WITH A LOT OF HEART <span className="announcement-divider">·</span> <span className="announcement-secondary">It’s free to open your shop.</span> <Link href="/signup">Come on in <ArrowRight size={13} /></Link></div>
    <header className="site-header"><div className="nav-inner wrap"><Link className="brand" href="/" aria-label="ZMAT home"><Flower2 className="brand-flower" size={29} strokeWidth={2.2}/><span>ZMAT<span className="brand-dot">.</span></span></Link><nav className="main-nav" aria-label="Main navigation"><Link className={pathname === "/" ? "nav-active" : ""} href="/">Discover</Link><Link className={pathname === "/marketplace" ? "nav-active" : ""} href="/marketplace">Shop the market</Link><Link className={pathname === "/sell" ? "nav-active" : ""} href="/sell">Sell with us</Link></nav><div className="nav-actions"><button className="icon-button search-toggle" aria-label={searchOpen ? "Close search" : "Search"} onClick={() => setSearchOpen(!searchOpen)}>{searchOpen ? <X size={20}/> : <Search size={20}/>}</button><Link className="saved-nav" href="/saved" aria-label={`Saved finds, ${saved.ready ? saved.ids.length : 0} items`}><Heart size={19}/>{saved.ready && saved.ids.length > 0 && <span>{saved.ids.length}</span>}</Link><Link className="nav-account" href={signedIn ? "/dashboard" : "/login"}><UserRound size={18}/><span>{signedIn ? "Dashboard" : "Sign in"}</span></Link><Link className="bag-link" href="/cart" aria-label={`Shopping bag, ${ready ? count : 0} items`}><ShoppingBag size={19}/><span>Bag</span><span className="bag-count">{ready ? count : 0}</span></Link><Link className="nav-cta" href={signedIn ? "/dashboard" : "/signup"}>{signedIn ? "My shop" : "Open your shop"} <ArrowRight size={15}/></Link><button className="icon-button mobile-menu-button" onClick={() => setMenuOpen(!menuOpen)} aria-label={menuOpen ? "Close menu" : "Open menu"} aria-expanded={menuOpen}>{menuOpen ? <X size={23}/> : <Menu size={23}/>}</button></div></div>{searchOpen && <form action="/marketplace" className="header-search wrap"><Search size={20}/><input name="q" autoFocus placeholder="Search for something special..." aria-label="Search the marketplace"/><button type="submit">Search <ArrowRight size={16}/></button></form>}{menuOpen && <nav className="mobile-nav" aria-label="Mobile navigation" onClick={() => setMenuOpen(false)}><Link href="/">Discover</Link><Link href="/marketplace">Shop the market</Link><Link href="/saved">Saved finds</Link><Link href="/sell">Sell with us</Link><Link href={signedIn ? "/dashboard" : "/login"}>{signedIn ? "Dashboard" : "Sign in"}</Link><Link href={signedIn ? "/dashboard" : "/signup"}>Open your shop <ArrowRight size={16}/></Link></nav>}</header>
  </>;
}
```

### `src/components/hero-art.tsx`

```tsx
"use client";

import { useRef, type PointerEvent } from "react";
import { ArrowUpRight, Flower2, Sparkles } from "lucide-react";

export function HeroArt() {
  const ref = useRef<HTMLDivElement>(null);
  function move(event: PointerEvent<HTMLDivElement>) {
    if (!ref.current || window.matchMedia("(prefers-reduced-motion: reduce)").matches || event.pointerType === "touch") return;
    const rect = event.currentTarget.getBoundingClientRect();
    ref.current.style.setProperty("--tilt-x", `${((event.clientY - rect.top) / rect.height - 0.5) * -6}deg`);
    ref.current.style.setProperty("--tilt-y", `${((event.clientX - rect.left) / rect.width - 0.5) * 7}deg`);
  }
  function reset() { ref.current?.style.setProperty("--tilt-x", "0deg"); ref.current?.style.setProperty("--tilt-y", "0deg"); }
  return <div className="hero-stage" onPointerMove={move} onPointerLeave={reset}><div className="hero-art" ref={ref}><img src="/images/marketplace-hero.jpg" alt="A sunlit arrangement of flowers and handmade ceramics"/><div className="hero-stamp"><span>MADE FOR</span><Flower2 size={29}/><span>DISCOVERY</span></div><div className="hero-image-note"><span className="note-icon">✳</span><div><strong>A little more human.</strong><small>A lot more meaningful.</small></div><ArrowUpRight size={17}/></div><span className="hero-image-caption">A PLACE FOR GOOD THINGS <span>01 / 03</span></span></div><div className="hero-floating-spark" aria-hidden="true"><Sparkles size={20}/></div><div className="hero-orbit-dot" aria-hidden="true"></div></div>;
}
```

### `src/components/payment-settings.tsx`

```tsx
"use client";

import { useActionState, useEffect, useState } from "react";
import { ArrowRight, BadgeCheck, Building2, Check, CircleDollarSign, CreditCard, LockKeyhole, ShieldCheck, Sparkles } from "lucide-react";
import { updateCurrencyAction } from "@/app/payment-actions";
import { CURRENCIES } from "@/lib/catalog";

type Props = { currency: string; locked: boolean; configured: boolean; mode: string | null; connected: boolean; bankName: string | null; accountName: string | null; last4: string | null; needsReconnect: boolean };
type Bank = { name: string; code: string };
export function PaymentSettings(props: Props) {
  const [currencyState, currencyAction, saving] = useActionState(updateCurrencyAction, {});
  const [banks, setBanks] = useState<Bank[]>([]);
  const [bankCode, setBankCode] = useState("");
  const [accountNumber, setAccountNumber] = useState("");
  const [verifiedName, setVerifiedName] = useState("");
  const [confirmed, setConfirmed] = useState(false);
  const [busy, setBusy] = useState(false);
  const [message, setMessage] = useState("");
  const [connected, setConnected] = useState(props.connected);
  const eligible = props.configured && ["NGN", "GHS"].includes(props.currency) && !connected;
  useEffect(() => {
    if (!eligible) return;
    let cancelled = false;
    fetch("/api/paystack/banks").then(async (r) => { const data = await r.json(); if (!r.ok) throw new Error(data.error); if (!cancelled) setBanks(data.banks); }).catch((error) => { if (!cancelled) setMessage(error.message || "Could not load banks."); });
    return () => { cancelled = true; };
  }, [eligible]);
  async function verify() {
    setMessage(""); setVerifiedName(""); setConfirmed(false); setBusy(true);
    try { const r = await fetch("/api/paystack/resolve", { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ bankCode, accountNumber }) }); const data = await r.json(); if (!r.ok) throw new Error(data.error); setVerifiedName(data.accountName); } catch (error) { setMessage(error instanceof Error ? error.message : "Could not verify your account."); } finally { setBusy(false); }
  }
  async function connect() {
    setMessage(""); setBusy(true);
    try { const r = await fetch("/api/paystack/connect", { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ bankCode, accountNumber, accountName: verifiedName, confirmed }) }); const data = await r.json(); if (!r.ok) throw new Error(data.error); setConnected(true); setAccountNumber(""); window.location.reload(); } catch (error) { setMessage(error instanceof Error ? error.message : "Could not connect your account."); } finally { setBusy(false); }
  }
  return <div className="payments-workspace">
    <div className="payments-hero"><div><span className="section-kicker"><span>✳</span> YOUR BUSINESS, BUILT TO GROW</span><h2>Make money moves<span>.</span></h2><p>Set up your currency and a secure payout account. Your shop is free to create; Paystack’s processing fees apply to online payments.</p><div className="payments-hero-tags"><span><ShieldCheck size={15}/> Secure setup</span><span><Sparkles size={15}/> No listing fees</span></div></div><div className="payment-orbit" aria-hidden="true"><div className="payment-orbit-ring"></div><div className="payment-mini-card"><span>ZMAT<span>.</span></span><CreditCard size={25}/><small>YOUR NEXT CHAPTER</small><b>✳ ✳ ✳ ✳</b></div><div className="payment-orbit-coin">✳</div></div></div>
    <div className="payment-layout"><div><div className="dashboard-card"><div className="payment-card-header"><span className="payment-icon"><CircleDollarSign size={21}/></span><div><h3>Shop currency</h3><p>The currency used for all your listings and orders.</p></div></div><form action={currencyAction} className="currency-form"><label>Currency<select name="currency" defaultValue={props.currency} disabled={props.locked}>{CURRENCIES.map((currency) => <option value={currency.code} key={currency.code}>{currency.label}</option>)}</select></label><button type="submit" disabled={saving || props.locked}>{saving ? "Saving..." : "Save currency"}</button></form><p className="payment-helper">{props.locked ? "Currency is locked to protect existing listings, orders, and payout details." : "Choose before you add products, receive orders, or connect a payout account."}</p>{currencyState.error && <div className="form-alert error" role="alert">{currencyState.error}</div>}{currencyState.success && <div className="form-alert success" role="status">{currencyState.success}</div>}</div>
    <div className="dashboard-card payout-card"><div className="payment-card-header"><span className="payment-icon peach-icon"><Building2 size={21}/></span><div><h3>Bank account for payouts</h3><p>Connect a verified bank account with Paystack.</p></div><span className={`payment-status ${connected ? "is-connected" : ""}`}>{connected ? "Connected" : "Not connected"}</span></div>
    {connected ? <div className="connected-bank"><BadgeCheck size={26}/><div><strong>{props.bankName || "Payout account connected"}</strong><span>{props.accountName} {props.last4 && `· •••• ${props.last4}`}</span><small>{props.mode === "test" ? "Test mode — no real money is transferred." : "Paystack will settle eligible payments to this account."}</small></div></div> : <><div className="payout-notice"><LockKeyhole size={17}/><p>{!props.configured ? "Paystack is ready to configure. Bank connection will unlock when the platform adds its Paystack credentials and public app URL." : props.needsReconnect ? "Your previous connection was for a different Paystack mode. Verify your account again for this mode." : !["NGN", "GHS"].includes(props.currency) ? "Bank-account onboarding is currently available for NGN and GHS shops. Other currencies can continue with direct payment arrangements." : "Verify the account name carefully before connecting. Paystack processing fees are borne by sellers; ZMAT adds no listing fee."}</p></div><div className="payout-form"><label>Bank<select value={bankCode} disabled={!eligible || busy || !banks.length} onChange={(event) => { setBankCode(event.target.value); setVerifiedName(""); setConfirmed(false); }}><option value="">{eligible && !banks.length ? "Loading supported banks..." : "Select your bank"}</option>{banks.map((bank) => <option key={bank.code} value={bank.code}>{bank.name}</option>)}</select></label><label>Account number<input inputMode="numeric" autoComplete="off" value={accountNumber} maxLength={20} disabled={!eligible || busy} placeholder="Enter your account number" onChange={(event) => { setAccountNumber(event.target.value.replace(/\D/g, "")); setVerifiedName(""); setConfirmed(false); }}/></label><button className="payout-verify" type="button" disabled={!eligible || busy || !bankCode || accountNumber.length < 6} onClick={verify}>{busy ? "Please wait..." : "Verify account"} <ArrowRight size={15}/></button>{verifiedName && <div className="verified-account"><BadgeCheck size={21}/><div><small>ACCOUNT NAME FROM PAYSTACK</small><strong>{verifiedName}</strong><label><input type="checkbox" checked={confirmed} onChange={(event) => setConfirmed(event.target.checked)}/> I confirm this is the correct account.</label></div></div>}{verifiedName && <button type="button" className="button button-dark" disabled={!confirmed || busy} onClick={connect}>{busy ? "Connecting..." : "Connect payout account"} <ArrowRight size={16}/></button>}<small className="payment-helper"><LockKeyhole size={13}/> Your full account number is sent securely to Paystack and is not stored by ZMAT.</small>{message && <div className="form-alert error" role="alert">{message}</div>}</div></>}
    </div></div><aside className="payment-aside"><div className="payment-info-card"><span className="section-kicker"><span>✳</span> THE LITTLE DETAILS</span><h3>Good to know.</h3><div><Check size={15}/><p><strong>Free to open your shop</strong>No subscription or listing fees from ZMAT.</p></div><div><Check size={15}/><p><strong>Paystack handles payments</strong>Available channels depend on your market and Paystack account.</p></div><div><Check size={15}/><p><strong>Keep your customers informed</strong>Shipping and any applicable taxes are arranged separately.</p></div></div><p className="payment-footnote">Paystack must approve the platform and seller accounts before live payments can work. Bank onboarding currently supports NGN and GHS.</p></aside></div>
  </div>;
}
```

### `src/components/product-card.tsx`

```tsx
import Link from "next/link";
import { ArrowUpRight, Flower2 } from "lucide-react";
import { formatMoney } from "@/lib/catalog";
import { SaveButton } from "@/components/save-button";

export type ProductCardData = { id: string; name: string; priceCents: number; inventory: number; category: string; hasImage: boolean; storeName: string; storeSlug: string; currency: string };
export function ProductCard({ product }: { product: ProductCardData }) {
  return <article className="product-card"><div className="product-card-image"><Link href={`/product/${product.id}`} className="product-image-link" aria-label={`View ${product.name}`}>
    {product.hasImage ? <img src={`/api/product-image/${product.id}`} alt={product.name}/> : <div className="product-placeholder"><Flower2 size={40} strokeWidth={1}/><span>Made with care</span></div>}
    {product.inventory === 0 && <span className="product-badge">Sold out</span>}<span className="product-arrow"><ArrowUpRight size={17}/></span>
  </Link><SaveButton productId={product.id}/></div><div className="product-meta"><div><Link href={`/shop/${product.storeSlug}`} className="product-store">{product.storeName}</Link><Link href={`/product/${product.id}`} className="product-name">{product.name}</Link></div><span className="product-price">{formatMoney(product.priceCents, product.currency)}</span></div></article>;
}
```

### `src/components/product-form.tsx`

```tsx
"use client";

import { useActionState, useState } from "react";
import { ArrowRight, ImagePlus, Trash2 } from "lucide-react";
import { deleteProductAction, saveProductAction, type ActionState } from "@/app/actions";
import { CATEGORIES, CURRENCIES } from "@/lib/catalog";

type EditableProduct = { id: string; name: string; description: string; category: string; priceCents: number; inventory: number; status: string; hasImage: boolean };
export function ProductForm({ product, currency }: { product: EditableProduct | null; currency: string }) {
  const [state, action, pending] = useActionState(saveProductAction, {} as ActionState);
  const [fileName, setFileName] = useState("");
  const symbol = CURRENCIES.find((item) => item.code === currency)?.symbol || currency;
  return <div><form action={action} className="product-editor-form"><input type="hidden" name="currency" value={currency}/>{product && <><input type="hidden" name="productId" value={product.id}/><input type="hidden" name="originalInventory" value={product.inventory}/></>}<div className="editor-main"><div className="dashboard-card"><div className="card-title"><div><h3>The details</h3><p>Give your product a name and tell its story.</p></div></div><div className="settings-fields"><label>Product name<input name="name" defaultValue={product?.name} placeholder="What are you selling?" required minLength={2} maxLength={120}/></label><label>Description<textarea name="description" rows={6} defaultValue={product?.description} maxLength={5000} placeholder="Share the details, materials, dimensions, or anything else a customer should know."/></label><label>Category<select name="category" defaultValue={product?.category || CATEGORIES[0]} required>{CATEGORIES.map((category) => <option key={category} value={category}>{category}</option>)}</select></label></div></div><div className="dashboard-card"><div className="card-title"><div><h3>Product photo</h3><p>A great photo helps people fall in love with your product.</p></div></div>{product?.hasImage && <div className="editor-current-image"><img src={`/api/product-image/${product.id}`} alt="Current product photo"/><label className="checkbox-label"><input type="checkbox" name="removeImage"/> Remove current photo</label></div>}<label className="upload-zone"><ImagePlus size={26} strokeWidth={1.4}/><strong>{fileName || (product?.hasImage ? "Choose a replacement photo" : "Choose a photo to upload")}</strong><span>JPG, PNG, or WebP · Up to 3 MB</span><input type="file" name="image" accept="image/jpeg,image/png,image/webp" onChange={(event) => setFileName(event.target.files?.[0]?.name || "")}/></label></div></div><aside className="editor-aside"><div className="dashboard-card"><div className="card-title"><div><h3>Pricing & stock</h3><p>Prices are listed in {currency}.</p></div></div><div className="settings-fields"><label>Price ({currency})<div className="price-input"><span>{symbol}</span><input name="price" type="number" min="0.01" max="1000000" step="0.01" required defaultValue={product ? (product.priceCents / 100).toFixed(2) : ""} placeholder="0.00"/></div></label><label>Quantity in stock<input name="inventory" type="number" min="0" max="999999" step="1" required defaultValue={product?.inventory ?? 1}/><small>Stock is reserved when a customer places an order.</small></label></div></div><div className="dashboard-card"><div className="card-title"><div><h3>Visibility</h3><p>Choose when you’re ready to share.</p></div></div><label className="select-label">Product status<select name="status" defaultValue={product?.status || "active"}><option value="active">Active — visible to everyone</option><option value="draft">Draft — only visible to you</option></select></label></div>{state.error && <div className="form-alert error" role="alert">{state.error}</div>}<button className="button button-dark editor-submit" type="submit" disabled={pending}>{pending ? "Saving..." : product ? "Save changes" : "Add product"} <ArrowRight size={17}/></button></aside></form>{product && <form action={deleteProductAction} className="delete-product-form" onSubmit={(event) => { if (!window.confirm("Delete this product? This cannot be undone.")) event.preventDefault(); }}><input type="hidden" name="productId" value={product.id}/><button type="submit"><Trash2 size={15}/> Delete product</button></form>}</div>;
}
```

### `src/components/save-button.tsx`

```tsx
"use client";

import { Heart } from "lucide-react";
import { useSaved } from "./saved-provider";

export function SaveButton({ productId, large = false }: { productId: string; large?: boolean }) {
  const { ids, toggle, ready } = useSaved();
  const saved = ready && ids.includes(productId);
  return <button type="button" className={large ? "save-button save-button-large" : "save-button"} aria-label={saved ? "Remove from saved finds" : "Save this find"} aria-pressed={saved} onClick={() => toggle(productId)}><Heart size={large ? 18 : 17} fill={saved ? "currentColor" : "none"}/>{large && <span>{saved ? "Saved to your finds" : "Save for later"}</span>}</button>;
}
```

### `src/components/saved-provider.tsx`

```tsx
"use client";

import { createContext, useCallback, useContext, useEffect, useMemo, useState } from "react";

type SavedContextValue = { ids: string[]; ready: boolean; toggle: (id: string) => void; clear: () => void };
const SavedContext = createContext<SavedContextValue | null>(null);
const KEY = "zmat-saved-finds-v1";
export function SavedProvider({ children }: { children: React.ReactNode }) {
  const [ids, setIds] = useState<string[]>([]);
  const [ready, setReady] = useState(false);
  useEffect(() => { try { const data = JSON.parse(localStorage.getItem(KEY) || "[]"); if (Array.isArray(data)) setIds([...new Set(data.filter((id): id is string => typeof id === "string"))].slice(0, 100)); } catch {} setReady(true); }, []);
  useEffect(() => { if (ready) try { localStorage.setItem(KEY, JSON.stringify(ids)); } catch {} }, [ids, ready]);
  const toggle = useCallback((id: string) => setIds((current) => current.includes(id) ? current.filter((value) => value !== id) : [...current, id].slice(-100)), []);
  const clear = useCallback(() => setIds([]), []);
  const value = useMemo(() => ({ ids, ready, toggle, clear }), [ids, ready, toggle, clear]);
  return <SavedContext.Provider value={value}>{children}</SavedContext.Provider>;
}
export function useSaved() { const value = useContext(SavedContext); if (!value) throw new Error("useSaved must be used within SavedProvider"); return value; }
```

### `src/components/share-shop.tsx`

```tsx
"use client";

import { useState } from "react";
import { Check, Copy, Share2 } from "lucide-react";

export function ShareShop({ slug, name }: { slug: string; name: string }) {
  const [message, setMessage] = useState("");
  async function share() {
    const url = `${window.location.origin}/shop/${encodeURIComponent(slug)}`;
    try {
      if (navigator.share) { await navigator.share({ title: name, text: `Visit ${name} on ZMAT`, url }); setMessage("Ready to share!"); }
      else if (navigator.clipboard) { await navigator.clipboard.writeText(url); setMessage("Shop link copied!"); }
      else { setMessage(url); }
    } catch (error) { if (error instanceof Error && error.name !== "AbortError") setMessage(url); }
  }
  return <div className="share-shop"><button type="button" onClick={share}><Share2 size={15}/> Share your shop <Copy size={13}/></button>{message && <span role="status"><Check size={13}/>{message}</span>}</div>;
}
```

### `src/components/store-settings-form.tsx`

```tsx
"use client";

import { useActionState } from "react";
import { ArrowRight, Check } from "lucide-react";
import { updateStoreAction, type ActionState } from "@/app/actions";
import { THEMES } from "@/lib/catalog";

type SettingsStore = { name: string; description: string; location: string; contactEmail: string; shippingPolicy: string; returnPolicy: string; theme: string; slug: string };
export function StoreSettingsForm({ store }: { store: SettingsStore }) {
  const [state, action, pending] = useActionState(updateStoreAction, {} as ActionState);
  return <form action={action} className="settings-form">
    <div className="dashboard-card"><div className="card-title"><div><h3>Shop details</h3><p>Tell the world a little about your business.</p></div></div><div className="settings-fields"><label>Shop name<input name="name" defaultValue={store.name} required minLength={2} maxLength={80}/></label><label>Shop description<textarea name="description" rows={4} defaultValue={store.description} maxLength={1000} placeholder="Tell your story and what makes your shop special."/><small>This appears at the top of your public shop.</small></label><div className="field-row"><label>Location <span>(optional)</span><input name="location" defaultValue={store.location} maxLength={100} placeholder="City, country"/></label><label>Contact email<input type="email" name="contactEmail" defaultValue={store.contactEmail} maxLength={254} required/><small>Customers can use this to contact you.</small></label></div><label>Your shop link<input value={`zmat / shop / ${store.slug}`} readOnly/><small>Your unique shop link stays the same when you change your name.</small></label></div></div>
    <div className="dashboard-card"><div className="card-title"><div><h3>Shipping & returns</h3><p>Help customers know what to expect before they order.</p></div></div><div className="settings-fields"><label>Shipping policy <span>(optional)</span><textarea name="shippingPolicy" rows={4} defaultValue={store.shippingPolicy} maxLength={2000} placeholder="Where do you ship, and how do you arrange delivery and costs?"/></label><label>Returns policy <span>(optional)</span><textarea name="returnPolicy" rows={4} defaultValue={store.returnPolicy} maxLength={2000} placeholder="Let customers know about returns, exchanges, or cancellations."/><small>These details appear on your public shop page.</small></label></div></div>
    <div className="dashboard-card"><div className="card-title"><div><h3>Make it yours</h3><p>Choose a look for your public storefront. You can change it anytime.</p></div></div><div className="theme-options">{THEMES.map((theme) => <label className="theme-choice" key={theme.value}><input type="radio" name="theme" value={theme.value} defaultChecked={store.theme === theme.value}/><div className="theme-choice-inner"><div className="theme-choice-preview" style={{backgroundColor: theme.color, color: theme.accent}}><span>✳</span><strong>your shop.</strong><div><i></i><i></i><i></i></div></div><div className="theme-choice-label"><div><strong>{theme.label}</strong><small>{theme.description}</small></div><span><Check size={13}/></span></div></div></label>)}</div></div>
    {state.error && <div className="form-alert error" role="alert">{state.error}</div>}{state.success && <div className="form-alert success" role="status">{state.success}</div>}<button type="submit" className="button button-dark" disabled={pending}>{pending ? "Saving..." : "Save shop settings"} <ArrowRight size={17}/></button>
  </form>;
}
```


## 7. STYLES — CSS design system

> Shipped minified (multiple rules per line). Long lines are wrapped in this document.

### `src/app/globals.css`

```css
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=DM+Serif+Display:ital@0;1&display=swap');
@import "tailwindcss";

:root{--ink:#1c3028;--green:#1f4032;--deep:#18382b;--muted:#6e756e;--cream:#f6f4ec;--paper:#fffefb;--line:#e5e7de;--rust:#b36347;--serif:'DM Serif Display',Georgia,serif;--sans:'DM Sans',Arial,sans-serif}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:var(--paper);color:var(--ink);font-family:var(--sans);-webkit-font-smoothing:antialiased;font-size:14px}a{color:inherit;text-decoration:none}button,input,textarea,select{font:inherit}button{cursor:pointer}button:disabled{cursor:not-allowed;opacity:.6}img{display:block;max-width:100%}svg{flex-shrink:0}::selection{background:#e6c8b3;color:var(--ink)}.wrap{width:100%;max-width:1440px;margin:0 auto;padding-left:56px;padding-right:56px}.button{display:inline-flex;align-items:center;justify-content:center;gap:25px;min-height:54px;padding:0 23px;border:1px solid transparent;border-radius:3px;font-weight:700;font-size:12px;letter-spacing:.01em;transition:background .2s,color .2s,transform .2s}.button:hover{transform:translateY(-2px)}.button-dark{background:var(--green);color:white}.button-dark:hover{background:#315847}.button-light{background:#f8f4e8;color:var(--green)}.button-light:hover{background:white}.text-link,.section-link,.inline-arrow{display:inline-flex;align-items:center;gap:10px;font-size:12px;font-weight:700}.text-link:hover,.section-link:hover,.inline-arrow:hover{text-decoration:underline;text-underline-offset:5px}.section-link{border-bottom:1px solid #a3ada4;padding-bottom:7px;white-space:nowrap}.section{padding-top:110px;padding-bottom:110px}.section-kicker,.eyebrow-small{display:inline-flex;align-items:center;gap:8px;color:#7e897f;font-size:10px;font-weight:700;letter-spacing:.15em;line-height:1.4}.section-kicker>span{color:#c46c4c;font-size:16px;line-height:1}.section-heading{display:flex;justify-content:space-between;align-items:end;gap:30px;margin-bottom:39px}.section-heading h2,.story-copy h2,.manifesto h2,.theme-showcase h2,.free-section h2{font:400 clamp(36px,3.4vw,49px)/1.08 var(--serif);letter-spacing:-.035em;margin:13px 0 10px}.section-heading p{margin:0;color:var(--muted);font-size:14px}.section-heading.centered{text-align:center;justify-content:center}.accent-dot{color:#cb7554}.back-link{display:inline-flex;align-items:center;gap:9px;color:#6d786e;font-size:12px;font-weight:600}.back-link:hover{color:var(--green)}

/* Header */
.announcement{height:34px;background:#1e3d30;color:#f3f4e9;display:flex;align-items:center;justify-content:center;gap:10px;font-size:9px;font-weight:700;letter-spacing:.12em}.announcement-star{font-size:15px;color:#e7b891}.announcement-divider{color:#b7c4b6}.announcement-secondary{letter-spacing:.02em;font-size:10px;font-weight:400}.announcement a{display:inline-flex;align-items:center;gap:4px;color:#e9cbb4;letter-spacing:.02em;font-size:10px;text-decoration:underline;text-underline-offset:3px}.site-header{background:#fffefa;border-bottom:1px solid #eeeee7;position:relative;z-index:20}.nav-inner{height:78px;display:flex;align-items:center;gap:60px}.brand{display:inline-flex;align-items:center;gap:7px;font-size:27px;font-weight:700;line-height:1;letter-spacing:.02em;white-space:nowrap}.brand-flower{color:#365e46}.brand-dot{color:#c67452}.main-nav{display:flex;align-items:center;gap:32px;height:100%;flex:1}.main-nav a{height:100%;display:flex;align-items:center;position:relative;color:#5c675e;font-size:12px;font-weight:600;white-space:nowrap}.main-nav a:hover,.main-nav a.nav-active{color:var(--ink)}.main-nav a.nav-active:after{content:'';position:absolute;height:2px;background:#bb6f50;left:0;right:0;bottom:0}.nav-actions{display:flex;align-items:center;gap:22px}.icon-button{border:0;background:transparent;color:var(--ink);padding:5px;display:inline-flex;align-items:center;justify-content:center}.nav-account,.bag-link{display:flex;align-items:center;gap:7px;font-size:12px;font-weight:600;white-space:nowrap}.bag-count{font-size:10px;background:#ebeee7;min-width:18px;height:18px;border-radius:100%;display:grid;place-items:center}.nav-cta{display:inline-flex;align-items:center;gap:15px;background:var(--green);color:white;padding:13px 16px;border-radius:3px;font-size:11px;font-weight:700;white-space:nowrap}.nav-cta:hover{background:#315847}.mobile-menu-button{display:none}.header-search{display:flex;align-items:center;gap:16px;padding-top:15px;padding-bottom:15px;border-top:1px solid var(--line)}.header-search input{flex:1;border:0;outline:0;background:transparent;font-size:15px}.header-search button{display:flex;align-items:center;gap:8px;background:none;border:0;font-weight:700;font-size:12px}.mobile-nav{display:none}

/* Home */
.hero-shell{position:relative;background:#f5f3eb;overflow:hidden}.hero-grid{display:grid;grid-template-columns:.95fr 1.05fr;gap:65px;align-items:center;padding-top:46px;padding-bottom:52px;min-height:585px}.hero-copy{padding:0 0 20px 12px}.hero-kicker{display:inline-flex;align-items:center;gap:9px;font-size:10px;letter-spacing:.15em;font-weight:700;color:#6e7d6d}.hero-kicker span{color:#bf6e4e;font-size:17px}.hero-copy h1,.sell-hero h1{font:400 clamp(59px,5.8vw,86px)/.99 var(--serif);letter-spacing:-.055em;margin:25px 0 24px}.hero-copy h1 em,.sell-hero h1 em,.cart-heading h1 em,.confirmation-page h1 em{color:#b96547;font-weight:400}.hero-copy>p,.sell-hero-grid>div:first-child>p{max-width:435px;color:#69756a;font-size:16px;line-height:1.85;margin:0}.hero-actions{display:flex;align-items:center;flex-wrap:wrap;gap:27px;margin-top:31px}.hero-footnote{display:flex;align-items:center;gap:13px;margin-top:64px;font-size:8px;letter-spacing:.1em;color:#8a9489;white-space:nowrap}.hero-footnote strong{color:#526a57}.little-stars{display:flex;color:#78917b}.little-stars svg:nth-child(2){margin-left:-5px;color:#d18a68}.little-stars svg:nth-child(3){margin-left:-5px;color:#d6b764}.hero-art{height:485px;position:relative;margin-right:2px}.hero-art>img{width:100%;height:100%;object-fit:cover;border-radius:150px 3px 3px 3px}.hero-stamp{position:absolute;right:23px;top:-22px;width:99px;height:99px;border-radius:50%;background:#e6cc77;color:#304b35;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:3px;transform:rotate(12deg);box-shadow:0 2px 12px #34431b14}.hero-stamp span{font-size:8px;letter-spacing:.16em;font-weight:700}.hero-image-note{position:absolute;left:-42px;bottom:42px;background:#fffefa;padding:15px 16px;min-width:278px;box-shadow:0 12px 35px #28362812;display:flex;align-items:center;gap:11px;border-radius:2px}.hero-image-note .note-icon{background:#f4e1d4;color:#ba6e4c;width:39px;height:39px;display:grid;place-items:center;border-radius:50%;font-size:23px}.hero-image-note div{flex:1}.hero-image-note strong,.hero-image-note small{display:block}.hero-image-note strong{font:400 17px var(--serif)}.hero-image-note small{font-size:10px;color:#8b938a;margin-top:3px}.hero-image-caption{position:absolute;bottom:15px;right:18px;color:#fff;font-weight:700;font-size:8px;letter-spacing:.12em;text-shadow:0 1px 5px #0006}.hero-image-caption span{margin-left:30px}.hero-scroll{position:absolute;bottom:18px;left:max(68px,calc((100vw - 1304px)/2));display:flex;gap:7px;align-items:center;font-size:8px;letter-spacing:.14em;color:#a2aa9e;font-weight:700}.promise-bar{border-bottom:1px solid #e7e9df;background:#fffefa}.promise-inner{min-height:76px;display:flex;justify-content:space-between;align-items:center;gap:20px}.promise-inner>span{display:flex;align-items:center;gap:10px;font-size:11px;font-weight:700;white-space:nowrap}.promise-inner svg{width:18px;height:18px;color:#79917a;stroke-width:1.5}.promise-inner i{font-style:normal;color:#d7b795;font-size:12px}.categories-section{padding-bottom:105px}.category-grid{display:grid;grid-template-columns:repeat(6,minmax(0,1fr));gap:14px}.category-card{height:222px;padding:16px;display:flex;flex-direction:column;transition:transform .2s;overflow:hidden}.category-card:hover{transform:translateY(-5px)}.category-peach{background:#f2e2d6}.category-lilac{background:#e9e4ed}.category-yellow{background:#f1e9c9}.category-blue{background:#dfe9e9}.category-sage{background:#e2e9db}.category-rose{background:#f0e0da}.category-card-top{display:flex;justify-content:space-between;align-items:center;color:#748276;font-size:9px;font-weight:700;letter-spacing:.08em}.category-card-top svg{color:#607466}.category-icon{flex:1;display:grid;place-items:center;color:#526e5d}.category-icon svg{transition:transform .25s}.category-card:hover .category-icon svg{transform:scale(1.1) rotate(-4deg)}.category-bottom small,.category-bottom strong{display:block}.category-bottom small{font-size:8px;letter-spacing:.1em;color:#839084;font-weight:700;margin-bottom:6px}.category-bottom strong{font:400 18px/1.1 var(--serif);letter-spacing:-.02em}.market-section{background:#f8f8f2;padding-top:102px;padding-bottom:108px}.empty-market{min-height:235px;border:1px solid #e1e5d9;background:#fcfcf7;display:grid;grid-template-columns:190px minmax(0,1fr) 220px;align-items:center;padding:34px 54px;gap:35px}.empty-art{width:132px;height:132px;background:#edf1e7;border-radius:50%;display:grid;place-items:center;color:#77917b;position:relative}.empty-spark{position:absolute;color:#c98a65;font-size:24px}.empty-spark.one{top:7px;right:5px}.empty-spark.two{bottom:13px;left:2px;font-size:18px}.empty-copy h3,.browse-empty h2{font:400 31px/1.1 var(--serif);letter-spacing:-.03em;margin:10px 0}.empty-copy p{max-width:500px;font-size:13px;color:#7a837a;line-height:1.75;margin:0 0 17px}.inline-arrow{color:#385f48}.empty-side-note{border-left:1px solid #e4e9dd;padding-left:35px;color:#92a08f;font-size:9px;font-weight:700;letter-spacing:.12em;line-height:1.7}.empty-side-note em{display:block;font:italic 23px var(--serif);letter-spacing:-.03em;color:#718b73;margin:5px 0}.empty-side-note svg{color:#d19a73}.story-section{display:grid;grid-template-columns:1.05fr .95fr;gap:9%;align-items:center}.story-image{height:475px;position:relative}.story-image img{width:100%;height:100%;object-fit:cover;border-radius:3px 140px 3px 3px}.story-image-tag{position:absolute;bottom:24px;right:-30px;background:#e7d183;padding:15px 19px;font-size:9px;letter-spacing:.1em;font-weight:700}.story-image-tag span{font-size:16px;margin-right:6px}.story-copy h2{font-size:clamp(42px,4vw,59px);margin:15px 0 20px}.story-copy h2 em,.manifesto h2 em,.theme-showcase h2 em,.free-section h2 em{font-weight:400;color:#b9694b}.story-copy>p,.theme-showcase-inner>div:first-child>p{font-size:14px;line-height:1.9;color:#738075;max-width:430px}.story-checks{display:grid;gap:11px;margin:25px 0 29px}.story-checks span{display:flex;align-items:center;gap:9px;font-size:12px;font-weight:700}.story-checks svg{background:#e4ecde;border-radius:50%;padding:2px;color:#5c8062}.story-learn{margin-left:22px;display:inline-flex;align-items:center;gap:5px;font-size:12px;font-weight:700}.manifesto{background:#eee8d3}.manifesto-inner{padding-top:66px;padding-bottom:66px;display:grid;grid-template-columns:70px 1fr .75fr 55px;gap:30px;align-items:center}.manifesto-flower{color:#aa7556}.manifesto-inner>div>span{font-size:9px;letter-spacing:.15em;font-weight:700;color:#879180}.manifesto h2{font-size:38px;margin:8px 0 0}.manifesto p{font-size:13px;line-height:1.8;color:#737f70;max-width:350px}.round-arrow{width:48px;height:48px;display:grid;place-items:center;border:1px solid #9ea995;border-radius:50%}.round-arrow:hover{background:var(--green);color:white}

/* Product cards and market */
.product-grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:24px}.product-image-link{display:block;position:relative;aspect-ratio:4/4.6;background:#f0f0e9;overflow:hidden}.product-image-link img{width:100%;height:100%;object-fit:cover;transition:transform .35s}.product-image-link:hover img{transform:scale(1.035)}.product-placeholder{width:100%;height:100%;min-height:180px;display:flex;align-items:center;justify-content:center;flex-direction:column;gap:12px;background:#edf0e8;color:#9cab9b}.product-placeholder span{font:italic 16px var(--serif)}.product-badge{position:absolute;top:12px;left:12px;background:#fff;padding:7px 9px;font-size:10px;font-weight:700}.product-arrow{position:absolute;bottom:12px;right:12px;width:34px;height:34px;background:white;border-radius:50%;display:grid;place-items:center}.product-meta{display:flex;justify-content:space-between;gap:12px;padding:15px 0}.product-meta>div{display:grid;gap:5px}.product-store{font-size:10px;color:#8c998b}.product-name{font-size:14px;font-weight:700}.product-price{font-size:13px;font-weight:700;white-space:nowrap}.marketplace-intro{background:#f2f2e9}.marketplace-intro-inner{min-height:260px;display:flex;align-items:center;justify-content:space-between;gap:30px}.marketplace-intro h1,.sell-hero h1,.cart-heading h1,.confirmation-page h1{font:400 clamp(47px,5vw,70px)/1.05 var(--serif);letter-spacing:-.045em;margin:14px 0}.marketplace-intro h1 em{font-weight:400;color:#b96547}.marketplace-intro p{color:#718074;margin:0;line-height:1.7}.intro-doodle{display:flex;align-items:center;gap:14px;color:#a2b09b}.intro-doodle span{font-size:9px;letter-spacing:.16em;line-height:1.5;font-weight:700}.market-browser{padding-top:34px;padding-bottom:120px;min-height:600px}.category-pills{display:flex;gap:9px;overflow-x:auto;padding-bottom:25px;border-bottom:1px solid var(--line);scrollbar-width:none}.category-pills::-webkit-scrollbar{display:none}.category-pills a{padding:10px 15px;border:1px solid #e0e5dd;border-radius:30px;white-space:nowrap;color:#6c786d;font-size:11px;font-weight:600}.category-pills a:hover,.category-pills a.active{background:var(--green);border-color:var(--green);color:white}.browse-toolbar{display:flex;justify-content:space-between;align-items:end;gap:20px;margin:34px 0 28px}.browse-toolbar h2{font:400 27px var(--serif);margin:0}.browse-toolbar p{font-size:11px;color:#8b958a;margin:4px 0 0}.browse-form{display:flex;align-items:center;gap:10px}.browse-search,.sort-label{height:42px;border:1px solid #e1e6dc;display:flex;align-items:center;gap:9px;padding:0 12px;color:#819082}.browse-search input{width:170px;border:0;outline:0;background:transparent;font-size:11px;color:var(--ink)}.sort-label select{border:0;background:transparent;outline:0;color:#536656;font-size:11px}.button-small{height:42px;border:0;background:#e8eee5;color:#3b5e45;padding:0 16px;font-weight:700;font-size:11px}.browse-empty{min-height:340px;background:#f8f9f3;border:1px solid #edf0e7;text-align:center;padding:55px 20px;display:flex;align-items:center;justify-content:center;flex-direction:column}.browse-empty-icon{width:96px;height:96px;border-radius:50%;background:#e9eee3;color:#8ca28b;display:grid;place-items:center;position:relative;margin-bottom:22px}.browse-empty-icon span{position:absolute;top:1px;right:2px;color:#c98563;font-size:23px}.browse-empty h2{margin:10px 0;font-size:31px}.browse-empty p{font-size:13px;line-height:1.75;color:#7f897e;max-width:430px;margin:0 0 22px}.empty-actions{display:flex;align-items:center;gap:22px}.market-product-grid{row-gap:45px}

/* Sell */
.sell-hero{background:#f4f2e8}.sell-hero-grid{min-height:560px;display:grid;grid-template-columns:1fr 1fr;gap:8%;align-items:center;padding-top:55px;padding-bottom:55px}.sell-hero h1{font-size:clamp(57px,5.4vw,78px);margin:22px 0}.sell-hero-image{height:450px;position:relative}.sell-hero-image>img{width:100%;height:100%;object-fit:cover;border-radius:3px 140px 3px 3px}.sell-sticker{position:absolute;left:-32px;bottom:28px;background:#e8d27f;width:125px;height:125px;border-radius:50%;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:7px;text-align:center;transform:rotate(-9deg)}.sell-sticker span{font-size:9px;font-weight:700;letter-spacing:.12em;line-height:1.4}.sell-footnote{display:flex;align-items:center;gap:8px;margin-top:38px;color:#7b8b7c;font-size:11px}.sell-footnote svg{color:#608166}.steps-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}.step-card{background:#f8f9f3;padding:30px;min-height:265px}.step-number{font-size:9px;letter-spacing:.13em;font-weight:700;color:#9ba69a}.step-icon{width:53px;height:53px;border-radius:50%;display:grid;place-items:center;margin:25px 0 17px;color:#68816c}.step-icon svg{width:23px;stroke-width:1.4}.step-icon.peach{background:#f1dfd4}.step-icon.yellow{background:#f0e9cc}.step-icon.sage{background:#e1eadd}.step-card h3{font:400 24px var(--serif);margin:0 0 8px}.step-card p{font-size:12px;line-height:1.8;color:#7a8679;margin:0;max-width:310px}.theme-showcase{background:#f2eee3}.theme-showcase-inner{padding-top:90px;padding-bottom:90px;display:grid;grid-template-columns:.7fr 1.3fr;gap:8%;align-items:center}.theme-showcase h2{font-size:47px}.theme-showcase .text-link{margin-top:17px}.theme-previews{display:grid;grid-template-columns:repeat(3,1fr);align-items:end;gap:14px}.theme-preview-window{aspect-ratio:3/3.5;padding:13px;box-shadow:0 10px 30px #47523b12}.preview-top{display:flex;align-items:center;gap:5px}.preview-top span{font-size:18px;flex:1}.preview-top i{width:19px;height:2px;background:currentColor;opacity:.4}.preview-title{font:400 clamp(16px,2vw,26px)/1.1 var(--serif);letter-spacing:-.04em;margin:25% 0 15%}.preview-blocks{display:flex;gap:5px}.preview-blocks b{height:40px;flex:1;background:currentColor;opacity:.14}.theme-preview>div:last-child{display:flex;flex-direction:column;gap:4px;padding-top:12px}.theme-preview>div:last-child strong{font-size:12px}.theme-preview>div:last-child span{font-size:10px;color:#8b9688;line-height:1.4}.free-section{display:grid;grid-template-columns:1.2fr .8fr;gap:8%;align-items:center}.free-card{background:#244b38;color:#f7f7ee;padding:60px;position:relative;overflow:hidden}.free-card .section-kicker{color:#b5c9b6}.free-card h2{font-size:47px}.free-card h2 em{color:#e8c394}.free-card p{max-width:360px;line-height:1.8;font-size:13px;color:#c4d1c4;margin:20px 0 27px}.free-flower{position:absolute;right:25px;bottom:-22px;color:#779a77;opacity:.6}.free-benefits{display:grid;gap:27px}.free-benefits>div{display:grid;grid-template-columns:35px 1fr;column-gap:15px}.free-benefits svg{grid-row:span 2;color:#b9795b;width:23px;stroke-width:1.4}.free-benefits h3{font:400 22px var(--serif);margin:0}.free-benefits p{margin:5px 0 0;color:#829081;font-size:12px;line-height:1.7}

/* Authentication and forms */
.auth-page{padding-top:55px;padding-bottom:75px;display:grid;grid-template-columns:1fr 1fr;gap:0;max-width:1220px}.auth-visual{background:#244a37;color:#f4f5e9;min-height:670px;padding:36px 48px;display:flex;flex-direction:column;justify-content:space-between;position:relative;overflow:hidden}.auth-visual:after{content:'✳';position:absolute;font-size:340px;right:-65px;bottom:-115px;color:#ffffff0b;line-height:1}.auth-visual-top{display:flex;justify-content:space-between;align-items:center;font-size:9px;letter-spacing:.14em;font-weight:700;color:#c9d8c6}.auth-visual h1{font:400 clamp(48px,4.5vw,67px)/1.05 var(--serif);letter-spacing:-.045em;margin:0 0 22px}.auth-visual h1 em{color:#e5c99a;font-weight:400}.auth-visual p{font-size:14px;line-height:1.8;color:#c2d0c0;max-width:320px}.auth-benefits{display:grid;gap:12px;margin-top:33px}.auth-benefits span{display:flex;align-items:center;gap:9px;font-size:12px}.auth-benefits svg{background:#668467;border-radius:50%;padding:2px}.auth-visual-bottom{font-size:9px;letter-spacing:.13em;font-weight:700;color:#a8bfa7;position:relative;z-index:1}.auth-panel{background:#f9f9f4;padding:38px 13% 44px}.auth-heading{margin:45px 0 27px}.auth-heading h2{font:400 41px/1.08 var(--serif);letter-spacing:-.04em;margin:12px 0}.auth-heading h2 em{font-weight:400;color:#b96547}.auth-heading p{font-size:13px;color:#829083;margin:0;line-height:1.6}.auth-form,.settings-fields,.checkout-fields{display:grid;gap:17px}.auth-form label,.settings-fields label,.checkout-fields label,.select-label{display:flex;flex-direction:column;gap:7px;font-size:11px;font-weight:700;color:#405347}.auth-form input,.auth-form select,.settings-fields input,.settings-fields textarea,.settings-fields select,.checkout-fields input,.checkout-fields textarea,.select-label select{width:100%;border:1px solid #dfe6dc;background:#fffefa;border-radius:2px;padding:12px 13px;min-height:44px;outline:none;color:#293f31;font-weight:400;font-size:12px;transition:border-color .2s}.auth-form input:focus,.settings-fields input:focus,.settings-fields textarea:focus,.settings-fields select:focus,.checkout-fields input:focus,.checkout-fields textarea:focus,.select-label select:focus{border-color:#77977b;box-shadow:0 0 0 3px #a7c3a426}.auth-form input::placeholder,.settings-fields input::placeholder,.settings-fields textarea::placeholder,.checkout-fields input::placeholder,.checkout-fields textarea::placeholder{color:#b0b9ae}.auth-form small,.settings-fields small{font-size:10px;font-weight:400;color:#9aa59a;line-height:1.5}.password-input{position:relative}.password-input input{padding-right:45px}.password-input button{position:absolute;right:10px;top:50%;transform:translateY(-50%);background:none;border:0;color:#91a092;padding:5px}.auth-submit{width:100%;justify-content:space-between;margin-top:4px}.auth-secure{display:flex;align-items:center;justify-content:center;gap:7px;color:#98a596;font-size:10px;margin:0}.auth-switch{border-top:1px solid #e5e9e0;text-align:center;padding-top:19px;margin:0;color:#8d9a8d;font-size:11px}.auth-switch a{display:inline-flex;align-items:center;gap:4px;color:#395f45;font-weight:700}.form-alert{padding:12px 14px;border-radius:2px;font-size:12px;line-height:1.5}.form-alert.error{background:#fff0e9;color:#9d4d37;border:1px solid #f1c9b9}.form-alert.success{background:#eef7eb;color:#42724b;border:1px solid #cee6ca}.auth-page-login .auth-visual{min-height:590px}

/* Storefront and product */
.store-hero{background:#eeeae0;padding:32px 0 65px}.store-theme-clay .store-hero{background:#f3dfd4}.store-theme-coast .store-hero{background:#dcebe8}.store-hero-content{display:grid;grid-template-columns:110px 1fr auto;gap:25px;align-items:center;margin-top:55px}.store-monogram{width:100px;height:100px;background:#fffaf0;color:#44644c;display:grid;place-items:center;position:relative;font:400 50px var(--serif)}.store-monogram svg{position:absolute;right:-7px;bottom:-7px;color:#b66b4d}.store-hero h1{font:400 clamp(47px,5vw,70px)/1 var(--serif);letter-spacing:-.04em;margin:12px 0}.store-hero h1>span{color:#b96547}.store-hero p{max-width:630px;line-height:1.8;color:#6e7f70}.store-info{display:flex;gap:20px;margin-top:17px;color:#67816a;font-size:11px;font-weight:700}.store-info span,.store-info a{display:flex;align-items:center;gap:6px}.store-hero-mark{color:#9caf9a;opacity:.7}.store-products{min-height:500px}.store-policies{margin-top:65px;padding-top:38px;border-top:1px solid var(--line)}.store-policies h2{font:400 32px var(--serif);margin:10px 0 22px}.store-policy-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:30px}.store-policy-grid h3{font-size:12px;font-weight:700;margin:0 0 9px}.store-policy-grid p{white-space:pre-wrap;line-height:1.8;font-size:12px;color:#7a897b;margin:0;max-width:520px}.store-empty{min-height:300px}.product-page{padding-top:40px;padding-bottom:120px}.product-detail-grid{display:grid;grid-template-columns:1fr .85fr;gap:9%;margin-top:30px}.product-detail-image{height:640px;background:#edf0e8}.product-detail-image>img{width:100%;height:100%;object-fit:cover}.product-detail-copy{padding:25px 0}.product-detail-copy h1{font:400 clamp(40px,4vw,58px)/1.05 var(--serif);letter-spacing:-.04em;margin:15px 0}.detail-shop-link{display:inline-flex;align-items:center;gap:4px;color:#718a74;font-size:12px;font-weight:700}.detail-price{font:400 27px var(--serif);margin:29px 0 18px}.detail-price small{font:700 9px var(--sans);letter-spacing:.1em;color:#a0ab9e}.detail-description{font-size:13px;line-height:1.9;white-space:pre-wrap;color:#718073;max-width:460px}.stock-line{display:flex;align-items:center;gap:8px;margin:25px 0 15px;font-size:11px;color:#6b806d;font-weight:700}.stock-dot{width:7px;height:7px;border-radius:50%;background:#80a27c}.stock-dot.sold{background:#c8866a}.add-to-cart .button{width:100%;justify-content:center}.add-to-cart>a{display:flex;justify-content:center;gap:6px;align-items:center;font-size:11px;font-weight:700;margin-top:12px;color:#507653}.detail-notes{display:grid;gap:18px;margin:30px 0;padding:25px 0;border-top:1px solid var(--line);border-bottom:1px solid var(--line)}.detail-notes>div{display:flex;align-items:start;gap:12px;color:#819681}.detail-notes span{font-size:11px;line-height:1.6;color:#89958a}.detail-notes strong{display:block;color:#405b46;font-size:11px}.product-policy-link{display:inline-flex;align-items:center;gap:5px;color:#688a6b;font-size:11px;font-weight:700;margin:-8px 0 25px}.store-mini-card{display:flex;align-items:center;gap:12px}.store-mini-card>span{width:43px;height:43px;background:#edf2e9;display:grid;place-items:center;color:#748e76}.store-mini-card>div{flex:1;display:grid;gap:3px}.store-mini-card small{font-size:8px;letter-spacing:.12em;color:#9aa69a;font-weight:700}.store-mini-card strong{font:400 18px var(--serif)}.store-mini-card em{font-size:10px;font-style:normal;color:#9aa69a}

/* Cart and checkout */
.cart-page{padding-top:45px;padding-bottom:110px;min-height:650px}.cart-heading{margin:45px 0 35px}.cart-heading h1{margin:12px 0 7px}.cart-heading p{color:#849084;font-size:13px}.cart-layout{display:grid;grid-template-columns:1fr 420px;gap:8%;align-items:start}.cart-items-header{display:flex;justify-content:space-between;align-items:center;padding-bottom:17px;border-bottom:1px solid var(--line)}.cart-items-header strong{font:400 22px var(--serif)}.cart-items-header span{font-size:11px;color:#93a092}.cart-item{display:flex;gap:20px;padding:20px 0;border-bottom:1px solid var(--line)}.cart-image{width:105px;height:120px;flex-shrink:0;background:#edf0e8;display:grid;place-items:center;color:#9eae9c}.cart-image img{width:100%;height:100%;object-fit:cover}.cart-item-info{flex:1;display:flex;flex-direction:column;align-items:start;gap:6px}.cart-item-info>a:first-child{font-size:10px;color:#91a091}.cart-item-name{font-weight:700;font-size:14px}.quantity-control{display:inline-flex;align-items:center;border:1px solid #e2e7de;margin-top:auto}.quantity-control button{border:0;background:transparent;width:30px;height:29px;display:grid;place-items:center}.quantity-control span{min-width:24px;text-align:center;font-size:11px}.cart-item-end{display:flex;flex-direction:column;align-items:end;justify-content:space-between;font-size:13px}.cart-item-end button{background:none;border:0;color:#9aa79a;font-size:10px;display:flex;gap:5px;align-items:center}.cart-note{display:flex;gap:12px;padding:18px;background:#f2f5ee;margin-top:25px;color:#7a927b}.cart-note p{font-size:11px;line-height:1.7;margin:0;color:#829183}.cart-note strong{display:block;color:#506d54}.checkout-card{background:#f6f7f0;padding:28px}.checkout-card h2{font:400 28px var(--serif);margin:10px 0 5px}.checkout-card>p{font-size:11px;line-height:1.7;color:#8b9a8a;margin:0 0 22px}.checkout-fields{gap:13px}.checkout-fields label span,.settings-fields label span{font-weight:400;color:#a4afa3}.field-row{display:grid;grid-template-columns:1fr 1fr;gap:12px}.checkout-total{border-top:1px solid #dde5da;display:flex;justify-content:space-between;margin-top:22px;padding-top:20px;font-size:12px}.checkout-total strong{font-size:17px}.checkout-card>p.checkout-fineprint{margin:10px 0 17px;font-size:10px}.checkout-button{width:100%;justify-content:space-between}.checkout-card>p.checkout-privacy{text-align:center;margin:12px 0 0;font-size:9px}.checkout-card .form-alert{margin-bottom:12px}.cart-loading{padding:50px;color:#8a9889}.confirmation-page{text-align:center;padding-top:90px;padding-bottom:120px;max-width:700px;min-height:650px}.confirmation-icon{width:94px;height:94px;border-radius:50%;display:grid;place-items:center;background:#e9f0e3;color:#6b916d;margin:0 auto 25px;position:relative}.confirmation-icon svg:last-child{position:absolute;right:-2px;top:0;color:#c67d59}.confirmation-page>p{max-width:500px;margin:15px auto 28px;color:#819081;font-size:13px;line-height:1.8}.confirmation-orders{text-align:left;border-top:1px solid var(--line);margin:25px 0}.confirmation-order{display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid var(--line);padding:17px 0}.confirmation-order>div{display:grid;gap:5px}.confirmation-order small{color:#9aa99a;font-size:9px;letter-spacing:.1em;font-weight:700}.confirmation-order strong{font:400 19px var(--serif)}.confirmation-order a{font-size:11px;color:#648467;display:flex;align-items:center;gap:5px}.confirmation-order>span{font-weight:700}.receipt-status{display:flex;gap:5px;margin-top:4px}.confirmation-reminder{background:#f5f7f0;text-align:left;padding:20px;margin-bottom:25px;display:grid;gap:7px}.confirmation-reminder strong{font-size:12px}.confirmation-reminder span{font-size:11px;line-height:1.7;color:#829182}

/* Dashboard */
.dashboard-wrap{display:grid;grid-template-columns:220px minmax(0,1fr);gap:50px;padding-top:45px;padding-bottom:100px;min-height:750px}.dashboard-sidebar{border-right:1px solid #e7ebe3;padding-right:20px;display:flex;flex-direction:column;min-height:650px}.sidebar-shop{display:flex;align-items:center;gap:10px;padding:0 6px 25px;border-bottom:1px solid var(--line)}.sidebar-shop>div{width:42px;height:42px;display:grid;place-items:center;background:#e7eee2;color:#66836a;font:400 22px var(--serif)}.sidebar-shop>span{min-width:0;display:grid;gap:4px}.sidebar-shop small{font-size:8px;letter-spacing:.13em;color:#9aa79a;font-weight:700}.sidebar-shop strong{font-size:12px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}.dashboard-sidebar nav{display:grid;gap:4px;margin-top:20px}.dashboard-sidebar nav a,.sidebar-bottom>a,.sidebar-bottom button{display:flex;align-items:center;gap:11px;padding:12px;color:#7c8a7c;font-size:12px;font-weight:600}.dashboard-sidebar nav a.active{background:#edf3e9;color:#345b3e}.dashboard-sidebar nav a>span{margin-left:auto;background:#dce9d8;border-radius:50%;width:19px;height:19px;display:grid;place-items:center;font-size:9px}.sidebar-bottom{margin-top:auto;border-top:1px solid var(--line);padding-top:15px}.sidebar-bottom>a svg:last-child{margin-left:auto}.sidebar-bottom button{background:none;border:0;width:100%;text-align:left}.dashboard-top{display:flex;align-items:end;justify-content:space-between;gap:25px;margin-bottom:28px}.dashboard-top h1,.editor-heading h1{font:400 clamp(37px,3.5vw,47px)/1.1 var(--serif);letter-spacing:-.04em;margin:10px 0 7px}.dashboard-top p,.editor-heading p{margin:0;color:#8b998a;font-size:12px}.dashboard-add{min-height:45px;gap:8px;white-space:nowrap}.dashboard-stats{display:grid;grid-template-columns:repeat(3,1fr);gap:15px;margin-bottom:20px}.dashboard-stats>div,.dashboard-card{border:1px solid #e6ebe2;background:#fffefa}.dashboard-stats>div{padding:21px}.dashboard-stats span{display:flex;align-items:center;gap:7px;color:#9ba99a;font-size:9px;letter-spacing:.1em;font-weight:700}.dashboard-stats span svg{color:#83a085}.dashboard-stats strong{display:block;font:400 31px var(--serif);margin:13px 0 3px}.dashboard-stats small{font-size:10px;color:#a0ada0}.dashboard-welcome{background:#eaf0e4;padding:29px;display:flex;justify-content:space-between;align-items:center;position:relative;overflow:hidden;margin-bottom:20px}.dashboard-welcome>div{position:relative;z-index:1}.dashboard-welcome h2{font:400 28px var(--serif);margin:10px 0 6px}.dashboard-welcome p{font-size:12px;line-height:1.7;color:#7a8c79;max-width:530px;margin:0 0 17px}.dashboard-welcome .button{min-height:42px;font-size:11px;padding:0 15px;gap:12px}.dashboard-welcome .text-link{margin-left:18px;font-size:11px}.welcome-flower{color:#a8c1a5;opacity:.7;margin-right:20px}.dashboard-card{padding:25px;margin-bottom:20px}.card-title{display:flex;justify-content:space-between;align-items:start;gap:15px;margin-bottom:20px}.card-title h3{font:400 23px var(--serif);margin:0 0 4px}.card-title p{font-size:11px;color:#99a699;margin:0;line-height:1.5}.card-title>a{font-size:11px;color:#618265;font-weight:700;display:flex;gap:6px;align-items:center;white-space:nowrap}.getting-started>a{display:flex;align-items:center;gap:13px;padding:14px 0;border-top:1px solid #edf0e9}.getting-started>a>div{flex:1;display:grid;gap:4px}.getting-started>a>div strong{font-size:12px}.getting-started>a>div small{font-size:10px;color:#9da99d}.getting-started>a>svg{color:#9aae9a}.check-circle{width:31px;height:31px;display:grid;place-items:center;border-radius:50%;background:#e8f1e4;color:#6d986f;font-size:11px}.check-circle.unchecked{background:#f5f6f0;color:#9cab9b}.dash-empty{padding:25px;text-align:center;display:flex;align-items:center;flex-direction:column;gap:8px;color:#a1b0a0}.dash-empty strong{font:400 19px var(--serif);color:#526b56}.dash-empty span{font-size:11px;color:#a0ada0}.dash-empty.big{padding:55px 20px;gap:12px}.dash-empty .button{min-height:42px;margin-top:8px;gap:8px;font-size:11px}.overview-order{display:flex;align-items:center;gap:20px;border-top:1px solid var(--line);padding:14px 0}.overview-order>div{flex:1;display:grid;gap:4px;font-size:12px}.overview-order small{color:#a0ada0;font-size:10px}.overview-order>strong{font-size:12px}.status-pill{display:inline-flex;align-items:center;justify-content:center;padding:5px 9px;border-radius:20px;background:#f0f2eb;color:#89978a;font-size:9px;font-weight:700;text-transform:capitalize;white-space:nowrap}.status-active,.status-completed,.status-accepted{background:#e8f3e7;color:#608866}.status-pending{background:#fbf1da;color:#ad8544}.status-shipped{background:#e7f0f1;color:#60828b}.status-cancelled{background:#f9eae6;color:#b06c5a}.status-draft{background:#f2f2ed;color:#969c91}.dashboard-product-row{display:flex;align-items:center;gap:15px;padding:13px 0;border-top:1px solid var(--line)}.dash-product-image{width:50px;height:55px;background:#eef2ea;display:grid;place-items:center;color:#a1b1a0;flex-shrink:0}.dash-product-image img{width:100%;height:100%;object-fit:cover}.dash-product-name{flex:1;display:grid;gap:4px}.dash-product-name>a{font-size:12px;font-weight:700}.dash-product-name small,.dash-stock{font-size:10px;color:#9aa99a}.dashboard-product-row>strong{font-size:12px;min-width:60px;text-align:right}.dash-edit{display:flex;align-items:center;gap:3px;font-size:10px;font-weight:700;color:#638269}.order-card{border-top:1px solid var(--line)}.order-card summary{display:flex;align-items:center;gap:15px;padding:16px 0;cursor:pointer;list-style:none}.order-card summary::-webkit-details-marker{display:none}.order-card summary>div{flex:1;display:grid;gap:4px}.order-card summary>div strong,.order-card summary>strong{font-size:12px}.order-card summary small{font-size:10px;color:#9aa99a}.order-expand{color:#78967c;font-size:10px;font-weight:700;white-space:nowrap}.order-detail{background:#f8f9f4;padding:20px;margin-bottom:15px}.order-detail-grid{display:grid;grid-template-columns:1fr 1fr;gap:25px}.order-detail h4{font-size:10px;letter-spacing:.08em;text-transform:uppercase;color:#9aa99a;margin:0 0 11px}.order-detail-grid>div:first-child{font-size:11px;line-height:1.7;display:flex;flex-direction:column;align-items:start}.order-detail-grid a{color:#628867}.order-detail-grid p{margin:8px 0;color:#839184}.order-line{display:flex;justify-content:space-between;gap:15px;font-size:11px;padding-bottom:8px}.order-line-total{border-top:1px solid #e3e9df;padding-top:10px;margin-top:3px}.order-detail-grid small{font-size:10px;line-height:1.6;color:#99a599}.order-actions{display:flex;gap:10px;flex-wrap:wrap;border-top:1px solid #e5eae1;margin-top:15px;padding-top:15px}.order-actions form{display:flex;gap:7px}.order-actions select,.order-actions button{border:1px solid #dce6d9;background:white;padding:8px;font-size:10px;color:#56725b}.order-actions button{font-weight:700}.settings-form>.button{min-height:46px}.settings-form>.form-alert{margin-bottom:15px}.theme-options{display:grid;grid-template-columns:repeat(3,1fr);gap:13px}.theme-choice{cursor:pointer}.theme-choice>input{position:absolute;opacity:0}.theme-choice-inner{border:1px solid #e3e9df;padding:8px}.theme-choice>input:checked+.theme-choice-inner{border:2px solid #668c6a;padding:7px}.theme-choice>input:focus-visible+.theme-choice-inner{outline:2px solid #668c6a;outline-offset:2px}.theme-choice-preview{height:125px;padding:10px;display:flex;flex-direction:column}.theme-choice-preview>span{font-size:15px}.theme-choice-preview>strong{font:400 18px var(--serif);margin:auto 0 10px}.theme-choice-preview>div{display:flex;gap:4px}.theme-choice-preview i{height:25px;flex:1;background:currentColor;opacity:.15}.theme-choice-label{display:flex;justify-content:space-between;align-items:start;padding:9px 3px 2px}.theme-choice-label>div{display:grid;gap:4px}.theme-choice-label strong{font-size:11px}.theme-choice-label small{font-size:9px;line-height:1.4;color:#9aaa9a}.theme-choice-label>span{width:18px;height:18px;border:1px solid #dfe6dc;border-radius:50%;display:grid;place-items:center;color:transparent}.theme-choice>input:checked+.theme-choice-inner .theme-choice-label>span{background:#6f9771;color:white;border-color:#6f9771}.editor-page{padding-top:42px;padding-bottom:100px;max-width:1180px}.editor-heading{margin:35px 0 25px}.product-editor-form{display:grid;grid-template-columns:1fr 330px;gap:20px;align-items:start}.editor-main .dashboard-card,.editor-aside .dashboard-card{padding:24px}.editor-current-image{display:flex;align-items:center;gap:15px;margin-bottom:15px}.editor-current-image img{width:75px;height:75px;object-fit:cover}.checkbox-label{display:flex;align-items:center;gap:7px;color:#8c9b8c;font-size:11px}.checkbox-label input{accent-color:#4d7856}.upload-zone{border:1px dashed #cddacd;background:#f9faf6;padding:28px;display:flex;align-items:center;flex-direction:column;gap:8px;cursor:pointer;color:#8ba58c}.upload-zone strong{color:#55775a;font-size:11px}.upload-zone span{font-size:10px;color:#a8b5a7}.upload-zone input{max-width:220px;font-size:10px;color:#9cab9d}.price-input{display:flex;align-items:center;border:1px solid #dfe6dc;background:#fffefa}.price-input span{padding-left:12px;color:#95a595}.settings-fields .price-input input{border:0;box-shadow:none}.editor-submit{width:100%;justify-content:space-between;min-height:46px}.delete-product-form button{display:flex;align-items:center;gap:7px;background:none;border:0;color:#b66d58;font-size:11px;font-weight:700}

.pagination{display:flex;align-items:center;justify-content:space-between;margin-top:42px;border-top:1px solid var(--line);padding-top:22px}.pagination a{display:inline-flex;align-items:center;gap:8px;color:#55745a;font-size:11px;font-weight:700}.pagination strong{font-size:10px;color:#9aa99a}.pagination>span{min-width:65px}.not-found-page{min-height:520px;display:flex;align-items:center;justify-content:center;flex-direction:column;text-align:center;padding-top:70px;padding-bottom:90px}.not-found-flower{width:100px;height:100px;border-radius:50%;background:#edf2e8;display:grid;place-items:center;color:#88a087;margin-bottom:25px}.not-found-page h1{font:400 clamp(42px,5vw,60px)/1.05 var(--serif);letter-spacing:-.04em;margin:15px 0}.not-found-page h1 em{color:#b96547;font-weight:400}.not-found-page p{font-size:13px;line-height:1.8;color:#879487;max-width:420px;margin:0 0 25px}

/* Footer */
.site-footer{background:#1c3c2e;color:#e7eee1}.footer-main{display:grid;grid-template-columns:1.5fr .8fr .9fr 1fr;gap:55px;padding-top:68px;padding-bottom:65px}.footer-brand{color:#f5f6ec}.footer-brand svg{color:#b7cfaa}.footer-brand-block p{font-size:12px;color:#b1c2b0;line-height:1.8;max-width:250px;margin:19px 0 30px}.footer-note{font-size:8px;letter-spacing:.15em;font-weight:700;color:#91ac92}.footer-note span{font-size:15px;color:#d0a47e}.footer-column{display:flex;flex-direction:column;align-items:start;gap:13px}.footer-column h3{color:#edf2e8;font-size:11px;margin:2px 0 8px}.footer-column>a{color:#acc0ad;font-size:11px}.footer-column>a:hover{color:white}.footer-cta p{font-size:11px;color:#acc0ad;line-height:1.8;margin:0}.footer-cta>a{display:flex;align-items:center;gap:12px;color:#eed1b3;font-size:11px;font-weight:700;border-bottom:1px solid #8fa991;padding-bottom:8px}.footer-bottom{border-top:1px solid #ffffff1d;min-height:60px;display:flex;justify-content:space-between;align-items:center;gap:20px;color:#91a994;font-size:9px}.footer-bottom>span:last-child{font-size:8px;letter-spacing:.14em;font-weight:700}.footer-spark{color:#d8b18e;font-size:15px}

@media(max-width:1200px){.wrap{padding-left:36px;padding-right:36px}.nav-inner{gap:35px}.main-nav{gap:22px}.nav-actions{gap:15px}.hero-grid{gap:40px}.hero-copy h1{font-size:clamp(58px,6vw,76px)}.hero-art{height:450px}.hero-scroll{left:48px}.category-grid{gap:10px}.category-card{padding:13px}.category-bottom strong{font-size:16px}.empty-market{grid-template-columns:150px 1fr 170px;padding:30px}.product-detail-image{height:560px}.dashboard-wrap{gap:30px}.footer-main{gap:30px}}
@media(max-width:1000px){.nav-cta{display:none}.main-nav{justify-content:center}.hero-grid{min-height:520px}.hero-art{height:420px}.hero-copy h1{font-size:61px}.hero-footnote{margin-top:42px}.promise-inner{flex-wrap:wrap;justify-content:center;padding-top:18px;padding-bottom:18px}.promise-inner i{display:none}.promise-inner>span{margin:0 12px}.category-grid{grid-template-columns:repeat(3,1fr)}.category-card{height:190px}.category-bottom strong{font-size:19px}.story-section{gap:6%}.story-image{height:400px}.manifesto-inner{grid-template-columns:55px 1fr .8fr}.manifesto-inner .round-arrow{display:none}.footer-main{grid-template-columns:1.4fr 1fr 1fr}.footer-cta{display:none}.cart-layout{grid-template-columns:1fr 360px;gap:5%}.theme-showcase-inner{grid-template-columns:1fr;gap:40px}.theme-previews{max-width:700px}.dashboard-wrap{grid-template-columns:180px minmax(0,1fr)}.product-editor-form{grid-template-columns:1fr 280px}.dashboard-product-row{gap:10px}.dash-stock{display:none}}
@media(max-width:760px){.wrap{padding-left:22px;padding-right:22px}.announcement{font-size:8px;gap:6px}.announcement-secondary,.announcement-divider{display:none}.nav-inner{height:67px;justify-content:space-between;gap:12px}.brand{font-size:26px}.brand-flower{width:26px}.main-nav,.nav-account,.search-toggle{display:none}.nav-actions{gap:14px}.bag-link span:not(.bag-count){display:none}.mobile-menu-button{display:inline-flex}.mobile-nav{display:grid;padding:10px 22px 20px;border-top:1px solid var(--line);gap:0}.mobile-nav a{display:flex;justify-content:space-between;align-items:center;padding:13px 0;border-bottom:1px solid #edf0e9;font-size:13px;font-weight:600}.hero-grid{grid-template-columns:1fr;gap:32px;padding-top:48px;padding-bottom:45px}.hero-copy{padding:0}.hero-copy h1{font-size:clamp(55px,11vw,75px);margin:17px 0}.hero-copy>p{font-size:14px;line-height:1.75}.hero-actions{gap:18px;margin-top:25px}.hero-footnote{margin-top:30px}.hero-art{height:auto;aspect-ratio:1.1; margin:0 0 0 15px}.hero-art>img{border-radius:100px 3px 3px 3px}.hero-stamp{width:80px;height:80px;top:-15px;right:15px}.hero-stamp svg{width:23px}.hero-stamp span{font-size:7px}.hero-image-note{left:-15px;bottom:25px;min-width:235px;padding:10px}.hero-image-note strong{font-size:15px}.hero-image-caption{font-size:7px}.hero-scroll{display:none}.promise-inner{display:grid;grid-template-columns:1fr 1fr;gap:15px;padding-top:19px;padding-bottom:19px}.promise-inner>span{margin:0;font-size:10px;white-space:normal}.section{padding-top:70px;padding-bottom:70px}.section-heading{align-items:start;gap:15px;margin-bottom:25px}.section-heading h2,.story-copy h2{font-size:37px}.section-heading p{font-size:12px}.section-link{font-size:10px;align-self:end}.category-grid{grid-template-columns:repeat(2,1fr)}.category-card{height:175px}.category-bottom strong{font-size:18px}.empty-market{grid-template-columns:90px 1fr;gap:15px;padding:25px 18px}.empty-art{width:80px;height:80px}.empty-art>svg{width:43px}.empty-spark{font-size:16px}.empty-copy h3{font-size:25px}.empty-copy p{font-size:11px}.empty-side-note{display:none}.story-section{grid-template-columns:1fr;gap:38px}.story-image{height:340px;margin-right:15px}.story-image-tag{right:-15px;font-size:8px}.story-copy h2{font-size:42px}.manifesto-inner{grid-template-columns:45px 1fr;gap:15px;padding-top:45px;padding-bottom:45px}.manifesto h2{font-size:30px}.manifesto p{grid-column:2;margin:0}.manifesto-flower{width:32px}.product-grid{grid-template-columns:repeat(2,minmax(0,1fr));gap:20px 12px}.product-meta{display:block}.product-price{display:block;margin-top:8px}.marketplace-intro-inner{min-height:215px}.marketplace-intro h1{font-size:48px}.marketplace-intro p{font-size:12px;max-width:300px}.intro-doodle svg{width:45px}.intro-doodle span{display:none}.market-browser{padding-top:24px;padding-bottom:70px}.browse-toolbar{align-items:start;flex-direction:column}.browse-form{width:100%;flex-wrap:wrap}.browse-search{flex:1}.browse-search input{width:100%}.browse-empty{min-height:310px}.sell-hero-grid{grid-template-columns:1fr;gap:38px;padding-top:50px;padding-bottom:50px}.sell-hero h1{font-size:53px}.sell-hero-image{height:320px;margin-left:18px}.sell-footnote{line-height:1.5}.steps-grid{grid-template-columns:1fr}.step-card{min-height:0}.theme-showcase-inner{padding-top:70px;padding-bottom:70px}.theme-showcase h2{font-size:39px}.theme-previews{gap:7px}.theme-preview-window{padding:8px}.preview-title{font-size:16px}.preview-blocks b{height:25px}.theme-preview>div:last-child span{display:none}.free-section{grid-template-columns:1fr;gap:40px}.free-card{padding:35px}.free-card h2{font-size:39px}.free-flower{width:90px}.auth-page{grid-template-columns:1fr;padding-top:25px;padding-bottom:60px}.auth-visual{min-height:320px;padding:25px}.auth-visual h1{font-size:46px}.auth-visual h1 br{display:none}.auth-visual p{font-size:12px}.auth-benefits{display:none}.auth-visual-bottom{font-size:8px}.auth-page-login .auth-visual{min-height:270px}.auth-panel{padding:30px 25px 40px}.auth-heading{margin:30px 0 22px}.auth-heading h2{font-size:35px}.store-hero{padding-bottom:45px}.store-hero-content{grid-template-columns:70px 1fr;gap:15px;margin-top:38px;align-items:start}.store-monogram{width:65px;height:65px;font-size:35px}.store-hero h1{font-size:43px}.store-hero p{font-size:12px}.store-hero-mark{display:none}.store-info{flex-wrap:wrap}.product-page{padding-top:25px;padding-bottom:70px}.product-detail-grid{grid-template-columns:1fr;gap:5px;margin-top:22px}.product-detail-image{height:auto;aspect-ratio:1}.product-detail-copy h1{font-size:42px}.cart-page{padding-top:30px;padding-bottom:70px}.cart-heading{margin:30px 0}.cart-heading h1{font-size:48px}.cart-layout{grid-template-columns:1fr;gap:30px}.checkout-card{padding:22px}.cart-image{width:80px;height:95px}.cart-item{gap:12px}.cart-item-name{font-size:12px}.cart-item-end strong{font-size:11px}.confirmation-page{padding-top:60px;padding-bottom:80px}.confirmation-page h1{font-size:50px}.dashboard-wrap{grid-template-columns:1fr;gap:25px;padding-top:25px;padding-bottom:70px}.dashboard-sidebar{min-height:0;border:0;padding:0}.sidebar-shop{padding-bottom:15px}.dashboard-sidebar nav{display:flex;overflow-x:auto;gap:4px;margin-top:10px;padding-bottom:3px}.dashboard-sidebar nav a{white-space:nowrap;padding:10px;font-size:11px}.dashboard-sidebar nav a svg{width:15px}.sidebar-bottom{margin-top:10px;padding-top:8px;display:flex;justify-content:space-between}.sidebar-bottom>a,.sidebar-bottom button{padding:7px;font-size:10px}.sidebar-bottom>a svg:last-child{margin-left:0}.dashboard-top h1{font-size:36px}.dashboard-top{align-items:start}.dashboard-add{font-size:10px;padding:0 10px}.dashboard-stats{gap:7px}.dashboard-stats>div{padding:13px}.dashboard-stats span{font-size:8px;gap:4px}.dashboard-stats span svg{width:15px}.dashboard-stats strong{font-size:24px}.dashboard-stats small{font-size:9px}.dashboard-welcome{padding:22px}.dashboard-welcome h2{font-size:25px}.welcome-flower{width:65px;margin:0}.dashboard-card{padding:18px}.dashboard-welcome .text-link{display:flex;margin:13px 0 0}.product-editor-form{grid-template-columns:1fr}.editor-page{padding-top:25px;padding-bottom:70px}.editor-heading h1{font-size:37px}.theme-choice-preview{height:95px}.theme-choice-label small{display:none}.dashboard-product-row .status-pill{display:none}.order-card summary{gap:8px;flex-wrap:wrap}.order-expand{display:none}.order-detail-grid{grid-template-columns:1fr}.footer-main{grid-template-columns:1fr 1fr;gap:35px;padding-top:50px;padding-bottom:45px}.footer-brand-block{grid-column:span 2}.footer-brand-block p{margin-bottom:15px}.footer-bottom{padding-top:15px;padding-bottom:15px;align-items:start;flex-direction:column;gap:8px}}
@media(max-width:400px){.hero-copy h1{font-size:51px}.hero-kicker{font-size:8px}.hero-actions{align-items:start;flex-direction:column}.hero-footnote{font-size:7px}.promise-inner>span{font-size:9px}.section-heading{flex-direction:column}.section-link{align-self:start}.empty-market{grid-template-columns:1fr}.empty-art{width:65px;height:65px}.theme-options{grid-template-columns:1fr}.theme-choice-preview{height:80px}.dashboard-stats{grid-template-columns:1fr}.dashboard-stats>div{display:grid;grid-template-columns:1fr auto;align-items:center}.dashboard-stats strong{margin:0;grid-column:2;grid-row:1 / span 2}.dashboard-top{flex-direction:column}.cart-item-end button{font-size:0}.announcement a{font-size:9px}}

/* A little depth, without slowing down the marketplace. */
.hero-stage{perspective:1400px;position:relative;min-width:0}.hero-stage .hero-art{transform-style:preserve-3d;transform:rotateX(var(--tilt-x,0deg)) rotateY(var(--tilt-y,0deg));transition:transform .25s ease-out;will-change:transform}.hero-stage .hero-art>img{box-shadow:0 28px 55px #203c291a}.hero-stage .hero-stamp{transform:translateZ(48px) rotate(12deg);animation:stamp-float 6s ease-in-out infinite}.hero-stage .hero-image-note{transform:translateZ(65px);animation:note-float 5.5s ease-in-out infinite}.hero-floating-spark{position:absolute;right:-18px;bottom:74px;width:54px;height:54px;background:#eacb79;color:#3e644a;border-radius:50%;display:grid;place-items:center;box-shadow:0 12px 28px #5d522638;animation:spark-float 5s ease-in-out infinite;z-index:2}.hero-orbit-dot{position:absolute;right:-30px;top:38%;width:12px;height:12px;border-radius:50%;background:#c47555;box-shadow:0 4px 8px #a56c4c55;animation:orbit-dot 4s ease-in-out infinite}.hero-stage:before{content:'';position:absolute;inset:38px -15px -15px 28px;border:1px solid #cbd3c1;border-radius:155px 4px 4px 4px;transform:rotate(3deg);opacity:.75}.hero-art{z-index:1}@keyframes stamp-float{0%,100%{transform:translateZ(48px) translateY(0) rotate(12deg)}50%{transform:translateZ(48px) translateY(-8px) rotate(17deg)}}@keyframes note-float{0%,100%{transform:translateZ(65px) translateY(0)}50%{transform:translateZ(65px) translateY(-8px)}}@keyframes spark-float{0%,100%{transform:translateY(0) rotate(-8deg)}50%{transform:translateY(-13px) rotate(12deg)}}@keyframes orbit-dot{0%,100%{transform:translateY(0) scale(1)}50%{transform:translateY(-18px) scale(1.2)}}
.growth-section{background:#edf1e7;overflow:hidden}.growth-inner{display:grid;grid-template-columns:1fr 1fr;align-items:center;gap:7%;padding-top:95px;padding-bottom:95px}.growth-copy h2{font:400 clamp(42px,4.2vw,61px)/1.04 var(--serif);letter-spacing:-.045em;margin:15px 0 20px}.growth-copy h2 em{color:#b9694b;font-weight:400}.growth-copy>p{font-size:14px;line-height:1.85;color:#758476;max-width:450px}.growth-points{display:grid;gap:11px;margin:25px 0 30px}.growth-points span{display:flex;gap:9px;align-items:center;font-size:12px;font-weight:700}.growth-points svg{background:#d8e6d5;border-radius:50%;padding:2px;color:#5a8360}.growth-stage{height:390px;position:relative;perspective:1000px;display:grid;place-items:center}.growth-glow{position:absolute;width:340px;height:340px;border-radius:50%;background:#dce8d6;box-shadow:0 0 0 35px #e3ecdd,0 0 0 70px #e8efe4}.growth-back-card{position:absolute;width:270px;height:315px;background:#d5b76b;border-radius:9px;transform:rotate(11deg) translate(45px,-5px);box-shadow:0 25px 45px #34513b20;padding:25px;color:#536641}.growth-back-card span{font-size:8px;letter-spacing:.15em;font-weight:700}.growth-back-card div{height:8px;background:#ffffff45;border-radius:5px;margin-top:18px;width:70%}.growth-back-card div:nth-child(2){margin-top:110px;width:85%}.growth-back-card div:last-child{width:48%}.growth-main-card{width:285px;height:330px;position:relative;background:#224b38;color:#f6f3e7;border-radius:9px;padding:23px;transform:rotate(-7deg) rotateY(-12deg);box-shadow:0 28px 55px #264b3642,0 4px 8px #244b3620;animation:growth-card-float 7s ease-in-out infinite}.growth-card-top{display:flex;justify-content:space-between;align-items:center}.growth-card-top>span{font-size:17px;font-weight:700;letter-spacing:.02em}.growth-card-top small{font-size:7px;letter-spacing:.12em;color:#afc5ad;font-weight:700}.growth-card-flower{color:#c9d8b4;margin:42px 0 15px}.growth-main-card>strong{font:400 26px/1.05 var(--serif);letter-spacing:-.035em}.growth-main-card>strong em{color:#e8c691;font-weight:400}.growth-card-bottom{display:flex;gap:12px;margin-top:32px;color:#b3cbb1;font-size:7px;font-weight:700;letter-spacing:.1em}.growth-chip{position:absolute;right:4%;bottom:45px;background:#fffefa;color:#4d7154;padding:14px 16px;display:flex;align-items:center;gap:7px;font-size:8px;letter-spacing:.12em;font-weight:700;box-shadow:0 15px 35px #36533b1c;animation:spark-float 6s ease-in-out infinite}.growth-chip svg{color:#c77c58}.growth-sphere{position:absolute;left:13%;top:45px;display:grid;place-items:center;width:62px;height:62px;border-radius:50%;background:radial-gradient(circle at 30% 25%,#f9e8ac,#cdaa57);box-shadow:0 12px 25px #9e86464d;color:#60754a;font-size:28px;animation:spark-float 5s ease-in-out infinite}@keyframes growth-card-float{0%,100%{transform:rotate(-7deg) rotateY(-12deg) translateY(0)}50%{transform:rotate(-5deg) rotateY(-7deg) translateY(-12px)}}
.saved-nav{position:relative;display:inline-flex;align-items:center;justify-content:center}.saved-nav>span{position:absolute;right:-8px;top:-7px;min-width:15px;height:15px;padding:0 3px;border-radius:50%;background:#bd6d50;color:white;display:grid;place-items:center;font-size:8px;font-weight:700}.product-card-image{position:relative}.save-button{position:absolute;top:12px;right:12px;width:36px;height:36px;display:grid;place-items:center;border:0;border-radius:50%;background:#fffefbf2;color:#5d7962;box-shadow:0 3px 12px #18382b12;z-index:2;transition:transform .2s,color .2s}.save-button:hover{transform:scale(1.08);color:#bd6d50}.save-button[aria-pressed=true]{color:#bc6b4f}.save-button-large{position:static;width:auto;height:auto;display:inline-flex;gap:8px;background:none;box-shadow:none;border-radius:0;color:#708a72;font-size:11px;font-weight:700;margin-top:17px;padding:0}.save-button-large:hover{transform:none}.saved-page{padding-top:65px;padding-bottom:110px;min-height:650px}.saved-heading{margin-bottom:35px}.saved-heading h1{font:400 clamp(46px,5vw,68px)/1.05 var(--serif);letter-spacing:-.045em;margin:14px 0}.saved-heading h1 em{font-weight:400;color:#b96547}.saved-heading p{color:#829083;font-size:13px}.clear-saved{background:none;border:0;color:#7b927c;font-size:11px;font-weight:700;text-decoration:underline;text-underline-offset:4px;margin-top:18px}.browse-toolbar .clear-saved{margin:0}.checkout-methods{display:grid;gap:8px;border-top:1px solid #dde5da;margin-top:20px;padding-top:18px}.checkout-methods>strong{font-size:11px;margin-bottom:2px}.payment-choice{display:flex;align-items:start;gap:10px;border:1px solid #e0e7db;padding:12px;background:#fffefa;cursor:pointer}.payment-choice.selected{border-color:#779a7a;background:#f8fbf6}.payment-choice.unavailable{opacity:.65;cursor:not-allowed}.payment-choice input{accent-color:#4f7957;margin-top:3px}.payment-choice span{display:grid;gap:4px}.payment-choice b{display:flex;align-items:center;gap:6px;font-size:11px}.payment-choice small{font-size:10px;line-height:1.5;color:#8c9c8c}.checkout-card>p.checkout-privacy{display:flex;gap:5px;align-items:center;justify-content:center}.pending-payment-banner{display:flex;align-items:center;gap:12px;background:#f7efda;border:1px solid #eee0ba;padding:15px 18px;margin-bottom:25px}.pending-payment-icon{font-size:24px;color:#b58a45}.pending-payment-banner>div{flex:1;display:grid;gap:4px}.pending-payment-banner strong{font-size:12px}.pending-payment-banner span{font-size:11px;color:#9b8d6d}.pending-payment-banner a{display:flex;align-items:center;gap:6px;font-size:11px;font-weight:700;white-space:nowrap}.confirmation-reminder a{display:inline-flex;align-items:center;gap:6px;font-size:11px;color:#608166;font-weight:700}
.share-shop{display:flex;align-items:center;gap:12px;margin:-3px 0 20px}.share-shop button{display:flex;align-items:center;gap:8px;background:#fffefa;border:1px solid #dce8db;padding:11px 13px;color:#557b5a;font-size:11px;font-weight:700}.share-shop>span{display:flex;gap:5px;align-items:center;color:#729678;font-size:10px;overflow-wrap:anywhere}.payments-hero{background:#e8efe2;display:flex;align-items:center;justify-content:space-between;gap:20px;min-height:235px;padding:30px 35px;margin-bottom:20px;overflow:hidden}.payments-hero>div:first-child{position:relative;z-index:1;max-width:510px}.payments-hero h2{font:400 37px/1.05 var(--serif);letter-spacing:-.04em;margin:12px 0}.payments-hero h2>span{color:#bf7353}.payments-hero p{font-size:12px;line-height:1.8;color:#748875;max-width:440px}.payments-hero-tags{display:flex;gap:16px;margin-top:18px}.payments-hero-tags span{display:flex;align-items:center;gap:5px;color:#5a7f60;font-size:10px;font-weight:700}.payment-orbit{position:relative;flex:0 0 230px;height:190px;perspective:800px}.payment-orbit-ring{position:absolute;width:180px;height:180px;border:1px solid #b7ceb1;border-radius:50%;left:20px;top:0;box-shadow:0 0 0 22px #dfeadb,0 0 0 43px #e3ecdf}.payment-mini-card{position:absolute;width:205px;height:126px;top:33px;left:10px;background:linear-gradient(135deg,#244e39,#153626);color:#f4f6e9;border-radius:9px;padding:16px;box-shadow:0 18px 35px #224b3840;transform:rotate(-9deg) rotateY(-14deg);animation:payment-card-float 6s ease-in-out infinite}.payment-mini-card>span{font-size:16px;font-weight:700;letter-spacing:.02em}.payment-mini-card>span span{color:#d6916e}.payment-mini-card>svg{float:right;color:#b9d0ad}.payment-mini-card small{display:block;margin-top:28px;font-size:7px;letter-spacing:.13em;color:#aac0a8}.payment-mini-card b{font-size:12px;letter-spacing:.15em;color:#d9c28d}.payment-orbit-coin{position:absolute;right:0;bottom:10px;width:50px;height:50px;border-radius:50%;background:radial-gradient(circle at 30% 25%,#fae4a5,#caaa55);display:grid;place-items:center;color:#617348;font-size:23px;box-shadow:0 10px 20px #8d773e36;animation:spark-float 5s ease-in-out infinite}@keyframes payment-card-float{0%,100%{transform:rotate(-9deg) rotateY(-14deg) translateY(0)}50%{transform:rotate(-6deg) rotateY(-8deg) translateY(-9px)}}
.payment-layout{display:grid;grid-template-columns:minmax(0,1fr) 235px;gap:20px;align-items:start}.payment-card-header{display:flex;align-items:start;gap:13px;margin-bottom:20px}.payment-icon{width:44px;height:44px;flex-shrink:0;background:#e9f0e5;color:#668a6a;display:grid;place-items:center}.payment-icon.peach-icon{background:#f5e7dc;color:#b77b59}.payment-card-header>div{flex:1}.payment-card-header h3{font:400 22px var(--serif);margin:0 0 4px}.payment-card-header p{font-size:11px;line-height:1.5;color:#96a396;margin:0}.payment-status{font-size:9px;white-space:nowrap;font-weight:700;background:#f4eee5;color:#ab8d6d;padding:6px 9px;border-radius:20px}.payment-status.is-connected{background:#e8f3e5;color:#648e69}.currency-form{display:flex;align-items:end;gap:10px}.currency-form label,.payout-form>label{display:grid;gap:7px;flex:1;font-size:11px;font-weight:700;color:#405347}.currency-form select,.payout-form select,.payout-form>label input{min-height:43px;width:100%;border:1px solid #dfe6dc;background:#fffefa;padding:10px 12px;color:#465d49;outline:0;font-size:12px}.currency-form button,.payout-verify{min-height:43px;border:1px solid #dbe6d9;background:#edf4ea;color:#4f7856;font-weight:700;font-size:11px;padding:0 14px}.payment-helper{font-size:10px;line-height:1.6;color:#99a699;margin:10px 0 0}.payment-helper svg{display:inline-block;vertical-align:middle}.payment-card-header+.connected-bank{margin-top:8px}.connected-bank{display:flex;gap:12px;padding:17px;background:#eef6eb;color:#709a75}.connected-bank>div{display:grid;gap:5px}.connected-bank strong{font-size:12px;color:#3c6244}.connected-bank span{font-size:11px;color:#718d73}.connected-bank small{font-size:10px;line-height:1.5;color:#98aa98}.payout-notice{display:flex;gap:10px;padding:13px;background:#f7f8f2;color:#88a087;margin-bottom:18px}.payout-notice p{margin:0;color:#8b9b8c;font-size:10px;line-height:1.7}.payout-form{display:grid;gap:14px}.payout-form label input:disabled,.payout-form select:disabled,.currency-form select:disabled{background:#f5f6f1;color:#aab5a9}.payout-verify{display:flex;align-items:center;justify-content:center;gap:8px}.verified-account{display:flex;gap:10px;padding:14px;background:#eef6eb;color:#7ca281}.verified-account>div{display:grid;gap:6px}.verified-account small{font-size:8px;letter-spacing:.1em;font-weight:700}.verified-account strong{font-size:12px;color:#3c6244}.verified-account label{display:flex;gap:7px;align-items:center;font-size:10px;color:#6c886e}.verified-account input{accent-color:#5f8666}.payout-form>.button{min-height:45px}.payment-info-card{background:#f6f7f0;padding:22px}.payment-info-card h3{font:400 26px var(--serif);margin:10px 0 20px}.payment-info-card>div{display:flex;align-items:start;gap:9px;margin:15px 0;color:#779a7b}.payment-info-card p{font-size:10px;line-height:1.6;color:#96a396;margin:0}.payment-info-card p strong{display:block;color:#536c56;font-size:11px;margin-bottom:2px}.payment-footnote{font-size:10px;line-height:1.7;color:#a0aca0;padding:0 3px}.order-payment-notice{font-size:10px;line-height:1.6;color:#8b805f;background:#f8f1df;padding:10px;margin-top:15px}
@media(max-width:1000px){.payment-layout{grid-template-columns:1fr}.payment-aside{display:grid;grid-template-columns:1fr 1fr;gap:15px}.growth-stage{transform:scale(.9)}}
@media(max-width:760px){.hero-floating-spark{right:-8px;bottom:45px;width:44px;height:44px}.hero-orbit-dot{right:-8px}.hero-stage:before{inset:30px -8px -10px 30px;border-radius:100px 4px 4px 4px}.growth-inner{grid-template-columns:1fr;gap:25px;padding-top:65px;padding-bottom:55px}.growth-copy h2{font-size:43px}.growth-stage{height:355px;transform:scale(.85);margin:-10px}.growth-chip{right:-4%}.saved-page{padding-top:45px;padding-bottom:70px}.saved-heading h1{font-size:48px}.payment-orbit{flex-basis:150px;transform:scale(.72);transform-origin:center}.payments-hero{padding:25px;min-height:210px}.payments-hero h2{font-size:31px}.payment-aside{grid-template-columns:1fr}.pending-payment-banner{align-items:start;flex-wrap:wrap}.pending-payment-banner>a{margin-left:34px}.saved-nav>span{right:-5px}.currency-form{flex-wrap:wrap}.currency-form label{min-width:180px}}
@media(max-width:450px){.payment-orbit{display:none}.payments-hero{min-height:0}.growth-stage{margin:-20px -35px;transform:scale(.74)}.payment-card-header{flex-wrap:wrap}.payment-status{margin-left:57px}.announcement{letter-spacing:.07em}}
@media(prefers-reduced-motion:reduce){html{scroll-behavior:auto}.hero-stage .hero-art,.hero-stage .hero-stamp,.hero-stage .hero-image-note,.hero-floating-spark,.hero-orbit-dot,.growth-main-card,.growth-chip,.growth-sphere,.payment-mini-card,.payment-orbit-coin{animation:none!important;transition:none!important;transform:none!important}.hero-stage:before{transform:none}.category-card,.button{transition:none}}
```


## 8. DOCUMENTATION

### `README.md`

```markdown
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
```

### `DEPLOY.md`

```markdown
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
```

### `SETUP.md`

```markdown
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
```

### `PAYSTACK_SETUP.md`

```markdown
# Paystack setup for ZMAT

The marketplace starts with Paystack disabled and continues to support direct payment arrangements. Do not put real keys in source control.

1. Configure server-only environment variables `PAYSTACK_SECRET_KEY` (a Paystack `sk_test_...` or `sk_live_...` secret) and `APP_URL` (the public HTTPS origin, e.g. `https://your-domain.example`). Restart the app. `APP_URL` is used for the payment callback and must be the actual public origin; localhost HTTP is accepted only for local testing.
2. In the Paystack dashboard, register `https://your-domain.example/api/paystack/webhook` as the webhook URL. Prefer a webhook signing secret and set `PAYSTACK_WEBHOOK_SECRET` to its complete `whsec_...` value. During secret rotation, optionally set `PAYSTACK_WEBHOOK_SECRET_PREVIOUS`. Legacy `x-paystack-signature` signed with the API secret is supported when no webhook signing secret is configured.
3. Sellers choose their shop currency before adding listings, then connect and confirm a supported bank in **Dashboard → Payments & payouts**. Account verification and subaccount onboarding currently support NGN and GHS. Paystack approval and currency availability depend on the platform's country and Paystack account. Existing USD stores remain USD; there is no automatic currency conversion.
4. Use Paystack test credentials and approved test bank/payment details with a **separate test database** before enabling live mode. Test transactions reserve inventory and create test orders; they are clearly marked and must never be fulfilled. Test and live subaccounts are separate; sellers must reconnect when switching modes.

Paystack checkout is available only when the platform is configured, all shops in the bag have connected subaccounts in the current mode, and the bag uses one supported currency. The buyer pays item subtotals only; shipping and any taxes are arranged separately. There is no ZMAT listing fee or platform commission; Paystack's processing fees are allocated proportionally to sellers by Paystack.

The webhook verifies its signature and the transaction against Paystack's Verify API (reference, status, amount, currency, and mode) before marking orders paid. Pending online payments reserve inventory. Abandoned or uncertain Paystack sessions require manual reconciliation in the Paystack dashboard; they are not automatically canceled or refunded, and online orders cannot be marked paid or canceled manually in ZMAT. Refunds, automated email, delivery rates, taxes, and scheduled reconciliation require additional integrations before a production launch.
```
