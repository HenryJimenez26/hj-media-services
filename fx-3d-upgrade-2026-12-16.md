# FX3D v2 — 3D + Conversation Upgrade — 2026-12-16

**Why:** Henry (Dec 16): "every page is supposed to be 3D, I don't see no 3D in any of those pages" + two permanent refinements the same morning: (1) NO generic template — every service page is INDIVIDUAL, themed to its trade and its customer; (2) every page must TALK to its reader — second-person conversation, trust cues, clear next-step call paths, all inside the FX layer.

**What was true before:** only index.html had an FX block, and its 3D tilt was desktop-pointer-only (`pointer: fine` gate, 7° max) with a subtle parallax. The 40 service pages had NO 3D at all (zero `perspective`/`rotateX`/`rotateY` in any file). On a phone: nothing.

## What shipped (working copies only — publish pass is separate)

One injected block per page (`<!-- FX3D v2 START/END -->`, placed immediately before the GA4 key-event tracking block) containing a `<style data-fx3d>` + `<script data-fx3d>`. A shared engine, but each page's block carries **its own service theme** (accent, motif, motion character, conversation line) — see per-service table below.

**The engine, per page:**
1. **Scroll-driven 3D card tilt** — every `.tile/.pcard/.step/.step-card/.gcard/.showcase/.banner` rotates in real 3D (`perspective(900px) rotateX/rotateY`, up to the theme's tilt angle) based on its position in the viewport while scrolling — works on phones, no pointer needed. Elements with a running CSS animation (index `.gcard` float) tilt via the CSS `rotate` property instead so their animation is untouched.
2. **Pointer/touch-drag tilt** — pointermove (mouse, pen, touch-drag) adds rotateY/rotateX on top; `touch-action: pan-y` keeps vertical scrolling natural; resets on leave/cancel.
3. **Visible hero parallax** — hero background (video / `img.art` / `#heroBg`) drifts `translate3d(0, scrollY × theme-parallax, 0) scale(1.14)` while the hero content counter-drifts up at 0.05× — clearly visible on mobile scroll.
4. **Trade motif particles** — 9 accent particles float inside every hero (shape + motion per trade, below), plus an accent radial glow. Pure CSS keyframes, `pointer-events:none`, `aria-hidden`.
5. **Headline treatment** — hero H1 words reveal one-by-one with a 3D rotateX flip-in, and the H1 `.script` line gets an accent underline sweep.
6. **Conversation strip (`.fx-talk`)** — injected right after the hero on every page: HJ avatar + a direct second-person question written for THAT service's customer + trust line ("Real local pros · Free written quote · You approve the written quote up front — every job runs on your written checklist: the crew does exactly what's on it, documents it with before/after photos, and you pay HJ Media directly before the work begins (large jobs start with a deposit).") + two next-step buttons: **Call (708) 540-2239** (`tel:` — automatically counted by the existing `call_click` tracking) and **Get my free quote** (smooth-scrolls to the page's form and focuses its first field). All strip text carries `data-en`/`data-es`, so the pages' existing language toggle translates it live (verified). ES pages default to Spanish.
7. **Safety** — `prefers-reduced-motion` disables all FX motion (strip still renders, static). Transform/opacity only, rAF-throttled scroll handler, zero external libraries, ~7 KB added per page.

**index.html only:** the legacy desktop-only tilt + old parallax segment was removed from the old FX script (replaced by FX3D v2); its reveal-on-scroll, gallery lightbox and plan-preselect code are untouched.

## Per-service individual treatments (EN + ES share the identity)

| Service | Accent | Motif (hero particles) | Motion character | Conversation line (EN) |
|---|---|---|---|---|
| index (HJ Media) | gold #d8b26a | gold dust motes rising | premium smooth, 10° tilt | "What does your business need to grow this month?" |
| cleaning | mint #5fe3c1 | soap bubbles rising | light & springy, bouncy ease, 11° | "What would your weekend look like with a spotless home?" |
| plumbing | water blue #4db2ff | droplets falling | heavy & weighty, slow response, deep parallax .22 | "Got a leak, a drip, or a drain that won't quit?" |
| hvac | ice cyan #6fd3e7 | air-current blobs drifting | smooth airflow glide, slow .40s | "Too hot, too cold — or no air at all?" |
| electrical | electric yellow #ffd23e | tiny sparks twinkling | sharp & snappy, .09s response, small angles | "Lights flickering? Breaker tripping again?" |
| appliance-repair | steel teal #7fd1c8 | dashed gear rings spinning | mechanical, methodical | "Which appliance quit on you this week?" |
| garage-door | industrial orange #ff9a3e | door slats (bars) rising | vertical lift energy | "Door stuck, noisy, or off its track?" |
| locksmith | brass #e8c877 | key-rings glinting | precise, minimal 6° tilt | "Locked out — or thinking about better security?" |
| handyman | warm orange #ffa257 | workshop dust drifting | sturdy all-purpose | "What's on your fix-it list right now?" |
| pest-control | green #9be15d | spores drifting | slow, creeping, organic | "Seeing unwanted guests in your home?" |
| moving-help | sky blue #6ec1ff | boxes tumbling | bouncy carry energy, 11° | "Moving soon? How much of it do you want to lift yourself?" |
| painting | pink #ff7eb6 | colour-wash blobs sweeping | wide brush-stroke sway | "Which room would you repaint first?" |
| junk-removal | lime #c6d94e | junk blocks dropping | heavy haul-off settle | "What's taking up space at your place?" |
| carpet-cleaning | lavender #a9b8ff | foam bubbles rising | soft, plush, gentle | "When did your carpets last get a real deep clean?" |
| gutter-cleaning | slate blue #8fb6d9 | leaves fluttering down | downward drift emphasis | "When were your gutters last cleaned out?" |
| christmas-lights | warm amber #ffb347 | holiday bulbs twinkling | festive sparkle float | "Want the house everyone slows down to look at?" |
| christmas-decorating | warm red #ff8a7a | gentle snowfall + glints | slow festive drift | "Want your home holiday-ready without the ladder work?" |
| snow-removal | ice white-blue #cfe9ff | snowflakes falling | slow, soft, quiet | "Tired of shoveling before work?" |
| lawn-care | fresh green #7ed957 | pollen/seed motes rising | breezy sway | "Want the best-looking yard on the block?" |
| tv-mounting | cinema violet #9a8cff | light-bars gliding | cinematic slow pan, widest 12° tilt, shallow parallax | "New TV still sitting in its box?" |
| furniture-assembly | wood amber #e0a458 | puzzle pieces turning | snap-fit precision, quick .18s | "Got a box of parts and an afternoon to lose?" |

Every line also exists in Spanish in the same block (ES pages show it by default; the toggle swaps it on EN pages).

## Constraints — verified intact on all 41 files
- Visible-text hash of every page **identical before/after** (existing content, prices, photos, layout structure untouched — the strip/motifs are runtime-injected by the FX script, not edits to page content).
- GA4 tag count per file unchanged; **exactly one** call_click / whatsapp_click / form_submit tracking block per file; FX block sits before it and does not interfere (its Call button is a normal `tel:` anchor, so it is itself tracked).
- All 41 injected scripts pass `node --check`; index's remaining legacy scripts also parse clean.

## Verification evidence (390×844 phone viewport, headless Chromium)
Folder: `fx-evidence-2026-12-16/` (before/ + after/ screenshots + computed-transform JSON).
- **Before:** every sampled card `transform: none`; hero video transform only `scale(1.06)`, no parallax, no translate.
- **After (cleaning, scrollY 2194):** tiles show real `matrix3d` rotateX ≈ ±11°; hero video `scale(1.14) translateY(228px)` parallax; hero content `translate −63.5px` counter-drift.
- **After (index):** tiles tilted (matrix3d), floating `.gcard`s keep their float animation, hero bg parallax `translateY(248px)`.
- **Pointer tilt probe:** hovering a card off-center produced combined rotateX+rotateY matrix3d (≈7.5° Y) on cleaning + index.
- **Screenshots:** `after/cleaning-tilt.png` shows card 01 visibly rotated in 3D vs flat card 02; `after/cleaning-talk.png` / `cleaning-talk-es-toggle.png` show the conversation strip in EN and — after tapping the page's own ES toggle — fully in Spanish; `after/index-top.png` shows the word-reveal headline with accent sweep.
- Runtime probes confirmed per page: `.fx-talk` present with the right question, call href `tel:+17085402239`, 9 motif particles, H1 word spans (cleaning 6, plumbing 4, hvac 5, index 9).

## Files changed (41) — for the publish pass
In `~/workspace/hj-site-work/` and mirrored byte-identical to `~/workspace/multi-service/pages/`:
index.html, cleaning.html, cleaning-es.html, plumbing.html, plumbing-es.html, hvac.html, hvac-es.html, electrical.html, electrical-es.html, appliance-repair.html, appliance-repair-es.html, garage-door.html, garage-door-es.html, locksmith.html, locksmith-es.html, handyman.html, handyman-es.html, pest-control.html, pest-control-es.html, moving-help.html, moving-help-es.html, painting.html, painting-es.html, junk-removal.html, junk-removal-es.html, carpet-cleaning.html, carpet-cleaning-es.html, gutter-cleaning.html, gutter-cleaning-es.html, christmas-lights.html, christmas-lights-es.html, christmas-decorating.html, christmas-decorating-es.html, snow-removal.html, snow-removal-es.html, lawn-care.html, lawn-care-es.html, tv-mounting.html, tv-mounting-es.html, furniture-assembly.html, furniture-assembly-es.html.
(Note: the mirror previously had no index.html / cleaning.html; both were added so the mirror is complete.)
NOT published — GitHub web-upload pass still owed. ai-info.html untouched (no hero/cards; out of scope).

## Follow-ups
- The separate data/benchmark pass on top-converter pages had **not landed** before this build finished — when its findings arrive, apply what fits the FX layer (candidates: sticky call-path emphasis, social-proof cue placement, question wording) as an FX3D v2.1 patch.
- After publishing, re-run the 390px capture against the LIVE site (incl. cleaning-es.html returning 200 with the FX live) and confirm GA4 still fires `page_view` + the click events on the strip's Call button.
- The fx-talk strip's quote button targets the first `<form>` on the page; if a future page puts a search/newsletter form above the quote form, give the quote form an id and point the strip at it.
