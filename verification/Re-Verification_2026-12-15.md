# Re-Verification Report: John Deere case package (correction round)

**Verifier: independent agent; did not author the documents or make the corrections. Same underlying model family as the authoring session.**

Date of run: 2026-12-15. This run was read-only. No file under `case-study/` or `sources/` was edited, and nothing was committed. The only file written is this report.

## Frozen state

| Item | At start | At end |
|---|---|---|
| `git rev-parse HEAD` | 1a4eaa3b7faa | 1a4eaa3b7faa |
| `John_Deere_Main_Case.md` (`wc -w`) | 2987 | 2987 |
| `John_Deere_Technical_Supplement.md` (`wc -w`) | 1472 | 1472 |
| `John_Deere_Additional_Sources.md` (`wc -w`) | 4898 | 4898 |
| SHA-256 of all 48 files under `case-study/` and `sources/` | baseline recorded | identical (`diff` empty) |

Nothing changed while the run was in progress, so this report is **not void**. `git status` was clean at both start and end.

Inputs I read:
- The first report (`verification/Independent_Verification_2026-12-15.md`).
- The full correction diff, `git diff 1356ffe 1a4eaa3 -- case-study sources verification-debt.yaml`.
- All three current documents, in full.
- The new source S38 and the changed source files S09, S15 and `Source_Registry.md`.
- The source files each fix relies on: S01, S06, S08, S09, S10, S11, S12, S13, S14, S16, S21, S22, S26, S27, S35, S37 and S38.

---

## Summary table

| # | Check | Items examined | Issues | Status |
|---|---|---|---|---|
| A | Fix confirmation | All 38 original findings (C1–C4, M1–M9, Minor 1–25), each compared against its source file | 32 FIXED, 4 PARTIALLY FIXED, 0 NOT FIXED, 2 LEFT BY DECISION | ISSUES (partials listed below) |
| B1 | Quote trace | 110 double-quoted spans (Main 43, Supplement 15, Additional Sources 52). A script normalized curly quotes, dashes, whitespace and asterisks, split each span on ellipses and brackets, and searched every fragment in all 38 source files. I then read each span by hand. | 109/110 string-matched a source file. The one non-match is AS line 152, an editorial note that quotes the omitted words with nested quote marks (`he said. 'And so,'`). That is not a defect. No broken quotes and no new misattributions. | PASS |
| B2 | Source IDs | Main cites 31 distinct IDs, the Supplement 19, Additional Sources 38 | Every cited ID exists in the bibliography, in the registry and as a file. No bibliography duplicates. S23 now appears only in the bibliography and is cited nowhere else. | PASS |
| B3 | Markdown tables | 10 tables in the 3 documents and 7 in the registry, checked by script (column counts, separator rows, rows orphaned after a blank line) | All tables render, and the timeline is now a single 34-row table. One registry row has cells under the wrong columns (N3). | ISSUES (Minor) |
| B4 | Timeline order | 33 dated rows | Strictly chronological, from 1997 to Jan 19, 2027 (scheduled) | PASS |
| B5 | Regressions in the diff | Every hunk of the correction diff (3 documents, 5 source and registry files, `verification-debt.yaml`) | 0 Critical, 0 Major, 7 Minor (N1–N7) | ISSUES (Minor) |
| B6 | Word limits | 3 documents | Main 2987 (≤3,000; 13 words of headroom). Supplement 1472 (500–1,500; 28 words of headroom). Additional Sources 4898 (3,000–5,000) | PASS (thin headroom) |
| B7 | Arithmetic | M3 recomputation plus 4 other derived figures | The result is now right, but the formula shown does not produce the number shown (N1) | ISSUES (Minor) |
| C | Live spot-checks | 4 facts; 9 fetches attempted | 4 of 4 facts confirmed. 2 fetches returned empty pages; the same facts were checked through other pages. | PASS (details and caveats below) |

---

## A. Per-finding status (all 38 original findings)

"Verified against" names the file or files I checked the new text against.

