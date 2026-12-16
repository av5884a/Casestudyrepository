# AI Usage Log

Running record of how AI tools were used on this case study: what was asked, what the AI produced, where it helped, and where the author had to correct or verify it.

**Author:** Anastasia Vepkhvadze
**Case:** Deere & Company (John Deere) — Smart Industrial technology strategy
**Primary AI tool:** Claude (Anthropic), used in a claude.ai session connected to this GitHub repository. Claude read and wrote the repository files directly and committed them, playing the role the course assigns to Claude Cowork. Web research was done with Claude's built-in web search and fetch tools.

---

## Session 1 — 2026-12-15, evening (Pacific time)

**Where we left off:** New project. Repository created from the starter kit template (v4.5.0); nothing configured yet.

**Plan for this session:** Read the assignment instructions, choose a company, configure the case, gather and register sources, assess readiness.

### Actions and key prompts

1. **Planning.** I asked Claude for a time and task breakdown of the assignment. It estimated about 5–6 hours of my own time across setup, sources, three documents, verification, the pledge and the two-page report.
2. **Reading the instructions.** I uploaded the Assignment Instructions PDF (updated 12/12/2026). Claude summarized the company rules: real DT initiative, different from my group project (Dominion Energy), not a pure tech or born-digital company, and at least 5–6 substantive sources.
3. **Choosing the company.** Claude first suggested Johnson Controls' OpenBlue because we had prior material on it. I decided not to use JCI because it was one of our class cases, and I didn't want to reuse course material. Claude then suggested four alternatives (John Deere recommended, Caterpillar, UPS, Maersk); I chose John Deere.
4. **Configuring the case.** Following the assignment's "Known Differences" section, Claude set `case-config.yaml` to Deere & Company, protagonist John C. May (Chairman and CEO), ITEC-617, Fall 2026; set `documents.required` to Additional Sources, Main Case and Supplement only (Teaching Note optional); and set word targets inside the assignment ranges (Main Case 2,500; Supplement 1,200; Additional Sources 3,500).
5. **Research.** Claude ran web searches to confirm current facts before writing anything. It confirmed John May is still CEO (since November 2019) and found three developments from 2026: Deere's fiscal 2026 results (Nov. 25, 2026), the $99 million right-to-repair class-action settlement (April 2026), and the FTC right-to-repair settlement (July 8, 2026).
6. **Saving sources.** Claude saved 19 source files into `sources/` (financial, news, reports, transcripts) and registered them in `sources/Source_Registry.md` with tier, independence and processing status.

### Where AI helped
- Found and organized 19 sources across all four required categories (executive statements, financials, news, industry reports) in well under an hour.
- Flagged the independence of each source. For example, the FTC press release is from the plaintiff, McKinsey is summarizing its own survey, and See & Spray savings figures are Deere's own estimates.

### Where AI output needed caution or correction
- **The AI fetch tool would not return full articles.** It gave AI-written summaries instead. Claude labeled those parts "paraphrase only" and kept verbatim quotes only from text that appeared word-for-word in search extracts. As a result, all sources are Tier 2 (partial), not Tier 1 (full text).
- **No usable direct interview quotes from John May.** The September 2026 NBIM podcast with May has no transcript, so it is registered as Tier 3 and no quotes from it may be used. May's voice in the case will come from his written statements in Deere's earnings releases.
- **Conflicting numbers for the same technology.** See & Spray herbicide savings appear as 59% (Deere, 2024), "nearly 50%" (Deere, 2025) and 60% (podcast summary). Claude recorded all three with dates rather than picking one.
- **Edited interview.** DTN's Deanna Kovar interview says it was "edited for clarity and context," so its quotes cannot be presented as verbatim.
- **Unreliable market-share figures were left out.** Market-share percentages found in LinkedIn posts were not saved because their origin could not be established.
- **Market size estimates disagree.** Two research firms put the 2026 market at about $133B and about $184B. They will be shown as a range with attribution.

### Closing entry
**Completed:** case configured; 19 sources saved and registered; readiness assessed (see `PROJECT_CONTEXT.md`).
**Next:** choose the Main Case opening scene; write Additional Sources, then Main Case, then Technical Supplement.

## Session 1 (continued) — Additional Sources

