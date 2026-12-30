# On-page SEO pass — changes log (Dec 16, 2026)

Applied to the 40 service files in `~/workspace/hj-site-work/` (20 services × EN/ES), mirrors synced byte-identical to `~/workspace/multi-service/pages/`. **NOT published — parent publishes.** index.html and gutter-cleaning*.html were NOT touched. Backups of all 40 originals: `/tmp/seo-backup-2026-12-16/`.

## Applied to ALL 40 files
- **(b) H1 first line → service name + concrete benefit** (price/proof pulled from each page's own published offers; the emotional script second line is untouched, same spans/classes — Dec-16 legibility and FX3D blocks untouched). Examples: Plumbing "Plumbing Services — licensed plumbers, exact price in writing first." · Cleaning "House Cleaning — standard from $120, deep clean reset from $250." · Locksmith "Locksmith — lockouts from $119, day or night, price in writing first." Full EN+ES set was applied per service (appliance, carpet, chimney, christmas-decorating, christmas-lights, cleaning, electrical, furniture, garage, handyman, hvac, junk, lawn, locksmith, moving, painting, pest, plumbing, snow, tv).
- **(c) Response-time line added to every hero** (was missing on all 40): `<p class="resp rv">` before the trust row — EN "We answer in minutes, 24/7 — (708) 540-2239." / ES "Respondemos en minutos, 24/7 — (708) 540-2239.", bilingual data-en/data-es so the language toggle handles it, plus one `.resp` CSS rule per file (gold, bold, text-shadow — legibility-safe).

## (a) FAQPage schema — verified NO-OP
Audit of all 40 files: every page with a visible FAQ section ALREADY carries FAQPage JSON-LD (same coverage as plumbing/gutter). The only pair with no FAQPage schema — cleaning / cleaning-es — has **no FAQ section at all** (zero FAQ markup), so there was nothing to mirror schema onto. Adding a new FAQ section to the cleaning pages is a content addition beyond this pass — flagged for parent decision.

## (d) Nationwide sweep — 13 pairs converted (title + og:title + twitter:title + hero eyebrow)
Pattern follows the gutter pages: "— Nationwide Service —/from $X" (EN) / "— Servicio en Todo el País —/desde $X" (ES); eyebrows "· Chicago & Elmwood Park, IL ·" → "· Nationwide — Serving Homes Across the USA" / "· Servicio en Todo EE. UU." (keeping qualifiers like 24/7, Spring Booking, Licensed Applicators).
Converted pairs: appliance-repair, carpet-cleaning, chimney-sweep, cleaning, furniture-assembly, garage-door, junk-removal, lawn-care, locksmith, moving-help, painting, pest-control, tv-mounting.
Already nationwide, titles/eyebrows untouched (7 pairs): christmas-decorating, christmas-lights, electrical, handyman, hvac, plumbing, snow-removal.
Cleaning pair also: meta description lead-in "Professional cleaning in Chicago & suburbs:" → "Professional cleaning nationwide:" (ES mirrored).

## Verification (all 40 files, before vs after)
- HTML parses with balanced tags (parser check) ✔
- Every JSON-LD block parses as valid JSON ✔
- Preservation counts IDENTICAL per file: GA4 `G-Z67V21QEL1`, `tel:+17085402239`, `wa.me/`, `hreflang`, `<form>` count, ld+json block count, FAQPage count ✔
- No title or hero eyebrow (attributes or visible default text) contains Chicago/Elmwood Park anymore ✔
- Mirrors byte-identical after sync ✔

## FLAGGED — deliberately untouched (factual local proof / out of scope)
- **Body-copy local mentions kept** (real proof, not service-area framing): chimney-sweep lead "peak fireplace season in Chicago"; hvac lead "Chicago winter does not wait"; christmas-lights lead citing Thumbtack's Chicago average; snow-removal lead's Chicago snow line; "Areas served" suburb lists (e.g., Elmwood Park/Oak Park/River Forest chips on cleaning); Mastercraft Barbershop Chicago case study.
- **JSON-LD `areaServed`** on the converted pages still lists Chicago/Elmwood Park alongside "United States" (the gutter rebuild narrowed its own to just "United States"). Left as-is — schema service-area broadening was outside item (d)'s title/H1 scope; parent may want a follow-up schema pass for consistency.
- **Cross-link cards/footers** on other pages still label the gutter service "Gutter Cleaning" (pre-Dec-16 wording) — site-wide rename to "Gutter Cleaning & Repair" is a separate pass.
- **Cleaning pair has no og:title/twitter:title meta tags at all** (pre-existing) — its `<title>` was updated; adding OG tags is a separate small fix.
- **Cleaning pair has no FAQ section** — see (a) above.
