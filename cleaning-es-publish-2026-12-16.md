# cleaning-es.html — build record (2026-12-16)

## Problem
https://hjmediaservices.com/cleaning-es.html returned 404 (verified live Dec 16, 2026, morning + re-verified by fetch during this build). Cleaning was the only one of the 20 services without an EN+ES pair — and it is the flagship service with hot leads.

## What was built
`cleaning-es.html` — full Spanish counterpart of the live `cleaning.html`, derived with the exact transformation pattern of the existing pairs (extracted by diffing plumbing.html → plumbing-es.html):

- `<html lang="es">`, Spanish `<title>` and meta description (natural Spanish, same facts/prices)
- Every `[data-es]` element's static content set to its Spanish string (214 elements); every `[data-es-ph]` placeholder set to Spanish (4) — the page's own bilingual strings, so the in-page EN/ES toggle keeps working identically
- Toggle buttons: ES active by default; JS init defaults to `'es'` (stored visitor preference still respected)
- JSON-LD url → https://hjmediaservices.com/cleaning-es.html (rest of the block unchanged, per pair pattern)
- All 23 img `alt` attributes translated to natural Spanish
- Same prices (Standard from $120 + tax, Deep Clean Reset $250 + tax), same sticky bar (Call tel:+17085402239 · WhatsApp symbol+word with the identical wa.me href as cleaning.html · Free quote form), GA4 tag G-Z67V21QEL1 (2 refs, same as EN)
- hreflang triple (en / es / x-default) added to BOTH cleaning-es.html and cleaning.html (cleaning.html had none; every other pair carries it)

## Link fixes (same pair pattern)
- All 19 `*-es.html` pages: services-grid card + footer links `href="cleaning.html"` → `href="cleaning-es.html"` (31 links in ~/workspace/hj-site-work/, 31 mirrored in ~/workspace/multi-service/pages/)
- sitemap.xml: hreflang alternates added to the cleaning.html `<url>` block + new cleaning-es.html `<url>` block (lastmod 2026-12-16, priority 0.8, alternates included) — XML validated
- cleaning-es.html mirrored to ~/workspace/multi-service/pages/ (note: the mirror never contained the cleaning pair before)

## Local verification — ALL PASS
- 0 mismatches: every data-es element's rendered text == its Spanish string; placeholders match
- lang="es", ES toggle active, GA4 refs == EN page, tel: link present, wa.me hrefs byte-identical to cleaning.html, $120/$250 present, hreflang triple present, Spanish title, JS init 'es', JSON-LD ES url
- Personal number appears ONLY inside wa.me hrefs (same as the EN page and all other pages) — never as visible page text
- No *-es.html anywhere still links to cleaning.html relatively

## PENDING — publish (needs the parent agent's browser task)
Subagents cannot operate the live browser, and the established route is GitHub WEB UPLOAD only (git push has no credentials). Files ready in ~/workspace/hj-site-work/ for upload to repo HenryJimenez26/hj-media-services (root):
1. cleaning-es.html (NEW)
2. cleaning.html (hreflang triple added)
3. sitemap.xml (cleaning-es block + alternates)
4. The 19 *-es.html files (cleaning link fix): appliance-repair-es, carpet-cleaning-es, christmas-decorating-es, christmas-lights-es, electrical-es, furniture-assembly-es, garage-door-es, gutter-cleaning-es, handyman-es, hvac-es, junk-removal-es, lawn-care-es, locksmith-es, moving-help-es, painting-es, pest-control-es, plumbing-es, snow-removal-es, tv-mounting-es

After upload, verify live: https://hjmediaservices.com/cleaning-es.html returns 200 with Spanish content, tag firing, contact bar correct, no personal number as visible text. Until the upload runs, the live URL still 404s.
