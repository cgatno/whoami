# christiangaetano.com

My personal site. It's built with Astro and runs on Cloudflare Workers.

## Commands

| Command            | Action                                                       |
| :----------------- | :----------------------------------------------------------- |
| `npm install`      | Install dependencies                                         |
| `npm run dev`      | Start the dev server at `localhost:4321`                     |
| `npm run build`    | Build the site to `.cloudflare/output/`                      |
| `npm run preview`  | Serve the build locally                                      |
| `npm run palettes` | Regenerate `src/styles/palette.css` from `scripts/palettes.mjs` |
| `npm run favicon`  | Redraw the favicons from `scripts/favicon.mjs`                |
| `npm run deploy`   | Build and deploy to production with `cf`                     |

Change colors in `scripts/palettes.mjs`. The CSS file is generated.

After cloning, run `pre-commit install` once. It checks every commit for
secrets with gitleaks (`brew install pre-commit gitleaks`).

## Layout

- `src/pages/index.astro` is the homepage.
- `src/components/Hero.astro` and `src/hero/` are the homepage's tidal map.
- `src/styles/` has the global CSS, in cascade layers.
- `/design` is the style reference, `/design/preview` shows the styles on
  sample content, and `/design/hero` is the hero with controls and timings.
  None of them are in the sitemap.

## Deploying

Cloudflare Workers Builds deploys from GitHub. Pushing `main` deploys the
site to `whoami.cgatno.workers.dev`. Pushing any other branch uploads a
preview version instead, served at `<branch>-whoami.cgatno.workers.dev`.
Until the domain moves over, every response carries `X-Robots-Tag: noindex`
(set in `public/_headers`).

Deploys use the `cf` CLI, configured in `cloudflare.config.ts`. The Workers
Builds settings in the Cloudflare dashboard are:

| Setting         | Command                                                              |
| :-------------- | :------------------------------------------------------------------- |
| Build command   | `npx astro build`                                                    |
| Deploy command  | `npx cf deploy --prebuilt`                                           |
| Version command | `npx cf workers versions create --prebuilt --preview-alias "$WORKERS_CI_BRANCH"` |

To move christiangaetano.com over:

1. Set `site` in `astro.config.mjs` to `https://christiangaetano.com`.
2. Set `workersDev: false` in `cloudflare.config.ts`.
3. Remove the noindex rule from `public/_headers`.
4. Point DNS at the Worker.
