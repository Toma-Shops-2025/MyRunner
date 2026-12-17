# Copy Netlify env vars → Vercel (one-time)

Production hosting moves to **Vercel** ([myrunner project](https://vercel.com/toma-shops-2025/myrunner/settings/environment-variables)). Names already set in Vercel: `SUPABASE_URL`, `VITE_SUPABASE_URL`, `PUBLIC_APP_URL`, `STRIPE_ENV`, `VITE_PAYMENTS_CLIENT_TOKEN`, `VITE_HERO_VIDEO_URL`.

## Still required (copy values from Netlify)

In **Netlify** → your MyRunner site → **Site configuration → Environment variables**, copy each **value** into **Vercel** → **myrunner** → **Settings → Environment variables** (Production + Preview):

| Name |
|------|
| `SUPABASE_PUBLISHABLE_KEY` |
| `VITE_SUPABASE_PUBLISHABLE_KEY` |
| `SUPABASE_SERVICE_ROLE_KEY` |
| `STRIPE_LIVE_API_KEY` |
| `PAYMENTS_LIVE_WEBHOOK_SECRET` |
| `MAPBOX_PUBLIC_TOKEN` |
| `GEMINI_API_KEY` (if support AI was on) |
| `DISPATCH_CRON_SECRET` (if you use dispatch cron) |
| `CHECKR_*` (if Checkr was configured) |

Also add the same `SUPABASE_PUBLISHABLE_KEY` value to both `SUPABASE_PUBLISHABLE_KEY` and `VITE_SUPABASE_PUBLISHABLE_KEY` in Vercel.

After saving, **Redeploy** the latest production deployment (Deployments → … → Redeploy).

## DNS: `myrunner.shop`

1. **Vercel** → **myrunner** → **Settings → Domains** — follow the A/CNAME records shown for `myrunner.shop` and `www`.
2. At your domain registrar, **remove** Netlify DNS records if they still point at Netlify.
3. Add the **TXT** records Vercel shows for domain verification (`_vercel.myrunner.shop`) until both domains show **Valid**.

Until DNS flips, test at `https://myrunner-toma-shops-2025.vercel.app`.

## Optional: Netlify CLI export (laptop)

If you use Netlify CLI locally:

```powershell
cd $env:USERPROFILE\Desktop\myrunner
npx netlify login
npx netlify link
npx netlify env:list --plain > netlify-env.txt
```

Open `netlify-env.txt` and paste each line into Vercel (do not commit that file).