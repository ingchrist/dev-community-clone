# Deploying dev-community-clone to Vercel

Forem is a **Ruby on Rails + Preact** application. Vercel natively runs Node.js/static frontends, so a full production deployment requires pairing Vercel (for the JS frontend build) with a Rails-compatible host for the backend. The two most common patterns are:

## Option A — Frontend on Vercel + Backend on Railway/Render (Recommended)

| Layer | Host | Notes |
|---|---|---|
| Rails API + Background Jobs | [Railway](https://railway.app) or [Render](https://render.com) | Full Ruby support |
| Postgres | Neon / Supabase / Railway Postgres | Managed, free tiers available |
| Redis | Upstash / Railway Redis | Required for Sidekiq |
| Frontend assets (Preact/esbuild) | **Vercel** | This repo's `vercel.json` covers this |

## Option B — Full stack on Railway

Railway supports Ruby natively and can run the entire Forem stack (Rails + Postgres + Redis + Sidekiq) in one project. Simpler for getting started.

---

## Vercel Setup (Frontend build)

### 1. Import the repo in Vercel

1. Go to [vercel.com/new](https://vercel.com/new)
2. Import `ingchrist/dev-community-clone`
3. Vercel will detect `vercel.json` automatically

### 2. Build settings (auto-detected from vercel.json)

| Setting | Value |
|---|---|
| Build Command | `node esbuild.config.mjs` |
| Output Directory | `app/assets/builds` |
| Install Command | `npm install` |
| Framework | None (custom) |

### 3. Environment variables

Copy the variables from `.env.vercel` into **Vercel → Project → Settings → Environment Variables**.

Minimum required for the frontend build:
```
NODE_ENV=production
```

Full production requires all variables in `.env.vercel` on the backend host.

### 4. Deploy

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy from project root
vercel --prod
```

---

## Local development

```bash
# Ruby dependencies
bundle install

# Node dependencies
npm install

# Database setup
bin/setup

# Start all services
bin/dev
```

Requires: Ruby 3.3.0, Node 18+, PostgreSQL, Redis.
See `.env_sample` for all required environment variables.

---

## Useful links

- [Forem self-hosting docs](https://developers.forem.com/self-host/self-host-guide)
- [Railway Ruby deployment](https://docs.railway.app/guides/ruby)
- [Vercel project dashboard](https://vercel.com/dashboard)
