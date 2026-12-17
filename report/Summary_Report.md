# Case Study Summary Report

**Anastasia Vepkhvadze** · ITEC-617 Information and Technology · December 16, 2026
**Company:** Deere & Company · **DT initiative:** Smart Industrial: connected machines, precision technology and software ("From Iron to Intelligence")
**Repository:** https://github.com/av5884a/Casestudyrepository

## 1. Case Study Quality

The protagonist is John C. May, Deere's chairman and CEO since 2019 and a former chief information officer. In 2020 he launched Smart Industrial, Deere's bet that it can sell connected machines, data and software, not just iron. Its pieces include Operations Center, See & Spray computer vision, autonomy kits, a generative AI assistant, and pay-per-acre pricing. The case opens on November 25, 2026: revenue rose 4%, but the large-farm business (PPA) fell 9% for the year and 15% in the fourth quarter. Growth came from construction and small ag, not from a farm recovery.

The case is built around four tensions. (1) **Invest through the cycle or cut?** May keeps R&D high while farmers cut spending. (2) **Adoption depth.** Deere hit its 500M engaged-acre goal, but only about 29% of acres are "highly engaged," against a 50% target that moved from 2026 to 2030. (3) **Control vs. openness.** Two proposed right-to-repair settlements would open Deere's repair software to farmers and independent shops for ten years, the same software a recurring-revenue model depends on. (4) **Whose evidence?** Most technology results are Deere's own numbers. The Main Case ends with open options and six discussion questions.

## 2. Quality Verification

**What I checked myself.** I traced seven quotations on the live pages, including May, the FTC, NPR, Kovar and a farmer quote with an ellipsis, and all seven matched. I confirmed the Blue River acquisition in Deere's 2017 10-K, the R&D figure in the Q1 10-Q, and publication dates for Drovers, iFixit and the National Agricultural Law Center. I also found four sources myself: two May biographies and two copies of the Investor Day transcript.

**AI errors I caught while reviewing.**

- **Segment results.** The AI wrote that revenue grew "helped by construction and small tractors." That hid the fact that PPA fell 9% while construction rose 22%.
- **Legal status.** It wrote "Deere settled both" lawsuits. Both settlements are only *proposed*: the class action's final approval hearing is January 19, 2027, and the FTC order needs a judge's signature.
- **Dates.** It dated an S&P article March from the URL, but the page says April 1. It filed a Bloomberg article under August when it was February 19, which made a false story of May growing more confident over the year.
- **Missing target.** It left the 45% return-on-assets goal out of Deere's targets.
- **AI memory without a source.** It wrote May's career and the PPA product list from memory. I had both replaced with sourced text from the 10-K and May's biographies.

**Independent checks.** A separate AI agent that had not written anything checked 107 quotations, 290 numbers and every factual sentence. It found 4 critical issues:

- a quote credited to the FTC that was really from Wisconsin's DOJ;
- a reporter's sentence credited to a Deere VP;
- Kovar's "has seen three years" of declines turned into a forecast;
- "the FTC and five states sued," when only two states filed first.

I checked the last one on DTN myself. After the fixes, a second fresh agent found the AI's "all fixed" was really 32 of 38, plus 7 new small errors the fixes had created. A third check confirmed those. One claim, about a delayed services-revenue goal, is still unconfirmed and is labeled that way in the case.

## 3. Reflection & Learning

**About AI.** One key lesson from working with AI was that the most dangerous errors were the ones that read perfectly. For example, the AI once wrote that Deere's 2027 outlook "sits below" 2026, when the midpoint was actually higher. In another case, one wrong date in a source note quietly produced a whole false narrative. The AI's memory was sometimes right (May really was CIO), but until I found a source, it was still just a guess. Fixing errors also created new ones, so "all fixed" became a claim to verify, not a result. The search tools, furthermore, return summaries rather than full text, which is why I checked quotes on the live pages myself. On the other hand, the AI was clearly strongest at volume and structure: it found 38 sources, traced quotes with scripts, kept word counts, and logged every change.

**About Deere's DT.** One key takeaway is that a digital transformation has to be judged across a full business cycle, not in one good year. By Deere's own measures, the technology works. Specifically, See & Spray cut herbicide use by about half across 5 million acres. The harder part is depth of use: getting farmers to move from uploading data to actually paying for decisions. Right to repair also showed me that a software business model depends on who controls the software. Looking at it more broadly, the settlements may not be a loss for Deere at all. They could turn repair tools into another subscription product.

## 4. AI Tool Usage & Process

I used Claude (Anthropic), connected to my GitHub repository and the starter kit's skills. It helped me set up the case, research, register sources with tiers, draft all three documents, run quote and number checks, and commit each step. Separate Claude agents did the independent verification. I used live websites and SEC filings to check things myself.

**What worked.** Specific instructions worked best:

- "pull this only from the 10-K and take any knowledge out";
- "get a more concrete source";
- "send me the links so I can check them myself."

Making the AI show me what it checked, not just "PASS," helped me catch problems. So did having a separate agent verify instead of the writer.

**What I would do differently.**

- Start from primary filings and full-text sources.
- Date sources from the page, not the URL.
- Plan for the word limits before drafting.
- Listen to May's NBIM podcast for a real interview.
- Have a classmate do one human review pass.

The AI usage log in the repository records every step, error and decision.