| ID | Status | Current text (quoted) / evidence | Verified against |
|---|---|---|---|
| C1 | **FIXED** | Supp. l.89: "The Wisconsin Department of Justice, a co-plaintiff, summarized the allegation: Deere makes "the only software repair tools…"" | S06 l.23 (WI DOJ release). Main l.92 and AS l.173 now agree. |
| C2 | **FIXED** | Main l.86: "AgNavigator, interviewing Matt Percy, … reported that Deere also offered precision upgrades for older machines (S14)." | In S14 l.21 the sentence is narration, not Percy's words. "Older machines" is a fair paraphrase of "machines that still have years of useful life". |
| C3 | **FIXED** (residual note in N7) | Main l.14: "told DTN/Progressive Farmer in March that the business had seen three straight years of double-digit sales declines." D9: "3 ("has seen three years in a row") / As stated Mar. 10, 2026; years not specified / … Fiscal 2026 PPA fell 9% (D5a), not double-digit." Timeline l.284: "PPA "has seen three years" of double-digit declines". | S09 l.20 is in the present perfect, and the paraphrase now keeps that tense. The forecast reading is gone from all three places. |
| C4 | **FIXED** | Main l.94: "In January 2025 the Federal Trade Commission, Illinois and Minnesota sued Deere; Arizona, Michigan and Wisconsin joined in February." Timeline: "Jan 15, 2025 — FTC, Illinois and Minnesota sue…" / "Feb 7, 2025 — Amended complaint adds Arizona, Michigan and Wisconsin" (S38) | S38 (joint motion text, complaint captions, Michigan AG release). Confirmed live (Check C1). |
| M1 | **FIXED** | Main l.106: "services revenue that, by one unconfirmed account, was already behind schedule." | S22; `verification-debt.yaml` item 4 (flagged) |
| M2 | **FIXED** | Main l.70: "That essentially reached the 2026 engaged-acres target a year early." DQ2 l.121: "essentially reached". AS l.256: "essentially reached". | S03 ("nearly 500M") |
| M3 | **PARTIALLY FIXED** | Supp. l.74: "rose about 1.9 points in a year (27.5% to 29.4%). At that pace, reaching 50% would take roughly a decade ((50 − 29.4) ÷ 1.9 ≈ 10.7 years)." | Recomputed: 125/455 = 27.473%; 147/500 = 29.400%; Δ = 1.927 pts. (50 − 29.4)/1.927 = 10.69, but **(50 − 29.4)/1.9, as written, = 10.84**. The conclusion ("roughly a decade") is now right; the formula shown does not produce the number shown. See N1. |
| M4 | **FIXED** | Supp. l.37: "McKinsey's 2024 survey of about 4,400 farmers found that 74% … In its 2026 survey of 5,500 farmers, only 24%…" | S16 l.25 (but see N6: in S16, "4,400" is in a header the capture tool wrote, not in a verbatim excerpt). Live: McKinsey says "about 4,400 farmers in nine countries" (Check C4). |
| M5 | **FIXED** (in the case documents) | AS bibliography S10: "2026-02-19; 2026-02-24; 2026-05-21". Registry S10: "2026-02-19 / 02-24 / 05-21". | S10 correction section. The S10 file's own header still says "2026-08" (N4). |
| M6 | **FIXED** | Main l.96: "though neither settlement was final as of mid-December." | S34, S35 |
| M7 | **FIXED** | Main l.38: "Blue River reappears in Deere's autonomy work (S11)." AS l.166: "Blue River Technology (acquired by Deere in 2017)" | S11, S24 |
| M8 | **FIXED** | Main l.106: "That would defend Deere's technology position against CNH Industrial, AGCO and Kubota". The phrase no longer claims a lead. | n/a (the unsourced claim is gone) |
| M9 | **FIXED** | Main l.76: "In 2025 Morningstar called Deere "wide-moat" (S21), and the undated summary put its shares at about 28.5 times 2026 earnings guidance (S22)." | S21 ("wide-moat Deere", FY Q3 2025); S22 ("28.5 times its guided earnings per share for 2026") |
| Minor 1 | **FIXED** | Main l.112: "a world where Deere would no longer fully control who could repair its machines." | S35 |
| Minor 2 | **FIXED** | Main l.96: "a proposed ten-year order that would require dealer-equivalent repair resources" | S35 l.19 (Axinn, "if approved, will require") |
| Minor 3 | **FIXED** | AS l.50: "Terms of the proposed 10-year right-to-repair order" | n/a. The registry's S06 key-content cell still reads "Terms of 10-year order"; this is registry hygiene only. |
| Minor 4 | **FIXED** | S34 and S35 moved to "1.2 Government and legal sources" (AS l.51–52). The voice count now includes them. | n/a |
| Minor 5 | **FIXED** | AS l.89: "two biographies are likely company-supplied (S25, S31)… a farmer (S13, which also quotes Deere's CTO)". S25 and S31 are no longer counted as outside voices. | Registry S25/S31 independence notes. S19 and S23 remain unclassified (N5). |
| Minor 6 | **LEFT BY DECISION** | Main l.16 still reads: "The release added that Deere's technology investments "are paying off…"". AS l.106 still says the speaker is not identified. | S01 has "Those investments are paying off…". Note that "technology" in "Deere's technology investments" is the author's reading of the antecedent of "Those"; the captured extract does not show what "those investments" refers to. This is the author's call; I am recording it, not reopening it. |
| Minor 7 | **FIXED** | Main l.14: "Deanna Kovar, who leads Deere's production and precision agriculture business" | The S09 addendum (Q3 FY26 call transcript title). Live DTN: "president, Worldwide Agriculture & Turf Division, Production & Precision Ag" (Check C3). |
| Minor 8 | **PARTIALLY FIXED** | Main l.26: "along with financial services (S18, S26)". This is fixed, and S26 lists a "Financial Services" segment. | **But Supp. l.14 still says "the fourth, John Deere Financial, finances that equipment (S26)".** The brand name "John Deere Financial" is still in no source file. See N2. |
| Minor 9 | **FIXED** | Main l.12: "Deere's largest business … (S01, S20)" | S20 ("Deere's largest unit") |
| Minor 10 | **FIXED** | Main l.92: "under which farmers and independent shops could buy access to its repair software and manuals." | S27 l.19 ("will be able to buy access") |
| Minor 11 | **FIXED** | Main l.94: "In June 2025 the court denied Deere's motion for judgment on the pleadings (S38)." | S38 joint-motion text. Confirmed live (Check C2). Moving the citation created N3a. |
| Minor 12 | **PARTIALLY FIXED** (softened as the author chose) | Main l.74: ""highly engaged" acres are likely where Deere can sell more software and services." | Still no source links highly engaged acres to monetization. "Likely" marks it as inference but does not attribute it. Acceptable if the author owns it as analysis. |
| Minor 13 | **LEFT BY DECISION** | Main l.38 is unchanged ("cameras, GPS receivers, a display and a cellular modem … flows into John Deere Operations Center"). The description has no source ID. | The author kept it as author framing. Recorded, not reopened. |
| Minor 14 | **PARTIALLY FIXED** | Main l.40 is unchanged. The gap is now disclosed in AS §5 item 6 ("Autonomy target outcome unknown…") and in `verification-debt.yaml` (status: flagged). | The Main Case reader still sees the target raised and never resolved. The disclosure exists only in the evidence file. |
| Minor 15 | **FIXED** | Supp. l.22: "SAT and C&F descriptions are from the fiscal 2022 10-K (S37)." | S37 (FY2022 SAT and C&F sentences) |
| Minor 16 | **FIXED** | Supp. l.24: "large farms whose spending fell in 2025 and 2026 (S20, S01)" | S20 and S01 report Deere PPA *sales* falling (−17% and −9%), not farm *spending*. Using sales as a stand-in for spending is reasonable but is an inference. Not flagged further. |
| Minor 17 | **FIXED** | Supp. l.32–33: "…, according to MarketsandMarkets, is …" in both bullets | S17 |
| Minor 18 | **FIXED** | D12: "Column reading confirmed by the author" | Consistent with the bibliography (l.34) and the debt file |
| Minor 19 | **FIXED** | D21: "Deere says cost is aligned with the acres left unsprayed" | S12 l.27 |
| Minor 20 | **FIXED** | Timeline l.262–295 is one 34-row table with no blank lines, in chronological order | Script check (B3, B4) |
| Minor 21 | **FIXED** | "Jan 2023 — … announce a repair memorandum of understanding (NPR, Jan. 10) — S27". "Jan 15, 2025 … — S38" | S27 ("announced Sunday"); S38 |
| Minor 22 | **FIXED** | Bibliography and registry: "2025-12-08 (posted 12-09)". Theme A: "Dec. 8, 2025" | S32 header |
| Minor 23 | **FIXED** | AS l.136: "…savings of 59% on corn…" (footnote marker removed) | S12. Removing a footnote asterisk inside a quotation is an acceptable difference. |
| Minor 24 | **FIXED** | The S15 caution now reads "Publication date confirmed by the author on the live page: Feb. 13, 2026." The S25 debt note now cites the verifier's live check. | Diff. The S15 date confirmation is the author's statement; I did not re-check it live. |
| Minor 25 | **FIXED** | Main l.84: "In May he said customers "face ongoing challenges" and Deere "remains firmly committed to supporting their success…"" | S10 l.24. Both fragments are verbatim and "their" now has an antecedent. The source says "John Deere remains"; the case's "Deere" sits outside the quotation marks, which is acceptable. |

