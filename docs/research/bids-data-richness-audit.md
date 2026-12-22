# Audit: `bids.json` Data Richness & Guardrails for Insight-Driven Views

**Ticket:** [#31](https://github.com/CivicTechTO/toronto-bids-frontend/issues/31) (part of map [#29](https://github.com/CivicTechTO/toronto-bids-frontend/issues/29) — Frontend UX & Information Presentation Overhaul)
**Scope:** Primary-source audit of the frontend export contract, prepare pipeline, record templates, design spec, validation notes, and test fixture.

> **Local export note:** `.data/bids.json` is not checked into the repo or present locally in this workspace. All schema definitions, invariants, and production corpus figures cited below come directly from primary sources in this repository:
> - `src/prepare/types.ts` (authoritative `ExportDoc` & `Prepared` schema)
> - `src/prepare/prepare.ts`, `amounts.ts`, `awards.ts`, `indexes.ts`, `domains.ts`, `titles.ts`, `links.ts`, `slugs.ts`, `validate.ts`, `guard.ts`
> - `src/pages/index.astro`, `about.astro`, `data.astro`, `solicitations/[doc].astro`, `suppliers/[slug].astro`, `council/[ref].astro`, `buyers/index.astro`, `buyers/[slug].astro`
> - `src/components/StatsStrip.astro`, `BidsTable.astro`, `ScopedBids.astro`
> - `src/islands/BrowseTable.tsx`, `src/lib/dates.ts`
> - `docs/superpowers/specs/2026-07-18-frontend-design.md`
> - `docs/buyer-records-validation-2026-10-23.md`
> - `tests/fixtures/bids.fixture.json`

---

## 1. Executive Summary

The `bids.json` export is rich enough to power **compelling, build-time precomputed insight views**—including spending by division/category/year, non-competitive reason breakdowns, supplier award concentration, single-bidder and competition-depth views, data-transparency diagnostics, and agency activity cards—**without shipping the ~24 MB export to browsers**.

However, **naive aggregation will routinely produce misleading numbers**. Every insight view must obey the archive's load-bearing data-honesty rules and account for four structural constraints that are easy to miss:

1. **Outliers & undercounts:** Every dollar total sums `*_numeric` only (excluding `null` and `*_verdict === 'not_an_award'`) and must report `counted` vs. `skipped`. Competitive award totals must additionally surface trimmed sums excluding `IMPLAUSIBLE_AWARD_THRESHOLD` ($1B), because three City-published award lines (~$15B combined) otherwise dominate every chart (`src/prepare/amounts.ts`, `src/components/StatsStrip.astro`).
2. **Disjoint keyspaces & agency separation:** Competitive awards (`document_number`), non-competitive contracts (`workspace_number`), council items (`reference`), and agency records (`buyers[]`) never merge into a single total (`src/prepare/links.ts`, `src/pages/data.astro`). Within `buyers[]`, `portal_listings`, `award_publications`, and `published_awards` are distinct from contract `solicitations`/`awards`/`bids` (`src/prepare/types.ts`, `docs/buyer-records-validation-2026-10-23.md`).
3. **Bid-record asymmetry & `bid_scopes`:** The City does not publish bidder lists for most awards, and the Bid Award Panel corpus ended on `2025-10-01` (replaced by Award Summary Forms for awards >$500K only) (`src/pages/about.astro`, `src/pages/solicitations/[doc].astro`). Furthermore, multi-lot / multi-alternative procurements now carry structured `bid_scopes` + `bid_scope_summary` (`src/prepare/types.ts`, `src/components/ScopedBids.astro`), and `AwardRow` has **no `hst_basis` field**, which strictly limits bid-spread and bid-vs-award comparisons.
4. **Sparsity, nullability, and non-normalized text:** 46.5% of solicitations have `title === null` (`src/prepare/titles.ts`); `division`, `category`, `award_date`, `contract_date`, `reason`, `supplier_id`, and `hst_basis` are all nullable; future-dated `contract_date` values exist (up to `2026-12-18`); and `2009–2012` `composite_awards` are no longer exported (`src/prepare/guard.ts`, `src/pages/about.astro`).

---

## 2. Non-Negotiable Data-Honesty Guardrails

Any new build-time summary module (e.g., `src/prepare/insights.ts`) must enforce these rules from the existing prepare layer:

| # | Rule | Primary Source | Implication for Visuals & Summaries |
|---|---|---|---|
| 1 | **Dual-provenance award dedupe** | `src/prepare/awards.ts`, `prepare.ts` | Always aggregate from `Prepared.dedupedAwardsByDoc` (keyed by `supplier_name_raw + award_amount + award_date`, `odata` wins over `ckan_awarded`). Never dedupe by `(document_number, supplier_id)` because standing-offer call-ups legitimately repeat suppliers. |
| 2 | **Three amount tiers & undercounts** | `src/prepare/amounts.ts` | Sum `*_numeric` only; exclude `*_verdict === 'not_an_award'` and `numeric === null`. Every aggregate must carry `{ total, counted, skipped }` and label itself a machine-parseable undercount. |
| 3 | **Implausible award outliers** | `src/prepare/amounts.ts`, `StatsStrip.astro` | `IMPLAUSIBLE_AWARD_THRESHOLD = 1_000_000_000` ($1B). Three City-published lines (~$15B total, e.g., $9.05B to an individual) distort sums. Any competitive-dollar chart or ranking should default to or pair with the trimmed figure and explicitly note the dropped outlier count. |
| 4 | **Four disjoint keyspaces** | `src/prepare/links.ts`, `src/pages/data.astro` | Never sum competitive awards (`document_number`) + non-competitive (`workspace_number`) + agencies (`buyers[]`) into one figure. Keep them in separate panels/tabs/series with separate axes. |
| 5 | **Bid `hst_basis` separation** | `src/prepare/domains.ts`, `BidsTable.astro`, `ScopedBids.astro` | Flat bids split across `'including'` (~10k), `'excluding'` (~5.4k), and `null`. Scoped prices add `'net_of_HST'` and `'net_of_all_applicable_taxes'`. Never compare or aggregate bid prices across tax bases. |
| 6 | **Title nullability & recovery** | `src/prepare/titles.ts` | `title === null` (3,464 / 7,444 = 46.5%) means the City published no title; use `displayTitle()` + untitled marker. Recovered titles carry `title_source`. |
| 7 | **Category normalization** | `src/prepare/titles.ts` | Fold `'Goods & Services'` (91) into `'Goods and Services'` (2,364) via `normalizeCategory()` for all charts and facets. |
| 8 | **Unstable `supplier_id`** | `src/prepare/slugs.ts`, `src/prepare/links.ts` | `supplier_id` is rebuilt nightly and is build-internal only. Always key supplier insights, rankings, and links by `supplierSlug(supplier_key)` (which merges duplicate `supplier_id`s sharing a `supplier_key` in `buildSupplierRollups`). |
| 9 | **Agency separation & record kinds** | `src/prepare/types.ts`, `guard.ts`, `buyers/[slug].astro`, `docs/buyer-records-validation-2026-10-23.md` | Agency records never enter City headlines. Within a buyer, keep contract records (`solicitations`/`awards`/`bids`) separate from `portal_listings` (shared `native_ref` ≠ distinct contract), `award_publications`, and `published_awards` (`publication_month` ≠ `award_date`; `title_extracted` is extracted). Render `value_confidential === 1` as withheld, distinct from missing. |
| 10 | **Stale "Open" status & future dates** | `src/lib/dates.ts`, `solicitations/[doc].astro`, `src/pages/data.astro` | Compare `submission_deadline` against `meta.generated_at` via `deadlinePassed()` so expired "Open" records aren't presented as live tenders. Clamp or explicitly call out future-dated `contract_date` rows (up to `2026-12-18`). |
| 11 | **Unlinked buckets & retired tables** | `src/prepare/prepare.ts`, `guard.ts`, `src/pages/data.astro` | `unlinked_awards` are included in `dedupedAwardsByDoc` (and `headline.awardedTotal`) but have no parent `Solicitation` (so no `division`, `category`, or `issue_date`). `composite_awards` (2009–2012) were retired from exports (`RETIRED_KEYS` in `guard.ts`). |

---

## 3. Reliability Matrix: Candidate Insight-Driven Summaries & Visuals

| Candidate Insight / Visual | Reliability | Verdict | Key Constraints & Required Guardrails |
|---|---|---|---|
| **Competitive spending by year** | High | **Green (with guardrails)** | Use `dedupedAwardsByDoc`, `sumAwardNumericExcludingOutliers()`, show `counted`/`skipped` + outlier note. Choose axis cleanly: `award_date` (nullable) vs. `issue_date` (always string, excludes `unlinked_awards`). Note post-2012 coverage only (2009–2012 `composite_awards` retired). |
| **Competitive spending by division / category / RFx type** | High | **Green (with guardrails)** | Join via `solByDoc`; apply `normalizeCategory()`; bucket `division === null` and `unlinked_awards` explicitly ("Not stated" / "Unlinked"). Watch for raw division encoding artifacts (e.g., `"Children?s Services"` in fixture). |
| **Non-competitive spending & counts by reason, division, and year** | High | **Green (with guardrails)** | Separate keyspace—never merge with competitive totals. Filter `contract_amount_verdict !== 'not_an_award'` & non-null numeric; clamp/flag future `contract_date`s; group long-tail `reason` values into Top-N + Other + "(Not stated)". |
| **Top suppliers & supplier concentration (per keyspace)** | High | **Green (with guardrails)** | Separate rankings for City competitive awards vs. non-competitive contracts. Key by `supplier_key` slug; show `operatingName()` for numbered companies; surface trimmed vs. raw totals for outlier transparency. |
| **Data-completeness & transparency scorecard** | Very High | **Green** | `title === null` vs. recovered (`title_source`) vs. native; `Open` active vs. stale-open (`deadlinePassed`); `documents` coverage by source; `codedDomains()`; `unlinked_*` counts. Zero data-honesty risk and directly explains the archive's limits. |
| **Agency / buyer overview cards & timelines** | Medium-High | **Amber (strict separation)** | Never merge into City totals. Show counts per record kind (`solicitations`, `portal_listings`, `awards`, `published_awards`, `bids`), `partnered`/`funding_share` badges, `value_confidential` count, and coverage cutoffs (e.g., Exhibition Place stops `2019-08-27`; Toronto Hydro absent). Label `publication_month` as publication month, not award date. |
| **Sole-bidder rates & bidder-count distributions** | Medium | **Amber (strict denominator & scope rules)** | Denominator MUST be *records with a captured bid table*, NOT all solicitations. Annotate the `2025-10-01` regime break (Bid Award Panel ended; Award Summary Forms cover >$500K only). Exclude `bid_scopes` from flat `nb === 1` counts (use `bid_scope_summary.participating_firms` only if `unresolved_party_cells === 0`). Filter non-bidder header artifacts. |
| **Supplier bid-to-win history & win rate** | Medium | **Amber (conditional)** | Restrict denominator to non-scoped bids on records with a resolved deduped award (`Won` vs. `Lost`, excluding `—` and `Scoped responses`, matching `suppliers/[slug].astro`). Note unattributed `supplier_id === null` bids. |
| **Bid-spread distributions (lowest vs. 2nd lowest)** | Low-Medium | **Amber (narrow subset only)** | Compute ONLY on flat (non-scoped) bid tables with ≥2 parseable `bid_price_numeric` rows sharing the **exact same non-null `hst_basis`**. Exclude `bid_scopes` unless restricted to a single scope with identical `value_kind === 'money'`, `unit`, `price_basis`, and `hst_basis`. State sample size (`N` eligible competitions out of total). |
| **Bid-price vs. Award-amount variance ("markup / discount")** | Very Low | **Red (do not build)** | `AwardRow` has **no `hst_basis` field** (`src/prepare/types.ts:10`), whereas `BidRow` splits ~10k incl. HST vs. ~5.4k excl. HST. Comparing `bid_price_numeric` against `award_amount_numeric` risks a systematic 13% HST mismatch. |
| **Combined "Total City Spend" (competitive + non-competitive + agencies)** | Invalid | **Red (do not build)** | Explicitly prohibited by data rules 3 and 9 (`src/prepare/links.ts`, `src/pages/data.astro`, `docs/superpowers/specs/2026-07-18-frontend-design.md`). |
| **All-solicitation sole-bidder rate (`sole / total solicitations`)** | Invalid | **Red (do not build)** | Most solicitations have no published bid table (`solicitations/[doc].astro:161-166`). Dividing by all solicitations drastically understates the true rate and implies missing bid tables mean multi-bidder competitions. |

---

## 4. Deep-Dive Findings by Insight Domain

### 4.1 Competitive Spending by Division, Category, RFx Type, and Year
- **What is reliably available:**
  - `Solicitation` guarantees `document_number: string` and `issue_date: string` (`src/prepare/validate.ts:55-56`).
  - `division`, `category`, `rfx_type`, and `wards` are nullable (`src/prepare/types.ts:18`).
  - `AwardRow` provides `award_amount_numeric: number | null`, `award_amount_verdict?: string | null`, and `award_date: string | null` (`src/prepare/types.ts:10`).
- **Build-time rules required:**
  1. Start from `Prepared.dedupedAwardsByDoc` (already dual-source deduped by `dedupeAwards()`).
  2. Aggregate with `sumAwardNumericExcludingOutliers()` (and retain `sumAwardNumeric()` raw totals + `outliers` count) so the 3 awards >$1B don't flatten every other bar on a division or year chart to near-zero (`src/prepare/amounts.ts:39-61`).
  3. Apply `normalizeCategory(sol.category)` so `'Goods & Services'` and `'Goods and Services'` do not split into two bars (`src/prepare/titles.ts:21-24`).
  4. **Time-axis choice:**
     - Grouping by **solicitation `issue_date` year** is 100% populated for linked solicitations, but excludes `unlinked_awards` (which have no `Solicitation` record) and can differ from `award_date` by a year (e.g., fixture `0101110129`: `issue_date: 2011-11-18`, `award_date: 2012-04-02`).
     - Grouping by **`award_date` year** includes `unlinked_awards`, but must bucket `award_date === null` explicitly.
     - Whichever axis is chosen, state it clearly in the chart subtitle and note that 2009–2012 `composite_awards` are not in the export (`src/pages/about.astro:18`).
  5. **Sparsity & dirty-value caveats:**
     - `division === null` occurs on real awarded solicitations (e.g., fixture `1669551201`), and raw division strings can contain encoding artifacts (e.g., `"Children?s Services"` on fixture `0902130156`). Group nulls as `"Division not stated"` rather than dropping them.
     - **Existing index bug to avoid replicating:** `buildSolicitationIndex()` (`src/prepare/indexes.ts:48`) sets `a: dedupedRows.length > 0 ? total.total : null`. When a solicitation has award rows that are all unparseable or `not_an_award` (e.g., fixture `0113130187` with `"18322.19253664.44"` / verdict `"corrupt"`, or `4462198346` with `award_amount: null`), `total.counted === 0` yet `a` becomes `0` instead of `null`. Any insight computation must check `total.counted > 0` before treating a solicitation as having a parseable award amount.

### 4.2 Non-Competitive (Sole-Source) Contract Breakdowns
- **What is reliably available:**
  - `NonCompetitive` (`~2,856` rows per design spec; `2,955` in fixture `meta.sources`) has `workspace_number` (required), `reason`, `division`, `contract_date`, `supplier_id`, `supplier_name_raw`, `contract_amount_numeric`, and `contract_amount_verdict` (`src/prepare/types.ts:19`).
  - Unlike competitive awards, non-competitive rows come from a single feed (`odata_noncompetitive`) and do not require dual-source deduping.
- **Build-time rules required:**
  1. Never merge with competitive awards into a combined spend total. Side-by-side comparison cards are acceptable only when clearly separated as distinct keyspaces with separate totals and caveats.
  2. Sum `contract_amount_numeric` excluding `contract_amount_verdict === 'not_an_award'` and `null` via `sumAwardNumeric()`, displaying `counted` and `skipped`.
  3. **Date clamping:** Future-dated `contract_date` values exist (up to `2026-12-18`, per `src/pages/data.astro:191` and design spec rule 7). Time-series charts should clamp the x-axis at `meta.generated_at` year (or isolate future-dated rows in a callout) and bucket `contract_date === null`.
  4. **Reason & division cardinality:** `reason` and `division` are nullable strings; bucket `null` as `"Not stated"` and cap reason charts at Top-N + `"Other"` so long-tail free-text reasons remain readable.

### 4.3 Sole-Bidder Rates & Competition-Depth Distributions
- **Why this is high-value but treacherous:**
  - The home page already links to `/solicitations/?sole=yes` ("Which solicitations drew only a single bidder?") (`src/pages/index.astro:40`), and supplier pages show "Single-bidder appearances" (`src/pages/suppliers/[slug].astro:257`).
  - However, **four distinct pitfalls** constrain what we can honestly compute:
    1. **Selection bias / missing bid tables:** Most City solicitations have `bids.length === 0` because the City only published bid tables in Bid Award Panel agendas and (from `2025-10-01` onward) Award Summary Forms for awards **>$500K** (`src/pages/about.astro:21`, `src/pages/solicitations/[doc].astro:161-166`). Therefore, any sole-bidder rate MUST use **solicitations/council items with ≥1 captured bid** as the denominator, and any trend over time MUST annotate the `2025-10-01` regime shift (dropping small awards changes the underlying mix of contracts).
    2. **Scoped bids (`bid_scopes` / `bid_scope_summary`):** Recent exports include structured `bid_scopes` and `bid_scope_summary` for multi-lot, multi-year, or multi-alternative competitions (`src/prepare/types.ts:12-15`, `tests/fixtures/bids.fixture.json` has 6 such solicitations). In these records:
       - Flat `sol.bids.length` does **not** equal the number of competing firms (e.g., fixture `1002133108` has 8 scopes, 48 response observations, 20 explicit `"No Bid"` cells, and 4 `participating_firms`).
       - `bid_scope_summary.unresolved_party_cells > 0` means some source party names could not be resolved to firms and are excluded from `participating_firms` (e.g., fixture `0902130156`: `unresolved_party_cells: 1`).
       - Note an existing edge case: `src/pages/suppliers/[slug].astro:61` properly returns `false` in `isSoleBidder()` when `entry.scoped` is true, whereas `src/prepare/indexes.ts:49` + `src/islands/BrowseTable.tsx:63,76` filter `sole=yes` by `nb === 1` (`sol.bids.length + councilBids === 1`) without checking `bid_scopes`. Insight computations should use `bid_scope_summary.participating_firms` (only when `unresolved_party_cells === 0`) for scoped solicitations, or exclude scoped solicitations from flat single-bidder counts and state that exclusion.
    3. **Scraped non-bidder rows in `bids[]`:** In `tests/fixtures/bids.fixture.json`, solicitation `4462198346` (source `award_summary`) contains a bid row with `bidder_name_raw: "Report/ Agenda Item Number (i.e. 2025.GG##.##)"`, `supplier_id: null`, `bid_price: null`. While `supplier_id === null` can also occur on legitimate unresolved bidders (the other two rows on `4462198346` have `supplier_id: null` with real prices and `(Lot A)` / `(Lot B)` suffixes), naive counts of `bids.length` without inspecting `bid_scopes` or null-price/null-supplier rows can misclassify bidder counts.
    4. **Unlinked & pre-2019 council bids:** Council bids with `document_number === null` (pre-2019) do not join to `solicitations` (`src/prepare/links.ts:15-17`), and `unlinked_bids` do not match any exported solicitation (`src/prepare/types.ts:32`). If reporting competition depth across the whole bid corpus, report Solicitation-linked competitions and Council-only competitions separately (or clearly state that the chart covers `solicitations` only).

### 4.4 Bid-Spread Distributions & Price Competitiveness
- **What is computable (narrow, explicitly scoped subset):**
  - Within a single **flat (non-scoped)** solicitation or council item, if there are **≥2 bids** with non-null `bid_price_numeric > 0` and the **exact same non-null `hst_basis`** (`'including'` or `'excluding'`), we can reliably compute:
    - Percentage spread between lowest and second-lowest bid: `(p2 - p1) / p1`.
    - Percentage spread between lowest and highest bid: `(pMax - p1) / p1`.
    - Whether the lowest-priced bid matched the awarded supplier (only when a deduped award exists and `supplier_id` matches; note that RFPs/nRFPs are scored on technical + price criteria, so "lowest bid did not win" is expected for RFPs and should be stratified by `rfx_type`—RFQ/RFT vs. RFP/NRFP).
- **What is NOT reliably computable:**
  - **Cross-`hst_basis` spreads:** Any competition mixing `'including'`, `'excluding'`, or `null` `hst_basis` MUST be excluded from price-spread calculations (`src/prepare/domains.ts:52`, `src/components/BidsTable.astro:52`).
  - **Scoped bid spreads (`bid_scopes`):** `ScopedPrice` includes `value_kind: 'money' | 'discount_percentage' | 'other'`, `unit`, `price_header`, `price_basis`, and 4 `hst_basis` values (`src/prepare/types.ts:12`). Comparing prices across scopes, lots, alternatives, units, or discount percentages is invalid (`src/components/ScopedBids.astro:45`). Exclude `bid_scopes` from general bid-spread charts unless explicitly restricted to single-scope, `value_kind === 'money'`, matching `unit` + `price_basis` + non-null `hst_basis`.
  - **Bid-price vs. Award-amount deltas:** `AwardRow` (`src/prepare/types.ts:10`) has **no `hst_basis` field**. Comparing `bid_price_numeric` (known HST basis) to `award_amount_numeric` (unknown HST basis, and potentially multi-year/multi-line) is unsafe and should not be built.

### 4.5 Supplier Win Histories & Concentration
- **What is reliably available:**
  - `Prepared.rollupsBySlug` (`src/prepare/links.ts:50-141`) already merges multiple `supplier_id`s sharing a `supplier_key` into one `SupplierRollup`, with separate `totals.cityAwards` and `totals.noncompetitive`, plus `awards[]`, `noncompetitive[]`, `bids[]`, and `suspended[]`.
  - `operatingName(supplier.variants)` (`src/prepare/titles.ts:44-59`) extracts human-readable trade names from numbered Ontario corporations (e.g., `"614128 Ontario Ltd, O/A Trisan Construction"` → `"Trisan Construction"`).
- **Build-time rules required:**
  1. **Separate leaderboards:** Top suppliers by City competitive awards (`totals.cityAwards`) and top suppliers by non-competitive contracts (`totals.noncompetitive`) must remain separate tables/charts.
  2. **Outlier handling:** Apply `sumAwardNumericExcludingOutliers()` to supplier competitive totals as well, or badge any supplier whose raw total includes an award >$1B so one corrupted row doesn't make an individual appear as Toronto's #1 contractor.
  3. **Win-rate denominators:** Match `src/pages/suppliers/[slug].astro:50-56`: only count bids as `Won` or `Lost` when `!entry.scoped` and the resolved `document_number` has ≥1 deduped award in `dedupedAwardsByDoc`. Bids with outcome `'—'` (no award record) or `'Scoped responses'` must be excluded from win-rate percentages and disclosed in the caption.
  4. **Unattributed rows:** Awards, non-competitive contracts, and bids with `supplier_id === null` never enter any `SupplierRollup` (`src/prepare/links.ts:88,94,100`). Supplier concentration shares (e.g., "Top 20 suppliers' share of parseable awards") must note that unattributed rows (`supplier_id === null`) are outside the supplier-attributed total.
  5. **Standing-offer repetition:** Multiple award lines on the same solicitation for the same supplier are legitimate call-ups (`src/prepare/awards.ts:8-10`). Label counts as **"award lines"** (or deduplicated distinct `document_number`s when counting "solicitations won")—never conflate the two.

### 4.6 Agency / Buyer Records (`buyers[]`)
- **What is reliably available:**
  - Each `Buyer` carries `slug`, `name`, `kind`, `partnered` (`0 | 1`), `funding_share: number | null`, `platform`, `notes`, `first_seen`, plus up to **six** distinct record arrays (`src/prepare/types.ts:29-31`):
    - Contract records: `solicitations`, `awards` (with `value_confidential: number`), `bids`.
    - Portal & publication records: `portal_listings`, `award_publications`, `published_awards` (joined by `publication_key`, with optional `evidence_json`).
  - Per `docs/buyer-records-validation-2026-10-23.md`, production data already includes non-trivial agency volume (e.g., 412 Library portal listings, 122 Zoo postings, 249 TRCA postings, 508 Waterfront published award claims, 510 Waterfront publication entries).
- **Build-time rules required:**
  1. **Never merge into City headlines or City charts.** Present agencies in a dedicated section or per-buyer view.
  2. **Respect record-kind semantics:**
     - `portal_listings` cannot be counted as "distinct contracts" because separate postings can share a `native_ref` (`src/pages/buyers/[slug].astro:119`).
     - `published_awards` have `publication_month` (via their linked `award_publications` entry), NOT `award_date` (`src/pages/buyers/[slug].astro:137`). Any timeline for Waterfront-style published awards must label its x-axis **"Publication month"**.
     - `awards` with `value_confidential === 1` must be counted as **"value withheld (confidential)"**, separate from null/unparseable amounts (`src/pages/buyers/[slug].astro:91-93`).
  3. **Honest coverage & empty states:** Always show `Captured since <first_seen>`, `partnered` / `funding_share`, and known gaps (Exhibition Place stops `2019-08-27`; Toronto Hydro publishes no record at all — `src/pages/about.astro:19-20`).

### 4.7 Capital Projects & Suspended Firms
- **`capital_projects[]` (~46 rows):** Useful as a standalone **"Upcoming Capital Pipeline"** summary (counts by `delivery_division`, `type_of_work`, `target_sourcing_year`, and `estimated_range` bands like `"Up to $5M"`, `"$5M to $50M"`). Must be explicitly labeled as a **City forecast, not open tenders and not awarded spend** (`src/pages/index.astro:52`). `estimated_range` is a categorical string band, not a summable number.
- **`suspended_firms[]` (~3 rows):** Best surfaced as a compact accountability callout linking each suspended firm to its `SupplierRollup` (historical awards/bids if `supplier_id !== null`) and `CouncilItem` (`council_authority`). Do **not** parse `start_date`/`end_date` as ISO dates—fixture values include `"December 16, 2025"`, `"November 27, 28, and 29, 2012"`, and `"N/A"` (`tests/fixtures/bids.fixture.json`).

---

## 5. Sparsity, Nullability & Schema-Constraint Reference

| Entity / Field | Nullable / Sparse? | Observed / Documented Caveat | Safe Handling in Build-Time Aggregates |
|---|---|---|---|
| `Solicitation.title` | **Yes (46.5% null)** | 3,464 / 7,444 published untitled (`titles.ts:4`) | Use `displayTitle()`; track untitled & `title_source` rates as a transparency metric. |
| `Solicitation.division` | **Yes** | Null on some awarded docs; encoding artifacts (e.g., `"Children?s Services"`) | Bucket `null` as `"Not stated"`; preserve raw value on record pages. |
| `Solicitation.category` | **Yes** | `'Goods & Services'` (91) vs `'Goods and Services'` (2,364) | Always pass through `normalizeCategory()`. |
| `Solicitation.status` | Non-null string | `'Open'` includes expired deadlines (`dates.ts:1-16`) | Split `'Open'` into active vs. stale-open using `deadlinePassed(deadline, meta.generated_at)`. |
| `Solicitation.issue_date` | Non-null string | Validated as string (`validate.ts:56`) | Safe for solicitation-year grouping; does not cover `unlinked_awards`. |
| `AwardRow.award_amount_numeric` | **Yes** | Unparseable strings (`"kj"`, `"31.65/MT"`, `"18322.19253664.44"`), `not_an_award`, and 3 outliers >$1B | Use `sumAwardNumericExcludingOutliers()`; distinguish `counted === 0` from `$0`. |
| `AwardRow.hst_basis` | **Absent** | Field does not exist on `AwardRow` (`types.ts:10`) | Do not compute bid-vs-award dollar deltas. |
| `AwardRow.award_date` | **Yes** | Can be null; can be in a different year than `issue_date` | Bucket `null` explicitly if grouping by award year. |
| `BidRow.hst_basis` | **Yes** | Splits ~10k `'including'`, ~5.4k `'excluding'`, plus `null` | Never mix bases in any price comparison or spread chart. |
| `BidRow.bid_price_numeric` | **Yes** | Null on unpriced / non-compliant / `bd_report` / header-artifact rows | Require non-null numeric > 0 for price stats; count excluded rows. |
| `BidRow.supplier_id` | **Yes** | Null on unresolved bidders & scraped header artifacts (`4462198346`) | Exclude from supplier rollups; note unattributed count. |
| `Solicitation.bid_scopes` | Optional array | Multi-lot / multi-alternative responses with `no_bid`, `unresolved`, `discount_percentage` | Never flatten into `nb === 1` sole-bidder checks or simple price spreads. |
| `NonCompetitive.contract_date` | **Yes** | Future dates exist up to `2026-12-18` (`data.astro:191`) | Clamp time-series axis at `generated_at` year; bucket nulls & future rows separately. |
| `NonCompetitive.reason` / `division` | **Yes** | Nullable strings | Bucket `null` as `"Not stated"`; group long tail into `"Other"`. |
| `Buyer.awards[].value_confidential` | `0 \| 1` | `1` means value withheld by agency (`buyers/[slug].astro:91`) | Count withheld awards separately from missing/unparseable amounts. |
| `Buyer.portal_listings[]` | Optional array | `native_ref` nullable & non-unique across postings | Never count as distinct contracts. |
| `Buyer.published_awards[]` | Optional array | Only has `publication_month` (on linked `award_publications`), not `award_date` | Label timelines as publication month, not award date. |
| `SuspendedFirm.start_date` / `end_date` | **Yes (free text)** | Non-ISO strings (`"November 27, 28, and 29, 2012"`, `"N/A"`) | Display verbatim; do not parse as ISO dates. |
| `composite_awards` | **Retired** | Removed from exports (`guard.ts:24`, `about.astro:18`) | Do not build 2009–2012 award continuity charts. |

---

## 6. Recommended Build-Time Implementation Strategy

1. **Add a pure prepare module (`src/prepare/insights.ts`)** that consumes `Prepared` at build time and emits small, typed summary objects (and/or static JSON under `/indexes/insights.json`)—keeping all heavy aggregation out of the browser and ensuring every visual is unit-tested against `tests/fixtures/bids.fixture.json`.
2. **Standardize a `MetricSum` / `CaveatedSeries` shape** so every chart component automatically renders:
   - `counted` and `skipped` counts (undercount transparency),
   - `outliers` dropped (when `IMPLAUSIBLE_AWARD_THRESHOLD` applies),
   - `regimeBreaks` or `coverageNotes` (e.g., `2025-10-01` Bid Award Panel cutoff; post-2012 competitive coverage).
3. **Fix two small existing edge cases before building insight visuals on top of the current indexes:**
   - In `src/prepare/indexes.ts:48`, emit `a: total.counted > 0 ? total.total : null` instead of `dedupedRows.length > 0 ? total.total : null`, so solicitations whose awards are all unparseable/`not_an_award` aren't indexed as `$0`.
   - For sole-bidder filtering (`src/prepare/indexes.ts:49` and `src/islands/BrowseTable.tsx:63,76`), align with `src/pages/suppliers/[slug].astro:61` so scoped multi-lot solicitations (`bid_scopes`) aren't misclassified by raw flat row counts.
