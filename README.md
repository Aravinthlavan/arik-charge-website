# ArikCharge website

Live site: https://arikcharge.com (GitHub Pages, custom domain in `CNAME`).

- `index.html` — the whole website (Home, Stations, Solutions, Partner, About,
  Contact, FAQ) as a hash-routed single page: `/#/stations`, `/#/partner`, …
- `stations.html`, `solutions.html`, `partner.html`, `about.html`,
  `contact.html`, `faq.html` — redirect stubs so old/clean links keep working.
- `data/stations.json` — station list shown on the site. Edit it via the
  admin at https://arikcharge.com/admin/ (see `PUBLISHING.md`) or directly.
- `admin/` — Decap CMS admin for adding/editing stations.
- `assets/` — logo, hero and photos. `assets/uploads/` — admin photo uploads.

Charge fast. Travel further. — Scan. Pay. Charge.