**Tally by row: 32 FIXED, 4 PARTIALLY FIXED (M3, Minor 8, Minor 12, Minor 14), 0 NOT FIXED, 2 LEFT BY DECISION (Minor 6, Minor 13). Total 38.**

Two of the FIXED rows carry residual notes that are reported as new findings rather than counted as partial: C3 (see N7) and M5 (see N4).

The authoring session reported that all 38 findings were fixed apart from three deliberate exceptions. That claim is **mostly but not entirely accurate**. M3 and Minor 8 were each fixed in one place but not completely (a formula error in M3; a second occurrence in the Supplement for Minor 8).

---

## B. NEW findings introduced or exposed by the correction round

No Critical or Major regressions were found.

### MINOR

**N1. The Supplement's M3 fix shows a formula that does not produce its own result.**
- Supp. l.74: `((50 − 29.4) ÷ 1.9 ≈ 10.7 years)`
- Evidence: (50 − 29.4) ÷ 1.9 = **10.84**. The 10.7 figure comes only from the unrounded rise of 1.927 points: 20.6 ÷ 1.927 = 10.69. The original finding (M3) was that the arithmetic was rounded before it was used. The fix moved the same problem into the shown working. A student who checks the arithmetic will get 10.8.
- Suggested fix: `((50 − 29.4) ÷ 1.93 ≈ 10.7 years)`, or keep ÷ 1.9 and write ≈ 10.8. "Roughly a decade" is correct either way.

