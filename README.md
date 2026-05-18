# Advanced Heating & Air — Website

Static HTML site for **Advanced Heating & Air** (Lincoln, IL), migrated from Webflow to Netlify.

- **Live URL:** https://advancedheatingil.com (DNS cutover pending)
- **Client:** David White, owner — Advanced Heating & Cooling
- **NAP:** 309 South Sangamon St, Lincoln, IL 62656 · (217) 503-3756 · hvac.advanced@yahoo.com
- **Original platform:** Webflow (Handyflow template)
- **New platform:** Netlify (auto-deploys from `main` branch)
- **Built by:** TrueXpanse

## Site map

| Page | Path |
|---|---|
| Home | `/` |
| About | `/about` |
| Services (index) | `/services` |
| Contact | `/contact` |
| Blog (index) | `/blog` |
| 6 service detail pages | `/service/[slug]` |
| 6 blog post pages | `/blog/[slug]` |

## Forms

3 forms wired to **Netlify Forms** — submissions delivered to `hvac.advanced@yahoo.com`:
- Contact form (`/contact`)
- Newsletter signup (footer, every page)
- Hero email signup (`/` home only)

## Deploy

Auto-deploys from GitHub `main` branch via Netlify.

To deploy manually:
```bash
netlify deploy --prod --dir .
```

## Local preview

```bash
npx serve -l 5184 .
# then visit http://localhost:5184
```

## File structure

```
/
├── index.html              # Home
├── 404.html
├── about/index.html
├── services/index.html
├── contact/index.html
├── blog/index.html
├── service/[slug]/index.html  × 6
├── blog/[slug]/index.html     × 6
├── css/                    # 3 stylesheets (normalize, webflow, hvac-lincoln.webflow)
├── js/webflow.js           # Webflow interactions runtime
├── images/                 # 255 images — all local, no external CDN dependencies
├── fonts/                  # 5 webfont files
├── netlify.toml            # Netlify build + headers config
├── _redirects              # Legacy URL redirects
├── sitemap.xml             # All 17 pages
├── robots.txt              # Permissive incl. AI crawlers
└── llms.txt                # AI-search content index
```
