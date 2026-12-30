# Design Data Spec — HJ Media & Services Homepage
**Date:** 2026-12-16 · **Prepared for:** Henry's order — "check colors/design against DATA and the team; make the site grab much more attention; make the 3D read stronger."
**Scope:** hjmediaservices.com homepage only. Spec only — no site files were edited.
**Current palette (verified from `~/workspace/hj-site-work/index.html`):** background `#0c0a08` / `#171208` (warm near-black), gold accent `#d8b26a`, cream text `#f2e9d8` / `#e8dfc9`, muted tan `#b8ab93`. FX3D tilt/parallax hero + video montage.

**How to read the evidence grades:** **[A]** peer-reviewed or large-n study · **[B]** named practitioner A/B test / large dataset analysis · **[C]** brand's own published guidelines or live site (fact about the winner, not proof it converts) · **[CALC]** contrast ratios computed by me with the WCAG 2.1 luminance formula · **[UNVERIFIED]** could not be confirmed — flagged, never load-bearing.

---

## 1. COLOR EVIDENCE — what the data actually says

### 1.1 There is no magic CTA color. CONTRAST is the variable that wins.
This is the single most replicated finding in the CTA literature, and it overturns the "red button" folklore:

- The famous HubSpot-published test (red beat green by **21%**) is routinely misread: the page's dominant scheme was already green, so the green button visually disappeared; red won because it was the only warm, contrasting element (Von Restorff / isolation effect). A replication across **89 stores** (Build Grow Scale analysis of 2,847 A/B tests) found red beat green in only 38% of stores, green beat red in 35%, no difference in 27% — **the predictor of the winner was the contrast ratio against surrounding elements, not the hue**. Contrast ratio impacted conversions **3.2× more than the specific color choice**; brand-consistent colors outperformed "high-converting" colors by 18% in repeat segments. **[B]** — buildgrowscale.com/color-psychology-conversion-rates
- The WiderFunnel "Big Orange Button" test: bright orange CTA on a cooler, muted layout produced a **32.5% conversion lift** — attributed to contrast *plus* generous thumb-friendly size, not orange alone. **[B]** — via marketingscoop.com/marketing/landing-page-design
- Contrast-ratio dose-response (Build Grow Scale, 234 product pages): under 3:1 → **−22%** conversion vs baseline; 4.5:1–6:1 = baseline; **6:1–8:1 → +17%**; over 8:1 → +13%. Practical target: **CTA contrast in the 6:1–8:1 band, never below 4.5:1.** **[B]**
- Warm CTAs do have real support *in e-commerce contexts*: a 2026 replication across 14 mid-sized e-commerce brands / 38,000 sessions found red CTAs held a 19–23% advantage over green on light backgrounds, and orange CTAs averaged slightly ahead of green/blue (Amra and Elma 2026, via verlua.com). **[B, weaker — secondary citation chain, and light-background e-commerce, not dark service pages.]** Treat as directional only.
- First impressions: up to ~90% of snap judgments about a product involve color (Singh 2006, via multiple secondary sources). **[B/C — the underlying stat is widely cited but its source paper is thin; the WhyWeProject source-check found the paper itself doesn't support the famous 62–90% figure. Directional only.]**

**Implication for HJ Media:** our gold `#d8b26a` on near-black `#0c0a08` computes to **≈9.8:1** [CALC] — already inside/above the winning band. The color is not the problem. What the data says to fix is (a) making the CTA the *single* isolated warm element (isolation effect), and (b) CTA size/tap area. **Do not chase a hue change; chase isolation, size, and repetition of one CTA.**

### 1.2 Trust color: blue has the best (still modest) evidence; black signals reliability/premium
- Su, Cui & Walsh, "Trustworthy Blue or Untrustworthy Red" (three studies, implicit + explicit): **blue consistently increased trust more than red**; ~half of the top-500 global brand logos include blue. **[A]** — researchgate.net/publication/334550253
- Hallock Colour Assignment survey (n=232, 2003): blue was the top association for **trust (34%), security (28%), reliability (43%)** — ahead of white and green. **[B — small, old, mostly-US sample.]**
- Labrecque & Milne (2012): blue raises perceived **competence**. Cyr, Head & Larios (2010): what drove website trust was how *appealing* the overall scheme was, varying by culture. **[A]**
- Honest counterweight: Elliot (2015) review calls color-and-behavior research early-stage; no published field test shows repainting a site blue increases real-world trust or sales (thewhyweproject.com). **[A]** Blue is a *category convention and a mild positive cue*, not a conversion lever by itself. Clear prices, a real phone number, and a working page do more.
- Black's associations (Jonauskaite et al. 2020, 4,598 people, 30 nations): black carried sadness/fear associations in emotion tasks, but in Hallock's data black was **second for "reliability"** — consistent with black+gold reading as premium/established rather than warm. **[A/B]**

**Implication:** HJ Media's black+gold reads *premium and reliable* but not *warm or neighborly* — the exact axis where Angi (coral) and Taskrabbit (green) differentiate. The evidence-backed, low-risk move is to **borrow a trust-blue as a secondary/supporting accent** (badges, trust strip, "licensed & insured" chips, link color) while keeping gold as the action color — not to rebrand blue.

### 1.3 Dark vs light hero: no universal winner; light wins on trust-heavy reading, dark can win on focused single-action pages
- Peer-reviewed synthesis (nbm4.com, reviewing ergonomics/eye-tracking/NeuroIS literature): **no peer-reviewed study establishes a universal conversion winner.** Light themes hold a consistent ergonomic and *trust* advantage in high-information, comparison-heavy funnels; dark themes convert competitively or better only when they match category norms or premium positioning. Users often *prefer* dark aesthetically while performing *worse* on reading/search tasks in it (preference–performance dissociation). The same synthesis found **40.9% of CSS color pairings on the top-500 domains fail WCAG AA contrast** — contrast failure is a bigger barrier than polarity. **[A]**
- Practitioner counterexamples where dark won: Search Engine Land's 50/50 paid-traffic test (industrial B2B SaaS) — light got +16.6% CTR but **42% fewer total conversions** than dark (small n: 30 conversions total — weak). **[B, low n]** A 294,478-interaction blog dataset: dark mode 12.5% vs light 11.1% conversion (p=0.035) — a blog, not a service funnel. **[B, off-category]** WP in EU hosting test: dark variant +34% conversion rate, −27% CPA (confounded — headline changed with theme). **[B, confounded]**
- Category fact: **every** national home-services winner in §2 uses a **light** hero. That is the category norm the synthesis says dark must overcome.

**Implication:** keeping the dark hero is defensible *only* as a premium differentiator with (a) cream text at very high contrast (ours is ≈16:1 [CALC] — good), (b) a light, trust-dense section immediately below the fold (reviews, prices, guarantees) to recover the light-theme trust advantage, and (c) zero low-contrast tan-on-black body text. Our muted `#b8ab93` on `#0c0a08` computes to ≈6.4:1 [CALC] — passes AA for normal text but is the weakest link; don't go dimmer anywhere.

### 1.4 Home-services-specific conversion evidence (what actually books jobs)
From contractor-page audits and home-service marketing practitioners:
- **Phone-first beats form-first:** across 200+ audited contractor pages, a phone-number CTA above the fold converted **3–5× better** than "Get a Quote" form CTAs (housecallseo.com). **[B — single-practitioner audit, but consistent across all three sources below.]**
- Mobile is the funnel: **70%+ of home-service traffic is mobile**; the number must be a tap-to-call button in a sticky header, ≥18px, whole button tappable (leadhorizonmarketing.com).
- Hero must answer in <3–5 seconds: *what you do, where, how fast* — headline formula "[Service] in [Area]: [speed/trust promise]", one primary CTA, trust strip (stars, review count, license) directly under it (leadhorizonmarketing.com; turnkeyweb.org; housecallseo.com).
- Two equal-weight CTAs split attention and cut conversion (housecallseo: "two CTAs cut conversion roughly in half"; turnkeyweb: one primary CTA repeated in header/mid/footer). **[B]**
- Speed: bounce rises ~32% going from 1s→3s load; target <2s (housecallseo, consistent with Google's published mobile benchmarks). **[B]**
- Real photos of real crews/jobs outperform stock; services grid with **price ranges** is a standard winner section (leadhorizonmarketing.com). Homepage baseline conversion for home services ≈1.5–2.5%; service-specific pages 6–12% (housecallseo). **[B]**

**Implication:** HJ Media's biggest attention/conversion gaps are probably *not* chromatic: they're (1) whether the phone CTA is the single dominant action above the fold, (2) whether a review/star trust strip sits in the first screen, (3) visible starting prices in the service picker (already partially present), and (4) hero load weight (video montage + 3D must not push first paint past ~2s on a phone).

---

## 2. WINNER TEARDOWN — 4 national home-service sites

| | **Angi** (angi.com) | **Thumbtack** (thumbtack.com) | **Taskrabbit** (taskrabbit.com) | **HomeAdvisor** (now Angi) |
|---|---|---|---|---|
| **Palette (hex)** | Coral-red `#FF6153`, deep brick `#A03027`; extended palette adds navy `#003359`, deep teal `#065C62`, white (Brandfetch/brandcolor.dev) **[C]** | Thumbtack Blue `#009FD9`, near-black "Shark" `#2F3033`, white + grays — from Thumbtack's own published brand guidelines **[C]** | Green `#0D7A5F` (current primary, Brandfetch/BrandKit site scrape), near-black green `#022022`, off-white `#F9FAFB` **[C]** | Orange-led identity (per logotyp.us brand history; exact current hex **[UNVERIFIED]** — brand was folded into Angi) |
| **Hero structure** | Light. One trust headline ("The one you trust to find the ones you trust"), ONE search box ("What can we help you with?" + ZIP), then a photo grid of *real pros working* (roofer, electrician, gutter cleaner…), then "Most in-demand services near you" with **review counts and starting prices** ("Handyperson 4.6 (599k+) from $158") (live site read 2026-12-16) **[C]** | Light, mostly white. Headline "Skip the search and book instead," three checkmark promises (price up front, pick a time, background-checked pro), service chooser, guarantee callout ("job done right — up to $2,500 back"), partner logos (Redfin, Nextdoor…), "Trusted pros, coast to coast" (live site read 2026-12-16) **[C]** | Light, white/green. Friendly lowercase wordmark, candid home-life photography, outlined service icons; green reserved for brand + action (brand sources) **[C]** | Light; search-first hero (historical) **[C/UNVERIFIED detail]** |
| **CTA color & placement** | Coral-red action elements against white — maximum isolation: red is the *only* warm saturated color on the page (textbook Von Restorff) | Blue used sparingly — brand book's own words: "just a dash of Thumbtack blue, a little gray and black, and a lot of white space," letting photography/copy carry personality | Green CTA on white/off-white; dark-green text surfaces | Orange CTA on light background (historical pattern) |
| **What creates the attention pull** | (1) The single coral-red accent on an otherwise neutral page; (2) social proof density — star ratings + six-figure review counts + "from $X" prices on every card; (3) real-worker photography, zero stock gloss | (1) Radical white space — the page feels calm, so the few blue elements and photos pop; (2) the money-back guarantee stated as a number ($2,500); (3) "see your price before you book" removes the #1 fear | (1) Warmth/friendliness (green = "go", neighborly help) in a category of blue/red corporates; (2) photography of real homes mid-task | Category lesson: it *chose* orange to be the warm outlier vs blue competitors — same isolation play as Angi's coral |

**Cross-winner patterns (the part to copy):**
1. **Light hero, one saturated accent, used sparingly.** Nobody in the category runs a dark hero. Attention comes from *isolation of one accent*, not from a dark canvas.
2. **The hero asks for one action** (search/zip or call), not three.
3. **Trust is quantified in the first screen or two:** star ratings, review *counts*, guarantee *dollar figures*, "background-checked."
4. **Prices are shown** ("from $158"). Price transparency is the category's #1 attention/trust device.
5. **Photography of real work** beats illustration/3D spectacle. None of the four uses 3D/tilt/parallax gimmicks on the homepage hero — depth is carried by photography and card shadows. (This is a fact about the winners, and a genuine tension with Henry's 3D order — see §3.4 and §5.)

---

## 3. 3D THAT READS — depth people can actually perceive, especially on phones

### 3.1 Why our tilt/parallax is weak on phones
- Tilt needs a mouse; phones have no hover. Gyroscope tilt is permission-gated on iOS and rarely enabled. Parallax via JS scroll listeners is the highest-jank approach and mobile browsers' scroll optimizations break `background-attachment: fixed`-style effects (talhaaslan.com parallax guide; web.dev guidance: animate only `transform`/`opacity`). Nielsen Norman Group has long noted parallax adds visual interest but frequently causes usability problems (slow load, hard-to-read content). **[B]**
- Motion risk: large-area scroll motion can trigger dizziness/nausea in vestibular-disorder users (WCAG 2.3.3 understanding doc) — `prefers-reduced-motion` support is mandatory, not optional. **[A]**

### 3.2 Depth cues that survive a phone screen (ranked by reliability)
From the depth-cue literature/practice (blogthetech.com depth-techniques survey; webdesignlistings.org; locallylost.com spatial-UX guide; promtify.dev 3D-UI survey):
1. **Overlap** — one element visibly sitting in front of another is the clearest front/back signal there is. Free, static, works everywhere. (E.g., the quote card overlapping the hero video's bottom edge; a price badge overlapping a service photo.)
2. **Layered shadows (elevation)** — 2–3 shadow layers with increasing offset/blur read as real height; a single flat shadow doesn't. Material-style recipe: `0 1px 2px rgba(0,0,0,.30), 0 8px 16px rgba(0,0,0,.24), 0 24px 48px rgba(0,0,0,.18)` for the top elevation tier. On a dark theme, shadows must be *blacker than the bg plus a 1px top highlight* (`inset 0 1px 0 rgba(255,255,255,.06)`) to register — a gray shadow on near-black is invisible.
3. **Scale + isolation** — the focal card slightly larger, everything else calmer. Promtify's rule from production 3D UI: **one focal depth moment per screen — if everything floats, nothing floats.**
4. **Scroll-triggered reveal (IntersectionObserver, transform/opacity only)** — cards rising 12–20px + fading in as they enter the viewport creates *temporal* depth (things arriving from "below"), works identically on touch, costs no scroll-listener jank, and doubles as an attention director. CSS scroll-driven animations (`animation-timeline: scroll()`) now do parallax natively in Chromium; use as progressive enhancement only.
5. **Static perspective** — a card rendered at a *fixed* slight `rotateX/rotateY` inside `perspective: 1000px` (the 800–1500px tasteful band; <600px looks cartoonish) reads as 3D in a still screenshot — this is the fix for "I can't see the 3D": bake a gentle permanent tilt into the hero collage/quote card instead of relying on pointer movement. Keep text-bearing cards flat; tilt only image/graphic cards (3D-transformed body text is, per locallylost, "an accessibility and readability disaster").
6. **Light-source consistency** — one implied light direction across all shadows/highlights/gradients; inconsistent light kills the illusion faster than no effect at all.
7. **Motion with physics** — ease-out curves and small overshoot on the focal card's entrance imply weight; linear tweens break the illusion (promtify.dev).

### 3.3 Glassmorphism vs neumorphism — the evidence says: neither for anything that carries text or a tap target
- **Neumorphism: reject.** Element and background are the same color; the only boundary is a soft shadow pair. It routinely fails WCAG 3:1 (UI boundaries) and 4.5:1 (text), collapses in bright sunlight and high-contrast mode, and CSS-Tricks/Interaction Design Foundation warn it makes CTAs undiscoverable — a direct conversion risk (designerdiscussion.com; medwaywebdesign.com; tremoloo.com). On our near-black theme it would be even worse (shadows have nowhere darker to go).
- **Glassmorphism: decorative use only, with a hard floor.** Frosted panels create real layering, but text legibility becomes hostage to whatever moves behind the panel — on a *video* hero that means contrast changes frame to frame; `backdrop-filter` is also GPU-expensive and stacking blurred layers tanks low-end phones (designerdiscussion.com; blog.vebnox.com). **Rule if used at all:** glass only on non-text decorative chips, panel tint dark enough that worst-frame contrast still computes ≥7:1 (i.e., rgba(10,8,6,.78) + blur), never behind body copy or the phone number. Given Henry's readability law, the safer recommendation is **skip glass on the hero entirely**; the same depth is available from overlap + elevation shadows without the risk.

### 3.4 What the winners actually use
Angi/Thumbtack/Taskrabbit homepages: flat light layouts, photography, card grids with soft single-level shadows, sticky headers. Depth = photography + whitespace + one accent. **No winner uses tilt, parallax heroes, glass, or neumorphism.** If HJ Media keeps 3D, it should be *our differentiator in one focal moment* (the hero collage card), executed with the static cues in §3.2 — not spread across the page.

---

## 4. THE SPEC — recommended changes, in priority order

> Design principle from the evidence: **keep the premium black+gold identity (it differentiates and its contrast math is already excellent); win attention the way the winners do — one isolated action color, quantified trust, shown prices, one action per screen — and make depth static-first so it reads on a phone screenshot.**

### Palette (final)
| Role | Hex | Notes / contrast [CALC] |
|---|---|---|
| Page background | `#0C0A08` (keep) | Warm near-black; identity anchor |
| Raised surface / cards | `#171208` (keep), top tier `#1D1712` | Existing tokens; formalize 3 elevation tiers (§3.2.2) |
| **Primary CTA (Call)** | **Gold `#D8B26A` fill, `#171208` text** (keep colors, change treatment — see P1) | ≈9.1:1 text-on-gold; gold-on-bg ≈9.8:1 — top of the winning 6–8:1+ band |
| Accent (headings rules, icons, stars) | `#D8B26A` (keep) | Same gold, decorative only — never body text below 18px |
| Body text | `#F2E9D8` (keep) | ≈16:1 on bg |
| Secondary text | `#E8DFC9` (keep); **retire `#B8AB93` for anything under 16px** | `#B8AB93` ≈6.4:1 — AA-legal but the page's weakest read |
| **Trust blue (NEW, secondary only)** | **`#2E9CCA`** for trust-strip icons/badges/links on dark (≈6.5:1 on bg [CALC]); Thumbtack's `#009FD9` is the category reference | Evidence §1.2: blue = trust/competence cue. Use in the trust strip, "Licensed & Insured" / guarantee chips, review stars row frame — **never** as a second CTA color (two action colors split attention, §1.4) |
| WhatsApp button | WhatsApp green `#25D366` fill, `#0C0A08` text (keep as the *secondary* contact path, visually subordinate to Call) | Recognizability does the work; keep it smaller/quieter than Call |
| ⚠️ Do NOT adopt | Orange `#F97316` CTA with white text | White-on-`#F97316` computes to ≈2.8:1 — **fails AA**; if the team ever tests orange, it must carry near-black text (≈6.9:1). Flagged per Henry's readability rule |

### P1 — Make Call the single isolated action (evidence §1.1, §1.4, §2)
- Hero keeps exactly **one** filled button: gold **"Call (708) 540-2239"**, minimum 56px tall, full-width on mobile, thumb-zone. "Free quote" becomes a text-link/ghost *below* it, not a co-equal button. WhatsApp stays in the sticky bar only.
- Remove/quiet every other saturated element in the hero so gold is the only warm color in the first screen (isolation effect) — the video montage gets a consistent dark warm grade (existing overlay, verify no bright red/orange frames compete).
- Repeat the identical gold Call button at the picker, mid-page, and pre-footer (one CTA, repeated — turnkeyweb pattern).

### P2 — Quantified trust strip in the first screen (evidence §1.2, §1.4, §2)
- Directly under the hero CTA: a single row — ★ rating + review count (only real numbers; if reviews are still few, use verifiable substitutes: "Licensed & Insured · IL LLC File #19096092 · Before/After Photos on Every Job · Pay Only After You Approve the Work").
- Style: trust-blue `#2E9CCA` icons on `#171208` chips with cream text; this is where blue earns its keep without touching the action color.
- Add a Thumbtack-style guarantee line with a concrete mechanism (ours: "Not right? We re-do it free — and the crew isn't paid until you approve").

### P3 — Make the 3D read on a still phone screen (evidence §3.2)
- Give the hero collage card a **permanent gentle perspective**: wrapper `perspective:1100px`, card `rotateY(-7deg) rotateX(2deg)`, 3-layer elevation shadow + 1px top highlight; pointer-tilt (FX3D) layers *on top of* this base pose on desktop instead of starting from flat.
- **Overlap moment:** the free-quote mini-card overlaps the hero's bottom edge by ~24px (negative margin), casting the top-tier shadow — the page's one focal depth moment.
- Service picker cards: tier-1 elevation at rest; on scroll into view, rise 14px + fade (IntersectionObserver, transform/opacity, `prefers-reduced-motion` disables). No JS scroll listeners.
- Kill criteria: any 3D treatment on text-bearing surfaces, any glass panel behind text, any neumorphic control — all rejected per §3.3.

### P4 — Light trust block below the fold (evidence §1.3)
- The reviews/prices section ("Popular services — from $X", real review cards) renders on a **light cream surface `#F2E9D8` with `#171208` text** — imports the category's light-theme trust advantage and creates a rhythm break that makes the dark hero feel intentional. This is also the strongest "grab attention" move available: a polarity flip mid-page is more noticeable than any accent tweak.

### P5 — Prices in the picker, Angi-style (evidence §2)
- Every service tile shows "from $X" (our published anchors: Cleaning from $120, Deep Clean $250, TV Mounting $99, Furniture Assembly from $59…) and, where honest, a jobs/reviews count. Price transparency is the winners' #1 pull.

### P6 — Performance guardrail (evidence §1.4)
- Hero first paint <2s on a mid-range phone: poster frame for the montage, lazy-load below-fold media, keep total hero weight lean; the 3D/reveal effects are transform/opacity only. If the montage threatens the budget, a graded still hero + the P3 static-perspective card beats a heavy video.

### KEEP list (identity — do not touch)
Black+gold+cream identity and logo treatment · gold as the sole action color · ContestaIA phone number as the only public number · EN/ES structure · the Dec-16 mobile legibility CSS (dark shade behind hero text) · video montage concept (graded darker) · FX3D code (re-based onto the P3 static pose).

### ⚠️ Readability flags (Henry's hard rule)
- Orange CTA + white text (2.8:1) — rejected above.
- Glass behind any text over moving video — rejected.
- Gold `#D8B26A` for small text on busy video frames — keep the dark scrim; gold is for ≥18px/bold or UI accents.
- `#B8AB93` small print — retire below 16px.
- Fixed-tilt on any card containing body text — image cards only.

---

## 5. TEAM QUESTIONS — for the four-brain adversarial check before applying

1. **Dark hero, yes or no?** The peer-reviewed synthesis gives light themes the trust edge in comparison-heavy funnels, and all four national winners run light heroes — while our black+gold contrast math is excellent and the identity is built. Each brain: argue the strongest case *against* your own instinct, with one source. What measurable signal (call-click rate per session in GA4) would settle it in 30 days?
2. **Is trust-blue `#2E9CCA` in the trust strip a real cue or decoration?** Blue-trust evidence is real but modest and partly convention (Su/Cui/Walsh vs Elliot's review). Does adding a second hue risk diluting the gold isolation effect that §1.1 says is our actual lever? Where exactly may blue appear, and where must it never?
3. **One focal 3D moment vs the winners' zero-3D pages:** Angi/Thumbtack/Taskrabbit use no tilt/parallax at all. Is our P3 static-perspective collage card a differentiator or a distraction from the call button? What would each brain cut from the hero before adding anything?
4. **CTA hierarchy conflict:** the data says one primary action, yet our model needs Call *and* WhatsApp *and* quote form. Defend or attack the P1 demotion of quote/WhatsApp — what does the broker model (client pays first, everything in writing by email) change about the generic home-services playbook here?
5. **Price display risk:** winners show "from $X" everywhere, but our doctrine is *contractor price first, then client price* (never arbitrary). Which services can honestly carry a "from" anchor today, and which would a "from" price mislead on? Who verifies each anchor before it ships?

---

## Sources
- Build Grow Scale — *Color Psychology and Conversion Rates: What the Data Actually Shows* (2,847 A/B tests; contrast-ratio table; HubSpot/WiderFunnel re-analysis): https://buildgrowscale.com/color-psychology-conversion-rates
- MarketingScoop — *CTA Button Color Won't Save Your Landing Page* (HubSpot red/green +21%, WiderFunnel orange +32.5% context): https://www.marketingscoop.com/marketing/landing-page-design/
- Verlúa — *Website Color Psychology: Colors & Conversions* (Amra and Elma 2026 meta-analyses; Baymard-attributed CTA data): https://www.verlua.com/blog/website-color-psychology-conversions
- Su, Cui & Walsh — *Trustworthy Blue or Untrustworthy Red* (ResearchGate): https://www.researchgate.net/publication/334550253_Trustworthy_Blue_or_Untrustworthy_Red_The_Influence_of_Colors_on_Trust
- Hueflow — *What Color Represents Trust?* (Hallock 2003 data; Elliot 2015 caveats; blue contrast warnings): https://hueflow.site/faqs/trust-colors
- The Why We Project — *Why Brands Reach for Blue* (source-check of blue-trust claims): https://thewhyweproject.com/articles/blue-color-psychology
- NBM — *Light vs. Dark Websites and Conversion Performance: An Empirical Synthesis* (peer-reviewed synthesis; 40.9% WCAG-failure stat): https://nbm4.com/solution-delivery/product/light-vs-dark-website-theme-research/
- Search Engine Land — *A dark landing page won our A/B test* (dark 4.08% vs light 3.65%, low n): https://searchengineland.com/landing-page-best-practices-wrong-465988
- HousecallSEO — *Home Service Landing Page Best Practices 2026* (phone-first 3–5×, 200+ page audit): https://housecallseo.com/landing-page-best-practices-2026/
- Lead Horizon — *Home Service Website Anatomy: 9 Sections That Book Jobs* (70%+ mobile, sticky tap-to-call, trust strip): https://leadhorizonmarketing.com/the-anatomy-of-a-home-service-website-that-actually-books-jobs-9-sections-every-site-needs-with-examples/
- Turnkey Web — *Lead Generation Website Design for Service Pros* (one primary CTA repeated; form friction): https://www.turnkeyweb.org/blog/lead-generation-website-design-3/
- Brandfetch — Angi brand colors (`#FC5647`/`#FF6153` family, `#003359`, `#065C62`): https://brandfetch.com/angi.com · DesignPieces/PickXColor Angi palette (`#FF6153`, `#A03027`): https://www.designpieces.com/palette/angies-list-color-palette-hex-and-rgb/
- MadeGoodDesigns — *Thumbtack Brand Guidelines* (Thumbtack Blue `#009FD9`, "a dash of blue… a lot of white space"): https://madegooddesigns.com/thumbtack-brand-guidelines/ · Mobbin Thumbtack palette (`#009FD9`, `#2F3033`): https://mobbin.com/colors/brand/thumbtack
- Brandfetch — Taskrabbit brand colors (`#0D7A5F`, `#022022`, `#F9FAFB`): https://brandfetch.com/taskrabbit.com
- Live reads 2026-12-16: https://www.thumbtack.com/ and https://www.angi.com/ (hero structure, guarantee, price/review cards)
- Locally Lost — *Immersive 3D & Spatial UX* (perspective band 800–1500px; layered shadow recipes; 3D text warning): https://www.locallylost.com/guides/immersive-3d-spatial-ux-2026/
- BlogTheTech — *How to Add Depth to Web Design* (depth-cue table: overlap/scale/shadows/contrast/motion): https://www.blogthetech.com/solid-ways-to-add-depth-to-your-web-designs/
- Talha Aslan — *Parallax Scrolling: Pros and Risks* (NN/g critique; mobile breakage; WCAG 2.3.3 vestibular risk; transform/opacity only): https://talhaaslan.com/en/blog/parallax-scrolling-effect-pros-and-risks/
- Promtify — *3D UI Design in 2026* (one focal depth moment; physics easing; backdrop-filter budget): https://promtify.dev/blog/3d-ui-design-trends-2026
- DesignerDiscussion — *Glassmorphism vs Neumorphism* (contrast verdict; backdrop-filter GPU cost): https://designerdiscussion.com/blog/glassmorphism-vs-neumorphism/
- Medway Web Design — *Neumorphism Explained* (IDF/CSS-Tricks: CTA discoverability + WCAG failures): https://medwaywebdesign.com/2026/08/05/what-is-neumorphism-explained/

## Could not verify (explicit)
- **HomeAdvisor's exact brand hex** — sources confirm an orange-led identity and its absorption into Angi; no authoritative current hex found. Not load-bearing.
- **Taskrabbit's live homepage CTA behavior** — palette verified via Brandfetch/BrandKit; hero description relies on brand materials, not a full live read (Angi and Thumbtack heroes *were* read live).
- **The 19–23% red-CTA and Baymard 1.1M-interaction figures** reach us through a secondary citation chain (Amra and Elma 2026 via Verlúa/Colorlib) and concern light-background e-commerce; used directionally only.
- **Search Engine Land dark-page test** — real but tiny (30 conversions); cited as a counterexample, not proof.
- All contrast ratios marked [CALC] are my own WCAG-formula computations from the stated hex values, not published measurements.
