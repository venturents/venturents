# Venturents

This repository contains:
- `web/` — Next.js app (deploy to Vercel; root dir = `/web`)
- `api/` — Node/Express + Prisma + Stripe API (deploy to Railway/Render; root dir = `/api`)

## Quick Start (Local)

### API
```
cd api
cp .env.example .env
npm install
npx prisma generate
npx prisma migrate dev --name init
npm run dev
```

### Web
```
cd ../web
cp .env.example .env.local
npm install
npm run dev
```

## Deploy

### API (Railway)
- Root Directory: `/api`
- Install: `npm install && npx prisma generate`
- Start: `node src/index.js`
- After first deploy: `npx prisma migrate deploy`
- Env vars: set from `api/.env.example`

### Web (Vercel)
- Root Directory: `/web`
- Env vars: set from `web/.env.example`
- Add domain `venturents.com` + `www.venturents.com`
- DNS (GoDaddy): A `@` -> 76.76.21.21, CNAME `www` -> cname.vercel-dns.com

PWA assets are in `web/public` (`manifest.json`, `service-worker.js`, app icons).
