# Tiny Bites — Baby & Toddler Meal Planner

A free, single-page web app that generates a weekly meal plan for babies (9–12mo) and toddlers (12+mo), with a built-in recipe assistant.

- **174 vegetarian, Indian-friendly recipes** across breakfast / lunch / dinner
- **Age switch** to flip between baby and toddler menus
- **Auto-generated weekly plans** with allergen filters
- **Recipe assistant** — type a question, get an answer (fully client-side, no backend)
- **Storage & safety tips** for batch cooking and reheating

## Deploy to Vercel (5 minutes, no GitHub needed)

Open Terminal (macOS: ⌘-Space → "Terminal").

### 1. Install Node (one-time, only if you don't have it)

Check first:

```bash
node --version
```

If you see a version like `v18` or higher, skip ahead. Otherwise, install Node from <https://nodejs.org> (use the LTS download).

### 2. Install the Vercel CLI (one-time)

```bash
npm install -g vercel
```

### 3. Log in to Vercel (one-time)

```bash
vercel login
```

It opens a browser. Sign up with GitHub, GitLab, Bitbucket, or email — any free account works.

### 4. Deploy

```bash
cd "$HOME/Documents/Claude/Projects/Baby Food/tiny-bites"
vercel
```

Vercel asks a few questions on the first deploy:

- *Set up and deploy "tiny-bites"?* — **Y**
- *Which scope?* — pick your username
- *Link to existing project?* — **N**
- *Project name?* — press Enter to accept `tiny-bites`
- *In which directory is your code?* — press Enter (current dir)
- *Want to override settings?* — **N**

In ~30 seconds you get a preview URL like `https://tiny-bites-abc123.vercel.app`.

### 5. Promote to production

```bash
vercel --prod
```

This gives you the permanent URL `https://tiny-bites.vercel.app` (or similar) that you can share with other moms.

## Updating later

Edit `index.html`, then run `vercel --prod` again from the same folder. Done.

## (Optional) Custom domain

In your Vercel dashboard → project → **Settings → Domains**, add your domain. Vercel walks you through the DNS records (usually just one CNAME).

## Files

- `index.html` — the entire app (HTML + CSS + JS + recipe data, all inline)
- `vercel.json` — Vercel config (clean URLs)
- `README.md` — this file

## What's *not* in here

- No analytics or tracking
- No login or accounts
- No backend or database
- No AI/LLM API calls — the assistant is a deterministic intent matcher over the recipe database

## Alternative: deploy via GitHub

If you'd rather use GitHub: create a public repo named `tiny-bites`, push this folder to it, then go to <https://vercel.com/new> and import the repo. Vercel auto-deploys on every `git push`.

## A note on recipes

Recipes were curated from a private nutritionist collection (NeatFreaks by Sanch). Make sure you have appropriate rights before publishing this site publicly.
