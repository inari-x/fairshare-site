# fairshare.ink — static marketing + privacy + support site

Hand-written HTML, CSS, and one image. No build step, no framework, no JS.

Lives inside the main app repo because there's no good reason to split it
out — three pages of HTML evolve fine alongside the app, and the deploy
is one GitHub Actions workflow (`.github/workflows/deploy-site.yml`).

## Files

- `index.html` — landing page (`/`)
- `privacy/index.html` — privacy policy (`/privacy/`)
- `support/index.html` — support page (`/support/`)
- `styles.css` — shared CSS (light + dark, mobile-first)
- `icon.png` — Fairshare app icon, used as logo + favicon
- `CNAME` — tells GitHub Pages the custom domain is `fairshare.ink`
- `.nojekyll` — disables Jekyll processing (we want plain HTML)

## Deploy: GitHub Pages via Actions

The workflow at `.github/workflows/deploy-site.yml` uploads `site/` to
GitHub Pages on every push to `main` that touches it.

### One-time setup

1. **Enable Pages with the Actions source.**
   Repo → Settings → Pages → Source: **"GitHub Actions"** → Save.

   (Don't pick "Deploy from a branch" — the workflow uses the newer
   Actions-based deploy, which doesn't need a `gh-pages` branch.)

2. **Add the custom domain.**
   Same Settings → Pages page → Custom domain → `fairshare.ink` → Save.
   GitHub will read the `CNAME` file from the deployed site and verify.

3. **Add DNS records at your registrar** (Namecheap / Cloudflare /
   Porkbun / wherever you bought the domain):

   ```
   A     @           185.199.108.153
   A     @           185.199.109.153
   A     @           185.199.110.153
   A     @           185.199.111.153
   AAAA  @           2606:50c0:8000::153
   AAAA  @           2606:50c0:8001::153
   AAAA  @           2606:50c0:8002::153
   AAAA  @           2606:50c0:8003::153
   ```

   Those are GitHub Pages' anycast IPs — same for everyone. They almost
   never change. (Cloudflare DNS users: keep "DNS only" / grey-cloud, NOT
   proxied — proxying breaks the cert handshake.)

4. **Wait 5–30 min for DNS propagation,** then GitHub issues a
   Let's Encrypt cert automatically. The Pages settings page shows
   progress.

### Deploys

Just push to `main`. The workflow runs only when files in `site/` (or the
workflow itself) change, so editing app code doesn't trigger redundant
deploys. Manual deploys via the Actions tab → Deploy site →
"Run workflow" if you want to redeploy without a code change.

### Confirm

- `https://fairshare.ink/` — landing
- `https://fairshare.ink/privacy/` — privacy policy
- `https://fairshare.ink/support/` — support page

## Updating

The privacy + support copy lives in `PRIVACY_POLICY.md` and `SUPPORT.md`
at the repo root, with HTML versions kept in sync here. When you update
one, update the other — they're meant to read identically. The HTML
versions get the design polish; the markdown versions are easier to
diff and can be linked from inside the app if needed.

## Why not a static-site generator?

For three pages and one CSS file, a generator is more complexity than the
content. If the site grows past ~10 pages or wants a blog,
[11ty](https://www.11ty.dev) or [Astro](https://astro.build) drop in
cleanly without changing the deployment story.
