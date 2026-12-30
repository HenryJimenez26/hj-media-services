# ContestaIA Demo Page — Build Note (2026-12-30)

**Pages built:** `contestaia-demo.html` (EN) + `contestaia-demo-es.html` (ES) in `~/workspace/hj-site-work/`, mirrored to `~/workspace/multi-service/pages/` (pages + media).

**What it is:** "Hear ContestaIA Answer" — the demo asset for the Dec 30 demo campaign (Henry's order: every prospect gets an email with a demo matched to their type of company). Built on the ai-receptionist-cost.html pattern (same CSS, royal-blue `#hj-indiv` identity, GA4 G-Z67V21QEL1, hreflang EN/ES/x-default, LocalBusiness + Service + FAQPage JSON-LD, only (708) 540-2239 shown, sticky Call/WhatsApp/Free demo bar).

**Sections:** hero (demo-is-the-trial wedge) · ticker · #general — flagship ContestaIA concept with the flagship avatar video · #dental — the Dental Demo agent (agent_9de24a114fb7d1244df186c7fd): what a patient caller hears (appointment requests, insurance basics never promised, no medical advice, urgent symptoms routed to office/911, hot-lead flag, post-call summary fields) + BAA-signed / HIPAA-ready SOC 2 block + FrontButler counter-line · #contractor — the Contractor Demo agent (agent_b8129f3adef17eabd4ccfca051): what a job caller hears (full intake, qualification questions, ballpark on the call, exact quote by email, hot-lead push) + Close-the-Loop points · #request — demo request form (same WhatsApp pattern as the cost page) · FAQ · footer.

**Media — existing assets only, zero credits burned:** the flagship avatar masters from `~/workspace/goals/contestaia-ai-receptionist-business/hidden_files/contestaia-avatar-batch1-2026-12-28/` (EN master + ES master, WhatsApp-sized encodes for web weight) copied to `img/contestaia-demo-en.mp4` / `img/contestaia-demo-es.mp4` with `cover-avatar-en.jpg` / `cover-avatar-es.jpg` as posters (`img/contestaia-demo-en.jpg` / `-es.jpg`). Nothing new was generated; no Retell/ElevenLabs credits were touched — the two demo agents were built once in Retell on Dec 30 and are reused for every prospect.

**Demo link strategy (used by the campaign batches):**
- Dental/medical prospects → `https://hjmediaservices.com/contestaia-demo.html#dental`
- Contractor / home-services prospects → `https://hjmediaservices.com/contestaia-demo.html#contractor`
- Everyone else → `https://hjmediaservices.com/contestaia-demo.html#general`
- Spanish-language businesses → same anchors on `contestaia-demo-es.html`
Anchors work (sections carry the ids; scroll-margin added for the fixed header), so one page serves all verticals — no per-prospect or per-vertical pages needed.

**Wiring done:** `sitemap.xml` (both URLs, lastmod 2026-12-30, priority 0.9/0.8, hreflang alternates) · `llms.txt` (demo entry right after the cost-comparison line) · `ai-info.html` (demo row after the cost-comparison row). All mirrored to `~/workspace/multi-service/pages/`.

**Publish status: BUILT, NOT LIVE.** Same GitHub publish queue as ai-receptionist-cost.html and services #26–#39 (still pending); the live URLs return 404 until that queue publishes. The BAA prerequisite noted on the cost page is now satisfied — the Retell BAA was signed Dec 30, 2026 (`retell-baa-signed-2026-12-30.pdf`), so the page's "BAA signed" line rests on a signed agreement.
