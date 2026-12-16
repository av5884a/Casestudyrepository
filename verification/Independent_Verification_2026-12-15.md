# Independent Verification Report — John Deere case package

**Verifier: independent agent; did not author the documents. Same underlying model family as the authoring session.**

Date of run: 2026-12-15 (finished 2026-12-16 03:02 UTC). Read-only: no file under `case-study/` or `sources/` was edited. Nothing was committed.

## Frozen state

| Item | At start | At end |
|---|---|---|
| `git rev-parse --short HEAD` | 01cc02c | 1000865 (see note) |
| `case-study/John_Deere_Main_Case.md` (`wc -w`) | 2992 | 2992 |
| `case-study/John_Deere_Technical_Supplement.md` (`wc -w`) | 1451 | 1451 |
| `case-study/John_Deere_Additional_Sources.md` (`wc -w`) | 4934 | 4934 |

**Note on HEAD:** two commits landed while this run was in progress (ae4baaf, 1000865, "Log author's quote trace"). `git diff --stat 01cc02c 1000865` shows that only `ai-usage-log.md` changed (+13 lines). Nothing under `case-study/` or `sources/` changed, and `verification-debt.yaml` did not change either. Word counts are identical. So the report is **not void** for the documents checked, but the repository was not frozen, and I did not read the new `ai-usage-log.md` entries. The report stands for the case-study and sources content at 01cc02c, which is identical at 1000865. If any document has been edited since, this report describes a version that no longer exists.

Evidence I read: all 37 source files (S01–S37), `sources/Source_Registry.md`, `verification-debt.yaml`, `case-config.yaml`. Procedures I followed: AGENTS.md (Quoting Rules, Who Verifies, A Check That Cannot Run), plus the skill files verify-all, verify-quotes, assess-bias and validate-financials/verify-consistency/verify-cross-document, as far as they apply.

---

## Summary table

