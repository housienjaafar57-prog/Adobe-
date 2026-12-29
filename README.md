# مداد — Midad

واجهة موقع إبداعي عربية (RTL) مستوحاة من روح مواقع برامج الإبداع الكبرى، بهوية واسم
وأدوات أصلية: **مداد**.

A fully original Arabic creative-suite landing page built with Next.js 16 (App Router),
React 19, TypeScript (strict) and Tailwind CSS v4. No Adobe trademarks, logos, or
copy are used — the aesthetic inspiration is expressed through dark-canvas surfaces,
gradient product tiles, a handwritten-style SVG collage, and a bento feature grid.

## What's inside

| Section | File | Highlights |
| --- | --- | --- |
| Sticky header | `src/components/sections/Header.tsx` | Scroll-aware blur, mobile sheet, Escape to close |
| Hero | `src/components/sections/Hero.tsx` | RTL headline, ambient gradients, hand-drawn SVG collage |
| Word ticker | `src/components/ui/Ticker.tsx` | Infinite marquee, duplicated copy marked `aria-hidden` |
| Products | `src/components/sections/ProductGrid.tsx` | 6 products, accessible tab filters with counts, 6 unique SVG artworks |
| Strengths | `src/components/sections/Strengths.tsx` | Asymmetric bento grid |
| Workflow | `src/components/sections/Workflow.tsx` | Light section with an editor mock + layers panel |
| AI band | `src/components/sections/AiBand.tsx` | 4 feature cards with inline SVG icons |
| Pricing | `src/components/sections/Pricing.tsx` | Monthly/yearly toggle (20% yearly discount), live region |
| FAQ | `src/components/sections/Faq.tsx` | Accordion driven by `aria-expanded` + CSS grid rows transition |
| CTA | `src/components/sections/CtaBanner.tsx` | Validated email form with error / success states |
| Footer | `src/components/sections/Footer.tsx` | 4 link columns, social icons, oversized wordmark |

## Design tokens

Defined in `src/app/globals.css` under `@theme inline`:

- Surfaces: `ink #0a0a0b`, `ink-soft #131317`, `cream #f4f0e8`, `paper #fffdf8`
- Accents: `coral #ff4b2b`, `amber #ffb020`, `violet #7a5cff`, `teal #12c7b6`, `blue #2f8bff`
- Type: **IBM Plex Sans Arabic** (body), **Space Grotesk** (display / numerals),
  **Instrument Serif** (italic accents) — self-hosted in `public/fonts/`

All motion is disabled under `prefers-reduced-motion: reduce`.

## Commands

```bash
pnpm install
pnpm dev          # http://localhost:3000
pnpm build        # production build
pnpm start        # serve the production build
pnpm type-check   # tsc --noEmit
pnpm test         # vitest run
```

## Tests (24 passing)

- `tests/products.test.ts` — catalogue filtering and category counts
- `tests/pricing.test.ts` — monthly/yearly price maths and formatting
- `tests/pricing.test.tsx` — pricing toggle, yearly totals, live region
- `tests/product-grid.test.tsx` — default grid, tab filtering, `aria-selected`
- `tests/faq.test.tsx` — accordion open/close state
- `tests/cta-banner.test.tsx` — email validation, success state, error reset

## Project structure

```
midad/
├─ public/fonts/            # self-hosted IBM Plex Sans Arabic, Space Grotesk, Instrument Serif
├─ src/app/                 # layout (lang="ar" dir="rtl"), page, global tokens
├─ src/components/sections/ # one file per page section
├─ src/components/ui/       # Logo, Button, Reveal, Ticker, ProductArt
├─ src/lib/                 # products.ts, pricing.ts (typed data + pure helpers)
└─ tests/                   # Vitest + Testing Library
```

## Notes

- Copy is original Arabic written for this brand; prices are in SAR and include VAT wording.
- Product tiles and the hero collage are inline SVG components — no external images, so the
  page ships with zero image requests beyond the self-hosted fonts.
