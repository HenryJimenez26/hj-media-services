# Conversion + First-in-Search Benchmark — HJ Media & Services
**Date:** 2026-12-16 · **Scope:** 20 service pages EN+ES, hjmediaservices.com, Chicago metro, broker model · **Budget rule:** $0 only (money-hold) · **Method:** our pages audited from `~/workspace/hj-site-work/` (cleaning.html = Henry-approved standard); external data from published studies, cited inline. Figures marked ⚠️ are vendor/agency data — directionally useful, not independently verified by us.

---

## PART 1 — CONVERSION DATA: what top-converting local service pages do

### The benchmark numbers
- Dedicated service landing pages convert paid/search traffic at **5–15%**; a general homepage converts the same traffic at **1–3%** (OnPurpose Media home-services research, via PipelineOn; Replo data shows the same 2–5× lift). Our architecture (one page per service) is already the winning architecture.
- Trade-level click→lead rates (LocaliQ 2025 Search Advertising Benchmarks, Apr 2024–Mar 2025): **Cleaning/maid 17.65%** (best in home services), Handyman 13.45%, Painting 10.80%, Electricians 9.08%, Plumbing 7.63%, HVAC 6.56%, all home services 7.33%. Cleaning being our #1 traffic page (54 of 163 GA4 views, Dec 13–16) aligns with it being the highest-converting trade in the industry.
- **Mobile converts 2.35× desktop** on contractor pages: 13.8% mobile vs 5.9% desktop (99 Calls, 578-variant analysis of its A/B test program, 2026). Phone-first is not a preference; it is where the money is.
- Adding **one clear call-to-action button** where none existed was worth ≈ **+1.7 percentage points** of conversion (≈+1.9 mobile) in 99 Calls' 537 controlled A/B tests (Mar–Jun 2026, 94 contractor sites, ~106K visitors; pooled baseline ≈9.3–9.8%). Note their counter-finding: rewrites of already-decent pages won only 38% of tests — change one thing at a time and measure.
- Pages with **3+ equal-weight CTAs convert below 3%** (Web Pinnacles, 200+ contractor site audits ⚠️). One dominant CTA; secondary options visually quieter.
- Speed: Google's "good" thresholds — **LCP ≤2.5s, INP ≤200ms, CLS ≤0.1**. In one audit, **75% of 235 home-service pages were slow**, mostly oversized images/video ⚠️ (The Overcome Media). Pages loading >3s on mobile lose a meaningful share of visitors before the headline renders.
- Reviews decide the click: **97% of consumers read reviews** for local businesses; **31% will only use a business rated 4.5★+** (up from 17% a year earlier); **47% won't use a business with fewer than 20 reviews**; 74% only weigh reviews from the last 3 months (BrightLocal Local Consumer Review Survey 2026, 1,002 US adults, Feb 2026). **80% are likely to use a business that responds to ALL its reviews** vs 45–47% for selective responders; 42% are unlikely to use one that never replies (BrightLocal 2026).
- **97.6% of home-services searches show the local map pack** (WebFX, May 2026 ⚠️) — the pack, not the blue links, is the front door.

### The winning page structure (what the data supports)
1. **Hero = service + city + benefit, above the fold**, headline matching what the visitor searched ("House Cleaning in Chicago — from $120, book in 2 minutes"), one real crew/job photo.
2. **Tap-to-call in the first screen** + sticky call bar through the whole scroll (mobile).
3. **3–5 real proof items high on the page:** Google rating + review count, licensed/insured, years/jobs done, real before/after photos.
4. **Price anchor visible early** (winners publish "from" prices; hidden pricing is a top objection).
5. **Short form (name, phone, what they need)** as the quiet second option — never competing with the call button.
6. **FAQ block answering the top 4–6 objections** (price, timing, guarantee, payment, area, who shows up) — doubles as AI-citation material (Part 2c).
7. **Guarantee + response-time promise stated in words** ("we answer 24/7", "quote in writing before work starts").
8. **Service-area named in text** (cities/suburbs listed), not a heavy map widget.