| # | Check | Items examined | Issues found | Status |
|---|---|---|---|---|
| 1 | Quotes: tracing spans to source files | 107 double-quoted spans across 3 docs (Main 42, Supplement 16, Additional Sources 49). I also read every attribution, editing status, splice and date by hand. | 106/107 matched a source file string-for-string after normalizing quote marks and whitespace (ellipsis fragments checked separately). The one that didn't match is an editorial note quoting source text with different quote marks (AS line 151), not a defect. Attribution problems: 2 (one quote misattributed, one paraphrase misattributed). Meaning changed: 1 (Kovar paraphrase). | ISSUES |
| 2 | Numbers: tracing and recomputing figures | Main Case: 166 numeric tokens (about 40 of them are source-ID digits). Supplement: 124 tokens. Every substantive figure was traced to a source. 14 derived figures recomputed. | 1 arithmetic error (Supplement percentage-point change and extrapolation). 1 figure attached to the wrong survey (McKinsey 2024 n). 1 overstatement ("met" the engaged-acres target). | ISSUES |
| 3 | Claims without citation | Every factual sentence in the Main Case (8 sections) and Supplement (7 sections) | 4 unsourced factual claims. 5 framing or interpretation statements written as fact. | ISSUES |
| 4 | Cross-document consistency | 30 source IDs cited in Main, 18 in Supplement, 37 in AS. All resolve to the bibliography and registry. Dates checked against 37 file headers. | 1 wrong date (S10 "2026-08"). 1 internal contradiction (D12). 2 misclassified sources (S34/S35 listed as "Company"). Timeline out of order, and the table breaks partway through. | ISSUES |
| 5 | Legal and settlement status | Every settlement and order passage in all 3 docs (grep for final/secured/permanent/requir*/approved/no longer, then read in context) | 1 statement asserting a future fact ("by year-end"). 2 wordings that treat the settlement terms as already in effect. Nothing calls either settlement final. | ISSUES |
| 6 | Balance (voices) | 42 Main Case quote spans, classified by speaker | 26 of 42 (62%) are Deere voices. Above 50%, so bias risk is at least MEDIUM under assess-bias. | ISSUES |
| 7 | Live spot-check | 12 facts checked against live pages | 10 confirmed. 1 contradicted (FTC suit states at filing). 1 differs in detail (Kovar's title). Separately, 3 fetch attempts failed and are listed as NOT RUN below. | ISSUES |
| 8 | Word limits | 3 docs | All within the limits you set. Main Case has 8 words of headroom (by `wc -w`). | PASS (with a warning) |

All live checks used WebFetch, which returns an AI model's summary of the page, not the page itself. Treat these results as a cross-check, not as proof.

---

## Findings ranked by severity

### CRITICAL (factual error, or a quotation/attribution that is altered or misattributed)

**C1. Supplement attributes Wisconsin DOJ wording to "the FTC and the states."**
- Document / section: Technical Supplement, §6 Right to Repair, line 89.
- Text: `The FTC and the states alleged that Deere made "the only software repair tools capable of performing all electronic repairs on Deere equipment" (S06).`
- Problem: The quoted words come from the Wisconsin Department of Justice press release, which was paraphrasing the joint complaint ("As alleged in the joint lawsuit, Deere makes…"). They are not the words of the FTC or of the complaint. The Main Case (§7, line 92) attributes the same words correctly to the Wisconsin DOJ, so the two documents disagree on who said them. The substance is unaffected; the speaker is wrong.
- Evidence: `sources/news/S06_FTC_right_to_repair_settlement_2026-07-08.md` line 23 ("Wisconsin DOJ release … 'As alleged in the joint lawsuit, Deere makes the only software repair tools…'"). Live: https://www.wisdoj.gov/PressReleases/press-release-John-Deere.pdf (dated July 8, 2026, per WebFetch summary).
- Suggested fix: "The Wisconsin Department of Justice, a co-plaintiff, summarized the allegation: Deere makes '…'"

**C2. A precision-upgrades claim is attributed to Matt Percy, but the source gives it as article narration.**
- Document / section: Main Case, §6 The Squeeze, line 86.
- Text: `Matt Percy, Deere's vice president of technology commercialization, said the company was also offering precision upgrades for older machines already on farms (S14).`
- Problem: In S14 the precision-upgrades sentence ("Through precision upgrades, Deere can bring new capabilities to machines that still have years of useful life…") is the AgNavigator writer's text, not a statement by Percy. The only Percy quote captured is about CES 2026 automation (X9 combine, Vögele paver). The case reports, in indirect speech, something Percy is not recorded saying.
- Evidence: `sources/news/S14_AgNavigator_Percy_interview_2026-12-01.md` lines 21–22.
- Suggested fix: "AgNavigator, in a December 2026 interview with Percy, reported that Deere was offering precision upgrades…". Or check the live article to see whether Percy says it himself.

**C3. The Kovar paraphrase changes her tense and conflicts with the case's own FY2026 figure.**
- Document / section: Main Case, §1, line 14. Also Additional Sources D9 (line 233: "3 | 2024–2026") and the timeline (line 283).
- Text: `…had told DTN/Progressive Farmer in March that 2026 would be the third year in a row of double-digit sales declines in the company's production and precision agriculture business.`
- Problem:
  - (a) The source sentence is in the present perfect: "John Deere **has seen** three years in a row in the production and precision ag segments double-digit down sales." She does not say 2026 *would be* the third year. The paraphrase turns an account of the past into a forecast. The source is also EDITED, so the exact time frame is already uncertain.
  - (b) As written, the paraphrase is contradicted by the case's own figure two paragraphs earlier. FY2026 PPA sales fell 9% (−9.4% unrounded: 15,682 vs 17,311), which is **not** a double-digit decline. A student who puts the two sentences side by side will find the case contradicting itself.
  - (c) D9 makes the same reading explicit ("2024–2026").
- Evidence: `sources/news/S09_DTN_Kovar_interview_2026-03-10.md` line 20; `sources/financial/S01_…` lines 38, 41. Live: the DTN article text matches S09 word for word, including the editing note "It has been edited for clarity and context." (https://www.dtnpf.com/agriculture/web/ag/equipment/article/2026/03/10/deeres-worldwide-ag-president-deanna, WebFetch summary).
- Suggested fix: Paraphrase what she actually said ("Kovar said Deere's production and precision ag business had seen three straight years of double-digit sales declines"). Then either drop the "2026 would be" reading, or set it against the actual −9% as a tension. Correct D9 and the timeline row to match.

**C4. "In January 2025 the FTC and five states sued Deere": live evidence says two states filed with the FTC; three joined later.**
- Document / section: Main Case, §7, line 94. Additional Sources timeline, line 276 ("Jan 15, 2025 | FTC and five states sue Deere").
- Problem: The repo source supports the wording (AP: "The Federal Trade Commission and attorneys general from Arizona, Illinois, Michigan, Minnesota and Wisconsin brought the antitrust lawsuit in January 2025"). Live sources say otherwise. On January 15, 2025 the FTC filed with Illinois and Minnesota only. Wisconsin (Feb. 7, 2025), Michigan (Feb. 10, 2025) and Arizona joined later through an amended complaint (FTC amended complaint PDF dated 2025-02-19 in its file name). The case passes on the wire story's compression as fact.
- Evidence: S07 line 21. Live: DTN, Jan. 15, 2025, "FTC, States Sue Deere on Repair Rights": "The Federal Trade Commission and attorneys general in Minnesota and Illinois filed a federal lawsuit on Wednesday" (WebFetch summary, https://www.dtnpf.com/agriculture/web/ag/equipment/article/2025/01/15/two-states-join-ftc-federal-lawsuit). Michigan AG release URL dated 2025/02/10 ("ag-nessel-joins-lawsuit"). Wisconsin DOJ "2.7.25_John_Deere_.pdf". Amended complaint "006020250219AmendedComplaint.pdf" (search results only; the Michigan, Wisconsin and Arizona pages were not fetched).
- Suggested fix: "In January 2025 the FTC, joined by Illinois and Minnesota, sued Deere; Arizona, Michigan and Wisconsin joined weeks later." Add a source file for this.
- Confidence note: the contradiction rests on one WebFetch summary plus URL dates in search results. The author should open the DTN page before acting on it.

### MAJOR (unsupported claim, wrong date, or status/arithmetic error)

**M1. The services-revenue postponement, labeled unconfirmed in §5, is stated as fact in §8.**
- Main Case §8, line 106: `…it would ask investors to keep waiting for services revenue that was already behind the original schedule.`
- Problem: §5 (line 76) correctly says the claim "names no analyst, and the claim is unconfirmed". `verification-debt.yaml` records the author's decision to keep it in the case explicitly labeled as unconfirmed (status: flagged). §8 then drops the label and asserts it. The only evidence is S22's truncated, unattributed sentence.
- Evidence: `sources/reports/S22_…` lines 23, 27–28; `verification-debt.yaml` item 4.
- Fix: "…for services revenue that one unattributed analyst summary says has slipped." Or remove the clause.

**M2. "Met the engaged-acres target" overstates a figure Deere itself reports as "nearly" 500M.**
- Main Case §5, line 70: `…"nearly 500M" engaged acres (S03). That met the engaged-acres target for 2026 a year early.` Repeated in Discussion Question 2 (line 121: "Deere met its 2026 engaged-acres target") and in Additional Sources line 255 ("Deere met the engaged-acres target").
- Problem: The target was 500 million. The report quoted in the very same sentence says "NEARLY 500M", which means not quite 500M. Investor Day material rounds to "500 million"/"about 500 million" (S02). The case quotes the hedge and then ignores it.
- Evidence: S03 line 21; S04 line 20; S02 lines 31, 34. Live: the 2025 Business Impact Report shows "NEARLY 500M ENGAGED ACRES*" (WebFetch summary of s22.q4cdn.com/…/2026/01/Business_Impact_Report_2025.pdf).
- Fix: "essentially reached" or "was within reach of", in all three places.

**M3. Supplement derived arithmetic: the percentage-point change and the extrapolation are both off.**
- Supplement §4, line 74: `On these figures, the highly engaged share rose about 1.5 points in a year. At that pace, it would take well over a decade to reach 50%.`
- Problem: 125 ÷ 455 = 27.47% and 147 ÷ 500 = 29.40%, a rise of **1.9 points**. The "1.5" comes from subtracting the rounded figures (29 − 27.5). At 1.9 points a year, 50% is reached in about **10.7 years** ((50 − 29.4) ÷ 1.93), which is "about a decade", not "well over a decade". If engaged acres are really below 500M ("nearly"), the 2025 share and the yearly rise are slightly higher still. The case says it shows its arithmetic, but the arithmetic shown is rounded before subtraction.
- Fix: "rose about 2 points… at that pace, roughly a decade". Show the unrounded calculation.

**M4. The 2024 McKinsey adoption figures are attributed to the 5,500-farmer survey; that edition surveyed 4,400.**
- Supplement §2, line 37: `McKinsey's surveys of about 5,500 farmers found that 74% of U.S. farmers used at least one agricultural technology in 2024, compared with 46% in Europe and 53% in Brazil.`
- Problem: S16 records the 2024 edition as "4,400 farmers, fielded early 2024". The 5,500 sample is the 2026 edition. The 74/46/53 figures come from the 2024 edition.
- Evidence: `sources/reports/S16_…` lines 20–21 and 25–26.
- Fix: "McKinsey's 2024 survey of about 4,400 farmers found…; its 2026 survey of 5,500 found only 24%…"

**M5. The S10 date is wrong in the bibliography and the registry (the correction recorded in the source file was never carried over).**
- Additional Sources bibliography, line 61: S10 dates `2026-02-24; 2026-05-21; 2026-08`. Source_Registry S10: `2026-02 / 05 / 08`.
- Problem: The S10 file records that the "2026-08" article is actually the February 19, 2026 Bloomberg/Farm Progress piece (lines 6, 24, 28–29). The bibliography still says 2026-08 and never lists Feb. 19, the date the case relies on for "bottom of the current cycle" and the 275 recalled workers. (Theme B and D11 do use Feb. 19 correctly.)
- Live: Farm Progress "Deere jumps as tractor maker sees upturn in farm economy" is dated February 19, 2026, and carries the "bottom of the current cycle" sentence and the ~275 callbacks. TT News, also dated Feb. 19, 2026, carries the same quote (WebFetch summaries).
- Fix: Replace "2026-08" with "2026-02-19" in the bibliography and the registry.

**M6. "Neither settlement was final by year-end" states a future fact.**
- Main Case §7, line 96.
- Problem: The documents are dated December 15, 2026, so year-end has not arrived. The FTC order could in principle be entered, or the status could otherwise change, before December 31. The Supplement uses the correct form ("as of December 15, 2026", line 91).
- Fix: "…though neither settlement was final as of mid-December 2026."

**M7. "Blue River still operates as a Deere subsidiary": no source for its current status.**
- Main Case §3, line 38, cited to S11.
- Problem: S11 (January 2025) only names "Willy Pell, Blue River Technology". No source states Blue River's status as of 2026, or that it is a "subsidiary". S24 says it was folded into the agriculture and turf segment in 2017. Additional Sources line 165 repeats "(Deere subsidiary)".
- Fix: "Blue River's Willy Pell presented Deere's autonomy work at CES 2025 (S11)." Drop "still operates as a subsidiary" unless a source is added.

**M8. "Deere's technology lead over CNH Industrial, AGCO and Kubota" has no source.**
- Main Case §8, line 106.
- Problem: No source in the corpus compares technology positions. S17 (a report vendor) lists the leading manufacturers and describes CNH and AGCO strategies, but ranks no one. The claim is in the narrator's voice, in the decision section, where it frames one of the options.
- Fix: Attribute it ("what Deere sees as its technology lead"), source it, or remove it.

**M9. Analyst figures that are undated or stale are presented as current.**
- Main Case §5, line 76: `Morningstar continued to rate Deere as a "wide-moat" company (S21), and the market valued its shares at roughly 28.5 times guided earnings (S22).`
- Problem: S21 is a fiscal Q3 2025 note. Its own caution says to use it only for the moat label, not for current views, so "continued" implies a 2026 rating the source does not show. S22 is undated ("2025–2026"). The 28.5× multiple is on "guided EPS for 2026", so it predates the FY2026 results, but the paragraph sits in a 2026 narrative with no date.
- Fix: Date both: "In 2025 Morningstar rated…"; "an undated Investing.com summary put the shares at about 28.5 times Deere's 2026 earnings guidance".

### MINOR (style, consistency, wording)

1. **Main §8, line 112: "a world where Deere no longer fully controlled who could repair its machines."** This treats the proposed orders as already in effect. Deere has agreed to comply pending entry (S35), so it is defensible in practice, but legally neither order is final. Suggest "a world where Deere would no longer fully control…".
2. **Main §7, line 96: "filed a proposed ten-year order requiring dealer-equivalent repair resources."** Suggest "that would require" (Axinn: "if approved, will require", S35 line 19).
3. **Additional Sources bibliography, S06 (line 52): "Terms of the 10-year right-to-repair order."** Add "proposed".
4. **S34 and S35 are listed under "1.1 Company sources (Deere & Company)"** (lines 38–39). S34 is DTN, a law-firm memo and a settlement site; S35 is the FTC and plaintiff states plus a law firm. Neither is a Deere source. The "Voice count" paragraph (line 88) also leaves S34/S35 out of every category.
5. **The voice count inflates outside voices.** It lists S25 (a roster bio, which S25's own file says is likely company-supplied) and S31 (the registry calls it "likely company-supplied") as "opposing or outside voices". S13 is listed as "a farmer", but it also carries the CTO Hindman.
6. **Main §1, line 16: "The release added that…'are paying off…'"** Additional Sources line 105 says the speaker is not identified. A live WebFetch summary of the Earnings Whispers copy says May said it. Not wrong as written; the author may want to confirm and attribute it.
7. **Main §1, line 14: Kovar's title.** Main Case: "president of Deere's Worldwide Agriculture & Turf Division". Live DTN gives "president, Worldwide Agriculture & Turf Division, Production & Precision Ag" (appointed November 2025). The shortened title suggests she heads the whole division. No repo source gives her full title.
8. **Main §2, line 26: "along with financing through John Deere Financial (S18)"**, and the list of product lines. Neither is in S18. (Segment names are in S26; the "John Deere Financial" brand name is in no source.)
9. **Main §1, line 12: "Deere's largest business" is cited to S01.** "Largest unit" comes from S20; S26's notes say so.
10. **Main §7, line 92: the 2023 MOU "promising farmers and independent shops access to its repair software and manuals".** NPR says they "will be able to **buy** access" (S27 line 19). Leaving out that access was paid matters, given line 98's point that repair software is still sold.
11. **Main §7, line 94: "refused Deere's attempt to have the FTC case thrown out early".** The source says "denied … attempt to get an early win" (S08 line 31). "Thrown out" may mislabel the motion type. Use the source wording.
12. **Main §5, line 74: "'highly engaged' acres are where Deere can sell more software and services."** This is interpretation written as fact; no source links highly engaged acres to monetization. Flag it as analysis.
13. **Main §3, line 38: the description of the bet ("cameras, GPS receivers, a display and a cellular modem… flows into John Deere Operations Center").** General-knowledge description with no source ID. Low risk; partly supported by S09/S36.
14. **Main §3, line 40: the 2026 "fully autonomous, battery-electric tractor" target is raised but its outcome is never reported.** This is a gap in the scoreboard (§5): the reader cannot tell whether it was met.
15. **Supplement, line 22 footnote: "SAT and C&F descriptions are from the fiscal 2022 and 2025 10-Ks".** S37 has only FY2022 text for SAT and C&F; S26 only names the segments.
16. **Supplement, line 24: "large farms whose spending fell in 2024–2026".** There is no source for 2024 apart from Kovar's edited interview. S20 covers 2025; S01 covers 2026.
17. **Supplement, lines 32–33: the CNH and AGCO strategy phrases are MarketsandMarkets' characterizations.** In bullet form they read as the companies' own words. Add "according to MarketsandMarkets" to each bullet.
18. **Additional Sources D12 (line 236) says "Column reading to confirm",** while the bibliography (line 34), the gaps list (line 303) and `verification-debt.yaml` say it was confirmed. Internal contradiction.
19. **The Additional Sources D21 note "Farmer pays only for acres the system leaves unsprayed"** is more specific than any source. S12 and CropLife (live) say only that the cost is "aligned" with unsprayed acres and is charged "when the technology delivers measurable savings". The Main Case wording ("tied to the acres the system left unsprayed") is acceptable.
20. **The Additional Sources timeline is out of order, and its table breaks.** "Jan 8, 2023" comes before "2022"; "May 18" before "May 1"; "Jan 19, 2027" before the Sept 2026 rows. A blank line at line 290 splits the Markdown table, so the last five rows (Sept 2, 2026 to Dec 1, 2026) will not render as part of it.
21. **Timeline "Jan 8, 2023" (MOU signed), cited to S27.** S27 says the AFBF "announced Sunday" in an article dated Jan 10, 2023. Jan 8 is derived (it was a Sunday) and the text says "announced", not "signed". Timeline "Jan 15, 2025" is cited to S06/S07, but neither has the day; only S30's notes do. Live sources confirm Jan 15.
22. **S32 date: bibliography (line 36) and registry give 2025-12-09.** Theme A and the S32 header give the event as Dec. 8, 2025, posted Dec. 9. Use one date consistently.
23. **Additional Sources Theme C, line 135: the quotation keeps the source's footnote marker ("59%**").** Strip it or mark it as a footnote.
24. **Source-file hygiene (not a case document).** S15's header gives 2026-02-13 as confirmed, but its "Caution" still says "Publication date not captured" (lines 6, 26–27). In `verification-debt.yaml`, the S25 item is marked "verified" while its note still says "Author to view live page to confirm wording". The live check below confirms the clause, so the risk is low.
25. **Main §6, line 84: "In May he said Deere 'remains firmly committed to supporting their success…'".** "Their" has no antecedent, because the quote cuts "our customers face ongoing challenges". Add "[customers']" or paraphrase.

---

## Check 1 — Quotes: details

**Method.** I extracted every span between double quotation marks (straight or curly) from all three documents with a script. I normalized quote marks, dashes, whitespace and asterisks, then split each span on ellipses and bracketed insertions. Every fragment was searched for in all 37 source files. Then I read each span by hand for speaker, editing status, splicing and date. Spans extracted: 107. Spans given a verdict: 107. Check complete.

| Verdict | Main | Supp. | AS | Notes |
|---|---|---|---|---|
| String-matched in a source file | 42/42 | 16/16 | 48/49 | AS line 151 is an editorial note quoting source text with different quote marks; not a defect |
| Speaker misattributed | 0 | 1 (C1) | 0 | The Main Case also has one *paraphrase* misattributed (C2) |
| From an EDITED source (S09) | 0 in quotation marks; paraphrased with an explicit "edited" note (line 14) and a "(S09, edited interview)" label (line 86) | 0 | 4, each labeled "**edited interview**" | Complies with the AGENTS.md rule. The Main Case paraphrase at line 14 changes the meaning (C3) |
| Ellipsis joins | 3 (Hindman, Garrett, S12 parenthetical) | 0 | 2 (Hindman, Garrett) | All three join consecutive sentences, or remove a parenthetical from the same sentence; none joins answers to different questions, so none is a splice. The Main Case does not disclose the joins (Additional Sources does) |
| Venue/date consistent with the source header | yes, apart from the issues listed | yes | S32 Dec 8 vs Dec 9 (Minor 22); S10 bibliography date (M5) | |

Caveats on what "matched" means here:
- **Source files are AI-captured extracts (T2).** A match shows that the document agrees with the repo's capture, not with the original publication. S01, S06 and S09 were captured through a fetch tool that returned AI summaries, and only the lines marked verbatim in them can be quoted. Every quoted line I checked from those files is one of the marked verbatim lines.
- **S32/S33 (Investor Day)** do not say who prepared the transcript or whether it was edited. Additional Sources says so; the Main Case presents the two May lines as spoken words without that caveat. I did not check them live.
- **Live re-confirmation of quotes:** May's two lines in the FY2026 release (Earnings Whispers), the "bottom of the current cycle" sentence (Farm Progress), the S&P sentence, the Blue River 10-K sentences, the Directors & Boards clause, the FTC NOTE and Guarnera quote, the Kovar DTN sentences, and the See & Spray 2025 sentences (CropLife) all matched in WebFetch summaries. These are AI summaries, not the page text.

## Check 2 — Numbers: recomputation

| Derived figure | Recomputed | Verdict |
|---|---|---|
| FY26 net income change, 4.860 vs 5.027 | −3.3% | OK ("down 3%") |
| Segment sum 15,682 + 11,739 + 13,871 | 41,292 (= equipment net sales, S01) | OK |
| PPA change, 15,682 / 17,311 | −9.4% | OK ("−9%"), but not double-digit; see C3 |
| SAT change / C&F change | +14.8% / +21.9% | OK |
| Q4 PPA margin, 406 / 4,018 | 10.1% | OK |
| FY27 midpoint, (4.50 + 5.25)/2 | 4.875 → $4.88B; +0.3% vs FY26 | OK ("roughly flat") |
| Highly engaged share 2025, 147/500 | 29.4% | OK (~29%) |
| Highly engaged share 2024, 125/455 | 27.5% | OK |
| Change in share, 2024→2025 | **+1.9 pts** | **Wrong in Supplement (1.5); M3** |
| Years to reach 50% at that pace | **≈10.7** | **"well over a decade" overstated; M3** |
| Gap to the 50% target | 20.6 pts | OK (AS "about 21") |
| Blue River, 284 + 21 | 305 | OK, consistent with TechCrunch's $305M (live) |
| R&D, 554/526 | +5.3% | Not stated in the docs; figures OK |
| Market-size gap, 183.9 − 133.48 | 50.4 | OK ("roughly $50B") |
| FY26 revenue vs FY25 ($45.68B per S03) | +4.4% | OK ("up 4%") |
| S&P consensus vs actual PPA | $15.7B vs $16.2B (−3.2%) | OK ("worse") |

Figures traced to a source with no value mismatch: all others in the Main Case and Supplement. That includes $1.2B tariffs, 3× tariffs, 75,000 employees, 1997, five years, Nov 2019, Sept 2017, $554M/$526M, 500M/50%/2026, 600M/1M/20%/45%/10%, >1M acres and 59%, >5M acres, ~50% and 31M gallons, $1/$5, 9,000 acres, 1M connected machines, 409K users, 28.5×, 6%/$16.2B/17%, 5,500, 24%, 275, 190,000, $99M, 10 years, Jan 19 2027, July 8, $183.9B, $133.48B, 35.4%, 74/46/53%, 455M/125M/775K. Wrong context or wording: M2, M4, and C3/C4 above.

## Check 3 — Claims without citation

Unsourced factual claims: M7 (Blue River's current status), M8 (technology lead), Minor 8 (John Deere Financial), Minor 16 (2024 spending). Framing or interpretation written as fact (acceptable if the author owns it, but readers cannot tell it apart from sourced material): Main line 12 "not a sign of a broad agricultural recovery"; line 38 "Each feature that saves the farmer money is something Deere can charge for, and charge for again"; line 60 "In effect, Deere had turned a hardware feature into a pay-for-results service"; line 74 (Minor 12); line 108 "put more of Deere's income at risk in bad seasons". The Supplement's opening claim that "Every figure is attributed to a source in the Additional Sources document" held for every figure I checked.

## Check 4 — Cross-document consistency

- Source IDs: Main cites 30 distinct IDs, the Supplement 18, Additional Sources all 37. Every ID appears in both the bibliography and the registry. Every file S01–S37 exists.
- Figures agree across the three documents (PPA $15.7B/−9%, SAT +15%, C&F +22%, 147M, ~500M, 29%, $99M, Jan 19 2027, $284M + $21M).
- Disagreements found: C1 (WI DOJ vs "FTC and the states"), M5 (S10 date), Minor 18 (D12), Minor 4 (S34/S35 category), Minor 22 (S32 date), D9/timeline vs S01 (C3).
- Names and titles: May's titles and history agree across documents. Hindman is "CTO" (Main) and "CTO" (Supplement glossary). Percy's title matches S14.

## Check 5 — Legal and settlement status

No passage in any document calls either settlement final, approved or in force. Main §1 ("two proposed settlements"), §7 (preliminary approval, the Jan 19 2027 hearing, the "force of law when approved and signed" note), Discussion Question 5 ("proposed"), Supplement §6 ("Neither settlement was final as of December 15, 2026"), and Additional Sources D22/D23 and the timeline all state the status correctly. Problems: M6 ("by year-end"), Minor 1 ("no longer fully controlled"), Minor 2 ("requiring"), Minor 3 (bibliography "order"). Live: the FTC release (stored copy retrieved 2026-12-15) calls the order "proposed" and reports no court entry. DTN (Aug 18, 2026) confirms preliminary approval only, with the fairness hearing on Jan 19, 2027. A web search found no report of the order being entered. That does not prove it has not been entered.

## Check 6 — Balance

Main Case quote spans by speaker: Deere (May 8, the release 1, Deere releases/filings/report terms 11, Hindman 3, Pell 1, Kovar 1, the Deere settlement statement 1) = **26 of 42 (62%)**. Outside voices = 16 (Directors & Boards 1, Garrett 1, Investing.com 1, Morningstar 1, S&P 1, McKinsey 2, NPR 1, NALC 3, Wisconsin DOJ 1, FTC 2, NFU 1, Zacks 1). The most-used single voice is May, with 8 spans (19%). Under assess-bias, a company share above 50% means bias risk is at least **MEDIUM**.

Places where only Deere speaks on a contested point:
- §3 (whether the strategy is sound): May only.
- §4 (does the technology deliver?): all results are Deere's. The text says so openly (line 58). The one farmer voice (Garrett) is a supportive testimonial taken from an article about Deere's product launch.
- §5: adoption metrics are Deere's; the single skeptical voice is unattributed.
- §6 ("Deere responded… by making technology cheaper"): Kovar and Percy only. No farmer, dealer or analyst says whether the cheaper bundles are working.

§7 (right to repair) is the best-balanced section: FTC, Wisconsin DOJ, NFU, NALC, AP, and Deere's denial.

Missing voices: dealers, independent repair shops, competitors in their own words, a named skeptical analyst, employees, and farmers critical of technology cost. iFixit (S28) is in Additional Sources but not used in the Main Case.

## Check 7 — Live spot-checks (WebFetch output is an AI summary; this is a check, not proof)

| # | Fact | Live source | Result |
|---|---|---|---|
| 1 | FY26 net income $4.860B ($17.95), prior year $5.027B; revenue +4% to $47.704B; segment sales 15,682/11,739/13,871 (−9/+15/+22); Q4 PPA $4,018M −15%, OP $406M −33%; FY27 outlook $4.50–5.25B incl. $0.25–0.40B pension charge | https://www.earningswhispers.com/article/DE/2611256110 | MATCH |
| 2 | May's "2026 represents the bottom of the current cycle" was said Feb 19, 2026; ~275 Iowa callbacks | https://www.farmprogress.com/farm-business/deere-jumps-as-tractor-maker-sees-upturn-in-farm-economy (dated Feb 19, 2026); https://www.ttnews.com/articles/deere-earnings-q1-2026 (dated Feb 19, 2026; mentions ~100 recalled C&F workers, not 275) | MATCH (275 confirmed by Farm Progress) |
| 3 | S&P Global article dated April 1, 2026, by Manali Baua; "−6% to $16.2B… 17% contraction" | https://www.spglobal.com/market-intelligence/en/news-insights/research/2026/03/deere-looks-to-construction-and-compact-equipment-for-2026-rebound | MATCH |
| 4 | Blue River: Sept 2017, ~$284M net of $4M cash, plus $21M escrow; Sunnyvale; the "optimize the use of farm inputs" and "Machine learning technologies could eventually…" sentences | FY2017 10-K, https://www.sec.gov/Archives/edgar/data/315189/000104746917007719/a2233505z10-k.htm (WebFetch at offset 200000; filing index confirms the 10-K was filed 2017-12-18 for the period ending 2017-10-29); TechCrunch, Sept 6, 2017, $305M | MATCH |
| 5 | Class action: preliminary approval only; fairness hearing Jan 19, 2027; objections due Dec 4, claims due Dec 31, 2026 | https://www.dtnpf.com/agriculture/web/AG/news/article/2026/08/18/court-sets-january-2027-hearing-date | MATCH (not final) |
| 6 | FTC stipulated order is proposed; 2–0 vote; five states; "force of law when approved and signed"; Guarnera quote | https://www.ftc.gov/news-events/news/press-releases/2026/07/ftc-states-secure-settlement-deere-company-advancing-farmers-right-repair | MATCH; no entry reported |
| 7 | See & Spray 2025: >5M acres, nearly 50%, ~31M gallons, $1/$5 guarantee | https://www.croplife.com/smart-tech/john-deere-customers-use-see--spray-technology-across-five-million-acres-in-2025/ | MATCH (the "pay only for unsprayed acres" mechanism is not confirmed; Minor 19) |
| 8 | 2025 Business Impact Report: "NEARLY 500M" engaged, 147M highly engaged, 1M connected machines, 409K users | https://s22.q4cdn.com/253594569/files/doc_downloads/2026/01/Business_Impact_Report_2025.pdf | MATCH (and it supports M2) |
| 9 | Directors & Boards: May joined 1997 "after five years as a management consultant at KPMG Peat Marwick" | https://www.directorsandboards.com/roster_individual/john-c-may/ | MATCH |
| 10 | FTC and "five states" sued in January 2025 | https://www.dtnpf.com/agriculture/web/ag/equipment/article/2025/01/15/two-states-join-ftc-federal-lawsuit, plus search-result URLs for the MI (2025-02-10) and WI (2.7.25) joinders | **CONTRADICTED** (C4) |
| 11 | Kovar DTN wording and "edited for clarity and context" note | https://www.dtnpf.com/agriculture/web/ag/equipment/article/2026/03/10/deeres-worldwide-ag-president-deanna | MATCH on wording and edit note; her title differs (Minor 7) |
| 12 | Wisconsin DOJ "As alleged in the joint lawsuit…" release date | https://www.wisdoj.gov/PressReleases/press-release-John-Deere.pdf | MATCH (July 8, 2026) |

Checks that could not run (NOT RUN, not passed):
- **Deere's See & Spray 2025 release on deere.com.** The page needs JavaScript; WebFetch returned only a shell. I substituted CropLife's copy.
- **NPR's January 15, 2025 FTC-suit article.** Fetch refused (robots_disallowed).
- **Direct download of the sec.gov 10-K with curl.** The proxy blocked it (HTTP 403, host not allowed). WebFetch of the same page did work.
- **Not spot-checked live at all:** the Investor Day transcript (S32/S33), the InformationWeek Garrett/Hindman quotes, McKinsey figures, Morningstar, Investing.com, Zacks, NALC, NPR 2023, iFixit, S09's 190,000-parts figure, the S12 2024 release, the 10-K segment text (S26/S37), and the Q1 FY2026 10-Q R&D line.

## Check 8 — Word limits

| Document | `wc -w` | Python `str.split()` | Your limit | config guide (case-config.yaml) | Verdict |
|---|---|---|---|---|---|
| Main Case | 2992 | 2998 | 1,500–3,000 | 2,000–3,000 | PASS, but only 8 words (by `wc`) or 2 words (by split) of headroom. Fixes that add words will break the cap. |
| Technical Supplement | 1451 | 1459 | 500–1,500 | 1,200–2,000 | PASS (49/41 words of headroom) |
| Additional Sources | 4934 | 4977 | 3,000–5,000 | 1,500–2,500 ("a guide, not a ceiling") | PASS under your limit; about twice the config guide, which the config allows |

The two counts differ because Python treats some Unicode characters (e.g., non-breaking spaces) as word separators and `wc` in this locale does not.

---

## What this verification did NOT check

- **The original publications themselves**, except the 12 live spot-checks, and those were AI summaries. Every "match" in Check 1 means the document matches the repo's AI-captured extract. All 36 captured sources are T2 extracts and S19 is T3. Nothing in the repo is a full-text primary source.
- **Whether the source files' "verbatim" sections are actually verbatim.** I took the files' processing labels as given, except where a live check overlapped.
- **Teaching Note.** Not required by `case-config.yaml` (`documents.required`: additional_sources, main_case, supplement), and not present.
- **Link validation (verify-links).** I did not request every URL in the bibliography. Only the 12 live URLs above were fetched.
- **Completeness of the evidence.** I did not search for sources the author did not capture (e.g., an independent See & Spray field study, dealer or competitor statements), apart from what Check 4 above turned up.
- **Pedagogical quality, case structure, and the fairness of the decision framing** beyond the voice count.
- **`ai-usage-log.md`, `lessons_learned.md`, `VERIFICATION_PLEDGE.md`, exports.** Not read.
- **Independence limits.** I did not author these documents, but I am the same model family as the authoring session, so I may share its blind spots (for example, trusting AI-summarized captures). A human reader, or a different tool, should repeat at least the C- and M-level checks before publication.
- **Corrections.** None were made. Any correction round is a change round and needs its own verification pass, run by someone who did not make the fixes.
