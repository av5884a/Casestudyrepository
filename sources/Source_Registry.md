# Source Registry

Central registry of all source materials for the case study, with quality tier classification.

> **Note**: This file is auto-maintained by `/add-sources`. You do not need to edit it manually.
>
> If you previously used `Source_Links.md`, that file is kept for reference. This registry replaces it.

---

## Source Summary

| Tier | Count | Description |
|------|-------|-------------|
| T1 — Primary | 0 | Full-text source in `sources/` folder |
| T2 — Partial | 37 | Partial text, search-derived, or paywalled |
| T3 — Referenced | 1 | Cited but not in repo; unverified |
| **Total** | **38** | |

> **Honest note on tiers (2026-12-15):** every source was captured through AI web search or an AI fetch tool, which returns extracts rather than full documents. That is why nothing is T1. Verbatim excerpts are marked as such in each file; AI-written summaries are marked "paraphrase only." Before submission, the author should open the live URL for any quote or number the Main Case relies on.

### Tier Definitions

- **Tier 1 (T1)**: Full-text primary source physically present in the `sources/` folder. Can be read and quoted directly. Examples: full transcript, downloaded PDF, complete article text.
- **Tier 2 (T2)**: Partial text available — extracted quotes, search snippets, or paywalled content where only key passages were captured. Source exists but cannot be fully verified.
- **Tier 3 (T3)**: Referenced only — cited in the case but the full source is not in the repository. May be from AI general knowledge, web search results, or sources that could not be downloaded. Requires verification before publication.

### Independence Classification

Tier measures **access** (do we have the full text?). Independence measures **interest** (who made this, and what do they gain?). A full-text transcript of a vendor-sponsored podcast is T1 *and* compromised — both facts must be recorded.

- **INDEPENDENT** — No commercial, employment, or personal interest in how the subject is portrayed. Example: a staff reporter at a general-interest outlet.
- **INTERESTED** — Producer has a stake: a consultancy summarizing its own report, a vendor whose product appears, a law firm selling related counsel, a podcast episode with a sponsor in the same industry, an interviewer with a long professional relationship to the subject.
- **COMPANY** — Produced or controlled by the case subject: press releases, filings, blog posts, official bios, company-supplied roadmaps.
- **UNKNOWN** — Could not establish. Treat as INTERESTED until resolved.

Record the *specific* interest, not just the label: "INTERESTED — episode sponsored by Outshift by Cisco (AI vendor)" or "INTERESTED — McKinsey partner summarizing McKinsey's own report; 18-year colleague of the protagonist."

Note: a company-produced source can be excellent evidence *of what the company says*. The classification is not a quality judgment — it is a caution about which claims the source can settle on its own.

### Processing Status

Record how the text reached its current form. This governs whether it can support verbatim quotation:

- **VERBATIM** — Official transcript, published article text, or filing. Quotable directly.
- **EDITED** — The source states it was edited (e.g., "edited for clarity and length"). **Cannot support verbatim quotation** — use indirect speech, or quote with an explicit note that the source is an edited transcript.
- **ASR** — Machine speech-to-text with no human correction and no audio available for adjudication. Expect corrupted names and terms. Quote only with the bracket convention, and never claim verbatim accuracy.
- **EXTRACTED** — Text pulled from a PDF (layout artifacts possible, content faithful). Quotable with care.

A source that is EDITED or ASR may still be T1 for access purposes, but the case must not assert that its quotations are verbatim.

---

## Primary Interviews & Transcripts