**N2. "John Deere Financial" is still unsourced in the Supplement (residue of Minor 8).**
- Supp. l.14: `the fourth, John Deere Financial, finances that equipment (S26).`
- Evidence: S26 says the table "lists four segments: … Financial Services". No source file contains "John Deere Financial". The Main Case was corrected to "financial services (S18, S26)"; the Supplement was not. The two documents now name the segment differently.
- Suggested fix: "the fourth, Financial Services, finances that equipment (S26)."

**N3. Two citation and registry defects created by the C4 fix.**
- (a) Main l.94: `Farmers filed a class-action lawsuit in 2022. In January 2025 … In June 2025 the court denied … (S38).` Before the fix, this paragraph ended "(S08)", which covered the 2022 class action. The paragraph's only citation is now S38, and S38 says nothing about the 2022 class action. The 2022 claim therefore has no citation in the Main Case. S08 supports it: "the issues raised in the 2022 complaint"; "would settle a 2022 lawsuit".
  - Suggested fix: "Farmers filed a class-action lawsuit in 2022 (S08)."
- (b) `sources/Source_Registry.md` l.100, the S38 row in the news table, has cells in the wrong columns. The header is `| # | Source | Tier | Date | Publication | Author | Independence | Key Content |`. The S38 row puts "INTERESTED (parties)" under **Author** and the file path `transcripts/S38_…md` under **Independence**. The table still renders (8 cells), but S38's independence label appears in the wrong column and its file path is mislabeled. S38 is also filed in the news table, although the file is in `sources/transcripts/`.
  - Suggested fix: make the cells `| Court filings | — | INTERESTED (parties) | FTC, IL, MN sued… |`, or move the row to a table that has a Local File column.

