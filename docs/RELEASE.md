# Release checklist (go / no-go)

Status as of 2026-12-14 on branch `claude/pro-polish`. **Verdict: READY**, once the owner merges and finishes the OWNER steps below.

IndustrialIQ is a static site (Vite build to `dist/`), with no server, database or account system. Running it costs nothing on GitHub Pages.

## Done

| Item | State |
| --- | --- |
| Tests (`npm test`) | Done: 68 passing |
| Lint (`npm run lint`) | Done: clean |
| Production build (`npm run build`) | Done: builds `dist/` with legal pages, robots.txt and third-party licenses |
| Every route loads in Chromium at 390 / 720 / 1280px | Done: no console errors, no sideways scroll |
| Tap targets at least 44px, minimum text size 11px | Done (see `docs/polish/AUDIT.md`) |
| No unsupported claims | Done. The overview hero no longer promises "AI-powered" tracking. The mentor no longer claims a weakness before any answers exist. The nav says "Study mentor" instead of "AI Mentor", because the default build uses local rule-based coaching (the roadmap lists an AI mentor as not yet a current feature). The docs now give the real question count (113). |
| Independence and trademark notice (not affiliated with Inductive Automation) | Done: in the app, the README and `disclaimer.html` |
| Privacy, terms, disclaimer pages | Done: `public/*.html`, linked from the footer |
| Social preview image | Done: `public/social-card.jpg` (1200×630 JPEG). Most social sites don't render SVG previews. |
| Secrets in repo | None. No `.env` files are committed. |

## OWNER steps

### 1. Merge the branch
1. On GitHub, open **Pull requests** and find the PR from `claude/pro-polish`. The parent session opens it.
2. Check that the **CI** check is green, then click **Merge pull request**.

### 2. Turn on GitHub Pages (free; recommended host)
The `Deploy study app` workflow (`.github/workflows/pages.yml`) deploys `main` to Pages on every push.
1. Repo → **Settings** → **Pages**.
2. Under **Build and deployment** → **Source**, choose **GitHub Actions**.
3. Go to **Actions** → **Deploy study app** → **Run workflow** → branch `main` → **Run workflow** (or just merge to `main`).
4. When it finishes, the site is at `https://mauriciohiggs.github.io/industrialiq/`.
5. Optional: repo home page → gear icon next to **About** → paste that URL into **Website** → **Save changes**.

Cost: $0.

### 3. Decide about the Vercel workflow
`.github/workflows/vercel.yml` runs on every pull request and every push to `main`, and needs three repository secrets. **Until those secrets exist, that workflow fails on every PR.** Pick one:
- **Use GitHub Pages only (simplest):** delete `.github/workflows/vercel.yml`, or go to **Actions** → **Deploy to Vercel** → **⋯** → **Disable workflow**.
- **Also deploy to Vercel:** create a project at vercel.com (Hobby plan, $0 for non-commercial use), run `vercel link` locally to get the IDs, then add them under repo **Settings** → **Secrets and variables** → **Actions** → **New repository secret**: `VERCEL_TOKEN` (from vercel.com → Account Settings → Tokens), `VERCEL_ORG_ID` and `VERCEL_PROJECT_ID` (from `.vercel/project.json` after `vercel link`).

`vercel.json` already sets a strict Content-Security-Policy and other security headers. GitHub Pages cannot set custom headers, so Pages serves the site without them. That's acceptable for a static site with no logins.

### 4. Environment variables: leave them unset
Do **not** set `VITE_MENTOR_API_BASE_URL`, `VITE_MENTOR_API_KEY`, `VITE_OPENAI_*` or `VITE_MENTOR_MODEL` for a public build:
- `VITE_` values are baked into the public JavaScript, so any API key set there is readable by everyone.
- The privacy page promises that no study data leaves the browser. Turning on the provider would break that promise.

With these unset, the mentor runs locally, which is the intended release.

### 5. Optional: custom domain
1. Buy a domain (about $10–15/year at any registrar).
2. Repo → **Settings** → **Pages** → **Custom domain** → enter it → **Save**, then tick **Enforce HTTPS** once it's offered.
3. At the registrar, add a `CNAME` record for `www` pointing to `mauriciohiggs.github.io`. For the bare domain, add `A` records for 185.199.108.153, 185.199.109.153, 185.199.110.153 and 185.199.111.153.

### 6. Optional: absolute social image URL
Some crawlers ignore relative `og:image` paths. Once the final URL is known, change `./social-card.jpg` in `index.html` (two places) to the full URL, e.g. `https://mauriciohiggs.github.io/industrialiq/social-card.jpg`.

## Costs

| Item | Cost |
| --- | --- |
| GitHub Pages hosting + Actions for a public repo | $0 |
| Vercel Hobby (optional) | $0 |
| Custom domain (optional) | about $10–15/year |
| AI provider | $0: not used in the public build |

## Known limits (not blockers)
- No dark mode yet.
- Progress lives in one browser. Users move it with export/import.
- Questions are original community material, not official exam content. The app says so in several places.
