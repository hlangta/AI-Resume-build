# TailorMyResume (Next.js + Clerk + Stripe + Prisma)

Dark-themed resume tailoring app with sign-in and subscriptions.

## One-time setup
1. Create a Postgres DB (Neon/Supabase) and set `DATABASE_URL`.
2. Create Stripe products (Starter/Pro/Career Boost) and copy their **Price IDs**.
3. Create a Clerk app (get `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` and `CLERK_SECRET_KEY`).

## Env vars
Create `.env.local` in the project root:
```
# App
NEXT_PUBLIC_APP_URL=http://localhost:3000

# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_xxx
CLERK_SECRET_KEY=sk_test_xxx

# Database
DATABASE_URL=postgresql://user:pass@host:5432/db?sslmode=require

# Stripe
STRIPE_SECRET_KEY=sk_live_or_test_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx

# Prices
NEXT_PUBLIC_STRIPE_PRICE_STARTER=price_xxx
NEXT_PUBLIC_STRIPE_PRICE_PRO=price_xxx
NEXT_PUBLIC_STRIPE_PRICE_BOOST=price_xxx
```

## Install & run
```bash
npm i
npx prisma migrate deploy
npm run dev
```

### Stripe webhook (local)
In another terminal:
```bash
stripe listen --forward-to localhost:3000/api/stripe/webhook
# Copy the signing secret into STRIPE_WEBHOOK_SECRET
```

## Deploy (Vercel)
- Push to GitHub, import the repo in Vercel.
- Add all env vars in Vercel Project Settings.
- Set Postgres (Neon add-on or external).
- After first deploy, run `npx prisma migrate deploy` via Vercel console if needed.

## How it works
- Auth via Clerk (`/sign-in`).
- Pricing page triggers Stripe Checkout (`/api/stripe/checkout`).
- Webhook syncs subscription state to Postgres.
- Gating: only active members can use `/api/tailor` (the demo tailoring route).
- Dark-themed UI in `components/JobTailorApp.tsx` and `components/Pricing.tsx`.
