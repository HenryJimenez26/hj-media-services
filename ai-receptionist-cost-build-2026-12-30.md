# AI Receptionist Cost Comparison — Build Note (2026-12-30)

**Pages built:** `ai-receptionist-cost.html` (EN) + `ai-receptionist-cost-es.html` (ES) in `~/workspace/hj-site-work/`, mirrored to `~/workspace/multi-service/pages/`.

**What it is:** The comparison page from the ContestaIA beat-them strategy (§3.4): "What an AI receptionist really costs" — ContestaIA vs Nextiva XBert vs Always Responding, built from the competitors' own published pricing (checked Dec 2026):
- XBert Premium: $100/mo incl. 100 conversations, then $0.99/conv → ~$298/mo at 300, ~$496 at 500; annual plan billed monthly; self-serve setup (up to 3 guided hours on Premium).
- Always Responding: 14-day trial, card required; plans from $299/mo (their own ad, Dec 29, 2026).
- ContestaIA: $500 setup + $99/mo flat, never metered (fair-use band 500 min/mo, $0.15/min itemized overage), no annual contract, answers on the client's existing number, bilingual EN/ES installed by a local owner, live in 48 hours or the setup fee is waived, first-10 founder lock ($99/mo × 12 months in writing).

**Sections:** hero (wedge line) · free-demo request form (no card, demo is the trial) · meter-math tiles · full comparison table · what the $500 setup buys (named deliverables) + dental/medical compliance block (HIPAA-ready, SOC 2-certified voice infrastructure; BAA available) · price cards · FAQ (visible + FAQPage JSON-LD) · footer + sticky Call/WhatsApp/Free demo bar. LocalBusiness + Service JSON-LD, GA4 G-Z67V21QEL1, hreflang EN/ES/x-default, per-page identity = royal blue (brand palette) via `#hj-indiv` override, only (708) 540-2239 shown.

**Wiring done:** `sitemap.xml` (both URLs, lastmod 2026-12-30, priority 0.9/0.8, hreflang alternates) · `llms.txt` (entry under Marketing and AI services, right after the ContestaIA line) · `ai-info.html` (comparison row added after the ContestaIA price-table row).

**Publish status: BUILT, NOT LIVE.** Publishing runs through the same GitHub queue as services #26–#39 (still pending); the live URLs https://hjmediaservices.com/ai-receptionist-cost.html and -es return 404 until that queue publishes. NOTE: before this page goes live, the Retell BAA self-sign (strategy §3.2) should be completed so the "BAA available" line rests on a signed BAA in our own workspace.


**Correction addendum (Dec 30, 2026, global sweep):** Always Responding's real tiers ($79/100 calls, $149/300, $299/600) replaced the wrong "$299 entry" everywhere on the page (hero, tiles, both tables, FAQ + JSON-LD, meta/OG, llms.txt, ai-info.html). Rosie and ElevenLabs Reception columns added at equal 300-call volume (Rosie $149 with the $49-plan rebuttal; ElevenLabs $151–199, no HIPAA). Smith.ai free-plan reference retired (closed to new signups Dec 3, 2026; entry now $50/25 calls). "Cheapest/lowest" language: none existed; the approved claim "flat $99, full-featured, installed for you" is now the hero chip. Close-the-Loop bundle block added (review requests + deposit payment link + outbound reminders/follow-ups). FrontButler counter-line added to the dental/medical block. Page remains BUILT, queued — not live.
