# WhatsApp Contact Path Verification — hjmediaservices.com
Date: Wed Dec 16, 2026 (CT) · Task: verify WhatsApp path end-to-end per Henry's Dec 16 decision

## Henry's decision (Dec 16, voice call)
KEEP the WhatsApp button linking to wa.me/17736682808 — customers text him there ("They only have to text me... make sure we do sales"). Do NOT remove or repoint. The number must never appear as VISIBLE TEXT on any page (href only).

## 1) Working-copy sweep (~/workspace/hj-site-work/*.html — 41 files)
- **index.html:** 6 WhatsApp CTAs, all `https://wa.me/17736682808`. ✅
- **39 service pages (20 EN + 19 ES):** each carries exactly 2 CTAs to `wa.me/17736682808` — one in-page quote CTA with a prefilled message ("Hi HJ Media, I need … please send my free quote") and one in the sticky bar. ✅ Consistent on every page.
- **No page anywhere uses a different wa.me number.** Zero mismatches, zero missing CTAs on customer-facing pages.
- **ai-info.html:** no WhatsApp CTA and no contact bar (AI-crawler info page by design) — noted, not a customer surface.
- **Share links:** 38 service pages also carry a `wa.me/?text=…` "Share on WhatsApp" link — share-intent only, embeds NO number; not a customer chat path. cleaning.html lacks the share link (cosmetic only; its chat CTA is present and correct).

## 2) Visible-text rule
- Personal number checked in raw and formatted forms (7736682808, 773-668-2808, (773) 668-2808, 668-2808, etc.) against tag-stripped page text of all 41 files: **appears NOWHERE as visible text.** ✅
- The only number shown as visible text sitewide is the ContestaIA line (708) 540-2239. ✅
- All `tel:` hrefs sitewide are `tel:+17085402239` only — no other tel number exists in any file. ✅

## 3) Sticky contact bar (Call · WhatsApp · Free quote)
- Present in all 40 customer-facing files (index + 39 service pages): Call → `tel:+17085402239`, WhatsApp → `https://wa.me/17736682808`, Free quote → on-page form anchor (#request / #quote). ✅

## 4) Live spot checks (fresh crawls, Dec 16 ~07:49–07:53 CT)
- Homepage, plumbing.html, hvac-es.html fetched live: visible text shows only (708) 540-2239; WhatsApp CTAs present and described ("message us on WhatsApp", "opens WhatsApp with your quote request already written"). ✅ Matches working copies.

## 5) wa.me link resolution
- Direct fetch of wa.me was blocked by the fetch tool's domain policy, so the redirect could not be machine-verified in this pass. The href uses the canonical `wa.me/<full international number>` format, identical on all 40 pages, and Henry himself confirmed on the Dec 16 call that customers reach him by texting that number — the path is live by his own report.

## Fixes / republishing
- **None.** No broken, different, or missing WhatsApp href was found on any customer-facing page. No files changed; nothing to republish via GitHub web upload.

## ⚠️ Gap found OUTSIDE WhatsApp scope (flagged, not fixed — task rule: no other site changes)
- **cleaning-es.html is missing:** no working copy exists and https://hjmediaservices.com/cleaning-es.html returns **404** live. All other 19 services have EN+ES pairs; cleaning is EN-only right now. Parent to schedule the ES cleaning page build + publish separately.
