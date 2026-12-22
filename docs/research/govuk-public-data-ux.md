# GOV.UK and Best-in-Class Public-Data UX Patterns

**Ticket:** [CivicTechTO/toronto-bids-frontend#30](https://github.com/CivicTechTO/toronto-bids-frontend/issues/30) (Map: [#29](https://github.com/CivicTechTO/toronto-bids-frontend/issues/29))  
**Feeds into:** `#32` (Information Architecture & Guided Entry Journeys), `#33` (Visual Identity, Typography & Component Restraint), `#34` (Data-Honesty Presentation & Progressive Disclosure)

## Research Question

> What concrete structural, typographic, navigation, and progressive-disclosure patterns make GOV.UK — and comparable public-spending or civic-data archives (UK Contracts Finder / Find a Tender, ProPublica Nonprofit Explorer, USAspending, Open Contracting Partnership) — feel calm, authoritative, and guiding rather than overwhelming? What specific visual and layout anti-patterns produce "AI-generic dashboard" fatigue that we should explicitly forbid?

---

## Executive Summary

Calm, authoritative public-data interfaces do not achieve clarity through visual polish or dense "command-center" dashboards. Across GOV.UK, UK procurement portals, ProPublica Nonprofit Explorer, USAspending.gov, and Open Contracting Partnership guidance, authority comes from **structural restraint**:

1. **Constrained reading measure & strict vertical rhythm** (`1020px` max container, two-thirds reading column capped at ~75 characters per line, 5px-based line-height rhythm, right-aligned tabular numerals).
2. **Journey-led entry points, not database-schema navigation** (leading with plain-language questions, guided search with concrete examples, and role-aware funnels before exposing raw tables, SQL, or bulk exports).
3. **Strict component semantics & two-level progressive disclosure** (Summary View $\rightarrow$ Detail View; using `Summary list` for key-value metadata, `Table` for numeric comparison, `Details` for optional context/caveats, and avoiding general-purpose cards, nested accordions, and decorative badges).
4. **Data honesty integrated into the reading flow** (putting tax/completeness caveats and entity-boundary notes directly adjacent to the figures they qualify, backed by an inline glossary and downloadable reference data—rather than hiding caveats in footers or shouting them in alert banners).
5. **Explicit ban on "AI-generic dashboard" tropes** (KPI bento grids, decorative gradients/glassmorphism, rainbow pill badges, card-as-table-row layouts, and unmotivated charts).

---

## 1. Structural & Layout Patterns

### 1.1 Constrained Container and Two-Thirds Reading Width
- **Maximum container width:** The GOV.UK Design System defaults to a **`1020px` width container** (`govuk-width-container`), centrally aligned, scaling down to a single full-width column on small screens ([GOV.UK Design System — Layout](https://design-system.service.gov.uk/styles/layout/)).
- **Two-thirds rule for prose and entity detail:** Primary narrative content, key-value metadata, and forms should sit in a **two-thirds column** (`govuk-grid-column-two-thirds`) on desktop—**even when the remaining one-third column is empty** ([GOV.UK Design System — Layout](https://design-system.service.gov.uk/styles/layout/)). This keeps line lengths at **no more than ~75 characters per line**, preventing horizontal eye fatigue on wide monitors.
- **Full-width reserved for comparative tables only:** Wide data tables (where users compare multiple columns of bids, years, or awards) are the legitimate exception to the two-thirds measure, paired with clean horizontal scroll containment when needed ([GOV.UK Design System — Table](https://design-system.service.gov.uk/components/table/)).

### 1.2 Uni-Directional Spacing Scale
- GOV.UK uses a fixed, responsive spacing scale applied with **uni-directional (bottom-only) margins** to eliminate margin-collapse surprises and maintain predictable vertical cadence across headings, paragraphs, lists, and tables ([GOV.UK Design System — Spacing](https://design-system.service.gov.uk/styles/spacing/)).
- Generous, consistent vertical whitespace separates sections instead of heavy boxes, drop shadows, or nested borders.

### 1.3 Anatomy of a Calm Public-Procurement Record Page
Synthesizing **UK Find a Tender / Contracts Finder** ([Find a Tender](https://www.find-tender.service.gov.uk/), [Contracts Finder](https://www.contractsfinder.service.gov.uk/)) and **ProPublica Nonprofit Explorer** ([ProPublica Nonprofit Explorer](https://projects.propublica.org/nonprofits/)):
1. **Orientation strip:** Breadcrumbs (or a Back link—never both) directly above the main content ([GOV.UK Design System — Back link](https://design-system.service.gov.uk/components/back-link/)).
2. **Identity header:** A muted caption above the `<h1>` indicating record type/section (`govuk-caption-xl`), the plain-language title as a single `<h1>`, and immediate verification metadata underneath (e.g., buyer/division, document number, status, or EIN/identifier).
3. **At-a-glance key facts:** A `Summary list` (`<dl>` key-value pairs) or restrained 3-metric callout bar surfacing the highest-intent facts first (value with explicit tax basis, dates, stage/status, buyer/supplier) so a reader immediately confirms they have the right record ([GOV.UK Design System — Summary list](https://design-system.service.gov.uk/components/summary-list/), [ProPublica Nonprofit Explorer](https://projects.propublica.org/nonprofits/)).
4. **Structured vertical sections:** Clear `<h2>` headings ordered by the **inverted pyramid**—most important findings and comparative tables first, detailed schedules, provenance, and raw source links lower down ([GOV.UK Content Design](https://www.gov.uk/guidance/content-design)).

---

## 2. Typography, Colour & Component Restraint

### 2.1 Purposeful Typographic Hierarchy
- **Generous base size & 5px line-height rhythm:** GOV.UK sets standard body copy (`govuk-body`) at **19px / 25px line-height** (lead text `govuk-body-l` at 24px / 30px; small/secondary text `govuk-body-s` at 16px / 20px), keeping every line-height on a 5px vertical grid ([GOV.UK Design System — Typography](https://design-system.service.gov.uk/styles/typography/)).
- **Captions over headings:** Pair a muted caption (`govuk-caption-l` / `xl`) directly above an `<h1>` to situate the record inside its archive category (e.g., *Solicitation · Doc4123456* above the tender title) without adding a noisy pill badge ([GOV.UK Design System — Typography](https://design-system.service.gov.uk/styles/typography/)).
- **Mandatory tabular numerals for data:** All currency amounts, bid spreads, counts, dates, and reference numbers must use **tabular figures** (`font-variant-numeric: tabular-nums`, matching `govuk-!-font-tabular-numbers`) so digits align vertically in tables and scan cleanly side by side ([GOV.UK Design System — Typography](https://design-system.service.gov.uk/styles/typography/)).
- **Right-aligned numeric table columns:** In tables, numeric columns are always right-aligned (units over units, tens over tens) while text columns are left-aligned ([GOV.UK Design System — Table](https://design-system.service.gov.uk/components/table/), [UK Government Analysis Function — Tables](https://analysisfunction.civilservice.gov.uk/policy-store/data-visualisation-tables/)).
- **Strict semantic heading hierarchy:** One `<h1>` per page, with logical `<h2>` $\rightarrow$ `<h3>` nesting and no skipped levels, enabling both screen-reader navigation and rapid visual scanning ([GOV.UK Content Design](https://www.gov.uk/guidance/content-design)).

### 2.2 Colour Restraint, Links & Focus States
- **Functional colour tokens, minimal palette:** Use near-black text on white/off-white surfaces, neutral greys for borders and secondary labels, and a single primary link/action colour. Never rely on colour alone to convey status or meaning ([GOV.UK Design System — Colour](https://design-system.service.gov.uk/styles/colour/)).
- **Underlined links by default:** Body links are **always underlined** so interactivity is unmistakable regardless of colour vision; underlines are omitted only in unmistakable structural regions like top navigation bars or breadcrumbs ([GOV.UK Design System — Links](https://design-system.service.gov.uk/styles/links/)).
- **High-contrast dual-tone focus indicators:** Interactive focus states should use a high-contrast two-colour treatment (e.g., GOV.UK's `#ffdd00` background with `#0b0c0c` underline/outline) that meets WCAG non-text contrast on both light and dark surfaces ([GOV.UK Design System — Colour & Focus](https://design-system.service.gov.uk/styles/colour/)).

### 2.3 Strict Component Semantics ("When to Use / When Not to Use")
GOV.UK's calm feel comes largely from **refusing to overload components**:

| Component | Use For | Explicitly Do NOT Use For | Primary Source |
| :--- | :--- | :--- | :--- |
| **Summary list (`<dl>`)** | Key-value facts and record metadata (e.g., Buyer, Closing date, Award basis) | Tabular comparisons or numeric columns requiring alignment | [GOV.UK Summary list](https://design-system.service.gov.uk/components/summary-list/) |
| **Summary card** | Repeating sibling groups of summary lists (e.g., multiple scoped bid lots or multiple agency notices on one page) | Single metadata blocks or general marketing/navigation tiles | [GOV.UK Summary list — Cards](https://design-system.service.gov.uk/components/summary-list/) |
| **Table (`<table>`)** | Comparing multiple rows/columns of structured or numeric data (bids, yearly totals, awards) | Page layout or simple key-value metadata; never merge/split header cells | [GOV.UK Table](https://design-system.service.gov.uk/components/table/), [Analysis Function](https://analysisfunction.civilservice.gov.uk/policy-store/data-visualisation-tables/) |
| **Tag (`govuk-tag`)** | Non-interactive record status (e.g., *Open*, *Awarded*, *Cancelled*) using light tint + dark text | Links, buttons, filter chips, or decorative category rainbows | [GOV.UK Tag](https://design-system.service.gov.uk/components/tag/) |
| **Inset text** | Short, high-value contextual notes directly tied to the current page (e.g., an undercount or HST-basis qualification) | Long blocks of prose, or repeated multiple times on one page (causes banner blindness) | [GOV.UK Inset text](https://design-system.service.gov.uk/components/inset-text/) |
| **Warning text** | High-stakes legal/compliance warnings (e.g., suspended supplier status) | Routine data footnotes or general tips | [GOV.UK Warning text](https://design-system.service.gov.uk/components/warning-text/) |
| **Notification banner** | Site-wide or cross-page notices unrelated to the specific record | Record-level caveats or validation errors (users ignore banners when overused) | [GOV.UK Notification banner](https://design-system.service.gov.uk/components/notification-banner/) |
| **General "Card"** | *(Omitted from GOV.UK core)* Only use bounded containers for truly modular, self-contained items | Table rows, continuous sequential reading, or compensating for weak typography | [GOV.UK Design System Backlog](https://github.com/alphagov/govuk-design-system-backlog), [USWDS Card](https://designsystem.digital.gov/components/card/) |

---

## 3. Navigation, Search & Guided Entry Journeys

### 3.1 Start with User Questions, Not Database Tables
- **GOV.UK Design Principles #1, #2, #4:** *"Start with user needs"*, *"Do less"*, and *"Do the hard work to make it simple"* ([GOV.UK — Government Design Principles](https://www.gov.uk/guidance/government-design-principles)). Government interfaces fail when they mirror internal departmental org charts or database schemas instead of the questions citizens actually ask.
- **Open Contracting Partnership (OCP):** Procurement portals that merely dump raw tables fail journalists and citizens. Effective portals organize entry points around **problem-driven questions** (e.g., *"Who won contracts in my city?"*, *"Which contracts were awarded without competition?"*, *"How do bids compare to awards?"*) while segmenting depth for three distinct audiences:
  1. **Curious citizens:** Plain-language narratives, clear summaries, and guided starting points.
  2. **Journalists & watchdogs:** Fast entity lookup, anomaly/non-competitive surfacing, and verifiable citations.
  3. **Data researchers:** Clean bulk downloads, schema/provenance documentation, and query tools one click deeper ([Open Contracting Partnership](https://www.open-contracting.org/)).

### 3.2 Funnel-to-Deep-Dive Homepage & Search Pattern
- **ProPublica Nonprofit Explorer** demonstrates an ideal civic-archive homepage:
  - A **single dominant search bar** with explicit scope options and **concrete query examples** (e.g., searching by supplier name, document number, or topic) to remove blank-page anxiety.
  - **Restrained macro-scale context** (a single concise line establishing archive scope and freshness—not a 6-card KPI wall) to build immediate institutional credibility ([ProPublica Nonprofit Explorer](https://projects.propublica.org/nonprofits/)).
- **MOJ Design System — "Filter a list" pattern:** Prefer a straightforward **search + faceted filter list** over complex "advanced search" forms:
  - Load the list unfiltered by default (or pre-filtered by a clear guided journey).
  - Show **active filters explicitly at the top of results** with one-click individual removal.
  - Pair with a clear result count and standard numbered pagination—**never infinite scroll**, which breaks keyboard navigation and prevents users from reaching footers or citing positions ([MOJ Design System — Filter a list](https://design-patterns.service.justice.gov.uk/patterns/filter-a-list/), [GOV.UK Pagination](https://design-system.service.gov.uk/components/pagination/)).

### 3.3 Predictable Orientation Chrome
- **Service Navigation** sits cleanly below the site header for multi-task, non-linear exploration archives ([GOV.UK Design System — Service navigation](https://design-system.service.gov.uk/components/service-navigation/)).
- **Breadcrumbs vs. Back link:** Use **breadcrumbs** on multi-level archive/entity pages so cold-landing users (arriving via Google or a journalist's link) immediately see where they are in the site hierarchy. Never combine breadcrumbs with a Back link on the same page ([GOV.UK Design System — Breadcrumbs](https://design-system.service.gov.uk/components/breadcrumbs/), [Back link](https://design-system.service.gov.uk/components/back-link/)).

---

## 4. Progressive Disclosure & Data-Honesty Presentation

### 4.1 The Two-Level Progressive Disclosure Rule
- **Nielsen Norman Group (NN/g)** and **GOV.UK** converge on a strict rule for complex data: **show only what the majority of users need on the primary layer, and defer secondary/technical detail to a single second layer** (Summary View $\rightarrow$ Detail View). Going deeper than two levels causes users to lose orientation ([NN/g — Progressive Disclosure](https://www.nngroup.com/articles/progressive-disclosure/)).
- **Choosing the right disclosure mechanism** ([GOV.UK Details](https://design-system.service.gov.uk/components/details/), [Accordion](https://design-system.service.gov.uk/components/accordion/), [Tabs](https://design-system.service.gov.uk/components/tabs/)):
  - **Details (`<details>`):** Best for **optional explanatory context** that only *some* users need (e.g., *"Why this total may be an undercount"*, *"How HST basis is reported"*, *"Source record provenance"*). Never hide information that *most* users need inside `<details>`.
  - **Accordion:** Use sparingly for long, independent reference sections; **never nest accordions inside accordions** or put tabs/details inside accordions.
  - **Tabs:** Never use tabs when users need to compare data across sections or read sequentially; prefer vertical headings with a compact table of contents or separate pages.

### 4.2 Presenting Caveats & Data Honesty Without Overwhelming Readers
Public-spending datasets always contain structural caveats (tax basis, partial coverage, entity renaming, unjoined registries). Three primary sources show how to preserve 100% rigour without turning every page into a wall of legal disclaimers:

1. **Demonstration view vs. Reference view (UK Government Analysis Function):**
   - Separate **demonstration tables/summaries** (small, focused tables/metrics that answer the reader's primary question) from **reference data** (full downloadable CSV/JSON/SQL with complete schema notes) ([UK Government Analysis Function — Tables](https://analysisfunction.civilservice.gov.uk/policy-store/data-visualisation-tables/)).
   - Place **essential caveats directly adjacent to the numbers they qualify**—never buried in an unrelated footer—while keeping technical methodology notes in a collapsible `<details>` or linked notes section ([UK Government Analysis Function — Communicating Quality, Uncertainty and Change](https://analysisfunction.civilservice.gov.uk/policy-store/communicating-quality-uncertainty-and-change/)).
   - Only visualize uncertainty or secondary metrics when they change the reader's interpretation; otherwise keep them in the underlying data to avoid visual noise ([UK Government Analysis Function / ONS](https://analysisfunction.civilservice.gov.uk/policy-store/communicating-quality-uncertainty-and-change/)).

2. **Inline Glossary & Structural Caveats (USAspending.gov):**
   - USAspending pairs domain-heavy financial views with an **accessible Glossary / Data Dictionary** explaining non-obvious distinctions (e.g., *Obligations* vs. *Outlays*, *Account Spending* vs. *Award Spending*) and places **concise structural caveats directly on entity profiles** (e.g., explaining *Multiple Parents* when corporate entities restructure) ([USAspending.gov](https://www.usaspending.gov/)).

3. **Two-Layer Provenance (ProPublica Nonprofit Explorer):**
   - Lead with clean, human-readable HTML summaries, and keep **original source links, raw filings, and bulk/API exports** cleanly accessible one step deeper—giving journalists immediate verification without cluttering the citizen view ([ProPublica Nonprofit Explorer](https://projects.propublica.org/nonprofits/)).

---

## 5. Explicitly Forbidden Anti-Patterns ("AI-Generic Dashboard" Fatigue)

To prevent the redesign from drifting into generic SaaS/AI-generated dashboard clutter, the following anti-patterns—contradicted by GOV.UK, USWDS, UK Analysis Function, and NN/g guidance—should be **explicitly forbidden** in `#33` and `#34`:

1. **Gratuitous KPI / Stat-Card Walls & Bento Grids:** Opening every page with a 4–6 card grid of giant rounded-corner metric tiles, trend arrows, and mini-sparklines. *Why it fails:* Fragments attention, encourages comparing incomparable numbers (a direct hazard for Toronto's five disjoint keyspaces), and wastes above-the-fold space that should orient the reader ([NN/g — Dashboards & Visual Clutter](https://www.nngroup.com/articles/progressive-disclosure/), [GOV.UK Design Principles — Do less](https://www.gov.uk/guidance/government-design-principles)).
2. **Card-as-Table-Row & Nested Card Soup:** Wrapping every list item, metadata block, or table row in a shadowed rounded box, or nesting cards inside cards. *Why it fails:* Both GOV.UK (which intentionally omits a general card component) and USWDS explicitly forbid using cards as substitutes for table rows or sequential reading—it destroys vertical scanning and uses borders as a crutch for weak typography ([USWDS — Card](https://designsystem.digital.gov/components/card/), [GOV.UK Design System Backlog](https://github.com/alphagov/govuk-design-system-backlog)).
3. **Decorative Gradients, Glassmorphism, Drop Shadows & Glows:** Hero banners with purple/indigo/teal mesh gradients, frosted-glass overlays, floating elevated surfaces, or decorative background illustrations. *Why it fails:* Signals marketing/SaaS hype rather than impartial civic authority and degrades text contrast ([NN/g — Visual Clutter](https://www.nngroup.com/articles/progressive-disclosure/), [GOV.UK Colour](https://design-system.service.gov.uk/styles/colour/)).
4. **Rainbow Pill-Badge Spam & Clickable Tags:** Decorating every row with 3–5 brightly coloured rounded pills for categories, years, sources, and statuses, or making status tags interactive. *Why it fails:* Creates visual noise that defeats preattentive scanning; GOV.UK restricts tags to restrained non-interactive status indicators using light tints with dark text ([GOV.UK Tag](https://design-system.service.gov.uk/components/tag/)).
5. **Unmotivated Charts & "Chartjunk" (Donuts, Gauges, Decorative Sparklines):** Adding donut charts, radial gauges, or micro-sparklines where a single right-aligned table or clean number communicates the fact faster and more honestly. *Why it fails:* Adds cognitive load and obscures missing/undercounted data; charts must only appear when they reveal a real trend or distribution, and must always have an accessible text/table alternative ([UK Government Analysis Function](https://analysisfunction.civilservice.gov.uk/policy-store/data-visualisation-tables/)).
6. **Alert-Banner Fatigue for Routine Caveats:** Stacking coloured warning boxes at the top of every page to state standard data-honesty rules. *Why it fails:* GOV.UK warns that overusing notification banners and warning text causes users to skip them entirely ([GOV.UK Notification banner](https://design-system.service.gov.uk/components/notification-banner/), [Inset text](https://design-system.service.gov.uk/components/inset-text/)). Caveats should be calm, concise, inline next to the affected figure, with full detail in `<details>`.
7. **Infinite Scroll & Deep Multi-Level Nesting:** Infinite-scrolling search results or nesting accordions/tabs inside accordions. *Why it fails:* Breaks keyboard accessibility, footer access, URL citability, and user orientation ([GOV.UK Pagination](https://design-system.service.gov.uk/components/pagination/), [GOV.UK Accordion](https://design-system.service.gov.uk/components/accordion/)).
8. **Synthetic "AI Summary" Chrome or Unverifiable Editorializing:** Adding sparkle icons, fake "AI Insights" boxes, or editorial prose detached from the underlying records. *Why it fails:* Erodes journalistic trust in a primary-source civic archive; every insight must be transparently derived from `bids.json` with a direct path to the underlying records.

---

## 6. Direct Translation to `toronto-bids-frontend`

| Downstream Ticket | Concrete Pattern to Adopt | How It Respects Our Invariants |
| :--- | :--- | :--- |
| **`#32` IA, Navigation & Guided Journeys** | Funnel-to-deep-dive homepage (dominant search with concrete examples + 3–4 plain-language guided entry journeys + restrained archive-scope line). Service navigation bar + breadcrumbs on detail pages. | Leads cold-landing Torontonians/journalists cleanly; keeps `/data/`, SQL, and raw exports one click deeper; preserves all existing citable permalink URLs. |
| **`#33` Visual Identity, Typography & Restraint** | `1020px` max container, two-thirds prose measure (~75ch), 5px line-height rhythm, `tabular-nums`, right-aligned numeric table columns, underlined body links, dual-tone focus states, neutral palette + single civic accent, explicit ban on the 8 anti-patterns above. | Delivers unmistakable civic authority in static Astro + Tailwind 4 with zero heavy UI frameworks or decorative bloat. |
| **`#34` Data-Honesty & Progressive Disclosure** | Two-layer disclosure: concise inline qualification directly beside figures (e.g., *"Reported minimum (excludes records without amounts)"*, *"Excl. HST"*) + `<details>` disclosure for full methodology/provenance + linked `/glossary/`. Separate visual sections (never merged totals) for the 5 disjoint keyspaces and agency records. | Satisfies every data-honesty rule (undercounts, `hst_basis`, 5 disjoint keyspaces, agency separation) calmly and legibly without alert-banner fatigue. |

---

## Primary Sources Cited

1. **GOV.UK Design System** — Layout (`https://design-system.service.gov.uk/styles/layout/`), Spacing (`https://design-system.service.gov.uk/styles/spacing/`), Typography (`https://design-system.service.gov.uk/styles/typography/`), Colour (`https://design-system.service.gov.uk/styles/colour/`), Links (`https://design-system.service.gov.uk/styles/links/`).
2. **GOV.UK Design System Components** — Summary list & Summary card (`https://design-system.service.gov.uk/components/summary-list/`), Table (`https://design-system.service.gov.uk/components/table/`), Tag (`https://design-system.service.gov.uk/components/tag/`), Details (`https://design-system.service.gov.uk/components/details/`), Accordion (`https://design-system.service.gov.uk/components/accordion/`), Tabs (`https://design-system.service.gov.uk/components/tabs/`), Inset text (`https://design-system.service.gov.uk/components/inset-text/`), Warning text (`https://design-system.service.gov.uk/components/warning-text/`), Notification banner (`https://design-system.service.gov.uk/components/notification-banner/`), Breadcrumbs (`https://design-system.service.gov.uk/components/breadcrumbs/`), Back link (`https://design-system.service.gov.uk/components/back-link/`), Service navigation (`https://design-system.service.gov.uk/components/service-navigation/`), Pagination (`https://design-system.service.gov.uk/components/pagination/`).
3. **GOV.UK Design System Backlog** — Cards discussion (`https://github.com/alphagov/govuk-design-system-backlog`).
4. **GOV.UK Service Manual & Government Design Principles** — Government Design Principles (`https://www.gov.uk/guidance/government-design-principles`), Content Design (`https://www.gov.uk/guidance/content-design`).
5. **Ministry of Justice (MOJ) Design System** — Filter a list pattern (`https://design-patterns.service.justice.gov.uk/patterns/filter-a-list/`).
6. **UK Government Analysis Function** — Data visualisation: tables (`https://analysisfunction.civilservice.gov.uk/policy-store/data-visualisation-tables/`), Communicating quality, uncertainty and change (`https://analysisfunction.civilservice.gov.uk/policy-store/communicating-quality-uncertainty-and-change/`).
7. **UK Public Procurement Portals** — Find a Tender Service (`https://www.find-tender.service.gov.uk/`), Contracts Finder (`https://www.contractsfinder.service.gov.uk/`).
8. **ProPublica Nonprofit Explorer** — (`https://projects.propublica.org/nonprofits/`).
9. **USAspending.gov** — Award/Recipient Profiles, Spending Explorer, Glossary & Data Dictionary (`https://www.usaspending.gov/`).
10. **Open Contracting Partnership** — User-centered procurement portals & OCDS guidance (`https://www.open-contracting.org/`).
11. **U.S. Web Design System (USWDS)** — Card component guidance (`https://designsystem.digital.gov/components/card/`).
12. **Nielsen Norman Group (NN/g)** — Progressive Disclosure (`https://www.nngroup.com/articles/progressive-disclosure/`).
