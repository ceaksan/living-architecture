# Bella's Kitchen - Architecture

Restaurant website. Static Astro site on Cloudflare Pages with bilingual content (EN/ES), R2 image hosting, and Tally.so form integration.

<!--
Living Architecture Template v1.0
Source: https://github.com/ceaksan/living-architecture
Depth: L1 (all sections)
Last verified: 2026-03-12
Based on: Fictional restaurant website (~50 source files, 2 locales)
-->

## Stack & Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| astro | ^5.x | Static site framework |
| @astrojs/cloudflare | ^12.x | Cloudflare Pages adapter |
| @astrojs/sitemap | ^3.x | XML sitemap with hreflang |
| tailwindcss | ^4.x | CSS framework (Vite plugin) |
| @tailwindcss/vite | ^4.x | Tailwind Vite integration |
| astro-icon | ^1.x | SVG icon components |
| @fontsource/playfair-display | ^5.x | Self-hosted serif font |

7 runtime dependencies. No JS framework, no client-side state.

### Infrastructure

| Layer | Technology | Detail |
|-------|-----------|--------|
| Hosting | Cloudflare Pages | Static HTML, CDN edge cached |
| Images | Cloudflare R2 | Food photos, gallery (WebP) |
| Forms | Tally.so | Reservation and contact forms |
| Domain | Cloudflare DNS | bellaskitchen.com |
| Analytics | Plausible | Privacy-friendly, script tag |

## Module Map

```
bellas-kitchen/
├── src/
│   ├── components/
│   │   ├── common/          # Header, Footer, Logo, Button, LanguageSwitcher
│   │   ├── sections/        # Hero, MenuHighlights, About, Testimonials
│   │   ├── menu/            # MenuCategory, MenuItem, DietaryBadge
│   │   ├── gallery/         # GalleryGrid, LightboxModal
│   │   └── blog/            # PostCard, PostList
│   ├── content/
│   │   ├── blog/            # Markdown posts (EN/ES)
│   │   └── menu/            # Menu items as JSON collections
│   ├── data/                # navigation.json, hours.json, social.json
│   ├── layouts/
│   │   └── BaseLayout.astro # Single layout: SEO, OG tags, JSON-LD
│   ├── lib/
│   │   ├── i18n.ts          # Locale utilities, translation loader
│   │   ├── seo.ts           # Restaurant, Article, LocalBusiness schema
│   │   └── images.ts        # R2 URL builder, srcset generator
│   ├── pages/
│   │   ├── en/              # English routes
│   │   ├── es/              # Spanish routes
│   │   └── index.astro      # Root redirect to /en/
│   └── styles/
│       └── global.css       # Design tokens, typography
├── public/                   # _redirects, robots.txt, favicon.svg
└── wrangler.jsonc            # CF Pages config
```

~50 source files. No tests, no custom build scripts.

## Data Flow

```
Build Time:
  Markdown (blog) + JSON (menu) --> Astro Content Collections --> Static HTML
  R2 image URLs --> srcset generation --> <img> tags in HTML

Request Time:
  CDN Edge --> Static HTML (no server processing)
  R2 bucket --> Food photos, gallery images (direct URL)
  Tally.so --> Reservation + contact form submissions (external)
```

## Route / API Structure

```
/                          # Root redirect --> /en/
/[lang]/                   # Homepage
/[lang]/menu               # Full menu page
/[lang]/about              # Story, team, values
/[lang]/gallery            # Photo gallery grid
/[lang]/contact            # Location, hours, reservation form
/[lang]/blog/              # Blog listing
/[lang]/blog/[slug]        # Blog post (recipes, events, news)
```

All routes static. No API endpoints.

## Data Model

| Collection | Purpose |
|------------|---------|
| blog | Markdown articles: recipes, seasonal menus, event news |
| menu | JSON entries: dishes with prices and dietary tags |

No database. All content in Markdown/JSON, validated by Zod at build time.

## Configuration & Environment

| Variable | Purpose | Secret |
|----------|---------|--------|
| CF_ACCOUNT_ID | Cloudflare account | Yes |
| CF_API_TOKEN | Cloudflare deploy token | Yes |
| R2_PUBLIC_URL | R2 bucket URL for images | No |
| SITE_URL | Canonical URL for sitemap/SEO | No |
| PLAUSIBLE_DOMAIN | Analytics domain | No |

All values consumed at build time. No runtime env vars.

## Security

- [x] Security headers via _headers file (HSTS, X-Frame-Options, X-Content-Type-Options)
- [x] CSP: allowlist for R2 bucket, Tally.so widget, Plausible script
- [x] Referrer-Policy: strict-origin-when-cross-origin
- [x] No user input (static site, forms via Tally.so)
- [x] No cookies, sessions, or authentication
- [x] R2 bucket: public read, write restricted to deploy pipeline

## Constraints & Trade-offs

| Decision | Reason | Trade-off |
|----------|--------|-----------|
| Static output only | Performance, zero cost | Menu changes require rebuild |
| No CMS | Simplicity, git-versioned | Developer edits only |
| Tally.so for forms | No backend needed | Data lives with vendor |
| R2 for images | Same-network CDN, cheap | Manual upload workflow |
| No JS framework | Zero client bundle | Interactivity limited to CSS |
| Self-hosted font | No external CDN dep | Larger initial bundle |

## Known Tech Debt

- No test framework, no linter/formatter
- Gallery lightbox uses inline vanilla JS (not extracted)
- Menu JSON manually maintained (no admin interface)
- No image optimization pipeline (manual WebP conversion)
- No blog search, no custom 404 page

## Code Hotspots

| File | Changes | Risk |
|------|---------|------|
| src/data/menu/*.json | High | Menu updates weekly |
| src/styles/global.css | High | All visual rules, design tokens |
| src/layouts/BaseLayout.astro | Medium | Single layout, all pages depend on it |
| src/lib/i18n.ts | Medium | Language utilities, translation keys |
| src/components/common/Header.astro | Low | Nav links, language switcher |

---

## Optional Modules

### i18n

- Locales: `en` (default), `es`
- URL strategy: prefix-based (`/en/path`, `/es/path`)
- Translation: per-component `t[lang]` objects in data files
- Blog cross-linking: `translationSlug` field in frontmatter
- Sitemap: automatic hreflang tags (en-US, es-ES)

### Content Collections

| Collection | Schema Highlights |
|------------|-------------------|
| blog | title, description, publishedAt, lang, translationSlug, tags, coverImage |
| menu | name, description, price, category, dietaryTags[], image, lang, available |

Schemas validated with Zod via `content/config.ts`.

### Design System

- **Font**: Playfair Display (serif, self-hosted, 400-700) + system sans-serif for body
- **Colors**: cream (#FFF8F0), charcoal (#1A1A1A), terracotta accent (#C4572A), dark brown text (#2D1810)
- **Spacing**: sections py-16/py-24, container max-w-6xl, grid gap-8
- **Typography**: fluid scale using clamp() across 375px-1280px
- **Components**: .btn (primary/outline), .card, .badge (dietary: V, VG, GF, DF)
