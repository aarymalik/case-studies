# Privacy-first tracking and compliance for an online education business

**Client:** an online trading-education business (name withheld)
**Stack:** marketing website on Vercel, member academy and checkout on Kajabi
**My role:** technical lead for tracking, consent and compliance, working with the client's operations lead, their attorney and the website developer
**Timeline:** October to November 2026, shipped in two staged launches

<p>
  <img src="https://img.shields.io/badge/Google_Tag_Manager-246FDB?style=flat-square&logo=googletagmanager&logoColor=white" />
  <img src="https://img.shields.io/badge/GA4-E37400?style=flat-square&logo=googleanalytics&logoColor=white" />
  <img src="https://img.shields.io/badge/Consent_Mode_v2-4285F4?style=flat-square&logo=google&logoColor=white" />
  <img src="https://img.shields.io/badge/CookieYes-1863DC?style=flat-square" />
  <img src="https://img.shields.io/badge/Meta_Pixel-0866FF?style=flat-square&logo=meta&logoColor=white" />
  <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Kajabi-1C1C1C?style=flat-square" />
</p>

---

## The problem

The business ran on two platforms: a custom marketing website on Vercel and a Kajabi academy, where members buy courses and subscriptions. Its tracking had grown without a plan:

- Google Analytics loaded for every visitor, before any cookie choice.
- YouTube and Calendly embeds set advertising cookies on page load.
- There was no consent banner, no consent record and no Global Privacy Control (GPC) handling.
- Academy sales were counted by Kajabi's built-in analytics, with no link back to the website visit that produced them.
- The client's attorney was finalising a new Privacy Statement, Terms of Service and related policies. Every promise in those documents had to be true in the code on the day they went live.

The brief: **strict opt-in consent for every visitor worldwide, without losing sales attribution for the people who do consent.**

## What I built

```mermaid
flowchart LR
  V[Visitor] --> B{Cookie banner<br/>CookieYes via GTM}
  B -- reject / no choice --> N[Necessary only<br/>no GA4, no pixel]
  B -- analytics yes --> GA[GA4<br/>website + academy]
  B -- marketing yes, no GPC --> MP[Meta pixel]
  GA --> F[Hidden checkout field<br/>client id + session ids]
  F --> K[Kajabi checkout]
  K -- purchase webhook --> R[Serverless relay<br/>on Vercel]
  R -- consented buyer --> MPR[GA4 Measurement Protocol<br/>purchase / generate_lead]
  R -- no consent --> X[Dropped and logged]
```

### 1. Consent across two platforms, one choice

- **CookieYes deployed through Google Tag Manager** with Consent Mode v2: every category denied by default and ads data redaction on. Tags fire only from custom triggers that read the consent cookie.
- **One choice covers both sites.** The CMP was moved to the root domain so a decision on the website carries over to the academy subdomain, and the other way round.
- **Strict opt-in worldwide**, including the US, as the client decided. The US opt-out template was tested and rejected.
- **GPC honoured in GTM.** The CMP only supports GPC in its opt-out template, so I built it in GTM instead: a GPC signal blocks every advertising tag and shows a visible confirmation inside the banner, which the attorney required.
- **A "Cookie Preferences" link on every page**, including Kajabi checkouts. Kajabi gives no hook for this, so a small script finds the right footer for each layout (theme pages, paid checkout, free checkout) and falls back to a floating link.
- **Branded banner.** The client's palette was applied with "Accept all" and "Reject all" styled identically, so neither choice is nudged.

### 2. Analytics and ads that wait for consent

- **GA4 on both properties**, gated on analytics consent, with cross-domain plumbing so academy sessions can be tied to website visits.
- **Meta pixel only after marketing consent**, with two extra blocks: never under GPC, and never on a URL that contains an email address. PII redaction is also on in both GA4 properties.
- **Kajabi's own GA and pixel integrations switched off.** Our consent-gated tags replace them, so nothing loads without a choice and nothing is counted twice.

### 3. A consent-aware sales relay

Kajabi doesn't send purchase data to GA4, and its webhook carries no analytics IDs. I built a small **Node.js serverless relay on Vercel**:

