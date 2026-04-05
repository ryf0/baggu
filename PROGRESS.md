# Baggu — Progress Tracker

> This file tracks what's been done and what's next. Update it as you build.

## Status: DESIGN COMPLETE — READY TO BUILD

---

## Completed

### Phase 0: Design & Planning
- [x] Office hours session — problem definition, premise validation, approach selection
- [x] Design doc written and approved (`design.md`)
- [x] Wireframe mockup created (`wireframe.html`)
- [x] Independent AI review (Claude subagent) — "bag genome" concept, Directus recommendation
- [x] Spec review — 2 rounds, 17/20 issues fixed, quality score 8/10
- [x] Tech stack decided: Next.js + Directus + Tailwind CSS + Cloudflare R2

---

## In Progress

_Nothing yet — starting Phase 1_

---

## Next Up

### Phase 1: Infrastructure Setup
- [ ] Initialize Next.js project (App Router)
- [ ] Set up Directus instance (Docker locally or Railway)
- [ ] Configure PostgreSQL database
- [ ] Define data model in Directus (bags, brands, categories tables)
- [ ] Set up Cloudflare R2 for image storage
- [ ] Connect Directus file storage to R2
- [ ] Set Directus API to public read-only

### Phase 2: Seed Data (10-15 bags)
- [ ] Enter 5+ backpacks you personally know
- [ ] Enter 3+ bags from other categories (totes, slings, duffels)
- [ ] Add brand entries for each bag
- [ ] Score traits (organization, weather resistance, comfort, etc.) for each bag
- [ ] Source and upload product images
- [ ] Write one-line editorial takes for each bag
- [ ] Generate AI review summaries (find 3-5 reviews per bag, summarize via Claude)

### Phase 3: Frontend — Catalog Grid
- [ ] Build homepage layout (header, stats bar, sidebar filters, grid)
- [ ] Fetch bag data from Directus API via Next.js ISR
- [ ] Implement client-side filtering (category, gender, price, features, material)
- [ ] Implement sort options (newest, price asc/desc, A-Z)
- [ ] Gender toggle (All / Men / Women)
- [ ] Empty state for zero filter results
- [ ] Responsive mobile layout (single column, collapsible filter drawer)

### Phase 4: Frontend — Detail Pages
- [ ] Build `/bags/[slug]` detail page
- [ ] Specifications section
- [ ] Feature tags
- [ ] Trait score bars (hidden when null)
- [ ] Review summary section
- [ ] "Similar bags" section (same category, nearest price)
- [ ] Build `/brands` index page
- [ ] Build `/brands/[slug]` brand page

### Phase 5: Polish & Deploy
- [ ] Dark theme styling (Tailwind — #111 bg, monospace data, sans-serif headings)
- [ ] Image fallbacks (category icon on dark placeholder)
- [ ] Loading states
- [ ] Deploy frontend to Vercel
- [ ] Deploy Directus to Railway/Fly.io
- [ ] Test full flow end-to-end
- [ ] Share with a friend for feedback

### Phase 6: Expand Catalog (50-100 bags)
- [ ] Add bags across all 6 categories (backpacks, totes, suitcases, duffels, messenger, slings)
- [ ] Ensure gender balance (men's, women's, unisex represented)
- [ ] All bags have review summaries
- [ ] All bags have trait scores

---

## Future (Post-MVP)

- [ ] Onboarding quiz for personalized bag recommendations
- [ ] TikTok review scraping pipeline (transcribe, clean, summarize)
- [ ] Bag genome comparison engine ("show me bags similar to X")
- [ ] Trait radar charts on detail pages
- [ ] Price tracking across retailers
- [ ] Deal alerts
- [ ] Affiliate links (after trust is established)
- [ ] Search (Fuse.js client-side, then server-side at 500+ bags)
- [ ] Community features (user collections, ratings)

---

## Key Decisions Log

| Date | Decision | Reason |
|------|----------|--------|
| 2026-04-06 | Approach B: Headless CMS + Next.js | Sweet spot — real infra that scales, ships fast with CC |
| 2026-04-06 | Include trait fields in schema from day one | Collect genome data early, build comparison UI later |
| 2026-04-06 | Destination site, not SEO play | Google crushed indie affiliate sites. Social distribution instead. |
| 2026-04-06 | Revenue deferred | Build trust and utility before affiliate links |
| 2026-04-06 | "Baggu" is a working title | Existing brand BAGGU has trademark — need new name |

---

## References

- Design doc: `design.md`
- Wireframe: `wireframe.html`
- Inspiration: [ciggies.app](https://ciggies.app)
- TikTok reviewer: [@patrickzhaoo](https://www.tiktok.com/@patrickzhaoo)
