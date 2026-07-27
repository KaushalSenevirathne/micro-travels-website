# Micro Travels — React (Vite)

Multi-page site for Micro Travels, covering all six service lines:

- Visit Visas
- Airline Ticketing
- Bungalow Collection
- Cab Service
- Airport Pickup
- Rent a Car

Built with React + Vite + React Router.

## Project structure

```
micro-travels/
├── index.html                    Vite entry HTML
├── package.json
├── vite.config.js
├── vercel.json                   SPA rewrite rule (for Vercel deploys)
├── public/
│   ├── _redirects                 SPA rewrite rule (for Netlify deploys)
│   └── image_7b8381.png           Logo (navbar + footer)
└── src/
    ├── main.jsx                   React root
    ├── App.jsx                    Route definitions (1 route per service + home)
    ├── Layout.jsx                 Navbar + page content + footer, subdomain redirect
    ├── index.css                  Full stylesheet
    ├── data/
    │   └── services.js            Single source of truth for every service's
    │                               copy, route, and nav/footer labels
    ├── utils/
    │   └── subdomainRouter.js     Maps a subdomain (e.g. visas.*) to its route
    ├── pages/
    │   ├── Home.jsx                Landing page — hero, about, all 6 services, contact
    │   ├── ServicePage.jsx         Generic template used by all 6 service routes
    │   └── NotFound.jsx            404 page
    └── components/
        ├── Navbar.jsx              Fixed glass navbar with a Services dropdown
        ├── Hero.jsx                Home page hero
        ├── About.jsx                Trust / expertise section
        ├── Services.jsx             6-card grid on the home page
        ├── ServiceHero.jsx          Hero used at the top of each service page
        ├── ServiceFeatures.jsx      "What's included" grid on each service page
        ├── Destinations.jsx         Visa destination cards (AU / Schengen / Japan)
        ├── CtaStrip.jsx             Reusable mid-page call to action
        ├── Contact.jsx              Enquiry form, reused on every page
        ├── Footer.jsx               Footer with links to all 6 services
        └── ScrollTopButton.jsx      Floating scroll-to-top button
```

## Routes

| Page               | Path                  |
|---------------------|------------------------|
| Home                | `/`                    |
| Visit Visas         | `/visit-visas`         |
| Airline Ticketing   | `/airline-ticketing`   |
| Bungalow Collection | `/bungalow-collection` |
| Cab Service         | `/cab-service`         |
| Airport Pickup      | `/airport-pickup`      |
| Rent a Car          | `/rent-a-car`          |

To add, rename, or edit a service, everything lives in `src/data/services.js` —
the nav, footer, home grid, and the service page itself are all generated from
that one file.

## Run it locally

```bash
npm install
npm run dev
```

Open the local URL Vite prints (usually http://localhost:5173).

## Build for production

```bash
npm run build
npm run preview   # optional, to preview the production build
```

Static output goes to `dist/`.

---

## About "subdomains for each part"

You asked for each service to live on its own subdomain
(e.g. `visas.microtravels.lk`, `ticketing.microtravels.lk`,
`bungalows.microtravels.lk`, `cabs.microtravels.lk`,
`airport.microtravels.lk`, `carrental.microtravels.lk`).

This is a **hosting/DNS decision**, not just a code decision — a subdomain is a
real DNS record, so it needs to be set up with whoever manages your domain
(Cloudflare, GoDaddy, your registrar, etc.), separately from this codebase.
There are two practical ways to do it, and this project supports both:

### Option A — Single deployment, wildcard subdomains (recommended)

Deploy this app **once**, then point a wildcard DNS record
(`*.microtravels.lk`) at that single deployment. The app already detects which
subdomain a visitor arrived on and redirects them straight to that service's
page — see `src/utils/subdomainRouter.js` and `src/Layout.jsx`.

Concretely:
1. Deploy this project to Vercel/Netlify/Cloudflare Pages as normal.
2. In your DNS provider, add a wildcard CNAME: `*.microtravels.lk` →
   your deployment's target (Vercel/Netlify give you this value).
3. In your hosting provider, add `*.microtravels.lk` as a custom domain on
   the same project (Vercel and Netlify both support wildcard custom domains).
4. Visiting `visas.microtravels.lk` will now load this same app, which
   immediately redirects to `/visit-visas` automatically.

This is simpler to maintain (one deployment, one build) and is what most
small businesses use "subdomains per service" to mean in practice.

### Option B — Fully separate deployments per subdomain

If you'd rather each subdomain be a completely independent deployment (its
own build, its own hosting slot), deploy this same project six more times,
each with a different environment variable or build flag that forces it to
open on a single service route instead of the home page. This is more moving
parts to maintain (six deployments to redeploy on every change) and is only
worth it if you specifically need each service to be able to go down or
scale independently. Ask if you'd like this variant built out — it's a
different project structure (six small apps instead of one).

**Either way**, the six paths (`/visit-visas`, `/airline-ticketing`, etc.)
already work today on whatever single domain you deploy to — you can ship
this immediately and add subdomains on top whenever your DNS is ready.

## Notes

- `overscroll-behavior: none` is set on `html`/`body` to prevent the
  mobile/trackpad scroll-bounce white bar.
- Every service's copy, features, and imagery lives in
  `src/data/services.js` — edit that file to update wording without
  touching any component.
- Images use permanent Unsplash photo IDs with
  `?auto=format&fit=crop&w=1200&q=80` — no expiring tokens.
- `public/_redirects` (Netlify) and `vercel.json` (Vercel) are included so
  refreshing on a sub-page like `/cab-service` doesn't 404 — client-side
  routed apps need this on any static host. If you deploy elsewhere, you'll
  need the equivalent rewrite rule for your host.
