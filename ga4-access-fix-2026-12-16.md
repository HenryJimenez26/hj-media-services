# GA4 Access Fix — hjmediaservices.com — Dec 16, 2026

Henry's order (Dec 16, ~7:48 AM CT): we must be able to check the site's traffic and confirm everything runs perfectly. "Missing permissions" is not an acceptable end state.

## What was verified today (Dec 16, ~7:49 AM CT, subagent pass)

### Website health — VERIFIED LIVE ✅
- Homepage https://hjmediaservices.com/ loads fully (fresh crawl): hero, ContestaIA, website plans ($1,200 / $3,000 / $49–$99 care), product shelf, quote section, phone (708) 540-2239 displayed.
- Cleaning page https://hjmediaservices.com/cleaning.html loads fully: prices ($120 Standard / $250 Deep), quote form (4 questions → WhatsApp), hiring form, call CTA (708) 540-2239.
- GA4 tag **G-Z67V21QEL1 present in the published source** of every page checked: index.html (3 references — loader + config), cleaning.html, plumbing.html, hvac.html (2 each). Tag was swapped in Dec 13 and verified firing Dec 13–14.
- Contact paths present in source on all checked pages: `tel:+17085402239` call links ✅ · quote/contact forms ✅ (index 1, cleaning/plumbing/hvac 2 each).
- sitemap.xml live in source with **41 URLs** (submission status in Search Console still to confirm — see below).

### ⚠️ DEFECT FLAGGED — WhatsApp links expose Henry's personal cell
Every WhatsApp CTA on the site points to `https://wa.me/17736682808` — Henry's **personal cell number is embedded in the public link URL** on index, cleaning, plumbing, hvac (and presumably all pages). The Dec 9 privacy rule says the personal number (ending 2808) must never appear on any public surface and WhatsApp shows as symbol+word only. The number is not visible as page text, but it IS exposed to anyone who taps or inspects the link. **Not changed by this pass** — the WhatsApp destination is a business decision (the ContestaIA line (708) 540-2239 cannot receive WhatsApp today; WhatsApp verification is queued behind the EIN). Parent/Henry decision needed: keep wa.me target as-is knowingly, or repoint once a business WhatsApp exists.

## GA4 numbers — NOT yet obtained in this pass (route blocked for a non-browser agent)

- No GA4 connector is connected. The **Ryze AI connector** ships full GA4 Data API tools (`google_analytics__listAccountSummaries`, `runRawReport`, `runRealtimeReport`, `runAdminRead`) but its status is **not_connected**; connecting requires opening its connect URL and authorizing with the business Google account — a user-side authorization click.
- The GA4 web UI diagnosis (Admin → Property Access Management) requires the live cloud browser, which a subagent cannot operate. **Parent: run the browser task below.**

### Root-cause hypothesis for Dec 15 "Missing permissions" (to confirm in browser)
Dec 14 night the data WAS read "in a session verified as henryjimenez2618@gmail.com." Dec 15 morning the same read returned "Missing permissions." GA4 shows exactly that message when the signed-in Google account has no access to the property. Leading cause: **the browser session was NOT actually on the business account on Dec 15** (account-context flip — the same session-flipping failure mode documented for the Meta profiles), i.e. the property was being opened under personal turizo26@gmail.com or another account with no grant on account 420321785 / property 569548163. Secondary possibilities: property picker landed on the OLD inaccessible property 568249309 instead of 569548163.

### Browser task spec for parent (cloud browser, business Google session)
1. Open analytics.google.com. Click the account avatar and CONFIRM the signed-in email is henryjimenez2618@gmail.com; if not, switch account (Google sign-in, business account — never retype a rejected password).
2. In the property picker, select property **569548163** (NOT the old 568249309). If 569548163 is missing/greyed → confirms the account-context cause; fix = sign in as business account.
3. Admin → Property access management: confirm henryjimenez2618@gmail.com is listed (Admin/Analyst). We own the property, so restore the grant here if missing.
4. Read and record: Reports → Realtime (last 30 min), then Reports snapshot for Dec 13–16: active users, sessions, views, top pages, session source/medium, and key events (click_call / click_whatsapp / form submits if configured).
5. Search Console (search.google.com/search-console, domain property hjmediaservices.com, verified Dec 15): confirm sitemap.xml submitted + status Success, and read Pages → indexed count.
6. Record the numbers + the confirmed signed-in account in this file.

### Standing route for future morning reports
Until a connector route is connected, the working route is: **cloud browser → analytics.google.com → verify avatar email = henryjimenez2618@gmail.com FIRST → property 569548163 → read.** If Ryze AI gets connected later (one authorization click by Henry on the connect URL), its `google_analytics__runRawReport` against property 569548163 becomes the hands-free route — recommend taking it when Henry next does account taps, since it removes the session-flip failure mode entirely.

## Verdict
- Site: **RUNNING** — pages load, tag present in source, call/form paths live.
- Open items: (1) GA4 numbers pending the browser pass above (root cause almost certainly account context, fixable in our own account); (2) WhatsApp wa.me links expose the personal number in the URL — flagged for Henry's decision; (3) Search Console sitemap-submitted/indexed counts pending the same browser pass.
