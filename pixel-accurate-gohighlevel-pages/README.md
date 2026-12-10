# Pixel-accurate builder pages from HTML mockups

**Client:** an online trading-education business (name withheld)
**Stack:** HTML mockups; this client's landing pages and popups were built in GoHighLevel (LeadConnector); QA in Claude Code with the Playwright browser. The workflow works with any page builder or a hand-coded page.
**My role:** built the QA workflow and ran the page reviews: comparing each built page with its design, writing and testing the fixes, and rechecking after the team applied them
**Timeline:** November to December 2026, three pages, ten review rounds

<p>
  <img src="https://img.shields.io/badge/Any_page_builder-6E40C9?style=flat-square" />
  <img src="https://img.shields.io/badge/GoHighLevel-1E88E5?style=flat-square" />
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white" />
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
</p>

---

## The problem

The marketing team designed each page as a polished HTML mockup, then rebuilt it in GoHighLevel's drag-and-drop builder. The rebuilt pages always looked *almost* right:

- GoHighLevel's default styles quietly replaced the design: blue Roboto buttons, Inter labels, its own form cards and checkboxes.
- Desktop font sizes stayed fixed down to tablet width, where the mockups scale down smoothly.
- Details the builder can't express (gradient text, highlighted phrases, numbered gradient circles, pill labels) were left out.
- Some problems weren't visual at all. A plan button opened the wrong checkout popup, and a countdown showed "1 HRS" instead of "01".

Checking by eye was slow and missed things. Fixes written in the usual way relied on custom CSS classes that someone then had to add by hand in the builder, and those classes broke whenever an element was edited.

The brief: **make each built page match its design at desktop, tablet and mobile, and hand the team fixes they can paste in without touching the page structure.**

## What I built

A repeatable QA workflow, run as a `/compare` command in Claude Code. It works with any page builder (GoHighLevel, ClickFunnels, HubSpot, Unbounce, Kajabi, WordPress/Elementor, Webflow, Wix, Squarespace, Shopify, Framer and others) or a hand-coded page. This client's pages were in GoHighLevel, so the examples below come from there. The workflow is open source: [aarymalik/buildcheck](https://github.com/aarymalik/buildcheck).

```mermaid
flowchart LR
  M[HTML mockup] --> B[Real browser<br/>Playwright, logged-in profile]
  P[Builder preview link<br/>any builder] --> B
  B --> C[Compare section by section<br/>1440 / 1024 / 390px<br/>screenshots + measured styles]
  C --> F[Fix: builder setting,<br/>scoped CSS or code]
  F --> T[Test on the live preview<br/>inject + re-measure]
  T --> R[Numbered report<br/>+ paste-ready code]
  R --> Q[Team applies fixes]
  Q -- recheck --> C
```

### 1. A real browser, not a fetch

GoHighLevel preview links answer a plain HTTP request with `403 Forbidden`, and the pages render with JavaScript anyway. The workflow opens the mockup and the preview in a **Playwright browser with a persistent profile**, so the builder login is kept. Before each capture it waits for fonts, scrolls to load lazy images, and hides cookie banners and animations.

### 2. Measured, not eyeballed

- **Fonts first.** If a font hasn't loaded, sizes and line wraps can't be judged, so that is checked before anything else.
- **Section by section** at 1440, 1024 and 390px, because whole-page screenshots never line up.
- **Computed styles side by side:** font size, weight, line height, letter spacing, colours, padding, widths, borders and grid layout, with set tolerances (±1px type, ±2px spacing).
- **Behaviour:** sticky bars, countdowns, every button's action, popup contents, hover states and form controls.

### 3. Fixes in the builder's own language

- **The lightest fix first:** a builder setting if one exists, then scoped CSS, then custom code.
- **Only the builder's own IDs.** The workflow reads each builder's stable element IDs and attributes from the page (in GoHighLevel: `#sub-heading-…`, `#button-…_btn`, `#hl_main_popup-…`). There are no new classes for the team to add, so nothing breaks when a page is republished.
- **Formatting the team already uses becomes a hook.** For example, phrases they made bold in the editor got a teal highlight, scoped by element ID so bold author names stayed plain.
- **CSS lifted from the mockup** with its media queries, so a mobile-only rule stays mobile-only.

### 4. Every fix tested before hand-off

Each CSS block and script was **injected into the live preview and re-measured** at every width before the team saw it. That testing caught problems a review would have missed:

