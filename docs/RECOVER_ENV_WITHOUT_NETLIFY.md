# Recover MyRunner secrets without Netlify

You **do not** need Netlify to bring the site back. Every variable MyRunner uses comes from **Supabase**, **Stripe**, **Mapbox**, or you can **create a new value** (cron secret).

**Where to paste:** [Vercel → myrunner → Environment Variables](https://vercel.com/toma-shops-2025/myrunner/settings/environment-variables) — enable **Production** and **Preview** for each.

Already set on Vercel (no action): `SUPABASE_URL`, `VITE_SUPABASE_URL`, `PUBLIC_APP_URL`, `STRIPE_ENV`, `VITE_PAYMENTS_CLIENT_TOKEN`, `VITE_HERO_VIDEO_URL`.

---

## 1. Supabase (required — free dashboard)

Project id in this repo: `ghcedtumkxhqdhrbrojn` → URL is `https://ghcedtumkxhqdhrbrojn.supabase.co` (already on Vercel).

1. Open [Supabase Dashboard](https://supabase.com/dashboard/project/ghcedtumkxhqdhrbrojn/settings/api) (sign in with the account that owns the project).
2. Under **Project API keys**, copy:

| Vercel variable name | Supabase field |
|----------------------|----------------|
| `SUPABASE_PUBLISHABLE_KEY` | **anon** `public` |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | **same value** as anon public |
| `SUPABASE_SERVICE_ROLE_KEY` | **service_role** `secret` (server only — never put in client code) |

If the dashboard asks you to **rotate** keys, you can; then paste the **new** values into Vercel and redeploy.

---

## 2. Stripe (required for payments — free dashboard)

1. [Stripe Dashboard → API keys](https://dashboard.stripe.com/apikeys) (live mode, not test).

| Vercel variable | Stripe field |
|-----------------|--------------|
| `STRIPE_LIVE_API_KEY` | **Secret key** (`sk_live_...`) |

Publishable key is already in repo `.env.production` and on Vercel as `VITE_PAYMENTS_CLIENT_TOKEN`.

**Webhooks (after Vercel URL works):**

1. [Stripe → Developers → Webhooks](https://dashboard.stripe.com/webhooks) → **Add endpoint**
2. URL: `https://myrunner.shop/api/public/payments/webhook` (or your `*.vercel.app` URL until DNS moves)
3. Copy **Signing secret** → Vercel: `PAYMENTS_LIVE_WEBHOOK_SECRET`
4. Redeploy on Vercel

---

## 3. Mapbox (maps — free tier)

1. [Mapbox → Access tokens](https://account.mapbox.com/access-tokens/)
2. Use your **public** default token → Vercel: `MAPBOX_PUBLIC_TOKEN`

If you never used Mapbox before, create a token; the map UI works once this is set.

---

## 4. Optional (skip until you need them)

| Variable | Where |
|----------|--------|
| `GEMINI_API_KEY` | [Google AI Studio](https://aistudio.google.com/apikey) — support chat only |
| `CHECKR_API_KEY`, `CHECKR_PACKAGE_SLUG`, `CHECKR_WEBHOOK_SECRET` | Checkr dashboard — driver background checks |
| `DISPATCH_CRON_SECRET` | **New** random string (see below) — only if you call `/api/public/hooks/dispatch-tick` |

**New dispatch secret (PowerShell — run once, paste into Vercel):**

```powershell
[Convert]::ToBase64String((1..32 | ForEach-Object { Get-Random -Maximum 256 }) -as [byte[]])
```

---

## 5. Redeploy

After variables are saved: **Vercel → Deployments → latest → Redeploy** (Production).

Smoke-test:

- `https://myrunner-toma-shops-2025.vercel.app` (or preview URL)
- `/deploy.json` should show a recent commit
- Sign up / login (Supabase)
- Driver signup submit (Supabase + optional Stripe Connect later)

---

## 6. Point `myrunner.shop` at Vercel (no Netlify payment)

At your **domain registrar** (where you bought the domain), replace Netlify DNS with what Vercel shows:

**Vercel → [myrunner → Domains](https://vercel.com/toma-shops-2025/myrunner/settings/domains)**

Add verification **TXT** records for `_vercel.myrunner.shop` until domains show **Valid**. The Android app can keep using `https://myrunner.shop` once DNS propagates.

---

## Supabase auth URLs (after public URL is final)

**Supabase → Authentication → URL configuration**

- **Site URL:** `https://myrunner.shop`
- **Redirect URLs:** `https://myrunner.shop/auth/callback`, `https://*.vercel.app/auth/callback`