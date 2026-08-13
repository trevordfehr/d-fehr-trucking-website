# D Fehr Trucking — Website

Marketing site for D Fehr Trucking (High Level, Alberta) — heavy haul, oilfield hauling,
equipment operation, aggregate hauling, road construction, and related services.

## Project structure

```
.
├── index.html      # The entire site — HTML, CSS, and JS in one file.
│                    # All photos and logos are embedded as base64 data URIs,
│                    # so there are no separate /images or /assets folders
│                    # and no external dependencies at runtime.
├── package.json     # Local dev scripts only (no build step, no framework)
├── vercel.json       # Vercel routing, headers, and caching config
├── .gitignore
└── README.md
```

There is no build step. `index.html` is deployed as-is.

## Deploy to Vercel

### Option A — Vercel CLI (fastest)

```bash
npm install -g vercel
vercel login
vercel --prod
```

Run that from this project's root folder and follow the prompts. Vercel will detect
`vercel.json`, skip the build step, and deploy `index.html` as a static site.

### Option B — Git + Vercel dashboard

1. Push this folder to a GitHub/GitLab/Bitbucket repo.
2. Go to [vercel.com/new](https://vercel.com/new) and import the repo.
3. Leave the Framework Preset as **Other** — no build command is needed.
4. Click **Deploy**.

Every push to the connected branch will auto-deploy.

### Option C — Drag and drop

Go to [vercel.com/new](https://vercel.com/new) and drag this project folder directly
onto the page.

## Local preview

```bash
npm run dev
```

Opens the site at `http://localhost:3000` using the `serve` package (installed on
first run via `npx`, no manual install needed).

## Custom domain

After deploying, add your domain under the Vercel project's **Settings → Domains**
tab and follow the DNS instructions Vercel provides (usually an A record or CNAME
pointed at Vercel).

## Notes

- The Google Fonts (`Oswald`, `Inter`, `JetBrains Mono`) are loaded from Google's CDN
  via `<link>` tags in `index.html` — no local font files are bundled.
- The embedded Google Maps / phone links use the business's real number
  ((780) 926-1552) — update these directly in `index.html` if they ever change.
- Because everything lives in one HTML file, updating the site is just a matter of
  editing `index.html` and redeploying — there's no build pipeline to worry about.
