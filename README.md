# BagStore

A full-stack e-commerce store for bags - catalogue, cart, checkout, orders,
and an admin dashboard, with automated email and WhatsApp notifications on
every order.

Built with **Next.js 16 (App Router), React 19, and TypeScript**, backed by
**Supabase** (Postgres + storage) and deployed on **Vercel**.

## What it does

- **Storefront** - product catalogue with photos, cart, and checkout.
  Prices and order totals are validated server-side, so a tampered client
  cannot change what an order costs.
- **Orders** - persisted in Supabase with full order state; customers get an
  automated email confirmation (Resend / Nodemailer) and the store owner gets
  a WhatsApp notification for each new order.
- **Admin dashboard** - manage products, photos (with in-browser cropping),
  prices, and incoming orders without touching the database directly.
- **Input validation** - every form and API payload is parsed with Zod before
  it reaches the database.

## Stack

| Layer | Tech |
| --- | --- |
| Framework | Next.js 16, React 19, TypeScript |
| Styling / motion | Tailwind CSS, Framer Motion, Lenis |
| Backend / DB | Supabase (Postgres, storage), server-side API routes |
| Notifications | Resend + Nodemailer (email), WhatsApp |
| Validation | Zod |
| Hosting | Vercel |

## Running locally

```bash
npm install
cp .env.example .env.local   # fill in Supabase + email credentials
npm run dev
```

Other scripts: `npm run build`, `npm run lint`, `npm run typecheck`,
`npm run deploy` (Vercel production deploy).

## Notes

This is a real store built for a real seller, not a tutorial clone - the
admin flow, notifications, and server-side price validation exist because
actual orders depend on them.