### Our pages: HAVE vs MISSING (audited Dec 16, cleaning/plumbing/hvac/index)
| Element | Status |
|---|---|
| One dedicated page per service, EN+ES | ✅ HAVE — matches the #1 local-organic factor (Whitespark: "dedicated page for each service") |
| Sticky Call · WhatsApp · Free-quote bar; tel: links (8/page) | ✅ HAVE |
| Click tracking (call_click / whatsapp_click / form_submit) | ✅ HAVE (code added Dec 16; publish in flight) |
| Published "from" prices + flat dispatch fees | ✅ HAVE |
| Second-person, customer-talking copy ("your" ×32–56/page), local naming (Chicago ×8–22) | ✅ HAVE |
| 24/7 answered-by-ContestaIA angle (24/7 ×6–13/page) | ✅ HAVE — a differentiator most competitors can't claim |
| Before/after proof (cleaning) | ✅ HAVE on cleaning; ❌ absent on plumbing/HVAC |
| FAQPage schema | ⚠️ PARTIAL — plumbing has it; cleaning + index do not |
| **Reviews / star rating on page** | ❌ **MISSING — zero review content, zero AggregateRating on every page audited. This is the single biggest conversion gap: the #1 trust element in every dataset above.** (Root cause: zero completed jobs → zero reviews yet. The ask-for-review step is already in the broker satisfaction protocol; the first jobs must feed it.) |
| **Guarantee language** | ❌ MISSING on cleaning/plumbing ("guarantee" ×0) — the broker model HAS a satisfaction mechanism (provider paid only after client approval) but the pages don't say it |
| **Response-time promise in minutes** | ❌ MISSING ("minutes"/"response" ×0) — we answer 24/7 by AI but never promise a callback/quote speed |
| Licensed/insured trust line | ⚠️ PARTIAL — strong on plumbing (×24/×22), absent on cleaning (×0) |
| Same-day language | ⚠️ PARTIAL — plumbing only |
| Page weight | ⚠️ Cleaning HTML alone is 78KB; images are WebP + lazy-loaded (good), but LCP on cellular is unverified — measure before adding any heavier 3D/FX |
| Headline formula | ⚠️ Mixed — H1s are emotional ("You see exactly how we clean…") rather than service+city+benefit; the service+city lives in the title tag instead. Winners put both in the H1. |

---

## PART 2 — FIRST-IN-SEARCH PLAN

