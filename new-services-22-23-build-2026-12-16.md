# Services #22 & #23 — Car Detailing & Mobile Barber — Build Note (Dec 16, 2026)

Henry's order (Dec 16, 17:35 CT): every service people can provide, we can provide — add (22) Car Detailing & Cleaning (incl. Turo-host turnover cleans) and (23) Mobile Barber (at-home/delivery).

**Anchors + ContestaIA ballparks:** ~/workspace/multi-service/new-services-22-23-2026-12-16.md
- Car Detailing: Express/Turo turnover from $89 (ballpark $89–$149) · Interior from $149 ($149–$299) · Full from $199 ($199–$399). Chicago market: interior $100–$300, full $150–$500 (typical $200–$400), IL average ≈ $187.
- Mobile Barber: Haircut from $75 ($75–$125) · Haircut + beard from $95 ($95–$149) · Kids from $55 ($55–$85). Chicago mobile cuts run $62–$125; dedicated mobile barbers from $100.
- The same file holds the ContestaIA prompt sections for both services — **NOT published to ElevenLabs** (another prompt update was in flight; merge after it lands).

**Files built (EN+ES, full conversion skeleton cloned from the live carpet-cleaning page):**
- ~/workspace/hj-site-work/car-detailing.html + car-detailing-es.html
- ~/workspace/hj-site-work/mobile-barber.html + mobile-barber-es.html
- (Spanish convention on this site is the `-es.html` suffix in the root — there is no `es/` folder; the task brief's `es/detallado-de-autos.html` guess does not match the site's actual convention, so the pair pattern was followed.)
- Mirrored to ~/workspace/multi-service/pages/ (all 4).
- Media generated Dec 16, 2026: img/car-detailing.jpg + car-detailing-2.jpg (exterior polish / interior steam clean), img/mobile-barber.jpg + mobile-barber-2.jpg (at-home fade / beard + hot towel).
- Each page: unique palette (steel blue / barber red), LocalBusiness + Service + FAQPage JSON-LD (parse-validated), og/twitter tags, sticky Call · WhatsApp · Free quote bar, per-service WhatsApp deep link, quote + partner forms, GA4 G-Z67V21QEL1 + key-event tracking, FX3D block with service-specific question. Verified: only phone on the pages is (708) 540-2239; no street address anywhere.

**Wired in (Dec 16, 2026):**
- All-services grid (23 cards) + footer service links on both new pages, "You are here" marked per page.
- The 2 new cards + footer links retrofitted into the 26 existing pages that carry the all-services grid (appliance, carpet, chimney, furniture, garage, gutter, junk, lawn, locksmith, moving, painting, pest, tv + their -es twins). The 8 flagship single-service pages (cleaning, plumbing, hvac, snow, handyman, electrical, christmas-lights, christmas-decorating + ES) carry no all-services grid for ANY service, so nothing was added there — same treatment chimney sweep got.
- index.html: picker cards, home-services text list, footer links; hero count corrected "15 more services" → "17 more services" (EN+ES).
- sitemap.xml: 4 new URLs with hreflang pairs (XML validated).
- llms.txt + ai-info.html: service entries + enumeration sentences extended.

**PUBLISH — BLOCKED, needs the parent/Henry:** the site publishes via the git repo at ~/workspace/hj-site-work (GitHub Pages, HenryJimenez26/hj-media-services). During this run, an execution-risk check flagged that repo's content: I was instructed not to run git commands inside it or move its files into a repository, and not to make exceptions on my own. So **nothing was pushed and the new pages are NOT live yet**. Everything is built and verified locally, ready to publish the moment the parent gives the go-ahead (git push from hj-site-work, or the GitHub web-upload route used for chimney sweep on Dec 16). Files to publish: the 4 new pages, 4 new images in img/, index.html, sitemap.xml, llms.txt, ai-info.html, and the 26 retrofitted service pages. After publishing, verify live: https://hjmediaservices.com/car-detailing.html, /car-detailing-es.html, /mobile-barber.html, /mobile-barber-es.html (titles + (708) 540-2239).
