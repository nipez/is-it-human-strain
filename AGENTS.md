# is-it-human-strain

Human Strain Probiotic Checker — a single-page web app that classifies probiotic
strains by origin (human / animal / dairy / soil / plant).

## Architecture

- `index.html` — the entire frontend. A React SPA loaded from CDN and transpiled
  in the browser via Babel Standalone (`<script type="text/babel">`). There is no
  build step and no bundler. It ships a large in-app `STRAIN_DATABASE`, so the
  "Browse All Strains" search works fully client-side with no backend.
- `functions/api/analyze.js` — a Cloudflare Pages Function at route `/api/analyze`.
  It proxies requests to the Anthropic API (with 7-day edge caching) and is used by
  the product-search and label-photo features. It requires the `ANTHROPIC_API_KEY`
  environment variable; without it the endpoint returns `{"error":"API key not configured"}`.

There is no `package.json`, lockfile, test suite, linter, or build config in this repo.

## Cursor Cloud specific instructions

### Running the app (dev)

This is a Cloudflare Pages project, so the dev server is Wrangler:

```
wrangler pages dev . --port 8788 --ip 127.0.0.1
```

Then open `http://127.0.0.1:8788/`. This serves `index.html` and runs the
`functions/` directory as Pages Functions. Because the HTML is transpiled in the
browser at runtime, editing `index.html` just needs a page refresh (no rebuild).

Notes:
- Wrangler is installed globally into a user-writable prefix (`~/.npm-global`) by the
  update script; its bin dir is added to `PATH` via `~/.bashrc`. If `wrangler` is not
  found on `PATH`, invoke it directly at `~/.npm-global/bin/wrangler`.
- Wrangler prints a harmless warning about a missing `compatibility_date`; it is safe
  to ignore, or pass `--compatibility-date=YYYY-MM-DD`.

### The Anthropic-backed features need a key

The product-name search and "upload your supplement label" flows call
`/api/analyze`, which needs `ANTHROPIC_API_KEY`. It is not set by default in this
environment, so those two flows will surface an error until the secret is provided.
To run them locally, either export `ANTHROPIC_API_KEY` before starting Wrangler or
add it to a git-ignored `.dev.vars` file (Wrangler auto-loads `.dev.vars`).

The **"Browse All Strains"** search does NOT need a key — it runs entirely against the
bundled `STRAIN_DATABASE` in `index.html` and is the best way to smoke-test the app
end to end without any secrets.

### Tests / lint / build

There are none in this repo (no `package.json`, no CI config). "Building" is just
serving the static files with Wrangler as above.
