# INVANTI Static Clone

Static single-page clone of [invanti.co](https://www.invanti.co) built for GitHub and Vercel hosting.

## Local run

Serve the site from the repo root:

```bash
python3 -m http.server 8080
```

Then open [http://localhost:8080](http://localhost:8080).

## Project layout

- `index.html` contains the captured page markup with Squarespace runtime removed.
- `assets/css/site.css` and `assets/css/static.css` are localized copies of the rendering CSS from the live site.
- `assets/css/fonts.css` locally serves the Aktiv Grotesk webfonts used by the design.
- `assets/css/overrides.css` hides stripped Squarespace-only UI like the empty burger/menu shell.
- `assets/images/` contains the localized logo, favicons, and social preview image.
- `assets/fonts/` contains localized critical webfonts.

## Vercel

This repo is ready to deploy as a static site.

If you have the Vercel CLI installed and authenticated:

```bash
vercel --prod
```

If you are deploying from the Vercel dashboard:

1. Import the GitHub repo.
2. Framework preset: `Other`.
3. Build command: leave empty.
4. Output directory: leave empty.
5. Deploy.

## Repo / deploy notes

- No build step is required.
- `vercel.json` adds long-cache headers for static assets.
- This is a root-only single-page site, so no rewrites are required.

## Remaining external dependencies

- Outbound links still point to their live destinations like LinkedIn, Substack, Airtable, and portfolio company websites.
- There are no remaining Squarespace or Adobe font runtime dependencies needed for rendering.

## Intentionally removed from Squarespace

- Squarespace analytics and performance scripts
- Typekit loader script
- Squarespace polyfills, rollups, and site bundle runtime
- Empty mobile menu overlay and burger interaction shell
- Floating cart / commerce shell
- Announcement bar dropzone and other unused Squarespace service hooks

## Limitations

- This is a static clone of the current homepage only.
- It does not include any CMS editing, forms backend, commerce, search, or member functionality.