- **The checkbox stayed blue.** GoHighLevel draws its own checkbox, so `accent-color` did nothing. The fix recolours the checked state and re-centres the tick for the larger box.
- **The Email field's padding can't be changed.** GoHighLevel sets it with an inline `!important`, so the envelope icon stays and the gap is used instead.
- **Arrows looked "off".** Montserrat has no → glyph, so the mockup fell back to the system font and the builder to Lucida Grande. Matching the font stack fixed it.
- **Plan buttons are `<button>` elements and links are `<a>`.** Targeting GoHighLevel's `_btn` IDs covers both.

### 5. Recheck rounds until it's closed

After the team pasted the fixes, a **recheck** re-measured the page against the mockup and reported each issue as ✅ fixed, ⏳ still open, 🆕 new or 🙈 ignored. Each round was saved as a numbered report, so the team could reply "ignore 5, redo 2 as CSS".

### 6. Any builder, not just one

Nothing in the workflow is tied to GoHighLevel:

- **It finds each builder's own hooks.** It reads the element IDs, data attributes and structural classes in the built page, then reloads to check they don't change. Random generated classes are skipped.
- **When an element has no stable hook,** the fix is an editor step: set an ID in the builder's own "CSS ID" or attribute field. It never relies on made-up classes.
- **Breakpoints come from the mockup,** checked against the builder's own, so a fix doesn't clash with the builder's responsive rules.
- **Paste locations for each builder:** page CSS, head code and HTML blocks. It warns when a builder only allows HTML inside an iframe, which page CSS can't reach.
- **Hand-coded pages** get a patch to the source instead of override CSS.
- **Quirks are logged under each builder,** so every new page in that builder starts from what is already known.

## The three pages

| Page | Rounds | Issues found | Highlights |
|---|---|---|---|
| Waitlist thank-you | 3 | 13 | Restyled the reminder form, added gradient step circles, made headings scale with screen width, highlighted the testimonial phrases the team had made bold, set the SEO title |
| One-time-offer upsell | 2 | 10 | Added thicker check icons, pill labels, gradient price text and gradient CTA buttons, plus hover states |
| Holiday sale with countdown | 5 | 14 in round 1, plus 9 later | **A plan button opening the wrong checkout**, the wrong add-on price in one checkout form, tablet layouts, three checkout popups and a pricing popup |

The holiday page went furthest:

- **Critical bug found:** the "1 Year" button opened the 6-month checkout popup.
- **Checkout popups matched to the design:** width, typography, form fields, a purple checkbox and a plain close button.
- **Tablet layouts:** fluid type and a 760px letter column, plus card grids that change from 3 to 2 + 1 and 4 to 3 + 1 or 2 + 2 at the same widths as the mockup.
- **Small scripts where the builder couldn't help** (none adds globals or loads anything):
  - zero-padded countdown numbers;
  - a popup button that scrolls to the plans *and* closes the popup;
  - clean URLs after scroll buttons, with no `#section-…` added.
- **Hover, press and keyboard-focus states** for every button, turned off for visitors who prefer reduced motion.
- **External issue list reviewed:** of 8 issues raised by an automated design-check tool, 3 were real. The other 5 were false positives, such as a label GoHighLevel hides on purpose. Applying those suggested fixes would have broken the page.

## Results

- **All three pages closed** with **0 open issues**, apart from a few the client chose to keep as built.
- **Every fix was tested on the live preview before hand-off.** In the recheck rounds, none of the pasted CSS or scripts broke something else.
- **No manual class editing.** All the CSS targets GoHighLevel's own IDs, so the team only pastes code into page settings.
- **Reusable in any builder.** The same workflow now runs on pages from any builder or hand-coded pages.
- **A growing knowledge base.** Each builder quirk and its fix is logged, so the next page starts ahead.

## What I'd point to

- **Measure, then fix, then measure again.** Most of the issues were 1–10px or one font weight: easy to miss by eye, easy to prove with computed styles.
- **Work with the builder, not around it.** Using the builder's own IDs and the team's existing formatting made the fixes durable and kept the pages editable.
- **Own the misses.** In the last round the client spotted that the pricing popup's width and type were still off. I traced why: popups were only compared by eye, a mobile-only rule had been applied at every width, and rechecks only confirmed earlier fixes. All three are now rules in the workflow.
- **Question automated reports.** A tool's issue list is a lead to check, not a list of instructions.

---

<sub>Client details, page names, links, prices and screenshots are withheld. The workflow is public; client results stay private.</sub>
