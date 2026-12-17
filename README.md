# House Manager website

The public marketing site for [House Manager](https://house-app.com), built as a statically rendered Astro site and served from Cloudflare Workers static assets (see Hosting).

## Local development

Use Node.js 26.8.2, pinned in `.node-version`, which Workers Builds also reads. With fnm, run `fnm use --install-if-missing` to select it.

```sh
npm ci
npm run dev
```

TypeScript stays on the latest 6.x release because `@astrojs/check` does not yet support TypeScript 7.

The production verification path is:

```sh
npm run test:ci
```

That command type-checks the Astro project, creates the production build, and validates metadata, canonicals, H1 usage, JSON-LD, internal links, assets, sitemap membership, invite indexing, required Apple files, and named crawler policies.

To check a build the way Cloudflare serves it, with `public/_headers`, trailing-slash redirects and the 404 page, run `npm run preview` (http://localhost:8787).

Run `npm run lighthouse` after a production build to check the homepage and three topical landing pages against the performance, accessibility, and SEO targets in `.lighthouserc.json`.

## Product facts

Visible product facts, metadata, and structured data use `src/config/site.ts` as their shared source. Update price wording or platform availability only after checking the US App Store listing. Change `lastReviewed` only when the factual product information has been reviewed.

## Social card

`public/assets/house-manager-social-card.png` is the 1200×630 link preview image for every page, including invite links. Its source is `design/social-card/social-card.html`. Edit that file, run `node design/social-card/render.mjs` (needs Playwright with Chromium), then bump the `?v=` query on `appFacts.socialImage` in `src/config/site.ts` so chat apps and social sites fetch the new image instead of a cached copy.

## Production contracts

- `public/_headers` sets security headers, cache lifetimes, `application/json` for the Apple association file, and `noindex` on workers.dev copies.
- `src/pages/404.astro` is served for unknown paths with a 404 status. It is noindex and left out of the sitemap.
- `public/favicon.ico` (16, 32 and 48 px) and `public/apple-touch-icon.png` (180 px) are made from `src/assets/appicon.png`. They live at the root because browsers, iOS and feed readers request those exact paths. The Apple touch icon is fully opaque, with the rounded corners filled in, because iOS draws transparent pixels as black before applying its own corner mask.
- `public/.well-known/` preserves Apple association and verification files.
- `public/assets/House_Manager_Press_Kit.zip` preserves the existing press-kit URL.
- `/invite/` and `/invite-beta/` remain redirect pages and are excluded from indexing and the sitemap.
- `public/robots.txt` contains the selected search-crawler and training-crawler policy. Review that list quarterly against vendor documentation.

## Hosting

house-app.com runs on Cloudflare Workers as static assets, set up the same way as progresstracker-app.com, recurrence-app.com and countdowns-app.com. The `house-web` Worker (`wrangler.jsonc`) is connected to this repository with Workers Builds:

- Every push runs `npm run test:ci`. `main` deploys with `npx wrangler deploy`; other branches get a preview URL on workers.dev from `npx wrangler preview`, posted on the pull request. A failed check fails the build, so nothing deploys. The build installs the Node version in `.node-version`, so no `NODE_VERSION` variable is needed.
- `wrangler.jsonc` serves `dist/` with trailing-slash URLs and `404.html` for unknown paths, and lists house-app.com and www.house-app.com as custom domains, whose DNS records Cloudflare manages. A hostname that still has other DNS records fails the deploy. No Worker script runs.
- The `www` to apex redirect is a zone Redirect Rule on house-app.com.
- Keep the Firebase `_domainkey` CNAMEs set to DNS only. A proxied CNAME stops answering DKIM lookups.
- `npm run deploy` checks, builds and deploys from your own machine (needs `npx wrangler login` once).

The site moved from GitHub Pages on 2026-12-16. To roll back, remove the Worker's custom domains, add back the GitHub Pages A records (185.199.108.153 to 185.199.111.153) and a `www` CNAME to `schayes04.github.io`, and restore the Pages workflow and `public/CNAME` from git history.

## Launch operations

Search Console launch work remains a manual account-level step:

1. Confirm or create the `house-app.com` domain property with DNS verification.
2. Submit `https://house-app.com/sitemap-index.xml`.
3. Request indexing for `/`, `/home-maintenance-app/`, `/home-inventory-app/`, and `/home-project-planner/`.
4. Inspect representative URLs and validate the homepage structured data with Google's Rich Results Test.
5. Record the prior 28-day baseline, then review indexed pages, crawl errors, non-branded impressions/clicks, Core Web Vitals, available generative-search reporting, and total App Store downloads at weeks 2, 4, 8, and 12.

App Store Connect download totals are an aggregate KPI; the site intentionally includes no analytics or outbound-click tracking, so they should not be presented as website-attributed downloads.