**N4. The S10 source file header still says "2026-08" (residue of M5).**
- `sources/news/S10_…md` l.5–6: the Publisher row was corrected ("2026-02-19; first recorded as 2026-08 in error"), but the **Date published** row still reads `2026-02-24; 2026-05-21; 2026-08`. The bibliography and the registry are correct; the evidence file contradicts them.
- The AS bibliography URL column for S10 also lists only the DTN and Barchart URLs. The Farm Progress URL for the Feb. 19 article, which the case relies on for "bottom of the current cycle" and the 275 workers, is not listed there, although the S10 file has it.
- Suggested fix: change the header date to `2026-02-19; 2026-02-24; 2026-05-21`, and add `farmprogress.com/farm-business/deere-jumps-as-tractor-maker-sees-upturn-in-farm-economy` to the bibliography URL cell.

**N5. The rewritten voice count does not cover all 38 sources, and it cites the verifier inside a student-facing document.**
- AS l.89 says "Of the 38 sources…", but the categories listed account for 36. S19 (the NBIM podcast, T3) and S23 (YesPress, outlet unknown) are in no category.
- The new sentence "The independent verifier counted about 62% of Main Case quotations as Deere voices" quotes a figure from the first report, which counted 42 spans at 01cc02c. The Main Case now has 43 spans (one May fragment was added in the Minor 25 fix). Only the company-voice share was carried over, so the figure is roughly but not exactly current.
- Whether a verification-process reference belongs in the student evidence file is the author's call.
- Suggested fix: add "S19 (podcast, unused) and S23 (unknown outlet, unused)". Either state the count as of a dated version or recount.

**N6. M4's "4,400" rests on the capture tool's own header in S16, not on a verbatim excerpt.**
- In S16, "4,400 farmers, fielded early 2024" appears only in a section heading written by the capture process (`### Verbatim excerpts — 2024 edition (4,400 farmers, fielded early 2024)`). It is not inside a quoted extract.
- The live McKinsey page confirms "about 4,400 farmers in nine countries from January to March 2024" (Check C4), so the fact is right. The repo evidence for it is weaker than the case implies, so the author may want to add the sentence to S16 as a verbatim excerpt.
- A related point: the live 2024 McKinsey *global* page does not carry the 74/46/53 figures. They come from McKinsey's January 27, 2025 European article, based on a 600-farmer European slice of the 4,400 survey. The Supplement's wording ("McKinsey's 2024 survey of about 4,400 farmers found that 74% of U.S. farmers…") is accurate about which survey the figures come from. It does not say they were first published in the European slice, which S16's URL list does include.

**N7. Residual tension in the Kovar claim (from C3; not a regression).**
- The Main Case now paraphrases Kovar faithfully. However, no source in the corpus documents three consecutive double-digit PPA declines. The corpus has only FY2025 (−17%, S20) and FY2026 (−9%, S01). D9 discloses the −9% discrepancy; the Main Case does not. A careful student reading §1 ("three straight years of double-digit declines") next to the −9% two paragraphs earlier may still ask which years she meant.
- The author already chose option 1 from the first report (drop the forecast reading), so I do not count this as unfixed. It is flagged so that the choice is made knowingly.
- Optional fix: add "(she did not say which years)" in the Main Case.

### Pre-existing items noticed again (not regressions, not re-ranked)
- The Main Case discloses none of its ellipsis joins (Garrett, Hindman, S12). Additional Sources does disclose them. The first report noted this. It complies with AGENTS.md, since none of the joins is a splice.
- Main l.14 and l.16 carry no source ID (DTN/S09 and the earnings release/S01 are named in prose only). This is unchanged from before.

---

## C. Live spot-checks

WebFetch returns an AI model's summary of a page, not the page text. Some results were stored copies with retrieval dates of Oct–Dec 2026. Treat these as a cross-check, not as proof.