- **Required reading.** My professor sent "Reading a Case Critically" (READING_A_CASE.md). Its main points (count voices, don't quote edited interviews as exact speech, and don't let the author verify their own work) shaped how sources were labeled and how verification will be done.
- **Opening scene chosen by me.** Claude offered three opening scenes: (A) the fiscal 2026 earnings day, Nov. 25, 2026; (B) the FTC right-to-repair settlement, July 8, 2026; (C) Investor Day, December 2025. I chose **A**.
- **Filling the analyst gap.** Claude noted the case lacked analyst perspectives, which the assignment requires. It added S20 (S&P Global / Visible Alpha), S21 (Morningstar) and S22 (Investing.com analyst summary), plus S23 (a profile of John May from an outlet whose ownership could not be established, marked UNKNOWN).
- **Additional Sources drafted by Claude** (`case-study/John_Deere_Additional_Sources.md`, 4,107 words): bibliography of 23 sources, 33 quotations grouped by theme, 27 data points and a timeline.
- **Claude's self-check:** a script matched each of the 33 block quotations against the source files; all 33 were found word for word. Limitation: Claude wrote both the document and the check, and the check did not cover short quotes inside sentences. An independent check is still to come.
- **AI found a mismatch worth keeping.** Deere's 2022 target was 50% "highly engaged" acres by 2026. The 2025 report shows 147M of ~500M (about 29%), and the 2030 goal restates "50% highly engaged" for 2030. Claude shows the arithmetic and notes that Deere did not itself describe this as a missed target.
- **Items flagged for me to confirm:** the 10% services-revenue postponement (truncated, unattributed source), Blue River's $305M price and May's 2017 quote (outlet unknown), and the R&D column reading.

## Session 1 (continued) — Main Case

- **Review approach.** Claude offered to write section by section with a pause after each, or to draft the whole document first. I chose to have Claude draft the full Main Case in one pass; I then reviewed and revised it section by section.
- **Main Case drafted by Claude** (`case-study/John_Deere_Main_Case.md`, about 2,630 words of narrative plus six discussion questions). Structure: earnings-day opening (my choice A), protagonist, Smart Industrial strategy, technology results, the scoreboard, the downturn, right to repair, the open decision.
- **Errors Claude caught in its own first draft before I saw it:**
  - It wrote that the fiscal 2027 outlook midpoint "sits below fiscal 2026." The arithmetic says otherwise: the midpoint is about $4.88B against $4.86B, roughly flat. Corrected. This read perfectly and was wrong.
  - It described May's earlier career ("leading agricultural solutions and IT functions") and Blue River's role from general knowledge, not from the sources. Replaced with the roles in the sourced biography (S18).
  - It described the CES 2025 autonomy kits with machine types that are not in the captured source. Replaced with the source's wording (S11).
