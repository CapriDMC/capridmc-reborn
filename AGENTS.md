# AGENTS.md — Capri DMC (`www.capridmc.com`)

> Repository guide and non-negotiable brand, SEO/GEO, and development rules for AI coding agents working in `CapriDMC/capridmc-reborn`.  
> Note: `CLAUDE.md` is a symlink to this file.

## 1. Brand Vision & Entity Identity (Source of Truth: Live Website)

- **Entity:** Capri Destination Management Company (**Capri DMC**), curated by **Team Nesea** (`Since 2010`, 100% Women-Owned).
- **Motto & Tagline:** `"Proudly Owned by a Caprese Ladies Team"` · `"Always present and reliable: we live on the island."`
- **Core Payoff:** *"Your Team in Capri. The best partner to plan experiences in Capri for your customers."*
- **Founding Leadership:** Three official licensed local tour guides born and raised in Capri:
  - **Giusy Perrotta:** Sharing the island’s authentic history and living community, focusing on local traditions and fashion.
  - **Melania Esposito:** Expert in tailoring bespoke cultural itineraries, culinary experiences, and hiking tours.
  - **Roberta De Martino:** Art Historian curating Capri’s Imperial and Roman Villas archaeology and literary heritage.
  - **Leadership Portrait:** `public/images/capri/capri-dmc-founders-team-nesea.jpg` (`.webp`) alongside `The Leadership` in `src/components/TheAuthority.astro`.
- **Languages:** Guiding and services in **Italian** and **English** (**Spanish** available upon special request). Never offer German.
- **Asset & Fleet Policy:** Capri DMC does **not** directly own boats, helicopters, or vehicles. Boats (gozzi capresi, speedboats, yachts), luxury NCC vehicles/vans, open-top taxis, and helicopters are arranged via trusted local boat companies and professional drivers with over 15 years of experience and decade-long relationships.

## 2. Official 10-Service Catalog (`src/data/services.json` & `src/components/BentoGridServices.astro`)

- **Cluster 1 · Exclusive Solutions (`01`–`04`):**
  1. `01 / Private Tours` — **Signature Guided Tours** (`Direct In-House`, highlighting *Capri Highlights*, *The Best of Capri*, *Capri Dolce Vita*, and *Made in Capri*).
  2. `02 / Boat Charters` — **Capri Exclusive Boat Charters** (`Top-Tier Partner Network`).
  3. `03 / Private Transfers` — **Private and Exclusive Transfer Services** (`Naples to Capri, Positano & Amalfi Coast VIP Logistics`, curated via premier NCC & boat companies; hostesses/stewards on request; greeting at `Capri Port`; open-top convertible taxis on request; luggage delivered to villas/suites).
  4. `04 / Conciergerie` — **Bespoke On-Island Conciergerie & White-Label Assistance** (`Direct In-House`).
- **Cluster 2 · Custom Experiences (`05`–`10`):**
  5. `05 / Environmental Guides` — **Hidden Hiking Excursions & Secret Nature Routes** (no `Direct In-House` badge).
  6. `06 / Personal Shopper Experience` — **Personal Shopper Service & High-Fashion Advisory** (no `Direct In-House` badge).
  7. `07 / Premier Culinary Experience` — **Authentic Caprese Cooking Masterclasses** (`Premier Partners` badge).
  8. `08 / Certified Fitness & Wellness Partners` — **Personal Training, Sunrise & Sunset Yoga, and Private Wellness** (`Premier Partners` badge).
  9. `09 / Vetted Family Care Partners` — **Dedicated Babysitting & Professional Pet Sitting** (`Premier Partners` badge).
  10. `10 / Curated Milestone Production` — **Private Celebrations, Dedicated Hostess & Tailored Event Services** (`Premier Partners` badge).

## 3. Non-Negotiable Copywriting, SEO & Legal Guardrails

1. **Zero Unauthorized Trademarks / Claims:** Never use *Virtuoso*, *Riva*, or *Maybach*. Never promote navigating under the Faraglioni arch (illegal per maritime ordinance). Boats and open-top taxis are always presented as arranged on request (`upon request`).
2. **Enforced Vocabulary Updates (Do Not Reintroduce Legacy Terms):**
   - Never use `"we live here"` → use `"we live on the island"`.
   - Never use `"Caprese People"` → use `"a Caprese Ladies Team"`.
   - Never use `"Marina Grande"` → use `"Capri Port"`.
   - Never use `"Licensed Tourist Guide · Co-Founder"` or `"Italy's National Register of Tourist Guides"` on the site/AI context.
   - Never mention `"no German"`, `"armatori"`, `"Maison Philosophy"` duplicate quote, `"Fast-track baggage"`, `"Ischia panoramas"`, `"catch of the day"`, or `"Eliminate operational blind spots"`.
   - Keep copy strictly non-denominational (never reference religious ceremonies or dietary frameworks such as `Jewish`, `Bar/Bat Mitzvah`, `Torah`, `Kosher`).
3. **All User-Facing Copy in English:** All visible HTML, ARIA attributes (`aria-label`), `ai-context.astro`, `JsonLd.astro`, and globe labels (`p.capital_en || p.capital`) must remain in English (`<html lang="en">`).
4. **Source of Truth Priority:** `src/data/services.json`, `src/components/*`, and `src/pages/*` represent the live website vision. Keep `scripts/generate-llm-text.mjs`, `src/components/Seo.astro`, `src/components/JsonLd.astro`, `public/robots.txt`, and `HANDOFF_CAPRI_DMC.md` synchronized whenever live copy or services change.

## 4. Architecture, Build & Indexing Commands

- **Stack:** Astro 5 static SSG + Tailwind CSS v4 + D3-Geo 3D Globe + GSAP ScrollTrigger.
- **Node PATH on local macOS:** Prefix shell commands with `export PATH="/opt/homebrew/bin:$PATH"`.
- **Dev Server:** `astro dev --background` (`astro dev stop`, `astro dev status`, `astro dev logs`).
- **Build & SEO/GEO Asset Generation:**
  ```bash
  export PATH="/opt/homebrew/bin:$PATH"
  npm run build
  ```
  Running `npm run build` executes:
  1. `scripts/generate-favicons.mjs` → favicon bundle under `public/`
  2. `scripts/generate-llm-text.mjs` → generates `public/llms.txt`, `public/llms-full.txt`, `public/ai-context.txt`, root `ai-context.txt`, and `public/index.md` directly from `src/data/services.json`
  3. `astro build` → compiles static pages (`/`, `/ai-context`, `/404`, legacy redirects) plus `dist/sitemap-index.xml` and `dist/sitemap-0.xml`
- **IndexNow Ping (after production deploys if desired):** `node scripts/notify-indexnow.mjs` (submits `https://www.capridmc.com/` and `https://www.capridmc.com/ai-context`).
- **Deploy Pipeline:** `git push origin main` triggers `.github/workflows/deploy.yml` → GitHub Pages (`CNAME: www.capridmc.com`) behind Cloudflare.

## 5. Astro Documentation References

- Full documentation: https://docs.astro.build
- Routing: https://docs.astro.build/en/guides/routing/
- Components: https://docs.astro.build/en/basics/astro-components/
- Styling & Tailwind: https://docs.astro.build/en/guides/styling/