| # | Source | Tier | Date | Speakers | Independence | Local File | Key Content |
|---|--------|------|------|----------|--------------|------------|-------------|
| S32 | Investor Day 2025 transcript (Deere PDF) | T2 | 2025-12-08 (posted 12-09) | Transcript | COMPANY | transcripts/S32_Deere_Investor_Day_2025_transcript.md | May: "This wasn't simply a matter of repositioning or tweaking a business model"; invest "regardless of where we are in the cycle" |
| S38 | FTC v. Deere court filings (complaint, amended complaint, joint motion) | T2 | 2025-01-15 / 2025-02-07 / 2026-07-08 | Court filings (FTC, states, Deere) | INTERESTED (parties) | transcripts/S38_FTC_v_Deere_court_filings_2025.md | FTC, IL, MN sued Jan 15, 2025; AZ, MI, WI joined Feb 7, 2025; June 9, 2025 motion denied |
| S33 | Investor Day 2025 transcript (StockAnalysis) | T2 | 2025-12 | Transcript aggregator | UNKNOWN | transcripts/S33_StockAnalysis_Deere_Investor_Day_2025_transcript.md | Cross-check of S32 |
| S31 | Business Roundtable member bio: John C. May | T2 | undated | Association website | INTERESTED (likely company-supplied) | transcripts/S31_Business_Roundtable_John_May_bio.md | CIO; president, Agricultural Solutions; president, Worldwide Ag & Turf; COO 2019; CEO Nov 2019; chairman May 2020 |
| S25 | Directors & Boards roster entry: John C. May | T2 | 2022 | Trade publication | INDEPENDENT (bio likely company-supplied) | transcripts/S25_Directors_and_Boards_John_May_roster.md | Joined Deere 1997 after five years at KPMG Peat Marwick; CEO 2019, chairman mid-2020 |
| S18 | John C. May official bio + career background (Deere; MarketScreener) | T2 | 2026 | — (bio) | COMPANY / aggregator | transcripts/S18_Deere_leadership_bio_and_background.md | Chairman & CEO; CEO since Nov 2019; 75,000+ employees; Smart Industrial; UNH / U. Maine MBA |
| S19 | NBIM *In Good Company* podcast — John May interview | T3 | 2026-09-02 | John May; Nicolai Tangen | INDEPENDENT host (NBIM is an index shareholder) | transcripts/S19_NBIM_podcast_John_May_2026-09-02.md | No transcript captured — publisher summary only (subscriptions, autonomy by 2030, right to repair). No quotes usable. |

---

## Financial Sources

| # | Source | Tier | Date | Type | Independence | Local File | Key Data |
|---|--------|------|------|------|--------------|------------|----------|
| S01 | Deere Q4 & FY2026 earnings release | T2 | 2026-11-25 | Press release | COMPANY | financial/S01_Deere_Q4_FY2026_earnings_release_2026-11-25.md | FY26 net income $4.86B; revenue $47.7B; PPA Q4 sales −15%; May quotes; FY27 outlook |
| S02 | Investor Day 2025 — refined LEAP Ambitions (+ Quartr, Digital Commerce 360) | T2 | 2025-12-08 | Investor presentation | COMPANY / INDEPENDENT press | financial/S02_Deere_Investor_Day_LEAP_Ambitions_2025-12-08.md | 1M connected machines; 500M engaged acres → 600M by 2030; 1M monthly digital users; 20% OROS; SaaS |
| S03 | 2025 Business Impact Report | T2 | 2026 | Annual impact report | COMPANY | financial/S03_Deere_2025_Business_Impact_Report.md | $45.68B; ~500M engaged acres; 147M highly engaged; 409K monthly digital users |
| S04 | FY2022 Annual Report — original LEAP targets; 2023 proxy | T2 | 2023 | SEC filings | COMPANY | financial/S04_Deere_FY2022_Annual_Report_original_LEAP_targets.md | 2026 targets: 500M engaged acres, 50% highly engaged, autonomous battery-electric tractor |
| S26 | FY2025 Form 10-K — segments and products | T2 | 2025-11 | SEC filing | COMPANY | financial/S26_Deere_FY2025_10-K_segment_products.md | PPA products: 4WD/track and row crop tractors, harvesters, cotton and sugarcane equipment, tillage/seeding/application/crop care |
| S36 | 2024 Business Impact Report | T2 | 2025 | Annual impact report | COMPANY | financial/S36_Deere_2024_Business_Impact_Report.md | 455M engaged; 125M highly engaged; 775K connected machines |
| S37 | 10-K excerpts FY2022/2023/2025 | T2 | 2022–2025 | SEC filings | COMPANY | financial/S37_Deere_10-K_excerpts_strategy_and_revenue.md | Production systems; tech stack layers; segment definitions; bundled technology revenue |
| S24 | FY2017 Form 10-K — Note 4, Blue River acquisition | T2 | 2017-12-18 | SEC filing | COMPANY | financial/S24_Deere_FY2017_10-K_Blue_River_acquisition.md | Acquired Sept 2017; ~$284M net of cash + $21M escrow; computer vision and machine learning |
| S05 | Q1 FY2026 Form 10-Q — R&D line | T2 | 2026-02 | SEC filing | COMPANY | financial/S05_Deere_Q1_FY2026_10-Q_R&D.md | R&D $554M vs $526M (column reading confirmed by author 2026-12-15) |

