# GA4 key events + Search Console sitemap — Dec 16, 2026

Goal: close the two visibility gaps from the Dec 16 GA4 read (property 569548163):
(A) sitemap never submitted in Search Console, only 1 page indexed;
(B) GA4 recorded ZERO key events — call/WhatsApp/form actions were invisible.

## B) CLICK TRACKING — DONE in working copies (publish still pending, see below)

One delegated tracking block added just before `</body>` on every page, using the
existing gtag (G-Z67V21QEL1). No layout, price, or visible-text changes.

Events fired:
- `call_click` — any click on an `a[href^="tel:+17085402239"]` link.
  Params: `link_text`, `page_path`.
- `whatsapp_click` — any click on an `a[href^="https://wa.me/"]` link.
  Params: `link_text`, `link_type` (`contact` for wa.me/<number> CTAs, `share`
  for wa.me/?text= share links), `page_path`.
- `form_submit` — any form submit (service pages: `quoteForm`, `jobForm`;
  homepage: `lead`). Params: `form_id`, `page_path`.

Implementation: capture-phase delegated listeners on `document`, so they fire
alongside each page's existing submit/click handlers without touching them.
JS syntax validated (node --check). Exactly one block per file.

Files changed (78 total):
- `~/workspace/hj-site-work/` — 40 files: index.html, cleaning.html, and all 38
  other service pages EN/ES (ai-info.html intentionally excluded: AI-crawler
  info page, no CTAs/forms).
- `~/workspace/multi-service/pages/` — the same 38 service pages (mirror).

⚠️ cleaning-es.html does NOT exist yet (sibling task building it). When it is
created, it must get the same tracking block before publish — copy the block
marked `<!-- GA4 key-event tracking: ... -->` from cleaning.html verbatim.

## PUBLISH — NEEDS THE LIVE BROWSER (parent agent)

Publish route is GitHub WEB UPLOAD only (git push has no credentials) — a
browser action, so it was NOT done by this subagent. Parent: upload the 40
changed files from `~/workspace/hj-site-work/` (index.html, cleaning.html +
38 service pages EN/ES) to the site repo, then verify live:
- View-source on https://hjmediaservices.com/ and /cleaning.html shows the
  `GA4 key-event tracking` block.
- Click a Call button, a WhatsApp button, and submit a quote form on the live
  site, then check GA4 → Reports → Realtime (or Admin → DebugView) for
  `call_click`, `whatsapp_click`, `form_submit` arriving.

## A) SEARCH CONSOLE — NEEDS THE LIVE BROWSER (parent agent)

Not done by this subagent (browser-only). Sitemap verified ready:
`~/workspace/hj-site-work/sitemap.xml` = 41 URLs, live at
https://hjmediaservices.com/sitemap.xml.
Parent steps (business Google account henryjimenez2618@gmail.com):
1. Search Console → property sc-domain:hjmediaservices.com → Sitemaps →
   submit `sitemap.xml` → confirm status "Success".
2. URL Inspection → Request Indexing (respect the daily quota, ~10/day) for,
   in priority order: /, /cleaning.html, /plumbing.html, /moving-help.html,
   /locksmith.html, and /cleaning-es.html ONLY once that page is live.

## GA4 KEY EVENTS — exact remaining step (after events first fire)

GA4 only lets you mark an event as a Key Event after it exists in the property.
Once the published site has produced at least one of each event (allow up to
24–48h for them to appear in standard reports; Realtime shows them in minutes):
GA4 → Admin (property 569548163) → Data display → Events → find `call_click`,
`whatsapp_click`, `form_submit` → toggle the star in the "Mark as key event"
column for each. (Admin → Settings route in the new UI: Admin → Data display →
Key events → "New key event" also works once the event name is known.)
Until this toggle is done, the events are recorded but not counted as
conversions/key events.

## State summary
- Tracking code: DONE in both working copies, validated.
- Publish via GitHub web upload: PENDING (parent, browser).
- Live verification + Realtime check: PENDING (after publish).
- Sitemap submit + Request Indexing: PENDING (parent, browser).
- Mark as Key Events in GA4 Admin: PENDING (only possible after first events fire).