Reality check first: "first everywhere" is won surface by surface. Proximity (Whitespark factor #2) can't be edited — a searcher in Oak Lawn will see Oak Lawn businesses first. What CAN be won: every service × every suburb where we hold complete, reviewed, cited presence. The plan below is sequenced by leverage, all $0.

### (a) Google — local pack / Maps + organic
Whitespark Local Search Ranking Factors 2026 (47 experts, 187 factors, published Nov 6, 2025 — expert consensus, not Google's spec). Local Pack weights: **GBP signals 32%, reviews 20%**, links 8%, citations 6%. Local Organic weights: **on-page 33%, links 24%**, GBP 7%. Top pack factors in order: 1) primary GBP category, 2) proximity, 3) keywords in business name, 4) address in city searched, 5) open at time of search, 6) high rating, 8) additional categories, 9) review quantity with text.
Localo's check of 16,098 real profiles against the survey (2026): profiles with **201–500 reviews rank top-3 73% of the time vs 39.3% at 1–5 reviews**; **6 additional categories → top-3 69.1% vs 47.9% with none**; full profile completeness (verified, website, description, extra categories, 10+ reviews, 10+ photos, 10+ citations, social link) → top-3 72.6% vs 58.5% baseline; **photo quantity was underrated (+25.4pp spread)**.
Our state: GBP verification case pending (document route). Until verified, pack ranking is capped — verification is the unlock for everything in this section.
Actions: correct primary category per profile + add ALL applicable additional categories (we have 20 services); set hours to 24/7 (factor #5 — true for us via ContestaIA); upload 10+ real photos per profile and keep adding; GBP description + services list with prices; weekly Google Posts (free); Q&A seeded with our own FAQs; review engine from Part 1 (every satisfied client asked — already protocol); respond to 100% of reviews within 24h (80%-likely-to-use stat above); dedicated service pages already satisfy organic factor #1; each GBP service links to its own page, not the homepage.

### (b) Bing
Bing Places for Business (free) is the GBP equivalent and feeds Bing search + Copilot answers. Claim/sync the listing, mirror categories/photos/hours exactly (NAP consistency also feeds AI corroboration, Part 2c). Submit the site in Bing Webmaster Tools (free; sitemap.xml import from Google Search Console in one click). Lower volume than Google but near-zero effort and it powers a large share of AI-assistant lookups.

### (c) AI answers (ChatGPT / Claude / Gemini / Google AI Overviews)
This is now a primary surface: **45% of US consumers used AI tools to find a local business in the past year, up from 6%** (BrightLocal 2026). Local Falcon found AI Overviews on **40.2% of local queries** tested (2025). Whitespark 2026 added an AI factor group: **on-page 24%, reviews 16%, citations 13%, links 13%, GBP 12%**.
Where AI gets local facts (Yext study, Oct 2025, 6.8M citations): **business websites 44%, listings/directories 42%** — 86% of citations come from sources the business controls. Per engine: ChatGPT leans on the wider web + **Yelp** (Yelp data licensed to OpenAI; Yelp appeared in ~96% of business-card runs in one Aug 2026 test ⚠️ single-tester); Google AI features lean on GBP + index; Perplexity leans Reddit/YouTube/Yelp. BrightLocal's AI study (200K prompts, Sep 2026): Maps named a business in 66% of searches vs 32–38% for AI surfaces, and ChatGPT's picks overlapped only ~19–20% with Google's — **AI visibility is a separate contest from Maps visibility and must be worked separately.**
Our state: llms.txt + ai-info.html live, robots.txt allows all crawlers (verified Dec 16 — no AI bot blocked), FAQ/price facts published in extractable form. Gaps: (1) llms.txt states "Founded December 2026" — keep every factual claim in GEO files exact, AIs repeat them; (2) Yelp profile (claimed, verification pending) is disproportionately important for ChatGPT — finish it; (3) FAQPage schema missing on most pages — add it so facts lift cleanly; (4) the David Roberts tactic already in our plan: "best/top" listicle YouTube videos (6–8 min, exact-search titles, full list in description) get cited by AI Overviews even at low view counts — produce the Chicago home-services listicles on Henry Deals; (5) corroboration: the same name/phone/prices must match across site, GBP, Yelp, Bing, Nextdoor — AIs cross-check before recommending; any mismatch (e.g., the WhatsApp number path) must never surface as a conflicting *visible* phone number.

### (d) Directories & platforms
Already claimed/submitted: Yelp (verification pending), Nextdoor (verified, posting), Bark, HomeGuide, Thumbtack (profile complete, not in search), Foursquare, Superpages/DexKnows/YellowPages (Thryv), Linktree. Remaining $0: **Bing Places, Apple Business Connect** (redo after EIN — Apple feeds Siri/Apple Maps and is a corroboration source for AI), BBB free listing, Chamber/local Elmwood Park + Chicago directories, trade-specific free listings. Rule: every directory carries the same NAP — HJ Media & Services LLC · (708) 540-2239 · hjmediaservices.com — plus the service-page link for its trade, never the homepage alone.

### TOP 10 highest-leverage $0 actions (in order)
1. **Close the GBP verification** (document case in flight; re-verify the moment it clears) — unlocks the pack, the biggest surface (97.6% of searches).
2. **GBP completeness pass the day it verifies:** primary + all additional categories, 24/7 hours, 10+ photos, services with prices, description, social links — the +14–21pp completeness/category effects above.
3. **Review engine ON from job #1:** every satisfied client gets the Google review ask (text/email — 40% prefer email per BrightLocal) + before/after photo; respond to every review ≤24h. Target: first 20 reviews (47% of consumers won't use a business under 20).
4. **Put the guarantee + response promise on every page** (no price change): "Your pro is paid only after you approve the finished work" + "answered 24/7 — quote in writing before any work starts."
5. **Add FAQPage schema + a 4–6 question objection FAQ to cleaning and every page missing it** — feeds Google rich results AND AI extraction.
6. **H1 fix:** service + city + benefit in the H1 on all 20 services (keep the emotional line as the sub-headline).
7. **Finish Yelp verification + complete the profile** (ChatGPT's top local source) and **claim Bing Places + Bing Webmaster Tools** the same day.
8. **Licensed/insured line on every page** (it exists on plumbing; cleaning has none) + before/after galleries rolled out beyond cleaning as jobs complete.
9. **Weekly GBP posts + Q&A seeding** (free, keeps the profile "active" and answers objections in Google's own surface).
10. **Produce the first Roberts-style listicle video** ("Best House Cleaning Services in Chicago & Suburbs") on Henry Deals YouTube with the full list + links in the description — the AI-Overview citation play; repeat per top service (cleaning → plumbing → HVAC).

---

## PART 3 — RELATIONSHIP / CONVERSATION LAYER: pages that talk to the visitor

What winners do that makes a page feel like a person talking, not a brochure (patterns verified across the sources above + our audit):

1. **Second person, present tense, their problem first.** Our pages already do this well ("your" ×32–56; H1s open on the customer's moment: "A leak never waits"). Keep it; extend it into every section header (header = the customer's sentence, not our feature).
2. **Name the fear, then remove it.** Home services = a stranger in your house. Winning copy names it and answers it: who shows up (vetted, insured local pro), what it costs before work starts (written quote), what if it's wrong (paid only after you approve). Our broker model HAS all three answers — the pages just don't say the third one yet (Part 1 gap).
3. **A human is reachable, provably.** "Answered 24/7 in English and Spanish" is already our strongest relationship line — most competitors show a form. Add the proof loop: ContestaIA answers, a human (Henry) owns the job. One named human + one phone number everywhere builds more trust than any badge.
4. **Response-time promises create the relationship before contact.** Winners promise a speed ("we reply within minutes", "quote today"). We can honestly promise: instant answer 24/7 (ContestaIA) + written quote before booking. Add it verbatim to every hero.
5. **Local proof, not stock proof.** Real before/after photos, suburb names in text (our pages name Chicago/suburbs; go one level deeper per page: the actual suburbs served, listed). Localo's data says GBP photo quantity alone carries a +25pp spread — photos are relationship AND ranking.
6. **Reviews answered like conversations.** 80% likely-to-use for businesses answering ALL reviews (BrightLocal 2026) — the reply IS the marketing: future customers read the owner's voice. Protocol: reply ≤24h, personal, never templated (50% are put off by generic replies).
7. **Ask for the review like a person.** 96% of consumers are open to writing one; only 29% did last year — the gap is simply not being asked, at the right moment (job approved, photos sent, satisfaction confirmed — exactly our protocol's sequence). Email is the preferred ask format (40%).
8. **Companies get talked to too.** Our B2B surfaces (partner pages, ContestaIA, websites service) should mirror the same pattern: their problem first (missed calls = missed money — the homepage H1 already does this), written terms, one human to call. The partner-pack already speaks this way; keep the website's digital-services pages at the same standard.

### Adoption rule
None of the above changes a price. Every item is copy, schema, photos, or process — all $0, all inside the money-hold.

---

## Sources
- 99 Calls — Landing Page Conversion for Local Service Businesses (537 A/B tests, 2026): https://99calls.com/blog/how-to-optimize-conversion-for-your-local-service-businesss-landing-page
- PipelineOn — Contractor Landing Page Tips (OnPurpose Media / Unbounce figures ⚠️): https://pipelineon.com/blog/contractor-landing-page-tips/
- The Overcome Media — Contractor Website Statistics (LocaliQ 2025 benchmarks, WebFX pack figure ⚠️): https://theovercomemedia.com/knowledge-base/contractor-website-statistics/
- Web Pinnacles — Why Home Service Websites Don't Convert (200+ audits ⚠️): https://webpinnacles.com/resources/low-converting-home-service-websites/
- Whitespark Local Search Ranking Factors 2026 via Localo data check (16,098 profiles): https://localo.com/blog/whitespark-localo-data
- Whitespark 2026 factor weights summary: https://areaserp.com/learn/google-local-algorithm-and-ranking-factors/
- BrightLocal Local Consumer Review Survey 2026 (via summaries; 1,002 US adults): https://www.companieshistory.com/reputation-management-statistics/
- BrightLocal Local Consumer Review Survey 2025: https://www.brightlocal.com/research/local-consumer-review-survey-2025/
- StayCitable — Local Business AEO (BrightLocal AI study, Local Falcon AIO figure): https://www.staycitable.com/blog/local-business-aeo
- SwiftBiz — What Sources Do ChatGPT, Perplexity and AI Overviews Cite? (Ahrefs/Profound/Semrush/Yext study comparison): https://www.swiftbiz.ai/blog/what-sources-does-chatgpt-cite
- Getfluence — Local businesses: the sources AI cites (Yext 6.8M-citation study, SOCi index): https://www.getfluence.com/seo-geo-news/local-businesses-sources-ai-assistants-cite
- Our own audit: GA4 Dec 13–16 (cleaning = 54/163 views) + page-source audit of cleaning/plumbing/hvac/index, 2026-12-16.

⚠️ = vendor/agency-published data; treat exact percentages as indicative, the direction (mobile-first, one CTA, reviews, completeness) is consistent across every independent source.
