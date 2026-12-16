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
