# Cape Vows — Claude Code Context

**Site:** capevows.co.za · **Repo:** Chadley29/cape-vows · **Branch:** `main` (single working branch)

## What this project is

Cape Vows is a curated Western Cape wedding venue directory — 24 hand-verified venues across 5 regions. The site is a **statically generated Astro site** (React islands for interactivity) deployed to Vercel. Domain managed via Cloudflare.

The owner-operator is Chadley Bissolati. The audience is engaged couples planning a wedding in the Western Cape, South Africa. The brand voice is warm, locally proud, romantic but practical — never generic wedding-industry fluff.

---

## Tech stack

- **Framework:** Astro 7 (static output) + React 19 islands, in `astro-build/`
- **Legacy:** the original React 18 + Vite SPA still sits at `src/App.jsx`. It is **no longer deployed** — kept as a reference for content and fact-checked copy only.
- **Hosting:** Vercel (free tier) — auto-deploys on push to `main`
- **DNS:** Cloudflare (Bot Fight Mode OFF, AI crawlers explicitly allowed in `public/robots.txt`)
- **Email:** hello@capevows.co.za (Cloudflare routing → Gmail)
- **Analytics:** GA4 `G-70RTTPE121` — each island defines a local `track(event, params)` helper guarding `window.gtag`; copy that pattern for new events
- **Form processing:** Formspree, single endpoint `mwvywnbp` shared across venue enquiries, "Get Listed," and "Get in Touch" forms — each distinguished by a hidden `_subject` and `type` field, not separate endpoints
- **Fonts:** Google Fonts CDN — Playfair Display, Cormorant Garamond, Jost. Preconnect hints and the stylesheet `<link>` live in `astro-build/src/layouts/Base.astro`

## Deploy process

Edit → commit → push to `main` → Vercel auto-deploys. All work happens directly on `main`; the `astro-preview` branch has been merged and retired.

`vercel.json` (repo root) drives the build:
`buildCommand: cd astro-build && npm run build` · `outputDirectory: astro-build/dist` · `cleanUrls: true` · `trailingSlash: false`.
Vercel's Root Directory must stay at the repo root, or the `cd astro-build` prefix doubles up and the build fails.

**Path B is done.** The prerender problem it was scoped to solve is resolved by Astro's static output: 41 pre-rendered HTML pages, full body content visible to non-JS crawlers.

## Critical infrastructure note

Cloudflare Bot Fight Mode must remain **OFF**, otherwise Googlebot is blocked with 403s and the entire site is invisible to search engines. `public/robots.txt` explicitly allows GPTBot, ClaudeBot, PerplexityBot, Google-Extended, CCBot, and Bingbot (GEO/AI-citation strategy) and includes the sitemap directive. If `curl https://capevows.co.za/robots.txt` ever shows these blocked again, check Cloudflare's "AI Audit" / "Block AI Scrapers" dashboard toggle — it can silently override the repo's robots.txt.

---

## Architecture — read this before editing anything

### Source of truth: `astro-build/src/`

```
astro-build/src/
├── data/          venues.js (VENUES[]) · posts.js (POSTS[]) · constants.js
│                  Pure data + pure functions, no React, no browser APIs —
│                  they run in Node at build time.
├── layouts/       Base.astro — head, nav, footer, global CSS import
├── pages/         file-based routes (see Routing below)
├── components/    React islands (.jsx)
└── styles/        global.css — 307 lines, imported once via <style is:global>
```

**`src/App.jsx` is legacy and no longer deployed.** Its `VENUES[]` / `POSTS[]` were copied verbatim into `astro-build/src/data/`. The two copies will drift: **edit the `astro-build/` copy**, which is what ships.

**Islands:** `EnquiryModal`, `FaqAccordion`, `Favourites` (+ `NavSavedBadge`), `CookieBanner`, `VenuesApp`, `SavedVenues`, `GetListedForm`, `VendorContactForm`, `ResearchPanel`. Everything else is static HTML.

**CSS is global, not scoped.** `Base.astro` uses `<style is:global>`. Without `is:global` Astro rewrites all 307 selectors to `[data-astro-cid-…]`, which matches the layout's own elements but *not* slotted page content — the page silently loses styling while nav and footer still look fine.

### Routing pattern

No React Router. Custom `useRouter()` hook uses `window.history.pushState` and a `popstate` listener. Navigation via the `navigate(path)` function passed as prop through the component tree.

Route matching order matters — `/venues/saved` must come BEFORE the `/venues/:slug` regex match.

```
/             → "home"
/venues       → "venues"       (reads/writes filters as URL query params, see below)
/venues/saved → "saved"        ← must precede slug match
/vendors      → "vendors"      (noindex meta injected while active; not in sitemap)
/blog         → "blog"
/admin        → "admin"
/venues/:slug → "venue"
/blog/:slug   → "blogpost"
```