- **Quote check (self-check, same author).** A script extracted every quoted span from the Main Case (33 spans, 36 segments) and matched them against the source files. All were found; one ("nearly 500M") differs only in capitalization. Limitation: Claude wrote both the document and the check.
- **Verification debt.** Seven items logged in `verification-debt.yaml` (Blue River, May's 1997 start, R&D column, services postponement, a general description of PPA, the Drovers date, the derived outlook midpoint).
- **Judgment left to me:** whether to keep the unattributed analyst claim about the services-revenue goal (currently stated as unverified), and whether the case is fair to Deere on right to repair.
- **My check of Claude's corrections.** I checked the three corrections myself and confirmed them: the outlook midpoint arithmetic ((4.50 + 5.25) ÷ 2 = 4.875 vs. 4.86, roughly flat), May's earlier roles against the biography source (S18), and the CES 2025 retrofit-kit wording against S11.
- **Confirming the Blue River acquisition.** I asked Claude to confirm this from an SEC filing. It found Note 4 of Deere's fiscal 2017 Form 10-K: Deere acquired Blue River in September 2017 for about $284M net of cash, plus $21M in escrow (together $305M, matching the unconfirmed profile, S23). Saved as S24; the Main Case now cites the 10-K instead of the profile and quotes the filing's line on machine learning.
- **Confirming May's 1997 start (source found by me).** I found a Directors & Boards roster entry for John May and gave it to Claude. It says he joined Deere in 1997 "after five years as a management consultant at KPMG Peat Marwick." Saved as S25; the Main Case now cites it instead of the unknown-outlet profile (S23). Caveat: the page was read through an AI fetch tool, so I should check the live wording.
- **My check of the SEC filing.** I opened Deere's fiscal 2017 10-K (S24) on sec.gov and confirmed that Note 4 matches the case: Blue River acquired September 2017, about $284M net of cash plus $21M in escrow.
- **My check of the R&D figure.** I checked Deere's Q1 fiscal 2026 10-Q (S05) and confirmed the column reading: R&D of $554M in Q1 fiscal 2026 vs. $526M a year earlier. Claude removed the "flagged for confirmation" note from the Main Case.
- **Removing AI general knowledge from the PPA description (my instruction).** I told Claude to take this only from the 10-K and remove anything from its own knowledge. Claude replaced "the big combines, planters, sprayers and high-horsepower tractors that Deere is known for" with the product list in Deere's fiscal 2025 Form 10-K (S26). It also dropped "most profitable," which no source supported; "largest" stays, sourced to S&P Global (S20).
- **Drovers date (checked by me).** I opened the live Drovers page: Kovar's interview was published Feb. 13, 2026, by Tyne Morgan, with no note that it was edited. Claude updated S15, the registry and Additional Sources.
- **Sourcing the right-to-repair history and business-model paragraph (my request).** I asked for concrete sources for two passages Claude had written without one: "For years farmers and independent repair shops argued…" and its paragraph on what the settlements mean for Deere's business model. Claude found four sources: NPR on the January 2023 Farm Bureau memorandum (S27), iFixit (S28, labeled as an advocate), the National Agricultural Law Center (S29) and Zacks Investment Research (S30). It rewrote both passages from them. The sourcing changed the point: the National Agricultural Law Center reports that repair tools will be offered "through a license or subscription model," so the settlements did not simply remove a revenue source, as Claude's original paragraph implied.
- **A source conflict Claude did not use.** Farm Progress (July 2026) dates the FTC lawsuit to January 2023; the FTC, AP and Equipment World give January 15, 2025. Farm Progress was left out.
- **Word limit.** The new section put the Main Case at 3,014 words, over the 3,000 limit. Claude cut two sentences of its own unsourced interpretation (on the cost of cheaper technology and on what investors were paying for). Now 2,963 words. Quote trace re-run: 40 quoted spans, 43 segments, all found in the source files (self-check by the same session).
- **My decisions on two open items.** (1) I kept the claim that Deere's 10% services-revenue goal was pushed back, stated in the case as unconfirmed, since its only source is a truncated, unattributed analyst summary (S22). (2) I reviewed the passages in Sections 3, 5 and 8 that are Claude's explanation rather than sourced fact (how connected machines create revenue, why highly engaged acres matter, and the four decision options) and decided to keep them as the case's framing.
- **iFixit date (checked by me).** I opened the iFixit article (S28): published Jan. 10, 2023.
- **National Agricultural Law Center date (checked by me).** I opened the article (S29): published Apr. 23, 2026, after the April 6 class-action settlement it discusses.
- **An oversimplification I caught in Section 1.** Claude's draft said revenue rose 4% "helped by construction and small tractors." I pointed out this oversimplified the results: for the full year, Construction & Forestry sales rose 22% and Small Agriculture & Turf rose 15%, while PPA fell 9%. I asked for the contrast to be explicit, to show that Deere's overall revenue growth was not evidence of a broad agricultural recovery. Claude checked my figures against two copies of Deere's release (the full-year segment table; the three segments add up to the $41.292B equipment total), added them to S01 and Additional Sources (D5a), and rewrote the paragraph. The gap existed because Claude's original capture of the release recorded only fourth-quarter segment figures. Main Case now 2,983 words.
- **Added at my request:** Claude noticed that PPA's actual fiscal 2026 sales ($15.7B, −9%) came in below the $16.2B (−6%) consensus S&P Global reported in March. I asked for it in the Main Case; it is now in Section 6 next to the consensus quote.
- **Additional May biography (source found by me).** I found May's Business Roundtable member biography and gave it to Claude (S31). It confirms his 1997 start after KPMG Peat Marwick and lists roles before CEO, including chief information officer and president, Agricultural Solutions. These are the same two roles Claude first wrote from its own general knowledge and then removed because no source supported them. Claude's memory was right, but it was unsourced until I found this page. Section 2 now cites S31 for his CIO background, which matters for a digital transformation case. To stay under 3,000 words, Claude cut "May is a Deere lifer" and shortened the closing sentence of Section 2. Caveat: the fetch tool returned a paraphrase, so only one sentence of S31 is treated as verbatim, and the case does not quote it.
- **Investor Day transcripts (sources found by me).** I found two copies of the December 2025 Investor Day transcript: Deere's own PDF (S32) and a StockAnalysis.com copy (S33). Claude fetched both. Neither says who prepared it or whether it was edited, so Claude treated only passages that appear in **both** copies as safe to quote, using the second copy as a cross-check. The two copies differ slightly (one comma; "industry leading" vs. "industry-leading"), and the case follows Deere's PDF.
- **What this changed.** This gives the case John May's own spoken words for the first time, rather than prepared earnings-release text. In Section 3, a Quartr summary sentence was replaced with May saying Smart Industrial "wasn't simply a matter of repositioning or tweaking a business model," and his line about investing "regardless of where we are in the cycle" now leads the R&D paragraph. Three May quotations were added to Additional Sources (Theme A). The Investor Day is still a prepared company presentation, not an interview, and the gaps note says so.
- **Word limit.** Main Case trimmed to 2,995 words. Quote trace re-run: 41 quoted spans, 44 segments, all found in the source files (self-check by the same session).
