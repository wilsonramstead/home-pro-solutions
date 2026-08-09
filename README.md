# Home Pro Solutions — Demo Website

Demo site built by [Wilson Innovations](https://wilsoninnovations.net) for **Home Pro Solutions**,
an all-trades handyman / home-maintenance business in **Ellenton, FL** (Manatee County).

- **Live demo:** https://wilsoninnovations.net/home-pro-solutions/ (also https://wilsonramstead.github.io/home-pro-solutions/)
- **Phone:** (941) 877-9098 — `tel:` + `sms:` CTAs throughout (solo-operator, call + text)
- **Address:** 472 Hillcrest Ln, Ellenton, FL 34222
- **Hours:** Mon–Fri 8:00 AM – 4:00 PM; Sat & Sun Closed
- **Rating:** 4.6★ across 45 Google reviews (shown — ≥4.4)
- **Tier:** 1 (Clean Slate — finalized DESIGN.md system)
- **Status:** DEMO — `noindex` meta is set; remove the robots tag when the site goes live.

## Design

- **Fonts:** Jockey One (display, condensed) + Carlito (body) — pre-assigned in the wave manifest.
- **Palette:** workshop navy `#1b2a3d` / `#101b28` · signal amber `#f2a01e` / `#c97e08` · concrete gray `#eef1f5` on white.
- Single self-contained `index.html` (inline CSS + JS, runs from `file://`).
- Finalized Tier 1 polish: above-the-fold hero stack with glass trust chip + Ken Burns, one-shot
  blur/scale scroll reveals (IntersectionObserver rootMargin +12%, motion-gated), layered shadows,
  hover lifts, sheen-sweep primary CTA, alternating white/concrete section bands.
- Mobile header standard: call CTA flush right at all widths, **icon-only ≤600px**, brand ≤2 lines.
- **No fixed bottom mobile call bar** (per playbook ban).

## Facts used (all from the Google Business Profile + its reviews — nothing invented)

- Services surfaced from reviews: kitchen-sink plumbing, garbage disposals, A/C air-handler
  maintenance (drip pans + drain lines), electrical jobs, ceiling fans, ceramic tile floors,
  bathroom vanity installs, wall removal, door repairs.
- Reviews shown (real, first name + last initial): Margaret B., Sy K., Donna G., Mindi S.
  The 2-star review was left out. Owner "Mike" appears only inside review quotes (no owner-shrine section).
- No email, license number, or founding year (none provided) — omitted.

## Images (Unsplash placeholders — swap for real project photos after sale)

Recorded here for the cross-wave dedup grep (self-hosted IDs hide from index.html; these are hotlinked
but listed for completeness). All verified unused against websites/*/index.html + README.md + templates/
immediately before download, and visually confirmed to match their alt text.

- photo-1731168273756-e02cae42265b — hero + og:image (handyman working at a bench)
- photo-1623161551706-318825cd18ef — Handyman & Home Repairs card (cordless drill on interior wall)
- photo-1661045327753-3f2a047d00a4 — Plumbing Repairs card (kitchen sink/faucet)
- photo-1576503963299-fcd31822b523 — Electrical & Ceiling Fans card
- photo-1522061541612-28ef361a3045 — Tile & Flooring card
- photo-1712214741533-3dd5b8013ca7 — Bathroom & Kitchen Updates card (vanity)
- photo-1594143232288-867bad6bda9c — Doors, Drywall & Carpentry card
- photo-1716698288217-2a2b6c042a2c — Estimate band (tape measure)

## Verification

- puppeteer-core + Edge at true 390px, 600px, 1440px + 1440×900 no-scroll fold shot.
- Zero horizontal overflow at every width (scrollWidth == clientWidth).
- Full hero stack (eyebrow → headline → sub → CTA pair → glass trust chip) visible with no scroll at 1440×900.
