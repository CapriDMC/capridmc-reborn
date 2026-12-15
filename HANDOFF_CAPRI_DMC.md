# CAPRI DMC — DOSSIER DI HANDOFF TECNICO ED EDITORIALE
**Progetto:** Capri Destination Management Company (`https://www.capridmc.com`)  
**Data Aggiornamento:** 15 Dicembre 2026  
**Stato:** Allineato al sito live corrente (`www.capridmc.com` — Post Fase 1, Fase 2 & Leadership Photo)

---

## 1. IDENTITÀ, BRAND & VISION ATTUALE DI CAPRI DMC

### 1.1 Chi siamo & Origini
- **Ragione Sociale:** Capri Destination Management Company (**Capri DMC**).
- **Sede Operativa & Legale:** 80076 Capri (NA), Italia (`40.5507° N, 14.2426° E`).
- **Anno di Fondazione:** **Since 2010** (oltre 15 anni di esperienza continua sull'isola).
- **Curatela:** **Team Nesea** — Impresa al 100% **Women-Owned** fondata da tre guide turistiche ufficiali abilitate nate e cresciute a Capri (*"official licensed local tour guides born and raised in Capri"*).
- **Mission & Payoff:** *"Your Team in Capri. The best partner to plan experiences in Capri for your customers."* — Ponte diretto tra i luxury travel designer globali e l'isola autentica, eliminando intermediari della terraferma.
- **Motto Identitario:** **"Proudly Owned by a Caprese Ladies Team"** · *"Always present and reliable: we live on the island."*

### 1.2 Founding Leadership (`src/components/TheAuthority.astro`)
- **Foto Ufficiale:** Ritratto delle tre fondatrici a Capri con i Faraglioni sullo sfondo (`public/images/capri/capri-dmc-founders-team-nesea.jpg` / `.webp`).
- **Board Fondatore (senza sottotitoli di ruolo né riferimenti a registri nazionali):**
  1. **Giusy Perrotta:** Sharing the island’s authentic history and living community, focusing on local traditions and fashion.
  2. **Melania Esposito:** Expert in tailoring bespoke cultural itineraries, culinary experiences, and hiking tours.
  3. **Roberta De Martino:** Art Historian curating Capri’s Imperial and Roman Villas archaeology and literary heritage.

### 1.3 Politica di Reperimento Mezzi & Rete Locale
- **Nessuna Proprietà Diretta di Mezzi:** Capri DMC **non possiede direttamente imbarcazioni, elicotteri o veicoli di trasporto**.
- **Rete Locale Oltre 15 Anni:** Barche (tradizionali gozzi capresi in legno, motoscafi, yacht), auto/van executive NCC, taxi scoperti e trasferimenti dedicati sono reperiti e coordinati esclusivamente attraverso rapporti diretti con **local boat companies** e autisti professionisti fidati (*professional drivers*) consolidati in oltre 15 anni di attività sull'isola.

### 1.4 Lingue Ufficiali
- **Lingue Primarie:** **Italiano** e **Inglese**.
- **Lingua su Richiesta:** **Spagnolo** (*Spanish available upon special request*).
- *(Nessun servizio in lingua tedesca; non esplicitare formule negative nel copy pubblico).*

### 1.5 Valori Non Negoziabili & Policy Editoriale
- **Presenza Stabile sull'Isola (`we live on the island`):** Presidio fisico costante 365 giorni l'anno e coordinamento immediato sul posto.
- **Dynamic Plan B & Resilienza Meteo:** Quando il mare blocca i collegamenti o si verifica un imprevisto, il team attiva immediatamente alternative di lusso a terra (*"Whenever the unexpected happens and a Plan B is possible, we are the best at finding it."*).
- **Integrità Commissionale B2B & White-Label:** Tariffe nette riservate (*wholesale net pricing*), copertura assicurativa professionale e rappresentanza *white-label* per proteggere e valorizzare il brand dell'agenzia partner.
- **Trasparenza Logistica & Hostess:** Accoglienza all'arrivo a **Capri Port** con assistenza hostess dedicata (*"Dedicated hostess assistance available upon arrival"* / *"Hostesses and stewards available to escort your customers at every step"*); i bagagli arrivano comodamente dopo i clienti nelle suite o nelle ville tramite facchinaggio dedicato.
- **Conformità Legale & Posizionamento Neutro:**
  - Nessun uso di marchi registrati terzi (no *Virtuoso*, *Riva*, *Maybach*).
  - Nessuna promozione della navigazione sotto l'arco dei Faraglioni (vietata da ordinanza marittima). Imbarcazioni e taxi scoperti sempre *upon request*.
  - Terminologia standardizzata: `Capri Port` (no *Marina Grande*), `a Caprese Ladies Team` (no *Caprese People*), `we live on the island` (no *we live here*), comunicazione 100% inclusiva e non confessionale per eventi e ristorazione.

---

## 2. DESIGN SYSTEM & USER EXPERIENCE ("CARTIER LUXURY ARCHITECTURE")

- **Palette:** Deep Navy (`#10285D`), Brand Dark (`#07142E`), Warm Gold (`#D4AF37`), Soft Cream (`#FAF8F5`), Pure White (`#FFFFFF`).
- **Tipografia:** *Cormorant Garamond* (Serif) e *Proza Libre* (Sans-Serif).
- **Parallasse Hardware-Accelerated:** Finestra Parallax Band 1 (`"Proudly Owned by a Caprese Ladies Team"`). *(La precedente sezione duplicata `Maison Philosophy` è stata rimossa per pulizia strutturale).*
- **Audio Onde del Mare:** Controller ambientale tenue (`0.10`) in basso a destra (`src/components/AmbientAudio.astro`).
- **Mappamondo 3D (D3-Geo Canvas):** Calcolatore ortodromico di distanza e tempo di volo verso Capri con etichette interamente in inglese (`src/components/LogisticsMap.astro`).

---

## 3. CATALOGO UFFICIALE DEI SERVIZI (10 SERVIZI B2B)

I dati sorgente risiedono in `src/data/services.json` e alimentano sia il sito (`src/components/BentoGridServices.astro`, `src/pages/ai-context.astro`) sia `scripts/generate-llm-text.mjs` e `src/components/JsonLd.astro`.

### Cluster A: Exclusive Solutions (`01` / `04`)
1. **01 / Private Tours — Signature Guided Tours** (`Direct In-House`):
   - *ID:* `exclusive-guided-tours`
   - Tour guidati privati condotti direttamente dal team fondatore di guide ufficiali native capresi in Italiano e Inglese (Spagnolo su richiesta): storia autentica, archeologia imperiale romana (Villa Jovis, Damecuta), musei e belvederi. Tour consigliati: **Capri Highlights**, **The Best of Capri**, **Capri Dolce Vita**, e **Made in Capri**. Tariffe nette B2B riservate e copertura assicurativa professionale.
2. **02 / Boat Charters — Capri Exclusive Boat Charters** (`Top-Tier Partners`):
   - *ID:* `capri-private-boat-tours`
   - Tour privati di un'intera giornata attorno all'isola di Capri e alla Costiera Amalfitana su tradizionali gozzi capresi in legno o motoscafi veloci reperiti tramite partner marittimi fidati con rapporti ultradecennali; equipaggio qualificato, catering su misura e champagne/frutta fresca con vista tramonto ai Faraglioni (tutto *upon request*).
3. **03 / Private Transfers — Private and Exclusive Transfer Services** (`Top-Tier Partners`):
   - *ID:* `transfers-ticketing`
   - Sottotitoli: *Curated via Premier NCC & Boat Companies · Naples to Capri, Positano & Amalfi Coast VIP Logistics*. Trasferimenti da Napoli (NAP/stazione) con auto o van NCC, traversata marittima privata, assistenza di hostess e steward in ogni fase, accoglienza a **Capri Port**, *iconic open-top convertible taxis* su richiesta e facchinaggio bagagli verso ville e suite.
4. **04 / Conciergerie — Bespoke On-Island Conciergerie & White-Label Assistance** (`Direct In-House`):
   - *ID:* `conciergerie`
   - Assistenza prioritaria per ristoranti, beach club, approvvigionamento ville, trasferimenti aerei/elicotteri tramite partner certificati e desk operativo WhatsApp in tempo reale in Italiano e Inglese (Spagnolo su richiesta).

### Cluster B: Custom Experiences (`05` / `10`)
5. **05 / Environmental Guides — Hidden Hiking Excursions & Secret Nature Routes** *(senza badge `Direct In-House`)*:
   - *ID:* `hiking-secret-routes`
   - Escursioni naturalistiche con guide ambientali locali certificate lungo sentieri panoramici lontani dai flussi commerciali: **Sentiero dei Fortini**, **Monte Solaro**, **Pizzolungo trail**, **Passetiello** ed eremi panoramici.
6. **06 / Personal Shopper Experience — Personal Shopper Service & High-Fashion Advisory** *(senza badge `Direct In-House`)*:
   - *ID:* `personal-shopper`
   - Accompagnamento personal shopping tra le vie e le boutique esclusive di Capri (alta moda, profumerie di nicchia, sandali capresi fatti a mano e ceramiche pregiate), visite private ai laboratori artigiani locali e supporto nella spedizione internazionale degli acquisti.
7. **07 / Premier Culinary Experience — Authentic Caprese Cooking Masterclasses** (`Premier Partners`):
   - *ID:* `cooking-classes`
   - Workshop culinari pratici in ville panoramiche per preparare *Ravioli Capresi*, pasta fresca fatta a mano, *Torta Caprese* e Limoncello biologico abbinati ai vini DOC della Campania (*fresh local food*; menu adattabili per esigenze vegetariane o gluten-free).
8. **08 / Certified Fitness & Wellness Partners — Personal Training, Sunrise & Sunset Yoga, and Private Wellness** (`Premier Partners`):
   - *ID:* `personal-trainer-sports`
   - Attività sportive e benessere su misura in villa, yacht o hotel tramite rete certificata: **yoga all'alba e al tramonto** vista Faraglioni (*Sunrise & sunset yoga*), Pilates privato, tennis coaching, sea kayak e SUP in cale riparate.
9. **09 / Vetted Family Care Partners — Dedicated Babysitting & Professional Pet Sitting** (`Premier Partners`):
   - *ID:* `babysitting-dogsitting`
   - Babysitter e pet sitter affidabili selezionati dalla rete locale per consentire agli ospiti di godersi escursioni o cene romantiche in totale tranquillità.
10. **10 / Curated Milestone Production — Private Celebrations, Dedicated Hostess & Tailored Event Services** (`Premier Partners`):
    - *ID:* `events-milestone`
    - Matrimoni intimi, anniversari e ricevimenti in ville storiche a picco sul mare coordinati con discrezione e stile; servizio dedicato di **hostess multilingue** per arrivi VIP, accoglienza ai moli e richieste su misura sull'isola.

---

## 4. SEZIONE B2B ADVANTAGE (`src/components/AdvisorPerks.astro`) & FOOTER (`src/components/Footer.astro`)

- **Sottotitolo AdvisorPerks:** *"We serve as your dedicated, on-the-ground extension in Capri. Count on flawless execution and verified local mastery, always at your disposal to guarantee the finest solutions."*
- **Pilastri Chiave:** Tariffe nette protette (`01`), presidio locale e resilienza meteo (`02`), servizio white-label (`03`), relazioni dirette con *local boat companies* e autisti professionisti in oltre 15 anni (`04`), **Plan B dinamico** per qualsiasi imprevisto (`05`), ed esperienze sartoriali (`06` — *Tailor-Made Experiences for Your Clients: "No request is beyond our local reach: if there is a solution, we will find it for you."*).
- **Footer & Banner Finale:** Descrizione comprensiva dei tour guidati pianificati da Team Nesea, citazione `"Always present and reliable: we live on the island."` e firma di chiusura `PROUDLY OWNED BY A CAPRESE LADIES TEAM`.

---

## 5. SEO, GEO, AI CONTEXT & INDICIZZAZIONE MOTORI DI RICERCA

Tutti i file per l'indicizzazione tradizionale (Google, Bing) e generativa (ChatGPT, Claude, Perplexity, Gemini, Apple Intelligence) sono sincronizzati sulla vision attuale del sito:
- **Documentazione Agenti Coding:** `AGENTS.md` (con symlink `CLAUDE.md`) alla root di `capridmc-reborn`.
- **Meta & Canonical (`src/components/Seo.astro` & `astro.config.mjs`):**
  - Canonical puliti `https://www.capridmc.com/` e `https://www.capridmc.com/ai-context`, tag `hreflang` (`en-us`, `en-gb`, `en`, `x-default`), `og:image` (`1600×1200`), token Google Search Console e Bing/IndexNow (`f63b28b7e08240409741a4a0342ebcb3.txt`).
- **Dati Strutturati (`src/components/JsonLd.astro`):**
  - Grafo Schema.org completo (`Organization` / `TravelAgency` / `LocalBusiness`, 3 `Person` per le fondatrici con ritratto `capri-dmc-founders-team-nesea.jpg`, `OfferCatalog` dinamico da `services.json`, `FAQPage`, `WebSite`, `WebPage`, `BreadcrumbList`, `TouristDestination`).
- **AI / GEO Mirrors (rigenerati da `scripts/generate-llm-text.mjs` durante `npm run build`):**
  - `public/llms.txt` & `public/llms-full.txt`
  - `public/ai-context.txt` & root `ai-context.txt`
  - `public/index.md`
  - `src/pages/ai-context.astro` (`/ai-context` in inglese coerente con `<html lang="en">`)
- **Crawler & Sitemap:**
  - `public/robots.txt` (`Allow: /` per motori classici e bot AI tra cui `Googlebot`, `GoogleOther`, `Google-Extended`, `Bingbot`, `OAI-SearchBot`, `GPTBot`, `PerplexityBot`, `ClaudeBot`, `Applebot`).
  - `dist/sitemap-index.xml` & `dist/sitemap-0.xml` (generati da `@astrojs/sitemap`).
  - Ping IndexNow opzionale: `node scripts/notify-indexnow.mjs`.

---

## 6. INFRASTRUTTURA, DEPLOY & CICLO DI PUBBLICAZIONE

```bash
cd /Users/pep/capridmc/capridmc-reborn
export PATH="/opt/homebrew/bin:$PATH"
npm run build
git add -A
git commit -m "feat: descrizione modifica"
git push origin main
```
Il workflow `.github/workflows/deploy.yml` (Node 22 LTS) compila `./dist` tramite `npm run build` e pubblica automaticamente su GitHub Pages (`capridmc.github.io`, CNAME `www.capridmc.com`) dietro Cloudflare (SSL Full Strict, CDN Anycast, WAF, SPF Infomaniak + IONOS).