---

## News Coverage

| # | Source | Tier | Date | Publication | Author | Independence | Key Content |
|---|--------|------|------|-------------|--------|--------------|-------------|
| S06 | FTC settlement press release + case page | T2 | 2026-07-08 | FTC.gov | FTC | INTERESTED (plaintiff) | Terms of 10-year order; Guarnera quote |
| S07 | AP coverage of FTC settlement (+ DTN, Farm Policy News) | T2 | 2026-07-08 | AP / CBS / ABC | Sarah Raza | INDEPENDENT | Second settlement of 2026; Deere called suit baseless; NFU reaction |
| S08 | $99M class-action settlement | T2 | 2026-04-06 | Reuters; AP | Staff | INDEPENDENT | $99M fund; 10-year digital tool access; no finding of wrongdoing |
| S09 | Deanna Kovar interview | T2 | 2026-03-10 | DTN/Progressive Farmer | Dan Miller | INDEPENDENT (Deere exec subject) | **EDITED** — "edited for clarity and context"; $1.2B tariffs; 3 yrs double-digit decline; Precision Essentials |
| S10 | May statements in FY26 quarterly releases | T2 | 2026-02-19 / 02-24 / 05-21 | DTN; Bloomberg | Hirtzer et al. | INDEPENDENT reporting COMPANY statements | "2026 represents the bottom of the current cycle"; R&D through the cycle; 275 recalled workers |
| S11 | CES 2025 second-gen autonomy | T2 | 2025-01-06 | DTN; Deere; Farms.com | Dan Miller | INDEPENDENT / COMPANY | Hindman: "No one is in the machines"; labor shortage; retrofit kits |
| S12 | See & Spray 2024 and 2025 results | T2 | 2024-09-18; 2025-11-04 | Deere; Farms.com; CropLife | Deere | COMPANY | 59% (2024, 1M acres); ~50% (2025, 5M acres); pay-per-acre guarantee $1/$5 |
| S13 | JD generative AI assistant | T2 | 2026-09 | InformationWeek | Staff | INDEPENDENT | Farmer Kelly Garrett quote; Hindman on AI |
| S14 | Matt Percy interview | T2 | 2026-12-01 | AgNavigator | Ryan Daily | INDEPENDENT (Deere exec subject) | Precision upgrades; CES 2026 automation; ex-Microsoft |
| S27 | NPR on Deere–AFBF repair MOU | T2 | 2023-01-10 | NPR | Staff | INDEPENDENT | "after years of pressure from farmers and right-to-repair advocates" |
| S28 | iFixit on the MOU | T2 | 2023-01-10 | iFixit | — | INTERESTED (advocate) | Repair software and payloads only dealers have |
| S29 | National Ag Law Center on class-action settlement | T2 | 2026-04-23 | NALC | — | INDEPENDENT (academic) | Service ADVISOR; repair resources via license or subscription |
| S30 | Zacks via Nasdaq on FTC settlement | T2 | 2026-07 | Zacks / Nasdaq | — | INDEPENDENT (equity research) | Deere to keep investing in repair tools and services |
| S34 | Class-action approval status | T2 | 2026-08-18 | DTN; Paul Weiss; Top Class Actions | Todd Neeley et al. | INDEPENDENT / professional | Preliminary approval May 18, 2026; final hearing Jan. 19, 2027 |
| S35 | FTC stipulated order status | T2 | 2026-07-08 | FTC; order text; Axinn | — | INTERESTED (plaintiffs) / law firm | Force of law only when judge signs; Deere complying pending entry |
| S15 | Kovar on the downturn | T2 | 2026-02-13 | Drovers | Tyne Morgan | INDEPENDENT (Deere exec subject) | "it's tough out there"; lowering barriers to tech |
| S23 | Profile: "John May and the tractor that learned to see" | T2 | 2026-08-20 | YesPress | — | UNKNOWN (outlet not established) | Joined Deere 1997 after KPMG; Blue River $305M (2017); May's 2017 ML quote; CES 2023 keynote — confirm before use |