- A **hidden checkout field** is filled by GTM *only after analytics consent*, with the GA client ID and both properties' session IDs. Buyers who reject cookies leave it empty.
- Kajabi's purchase webhook posts to the relay, which **sends `purchase` (or `generate_lead` for free sign-ups and trials) to both GA4 properties** through the Measurement Protocol, with value, currency, transaction ID and items.
- **No ID, no send.** A purchase without a valid consented ID is logged and dropped. Kajabi remains the record of revenue.
- **Safe rollout:** token auth on the webhook, an offer allowlist for a staged launch, a Google validation mode, debug switches, and 27 unit tests.
- **Ad blocker fallback:** browsers like Brave block GTM, which left the hidden field visible. A CSS rule using `:has()` hides it regardless.

### 4. Embeds that stay quiet until clicked

- **Click-to-load placeholders** for YouTube (privacy-enhanced domain, local thumbnails) and Calendly. No third-party request is made before the visitor clicks.
- Calendly showed its own cookie banner when loaded by hand. Switching to its official inline-widget API made it apply its "embedded" mode, and the banner went away.

### 5. Legal pages that match the documents exactly

- Published the **Privacy Statement, Terms of Service, Website Terms, Acceptable Use Policy and DMCA Policy** from the attorney's Word files.
- **Automated word-for-word checks** of every page against its source document. Plain-text conversion drops Word's automatic list numbering (`3.2`, `15.8(c)`), so I wrote a converter that rebuilds it from the document's numbering definitions and checks it against the document's own cross-references.
- Caught a **broken link hidden in the legal text**: an email-security URL wrapper spanning a whole block of definitions and pointing to a page that didn't exist. Flagged it to the client and left the link out, keeping the wording unchanged.
- **Checkout compliance:** required terms checkbox, attorney's wording swapped in by script (Kajabi doesn't allow editing it), the full Terms rendered as formatted HTML in the checkout's terms box, and a checkout heading change rolled out across 32 offers. An e-signature gate (SignWell embedded signing behind a small backend) was built, then retired when the legal team simplified the flow.

### 6. Security and hosting

- **Geo-blocking for sanctioned regions** with Vercel firewall rules, by country and by sub-national region. I also showed, with DNS and response headers, why a Cloudflare rule wouldn't work for either site and why the Kajabi-hosted academy couldn't be covered.
- **Content Security Policy** updates for the CMP, GA4, GTM Preview and the pixel, tested on preview deployments before production.
- **Ownership handover:** moved the relay, its repository and its secrets from personal accounts to the client's own Vercel and GitHub, and rotated every secret on the way.

## How it shipped

- **Everything tested before it went live**, on preview deployments, a test-only GTM loader (it ran only for testers, never for visitors) and test offers.
- **A test matrix in GTM Preview**: no choice, reject, accept, GPC (Brave), US VPN, and both sites in one session to prove shared consent.
- **Two staged launches, each with a written runbook:**
  1. Privacy Statement, banner, GA4, pixel and the sales relay.
  2. Terms of Service and the other policies, the new checkout wording, and the Community Guidelines.

  Each step had a check and a rollback.
- **Post-launch reconciliation:** three days later, I matched every Kajabi order against the relay logs. Every order arrived, each one either sent (consented) or dropped (not consented), with zero errors.

## Results

- **No analytics or advertising tag loads before a choice**, on either site, confirmed in GTM Preview and in the browser's cookie storage.
- **Academy sales and sign-ups reach GA4 again**, with attribution to the website visit, for every buyer who consents.
- **Five legal documents live, matching the attorney's files word for word**, with checkout wording and consent behaviour that do what the documents say.
- **Known limits documented, not hidden.** Kajabi's own platform analytics and some server-set cookies can't be blocked by any banner. These were flagged so the attorney could cover them in the Privacy Statement.

## What I'd point to

- **Reading the platform, not fighting it.** Kajabi gives very little control over checkout and consent, so much of the work was finding the one supported hook (a hidden field, a webhook, a checkout header) and building around it.
- **Legal text is code.** Treating policy pages like code, with source files, automated diffing and review before merge, is what made a same-day legal launch safe.
- **Explain the trade-off in plain words.** Every client decision (opt-in vs opt-out, GPC scope, the reCAPTCHA scope) came with a short, non-technical explanation of what each option meant.

---

<sub>Client details, IDs and screenshots are withheld. The architecture and approach are described with the client's work kept confidential.</sub>