### Filters in the URL

`VenuesPage` mirrors filter state (region, type, price, capacity, search, sort) to URL query params via `navigate` (debounced for text/slider inputs, immediate for dropdowns), and reads them back on mount. The existing `sessionStorage` `cv_pending_filters` mechanism (used by blog CTAs) still works and takes precedence on first mount if present. A URL like `/venues?region=Franschhoek&price=Luxury` reproduces that filtered view — useful for future targeted sharing/SEO landing pages.

### CSS pattern

All CSS is a single template literal injected via:

```js
const style = document.createElement("style");
style.textContent = css;
document.head.appendChild(style);
```

CSS variables are defined on `:root`. **Never use hardcoded hex colours in component JSX** — always reference `var(--green)` etc.

### Hero + trust strip viewport pattern

`.hero-viewport` is a flex wrapper (`min-height: calc(100vh - 64px)`, 64px = sticky nav height) containing `.hero` (`flex: 1`, grows to fill remaining space) and `.trust-strip` (fixed natural height, pinned at the bottom). Together with the nav, they sum to exactly 100vh with no gap on first load. Uses `min-height` not `height` so short viewports grow past 100vh rather than clipping hero content — don't change this to a rigid height.

---

## Design tokens

```
--cream:  #FAF7F2   (page background)
--cream2: #F3EDE3   (card/section backgrounds)
--green:  #2D4A3E   (primary — headings, CTAs)
--gold:   #A07840   (accent — links, highlights, eyebrows)
--gold2:  #C49A5A   (lighter gold — footer logo)
--text:   #1C1C1A   (body copy)
--muted:  #7A7266   (secondary text, captions)
--border: #DDD4C8   (dividers, input borders)

--ff-serif: 'Playfair Display'    (headings, titles)
--ff-body:  'Cormorant Garamond'  (body copy, descriptions)
--ff-sans:  'Jost'                (labels, eyebrows, CTAs, nav)
```

`<em>` inside headings renders in the gold/italic style — used for the highlighted word in every section title and the hero.

---

## Venue data structure

```js
{
  id, slug, name, region, type, capacity, price,
  address, phone, website, description, features[], highlight,
  town?, driveTime?
}
```

`driveTime` (optional): Optional per-venue override of the REGION_CONTEXT drive time, used by getVenueFaqs. Set for the-12-apostles-hotel and cape-point-vineyards because the Atlantic Seaboard region text was too coarse for them.

`town`: set on every Cape Winelands venue and on no other region. One of Stellenbosch, Franschhoek, Somerset West or Tulbagh, matching the town in the venue's `address`. Required for Cape Winelands venues: the hub page fails the build, naming the slug, if a Winelands venue has no `town` or an unknown one. Adding any field to `VENUES` also changes the serialised `EnquiryModal` props in each affected venue page's HTML (not its visible text), so expect those files to differ in a build diff.

**Regions:** Cape Winelands · Constantia Valley · Cape Town City · Atlantic Seaboard · Overberg (5 regions — not 8; older content/social copy referencing "8 regions" is wrong and should be corrected if found)

**Types:** Wine Estate · Historic Manor · Boutique Hotel · Farm & Country · Garden Estate · Beach & Coastal · Mountain Retreat

**Price tiers:** `Budget (< R50k)` · `Mid-Range (R50–150k)` · `Premium (R150–300k)` · `Luxury (R300k+)` · `Contact Venue`

**Known data gap:** there are currently zero Budget-tier venues. Tier counts (2026-10-25): Luxury 2 (Babylonstoren, Boschendal), Premium 2 (La Paris Estate, Belmond Mount Nelson), Mid-Range 9, Contact Venue 11. Venues that publish no wedding price are listed as Contact Venue. Belmond (Cape Town City) is the only non-Winelands venue in the Premium/Luxury bucket, so that bucket still limits the featured-venue rotation's regional variety. This is a real content gap, not a bug.

### Fallbacks

If `capacity === "Contact venue"` or `price === "Contact Venue"`, all UI must render "Enquire for…" instead of displaying the value. Never blank. Note the exact casing: `"Contact venue"` (lowercase v) is the string the fallback checks match — using `"Contact Venue"` will silently break the check.

### Venue count — dynamic, not hardcoded

`VENUES.length` is used dynamically in on-site copy (hero subtitle, Organization JSON-LD description, VenuePage meta-description fallback, VenuesPage heading) so the count is always accurate and never goes stale. **Never hardcode a venue count in JSX going forward.**

Static assets outside React's reach still have the count hardcoded and require manual updates whenever the venue count changes:

- `index.html`: meta description, `og:description`, `twitter:description`, and the inline JSON-LD `description` field
- `og-image.jpg` (check if it has a count baked into the graphic — current version's trust line is "NO ADS · NO FEES · HAND-VERIFIED" with no number, so likely fine)
- Instagram and Pinterest bio text (external, not in this repo)

**Content policy:** don't state an exact venue count in social copy (Instagram captions, Pinterest pin descriptions) since these can't be kept in sync automatically — use general phrasing ("hand-verified venues across the Western Cape") instead.

### Featured venues — weekly rotation, not a static list

`featuredSlugs` (a hardcoded 3-slug array) has been **replaced** by `getFeaturedVenues(allVenues)`, a pure deterministic function:

- Seeded by `getISOWeek()` (current ISO week number) — same week always produces the same 3 venues, different weeks produce different combinations
- No `Math.random`, no state — deterministic by construction
- **Runs at build time**, in `astro-build/src/pages/index.astro` frontmatter. The ISO week is whatever week Vercel last built, so featured venues rotate **on deploy, not automatically each week** — no push for a month means the same three venues for a month. A scheduled weekly Vercel deploy hook would restore automatic rotation if wanted.
- Venues are grouped into price-tier buckets (lower/Mid-Range, higher/Premium-Luxury, "Contact Venue" tier) and one is deterministically picked per bucket per week, so every week guarantees one from each tier by construction — duplicates are structurally impossible
- Region variance is attempted but constrained by the data gap noted above (the Premium/Luxury bucket has only one non-Winelands venue, Belmond Mount Nelson)

The section itself is titled **"A Few We'd Start With"** (not "Featured Venues" — the word "featured" reads as paid placement to most visitors) with a micro-disclosure line directly beneath the heading: "No venue pays to appear here. These rotate periodically and span different budgets and regions." (no em dash — see content policy below).

### Type-keyed gradients

`TYPE_GRADIENTS` provides distinct warm/cool palettes per venue type. Used in place of stock photos until venue-supplied photography is obtained. **Do not replace gradients with stock images** — this was a deliberate brand decision. Venue cards show a border/box-shadow ring matching the card's own gradient colour on hover/focus (accessibility: applies on keyboard focus too, not just mouse hover).

---

## Key feature patterns

### Favourites / save system

- Hook: `useFavourites()` reads/writes the `cv_saved` key in `localStorage`
- Heart button (`card-save-btn`) appears top-left of venue cards, top-right of venue detail card header
- Nav heart icon fills gold with a badge count when saves > 0
- GA4 event: `venue_save_toggle`

### Venue enquiry modal

- Located in `VenuePage` component
- Two-CTA hierarchy: primary "Enquire" (green, `aria-label="Enquire about [venue name]"`) with a muted line beneath it, "Free to enquire. No booking fees." (existing `.results-count` class); secondary "Visit Website" (ghost)
- Modal closes via ✕ icon button top-right (not a text "Close" button)
- Posts to Formspree endpoint `mwvywnbp`
- Requires consent checkbox (HTML5 `required` — POPIA/GDPR compliance), links to `/privacy-policy.html`
- Success state includes an expectation-setting line ("we typically respond within 1–2 business days") and a forward path (browse more venues in the same region, using the existing `sessionStorage` filter pattern)
- GA4 event: `venue_enquiry` on successful submit
- **Mobile:** a sticky bottom bar (≤960px) shows an "Enquire" button (same aria-label, no muted line) that opens this same modal. It reuses existing state and handlers rather than duplicating logic.
- **Stacking order** (highest first): `.modal-overlay` 1000 > cookie banner 999 (inline in `CookieBanner.jsx`) > `.mobile-enquiry-bar` 500 > `nav` 100. The sticky bar is also not rendered while the modal is open. Inside the modal hero, the close button (z-index 2) sits above the badge and title (z-index 1), which sit above the gradient overlay. On screens ≤960px the modal is capped at `calc(100dvh - 3rem)` (vh fallback), only `.modal-body` scrolls, and page scroll is locked while the modal is open.

### "Get Listed" and "Get in Touch" forms

Both were mailto links, now inline forms revealed via progressive disclosure (button click reveals the form in place, no modal). Same Formspree endpoint (`mwvywnbp`) as venue enquiries, distinguished by a hidden `_subject` (e.g. "Get Listed Request — Cape Vows") and a `type` field. Same consent checkbox pattern, same success-state styling as the venue enquiry form. GA4 events: `get_listed_submit`, `contact_submit`.

### Cookie banner

Both buttons previously called `acceptCookies()` regardless of label — fixed so decline is a genuine decline (no GA4 tracking fired) rather than a disguised accept. Check the current implementation before assuming which of the two documented fix approaches was used.

### Related Reading (venue pages)

Placed between the FAQ accordion and the related-venues block (see below). Derived by filtering `POSTS[]` for any post whose `sections[].venueLinks` includes the current venue's slug — **no new data field**, purely derived from the existing blog `venueLinks` structure. Reuses the existing `.blog-card` markup verbatim. Renders nothing if there are no matches (currently true for 16 of 24 venues).

### Related venues (venue pages)

Related-venues block (`venues/[slug].astro`): deterministic rotation, not the first three same-region venues. Takes same-region venues in `venues.js` order starting after the current venue (wrapping), up to 3. Small regions are topped up from other regions by fewest inbound links so far, ties broken by `venues.js` order. Result: every venue receives exactly 3 internal links from other venue pages. Heading is 'More venues in {region}' only when all three are same-region, otherwise 'More venues to consider'. Do not revert to `slice(0, 3)`; that concentrated links on the first three venues and left later-listed ones with none. Inbound-link tables: `_local/audits/2026-10-19/inbound-before.md` and `inbound-after.md`.

### Cape Winelands hub (`/venues/cape-winelands`)

Static page, `astro-build/src/pages/venues/cape-winelands.astro`, fully server-rendered with no islands. It reads `VENUES` (filtered to region "Cape Winelands"), `VENUES_WITH_ACCOMMODATION` and `ACCOMMODATION_NO` from `constants.js`, and computes every number at build time: venue count, count per town, the published-capacity range and how many publish one, how many cap at 80 or fewer, price-tier counts, and the three accommodation states. No count is hardcoded, so correcting a Winelands venue's data updates the page on the next build. Sections: answer-first intro, one section per town (Stellenbosch, Franschhoek, Somerset West, Tulbagh), "How to choose", "Beyond the Winelands", a three-question FAQ, and a CTA to `/venues?region=Cape%20Winelands`. JSON-LD: CollectionPage with an ItemList of the venue URLs, BreadcrumbList, and an FAQPage built from the same array as the visible FAQ. The only new CSS rule is `.hub-faq-q` in `global.css`. Linked from the `/venues` header and from the homepage "Cape Winelands" region tag. It is a static route, so `venues/[slug].astro` does not generate it.

### FAQ accordion (per venue page)

- `getVenueFaqs(venue)` generates 5 questions dynamically
- Topics: capacity, location (with driving times from `REGION_CONTEXT`), venue type, price, accommodation
- The accommodation answer has three states, all in `constants.js`. Keep membership in sync with source-verified venue facts, not just a static count.
  - **Yes (confirmed):** `VENUES_WITH_ACCOMMODATION` (20 slugs). Renders the standard "Yes, … offers on-site accommodation" answer.
  - **No (confirmed):** `ACCOMMODATION_NO` (lourensford-wine-estate only). Renders "[Name] does not offer on-site accommodation." plus a nearby-stays sentence.
  - **Unconfirmed:** any slug in neither Set (currently cavalli-estate, groot-constantia, cape-point-vineyards). Renders "We have not yet confirmed whether [Name] offers on-site accommodation, so ask the venue when you enquire." plus the nearby-stays sentence.
  - All three answers also feed the `FAQPage` JSON-LD. The nearby-stays sentence uses `venue.region` ("The Cape Winelands area"), not `REGION_CONTEXT.desc`, which already starts with "the".
- `FAQPage` JSON-LD injected per venue page on mount, removed on unmount
- Because FAQs are fully derived from `VENUES[]` fields, correcting a venue's data (capacity, accommodation Set membership, etc.) automatically corrects its FAQ answers — no separate FAQ edit needed

### Schema markup

**Per venue page** (id: `venue-jsonld`):

- `EventVenue`
- `FAQPage`
- `BreadcrumbList`

**Global** (id: `global-jsonld`, App mount):

- `Organization` (description now uses dynamic `${VENUES.length}`)
- `WebSite`

**Blog posts** (id: `blog-jsonld`):

- `BlogPosting`

All JSON-LD URLs use `https://capevows.co.za` (no www). Do not introduce www inconsistencies.

### Filter-aware blog CTAs

Blog post CTAs can pre-apply venue filters using `sessionStorage`:

```js
sessionStorage.setItem(
  "cv_pending_filters",
  JSON.stringify({ price: "Mid-Range (R50–150k)" }),
);
navigate("/venues");
```

`VenuesPage` reads and clears `cv_pending_filters` on mount (see "Filters in the URL" above for how this now interacts with URL query params).

### Blog system

6 posts in `POSTS[]` (see table below). Shape:

```js
{
  slug, title, category, date, summary,
  heroImg, heroCredit, metaDesc, notice?, intro,
  sections: [{ h2, paras?, items?, venueLinks?, notice? }],
  cta: { label, path, filters? }
}
```

`venueLinks: [{ name, slug }]` on a section enables `linkifyVenues()` — replaces venue name strings in paragraph text with inline gold-underlined clickable buttons, and also powers the Related Reading section on venue pages.

`items[].slug` adds a right-aligned "View venue →" button below each item.

`notice` (post-level): Optional. Raw HTML rendered after the hero credit and before the intro. Used for the legal review/disclaimer line on marriage-officer-guide-cape-weddings. Must not contain em dashes.

### AI Research Tool (Admin, `/admin`)

Uses Anthropic API with `web_search` tool. Paste any Western Cape venue URL → extracts structured JSON → editable form → adds to `extraVenues` state. Session-only (no backend).

---

## SEO / GEO architecture

### Answer-first principle

Every venue page title follows: `[Venue Name] Wedding Venue — [Region] | Cape Vows`. Every meta description leads with: `[Name] is a [type] wedding venue in [region], Western Cape…`.

This is deliberate for AI search citation (Gemini, Perplexity will extract the first sentence as a snippet). Preserve this pattern.

### robots.txt and AI crawlers

`public/robots.txt` explicitly allows GPTBot, ClaudeBot, PerplexityBot, Google-Extended, CCBot, and Bingbot, and includes `Sitemap: https://capevows.co.za/sitemap.xml`. This is a deliberate GEO/AI-citation strategy choice — don't add `Disallow` rules for these without discussion.

### Body-content visibility

The site is statically generated — Astro builds 41 HTML pages at deploy time, full body content visible to all crawlers.

Note: Vercel's build container cannot launch Chromium (`@sparticuz/chromium` tested and confirmed failing) and Prerender.io has no free tier (min $49/mo as of late 2025) — both were evaluated and rejected as prerender approaches before the Astro migration.

### South African terminology — non-negotiable

- "Marriage Officer" not "Officiant"
- "Winelands" not "wine country"
- "fynbos" not "local shrubs"
- "favour" not "favor"
- "colour" not "color"
- "kilometres" not "kilometers"

### Venue descriptions

Factual, not promotional. AI search engines prefer to cite factual sources. Avoid adjective inflation.

### GSC measurement method

- Use page-level pulls (`--dimensions page`) for venue-page metrics. Query-level rows miss most clicks (26 of 29 in the 21 Sep–16 Oct 2026 window) and undercount venue pages.
- Run the claude-seo scripts through the plugin launcher (`claude-seo run <script>.py`). Plugin version 2.6.2 keeps its own Python environment in `C:\Users\chadl\AppData\Local\claude-seo`, so no global Python is needed. Credentials live in `C:\Users\chadl\.config\claude-seo` (`google-api.json` and `service_account.json`); never read, print or commit them, and keep that folder out of the repo.

---

## Content rules

- Blog posts may only reference the 24 venues in `VENUES[]` — never fabricate venues. If a search-demand area only has one verified venue nearby (e.g. Bottelary Road → Eikenhof Estate only), write an honest single-venue-anchored piece rather than padding with unlisted venues.
- **No em dashes anywhere in site content** (venue descriptions, blog posts, UI copy). Rewrite using a full stop, colon, comma, or restructured sentence depending on context — never a blanket find-replace. This applies to body prose (venue descriptions, blog paragraphs, UI copy, meta descriptions). The em dash used as a title separator in venue page titles and the site tagline is an intentional exemption; see the Answer-first principle section.
- **No exact venue count in copy that can't be kept in sync automatically** (see "Venue count — dynamic, not hardcoded" above).
- All blog images are sourced from Unsplash with photographer credit rendered below the hero
- Hero copy and section titles use `<em>` for the highlighted word (renders in gold italic)
- Marriage Act 25 of 1961 and Civil Union Act 17 of 2006 are the legal sources for the marriage officer blog post — facts here have been verified, do not regenerate from memory

### Blog posts (9, as of this update)

| Slug                                            | Category          | Notes                                                                                                                                                                                                          |
| ----------------------------------------------- | ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `best-wine-estate-venues-franschhoek`           | Venue Guides      |                                                                                                                                                                                                                |
| `budget-friendly-winelands-venues`              | Budget Planning   | Nooitgedacht entry corrected to Stellenbosch (was incorrectly "Paarl")                                                                                                                                         |
| `best-seasons-cape-wedding`                     | Planning Guides   |                                                                                                                                                                                                                |
| `marriage-officer-guide-cape-weddings`          | Legal & Practical | No venue links — legal content only                                                                                                                                                                            |
| `mountain-backdrop-wedding-venues-western-cape` | Venue Guides      | "Banghoek" corrected to "Banhoek" throughout                                                                                                                                                                   |
| `wedding-venue-bottelary-road-stellenbosch`     | Venue Guides      | New. Anchored on Eikenhof Estate (the only verified venue in that specific area) with an honest note about not padding the list; secondary mention of Nooitgedacht for the broader Koelenhof/Stellenbosch area |
| `wedding-venue-prices-stellenbosch-winelands`   | Budget Planning   | New. Pricing-tier guide. Venue tier claims verified against `venues.js`: Lanzerac and Eikenhof are Mid-Range, La Paris is Premium (Zorgvliet is Contact Venue), Babylonstoren and Boschendal are Luxury. The "under R50,000" section names no Budget-tier venue (there are none); it points to the smallest-capacity venues, La Petite Ferme and Elgin Vintners.                        |
| `coastal-wedding-venues-cape-peninsula`         | Venue Guides      | New. Peninsula coastal guide. Links The 12 Apostles, Cape Point Vineyards, The Cellars-Hohenort, Steenberg Farm, Groot Constantia. The "Southern Peninsula" section names no venue, because the directory has none in that area. Note: The Cellars-Hohenort and Steenberg Farm sentences were rewritten on 2026-10-25 from the venues' own websites.                        |
| `wedding-venues-stellenbosch-town`              | Venue Guides      | New. Disambiguates Stellenbosch town from the wider "Winelands" region tag. Links the 5 venues genuinely in/near Stellenbosch by address: Lanzerac, Zorgvliet, Eikenhof, Nooitgedacht, Hawksmoor House. Closing section links to the Franschhoek guide via a raw HTML link in a `notice` field, not `venueLinks` (which hardcodes `/venues/` and would break on a blog-post slug).                        |

---

## Social Media

**Pinterest:** https://za.pinterest.com/0t84vkqdc2vm2cbzbuh7w1cjgtd0p3/

- Board: "Western Cape Wedding Venues"
- Strategy: keyword-first pin titles, 3 hashtags max, no em dashes, no exact venue counts
- Domain verified via the `p:domain_verify` meta tag in `astro-build/src/layouts/Base.astro` (renders on every page). The copy in the legacy `index.html` is no longer deployed.
- Posting cadence has lapsed, needs restart

**Instagram:** https://www.instagram.com/capevows/ (@capevows)

- Linktree: linktr.ee/capevows
- Content pillars: Education 40%, Curation 30%, Opinion 20%, Behind the scenes 10%
- Cadence target: 2x feed posts per week + 2-3 stories
- Posts 1-8 designed; posting has lapsed, needs restart
- Templates built in Illustrator (Template A cream carousel, Template B green statement post)

**Content rules (both platforms):**

- No em dashes
- No exact venue counts (use "dozens" or similar, since the count can change and posts cannot be auto-updated)
- SA English throughout
- Never fabricate venue details

---

## Fact-check status (source-verified against venue-supplied material)

All 24 venues now have source material from the venue itself in `_local/venue-details/`. 21 were cross-checked against official PDFs and web content in the original fact-check pass. The remaining 3 (Hawksmoor House, The Cellars-Hohenort, Belmond Mount Nelson) have notes taken from the venues' own websites, retrieved 2026-10-25.

**Corrections already applied from this process:**

- "Elgin Ridge Wines" renamed to **"Elgin Vintners"** (correct real name; slug changed from `elgin-ridge-wines` to `elgin-vintners` — check for stray old-slug references before assuming this is fully propagated)
- La Cotte Farm capacity: 100 → 80
- Lourensford Wine Estate capacity: 120 → 200; removed from `VENUES_WITH_ACCOMMODATION` (source explicitly contradicts on-site accommodation)
- Elgin Vintners and La Paris Estate added to `VENUES_WITH_ACCOMMODATION`
- Eikenhof Estate capacity: corrected to "Up to 180" (verified twice against source PDF — this is a real reception/lawn figure, not an error)
- La Paris Estate capacity: changed to "Contact venue" (only a 50-guest "Intimate Package" was evidenced in the available source; asserting 200 was unverified — needs a direct follow-up with the venue to confirm their full range)
- Steenberg Farm capacity: "Up to 100", per steenbergfarm.com (retrieved 2026-10-25): the Manor Lawn hosts ceremonies for up to 100 guests, and reception seats 50, or 100 standing.
- Hawksmoor House relocated: it is a Cape Winelands venue on Matjieskuil Farm, R304, Stellenbosch. It was previously listed in error as a Victorian manor in Bishopscourt, in the Cape Town City region.
- Nooitgedacht Wine Estate address/phone corrected via Google Business listing: `R304 Koelenhof Rd, Stellenbosch, 7605` / `021 865 2407`
- "Banghoek" → "Banhoek" spelling standardized (Zorgvliet Wines entry + mountain-backdrop blog post)
- The FAQ accommodation answer no longer uses a feature regex (it matched "Bridal Suite" for Cavalli Estate and wrongly claimed on-site accommodation). It now uses the three explicit states described under "FAQ accordion" above. After the 2026-10-25 source check, groot-constantia, holden-manz and hawksmoor-house moved to unconfirmed, and nooitgedacht-wine-estate and la-roche-estate were added as confirmed. After the web check the same day, hawksmoor-house and holden-manz were also added as confirmed.

**Stale-source flags (worth requesting updated brochures):** Lanzerac's source PDF is dated for the 2025–2026 season (others are 2026–2027 or later); Steenberg Farm's is dated August 2024; Cape Point Vineyards' source (a Canva deck, not a PDF) is titled "2025" and only 3 of 4 named packages were captured.

---

## Legal / compliance

- POPIA Information Officer registered: Chadley Bissolati, Reg. No. 2026-013846 (registered 10 May 2026)
- `public/privacy-policy.html` references a signed Formspree DPA + Standard Contractual Clauses covering the US cross-border data transfer
- Enquiry, Get Listed, and Get in Touch forms all require the consent checkbox linking to the privacy policy

---

## Files & their purpose

| File                         | Purpose                                                                                                                        |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `astro-build/src/`           | **The application.** Source of truth for all pages, layouts, components and data.                                              |
| `astro-build/public/`        | Static assets served at site root: sitemap.xml, robots.txt, favicons, og-image.jpg, privacy-policy.html, site.webmanifest      |
| `astro-build/astro.config.mjs` | `output: 'static'`, `format: 'file'`, `trailingSlash: 'never'`, `site:` (base for canonicals)                                 |
| `src/App.jsx`, `index.html`  | **Legacy Vite SPA. Not deployed.** Reference only for fact-checked copy.                                                       |
| `public/`                    | Legacy asset folder. The deployed copies live in `astro-build/public/`. **Edit both or they drift.**                           |
| `vercel.json`                | Astro build config: buildCommand, outputDirectory, cleanUrls, trailingSlash, redirects (the only place redirects live; use `"statusCode": 301`, since `"permanent": true` sends a 308) |
| `.gitignore`                 | Standard ignores (`node_modules/`, `dist/`, etc.) + `/_local/`                                                                 |
| `_local/`                    | **Not tracked by git.** Venue source material and local-only working notes. (This file lives at the repo root and *is* tracked.) See `_local/README.md`. |
| `_local/venue-details/`      | Source PDFs and `.md` reference docs used for the fact-check pass (all 24 venues covered)                                    |

---

## Change log for the 17 Nov measurement

- 2026-10-19: related-venues block rotated so every venue gets 3 internal links
- 2026-10-25: marriage guide corrected; privacy policy updated
- 2026-10-25: FAQ and blog factual fixes (29 routes, see sitemap lastmod)
- 2026-10-25: Stellenbosch-town hero image replaced (photo by Nenad Gataric)
- 2026-10-25: source-check fixes
- 2026-10-25: web-check fixes (Hawksmoor relocated; Cellars, Belmond, Steenberg, Mont Rochelle corrected; Holden Manz accommodation confirmed)
- 2026-10-25: Eikenhof wording and Stellenbosch-town location wording
- 2026-10-25: Babylonstoren feature; Stellenbosch-town title
- 2026-10-25: price tiers aligned with published figures (Zorgvliet, La Cotte, Mont Rochelle to Contact Venue; Lourensford to Mid-Range; Belmond to Premium)
- 2026-10-25: primary venue CTA shortened to 'Enquire' (aria-label keeps the venue name); mobile sticky bar no longer covers the open enquiry modal; no sitemap lastmod change because these are UI fixes
- 2026-10-25: enquiry modal hero (badge no longer overlaps the title, close button moved to the corner) and date field overflow fixed; UI only, no sitemap lastmod change
- 2026-11-26: Cape Winelands hub page added (/venues/cape-winelands); shipped alone, no other page changes for a week
- 2026-11-28: Cavalli capacity corrected to "Up to 350" in venues.js and the pricing post (source: main function venue seats 350, or 300 with a dance floor; the 400 figure is standing in the Sunken Garden); hub wording changed to "we found no published wedding price for {c} of the {n}"; 7 routes changed (sitemap lastmod)
- 2026-11-28: hub FAQ questions scoped to the Cape Vows directory (wording only)
- 2026-11-28: 301 redirect from /venues/elgin-ridge-wines to /venues/elgin-vintners added in vercel.json (old slug of the same listing, renamed in the fact-check pass; the old URL returned 404)

---

## Measurement log

- 2026-11-25: 60-day checkpoint. Impressions 3,962 to 6,476 (+63%), clicks 32 to 37, CTR 0.81% to 0.57%, position 25.0 to 25.3. Report: `_local/audits/2026-11-25/checkpoint-60d.md`.
  - Findings: Lanzerac's venue page was "Crawled, currently not indexed" (impressions stopped 16 Oct, before any logged change); Babylonstoren and Boschendal fell about 80% from 26 Oct; Saronsberg, La Petite Ferme and Elgin Vintners are indexed; Stellenbosch queries moved from about position 43 to 28; "farm wedding venue" has no data in the window.
- 2026-11-26: venue-page uniqueness test run. Index state does not track unique share, so no "At a glance" rewrite is planned. Report: `_local/audits/2026-11-25/uniqueness.md`.
- Rule: ship changes in separate batches at least a week apart and log the date; judge venue-page changes by index state and position on named queries, not clicks.
- Next checkpoint: about 2026-12-17, same prompt. Watch clicks and CTR, pages with clicks, the two Stellenbosch queries, Lanzerac's index state, and Babylonstoren and Boschendal.

---

## Currently pending (priority order)

1. Refresh stale sources: Babylonstoren, Eikenhof, Elgin Vintners, Lanzerac, Nooitgedacht, Steenberg, Cape Point Vineyards
2. Confirm La Paris Estate's actual full capacity range directly with the venue (currently "Contact venue" pending this)
3. If the venue count ever changes, two hardcoded `24`s need manual updating, both in `astro-build/src/layouts/Base.astro`: line 7 (fallback meta description) and line 81 (WebSite JSON-LD description). Everything else is already dynamic via `VENUES.length` — the homepage hero subtitle and both `/venues` strings.
4. Ongoing: Instagram posting cadence, Pinterest pin scheduling, Google Business Profile posts, venue photography outreach
5. `--gold` (#A07840) fails WCAG AA at 3.74:1 on cream. Proposed #8F6B39 (4.54:1, delta-E 5.57). Deferred until Pinterest/Instagram brand templates are next revised, since gold is baked into those assets.
6. Phase 2 after the 17 Nov read: apply the rule 'published venue fee plus published minimum catering, Contact Venue where nothing is published' to Cavalli and La Petite Ferme (both become Premium); add a short method note to the pricing post; show published fees with as-of dates on venue pages; add concrete under-R50k examples (Eikenhof venue hire from about R21,100 before catering (2027 off-peak, Sunday to Friday, January 2025 rate card; confirm current rates); Elgin Vintners packages from R15,000, Feb 2025 source). Elgin Vintners figures come from a February 2025 source with no validity period stated.
7. Draft the Cape Winelands hub copy for `/venues` (static text inside the reserved-height block); request indexing for `/venues/lanzerac-wine-estate` and re-inspect on about 2026-12-10.

---

## Workflow conventions

- Commit messages: short, present tense, no prefix tags. "Add Formspree enquiry modal" not "feat: added Formspree modal"
- Don't run `npm run build` unless explicitly asked — Vercel handles it
- Don't introduce new dependencies without confirming first
- `App.jsx` is legacy and not deployed. Edit `astro-build/src/` for all application changes.
- Read the existing route map before adding new routes (slug matches must come last)
- When adding new venues, also update `VENUES_WITH_ACCOMMODATION` or `ACCOMMODATION_NO` if relevant, and the sitemap; a Cape Winelands venue also needs a `town` (the build fails without one)
- When making multi-part changes, show diffs incrementally (one logical change at a time) rather than batching everything into one uneditable diff — this has been the working pattern throughout and should continue
- Don't run git commands (add/commit/push) unless explicitly asked — commits are made via GitHub Desktop after manual review

## What NOT to touch without asking

- The single-file architecture pattern
- The custom `useRouter()` hook (don't suggest React Router)
- The CSS-in-template-literal pattern (don't suggest CSS modules or Tailwind)
- Venue descriptions and blog post content (they've been fact-checked — re-verify against `_local/venue-details/` sources before changing facts, don't regenerate from memory)
- The Cape Vows colour palette (it's anchored in the privacy policy and Pinterest/Instagram assets too)
- The Information Officer details in privacy-policy.html (Reg. No. 2026-013846)
- The featured-venue rotation algorithm's bucket logic (price-tier balance is structurally guaranteed by design — don't "simplify" it back to a static list)

---

_This file is read by Claude Code at the start of every session. Update it when architectural patterns change so future sessions stay aligned._