---

## Industry & Analyst Reports

| # | Source | Tier | Date | Publisher | Independence | Local File | Key Data |
|---|--------|------|------|-----------|--------------|------------|----------|
| S16 | McKinsey Global Farmer Insights 2024 & 2026 | T2 | 2024-10; 2026-09 | McKinsey | INTERESTED (consultancy's own survey) | reports/S16_McKinsey_Global_Farmer_Insights_2024_2026.md | 5,500 farmers; more selective spending; 24% global digital agronomy; US 74% use ≥1 tech (2024) |
| S17 | Ag equipment market size | T2 | 2026 | Grand View; MarketsandMarkets | INTERESTED (report vendors) | reports/S17_Ag_equipment_market_size_estimates.md | $133B–$184B (2026) depending on scope; major OEMs; CNH/AGCO strategies |
| S20 | S&P Global — Deere 2026 rebound outlook | T2 | 2026-04-01 | S&P Global MI (Visible Alpha) | INDEPENDENT | reports/S20_SP_Global_Deere_2026_rebound_2026-04-01.md | PPA sales −17% in 2025, consensus −6% in 2026 to $16.2B; group revenue +4% to $47.6B |
| S21 | Morningstar — Deere earnings (FY25 Q3) | T2 | 2025 | Morningstar | INDEPENDENT | reports/S21_Morningstar_Deere_earnings_2025.md | "wide-moat"; NA large ag weakest; FV $550 |
| S22 | Investing.com — Deere SWOT (analyst summary) | T2 | 2025–26 | Investing.com | UNKNOWN (unattributed summary) | reports/S22_Investing_com_Deere_SWOT_analyst_summary.md | 10% services revenue goal postponed (truncated); 2/3 growth from equipment; ~28.5x P/E |

---

## Other Sources

| # | Source | Tier | Date | Type | Independence | URL/File | Key Content |
|---|--------|------|------|------|--------------|----------|-------------|

---

## Source Credibility Notes

| Source Type | Typical Credibility | Typical Tier | Notes |
|-------------|-------------------|--------------|-------|
| SEC Filings | Highest | T1 | Legally required accuracy |
| Direct Interviews | High | T1 | First-hand accounts, verify transcript accuracy |
| Earnings Calls | High | T1-T2 | Official statements; T1 if full transcript available |
| Major Publications | Medium-High | T1-T2 | T1 if full text downloaded; T2 if paywalled |
| Company Blog/PR | Medium | T1-T2 | Self-reported; useful for quotes and dates |
| Industry Reports | Medium-High | T1-T2 | T1 if full report; T2 if excerpts only |
| Social Media | Low | T3 | Verify independently before citing |
| AI-generated claims | Unverified | T3 | Must be sourced before publication |
| Sponsored podcasts/webinars | Medium | T1-T2 | Check for a sponsor read; classify INTERESTED and name the sponsor |
| Consultancy interviews/reports | Medium-High | T1-T2 | INTERESTED when the firm summarizes its own research or sells related services |
| Vendor technical content | Medium | T2-T3 | INTERESTED by construction; useful for product facts, not for market claims |

---

*Updated by `/add-sources`. Last updated: not yet.*
