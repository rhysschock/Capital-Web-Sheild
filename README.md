# Forge Web — from scratch on Vercel

No Durable, no monthly fee, no build step. Just HTML + CSS.

## Files
- `index.html` — Forge Web home: web design services, testimonials, contact
- `audit.html` — Security Audit page: what we check, pricing, how it works
- `style.css` — all styling in one file
- `vercel.json` — makes `/audit` work without `.html`

## Deploy to Vercel (free, 5 minutes)
1. Make a free account at vercel.com (sign in with GitHub or Google).
2. Go to vercel.com/new, choose "Browse" / drag this whole `forge-web-vercel` folder in.
   Or: `npm i -g vercel` then run `vercel` in this folder and follow the prompts.
3. Vercel gives you a free `*.vercel.app` link. Check both pages load.
4. That's live. No server to keep running.

## Connect forgewebdev.com later (after you transfer it)
1. Transfer the domain out of Durable/Name.com to Cloudflare Registrar (~$10/yr) before it expires Feb 26, 2027. You'll need the transfer / auth code from Durable.
2. In Vercel: Project > Settings > Domains > add `forgewebdev.com` and `www.forgewebdev.com`.
3. Vercel will tell you the DNS records to add at Cloudflare. Add them, wait a few minutes, done.

Don't pay Durable $25/mo just for the domain. Transfer + free Vercel does the same thing.

## How to change it with AI
Keep changes small, one file at a time:
- Change text/prices: edit `index.html` or `audit.html` only
- Change look: edit `style.css` only
- Add a page: copy `audit.html`, change the text, link it from the header in both files

Prompt that works: "In forge-web-vercel/audit.html, change the Full Audit price from $449 to $499, and update the same price in index.html"