| # | Fact | Live source | Result |
|---|---|---|---|
| C1 | Jan 15, 2025 complaint by the FTC with IL and MN; Feb 7, 2025 amended complaint adding AZ, MI, WI | (a) FTC-hosted amended complaint, https://www.ftc.gov/system/files/ftc_gov/pdf/dkt_44_-_redacted_public_amended_complaint.pdf: header "Filed: 02/07/25", case 3:25-cv-50017, plaintiffs FTC, IL, AZ, MI (Nessel), MN, WI. (b) Michigan AG release, Feb 10, 2025: "The FTC, Illinois, and Minnesota originally filed the lawsuit against Deere last month." (c) Wisconsin DOJ release (file name 2.7.25; the WebFetch summary gives Feb 11, 2025): WI "joined four states and the FTC". | **CONFIRMED.** Small caveat: the WI release date is Feb 11 per the summary, and the MI release is Feb 10. The amended complaint itself is Feb 7, which is the date the case uses. |
| C2 | June 9, 2025 denial of Deere's motion for judgment on the pleadings | DTN, June 11, 2025, https://www.dtnpf.com/agriculture/web/ag/equipment/article/2025/06/11/federal-court-rejects-deeres-motion: U.S. District Judge Iain D. Johnston, "denying Deere's motion for judgement on the pleadings", ruled "this week". Search results also list a Penn State Ag Law PDF titled "1 Opinion FTC v Deere 6.9.25". | **CONFIRMED** on the motion type and outcome. The exact day (June 9) rests on S38's joint-motion text and a PDF file name; DTN says only "this week". |
| C3 | Kovar's title (Production & Precision Agriculture) | DTN, Mar 10, 2026, https://www.dtnpf.com/agriculture/web/ag/equipment/article/2026/03/10/deeres-worldwide-ag-president-deanna: "president, Worldwide Agriculture & Turf Division, Production & Precision Ag … appointed president in November 2025." | **CONFIRMED.** (A June 2023 PR Newswire release on Yahoo gives her earlier role, Small Ag & Turf, Regions 1 & 2, effective Nov 1, 2023. That is consistent with a later move to PPA.) |
| C4 | McKinsey 2024: ~4,400 farmers; 74% US / 46% Europe / 53% Brazil | McKinsey Global Farmer Insights 2024, https://www.mckinsey.com/industries/agriculture/our-insights/global-farmer-insights-2024 (Oct 16, 2024): "about 4,400 farmers in nine countries from January to March 2024". The page does **not** carry 74/46/53. McKinsey's European article, https://www.mckinsey.com/industries/agriculture/our-insights/european-farmers-pursue-sustainability-cautious-about-profitability (Jan 27, 2025), says "only 46 percent saying they use at least one technology", followed by the US and Brazil figures, and is based on the 600-farmer European slice of the 4,400 survey. | **CONFIRMED** (sample size and 46%; the summary withheld the exact 74/53 wording because of a length limit, but said the US and Brazil figures follow). See N6. |

**Fetch attempts that returned no content (NOT RUN for that URL; the facts were checked through other pages above):**
- `deere.com/en/news/all-news/2025-senior-leadership-changes/`: JavaScript shell, no release text.
- `barchart.com/story/news/34529731/…`: empty page content.

**Not spot-checked live in this round:** the Feb 13, 2026 date for S15 (the author's statement); the Q3 FY2026 earnings-call transcript that the S09 addendum cites for Kovar's title; the ENR and Minnesota AG copies of the filings that S38 lists; and every fact the first report already checked live.

---

## What this did NOT check

- **The original publications in full.** Every "match" in B1 means the document matches the repo's AI-captured extract. All 38 sources except S19 are T2 extracts, and S19 is T3. Live checks were AI summaries of four facts.
- **Whether S38's "verbatim" excerpts are verbatim.** I confirmed its key facts against two other live pages but did not read the joint-motion PDF itself.
- **Material unchanged since the first report.** I did not re-check it beyond the full-document read and the script trace. In particular, figures that matched last time were not re-traced individually, unless a hunk in the diff touched them.
- **`ai-usage-log.md`** (12 lines changed in 1a4eaa3), **`lessons_learned.md`**, **`VERIFICATION_PLEDGE.md`**, `case-config.yaml` and exports. Not read.
- **Link validation.** Only the 9 URLs above were fetched.
- **Pedagogical quality and fairness of the framing.** Beyond the voice-count paragraph (N5), I did not re-run the assess-bias count; the Main Case company-voice share is still roughly 60% by inspection.
- **Teaching Note.** Not required by `documents.required` and not present.
- **Independence limits.** I did not author the documents or make the fixes, but I am the same model family as the authoring session, and like it I relied on AI-summarized captures. A human should at least open the S38 filings and the McKinsey European article before publication.
- **Next round.** If the N1–N7 items are fixed, that is another change round. It needs its own check, by someone other than the person who makes the fixes, covering both that each fix landed and that nothing new was introduced.
