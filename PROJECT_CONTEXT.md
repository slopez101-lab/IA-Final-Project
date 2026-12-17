# Project Context

Quick reference for session continuity. Auto-maintained by skills — you do not need to edit this manually.

## Project Overview

**Case Study**: JohnDeere — Deere's Smart Industrial transformation from a traditional equipment manufacturer into a connected software, AI, and autonomy platform (Operations Center, autonomous equipment, See & Spray)
**Company**: Deere & Company
**Protagonist**: John C. May, Chairman and Chief Executive Officer
**Course**: ITEC-617 at Kogod School of Business, American University, Fall 2026
**Case Type**: business
**Session Length**: 80 minutes

## Current Status

**Phase**: Source Collection — 16 sources, re-assessed YELLOW (cap lifted)

**Documents** (order from `documents.required`):
- [ ] Additional Sources — not started (target 3,000 words, a floor not a ceiling)
- [ ] Main Case — not started (target 2,500)
- [ ] Supplement — not started (target 1,500)
- [ ] Teaching Note — not started (optional and ungraded per the Assignment Instructions of 12/12/2026; config still lists it until the author decides)

## Source Quality

**Source Registry**: 16 sources (T1: 16 | T2: 0 | T3: 0). Re-assessed 2026-12-16: **YELLOW, 3.75/5, independence cap lifted** (see assess-sources-2026-12-16-rerun.log).
- COMPANY: #11 repair-settlement release, #12 JD + Farmer Data Commitment release, #1 Q3 release (web), #5 Q4/FY26 release, #6 Q3 release (full PDF), #2 See & Spray 2025 results, #7 Q3 call transcript, #8 Q4 call transcript (OCR; **May's passages verified** → use the verified-passages file), #13 May on NBIM podcast (ASR; **10 key passages verified by author** → use verified file; host's fund is a Deere shareholder)
- INDEPENDENT / other party: #3 FTC settlement release (FTC is a party), #4 DTN/Progressive Farmer farmer survey (subscriber sample), #9 WSJ on the $99M settlement (Bob Tita), #10 Bloomberg on JD launch (Michael Hirtzer), #14 AgNavigator analysis on OEM AI spending (Ryan Daily), #15 USDA ERS EIB-248 (2023; data to 2019), #16 CropLife/Purdue 2025 dealer survey
**Gaps**: FY26 10-K (not yet filed; FY25's was filed Dec. 18); Deere's own statement on the July FTC settlement (its April class-action release is #11); competitor context (CNH, AGCO)
**Last Assessment**: 2026-12-16 re-run — YELLOW 3.75 (Depth 4, Breadth 4, Reliability 3, Completeness 4); independent_share 37.5%, no cap. Held at YELLOW by Reliability: 60%/50% conflict; #13/#8 quotes unchecked. **Both since cleared (quotes verified; author chose to present both figures), not yet formally re-scored**

## Verification Debt

**Open Items**: 0
See `verification-debt.yaml` for details.

## Key Decisions Made

- **Herbicide-savings figure (author's choice, 2026-12-16): present both, attributed.** May said "60%" (#13 verified passage Q2); Deere's published results say nearly 50% for 2025 (#2) and "more than 50%" for 2026 (#8, Seibert). Never state either as fact without attribution; the gap may be used as a discussion point

- **Case decision (author's choice, 2026-12-16):** whether John May should keep Deere's autonomy and AI spending steady through the ag downturn

- Company: Deere & Company (short name JohnDeere); legal name **confirmed 2026-12-16** from the cover page of Deere's FY2025 Form 10-K and Q1 2026 Form 10-Q: "DEERE & COMPANY (Exact name of registrant as specified in its charter)", Delaware, Commission File No. 1-4121
- Protagonist: John C. May, Chairman and CEO (name/title as given in Source #1)
- Case type: business
- Session length: 80 minutes
- Word counts (targets inside the assignment's ranges): Main Case 2,500 (range 1,500–3,000); Supplement 1,200 (500–1,500); Additional Sources 4,000 (3,000–5,000); Teaching Note, if written, 1,500 (1,000–1,500)

## Open Questions

- **Kovar's title differs across sources** (#7, #10, #12, Farm Journal): settle on the official one before she appears in the case

- **Before making the repo public:** remove or reduce full-text copies of licensed sources: #9 WSJ, #10 Bloomberg (personal/subscriber copies), #7–#8 FactSet transcripts, #13 NBIM podcast transcript, and #14 AgNavigator article. See templates/SOURCE_ACQUISITION.md, "Protecting Yourself and Your Sources"

- Teaching Note: **optional and ungraded** (Assignment Instructions, 12/12/2026). Author to decide whether to write one; if not, drop it from `documents.required`.
- Additional Sources range (3,000–5,000) to confirm against the Assignment Instructions PDF.
- Unverified claims from the topic rationale: segment name/reporting (needs 10-K/10-Q); HBS cases are paid secondary sources.

## Next Steps

1. Write the Additional Sources document (quote May only from the two verified-passages files)
2. Add the FY26 10-K when filed: **not filed as of Dec. 16, ~6:37 PM PT** (latest is the FY2025 10-K, Dec. 18, 2025; prior years filed Dec. 12–18), so expect it within days
3. Checked against the Assignment Instructions PDF (12/16): TN optional; word ranges set. Remaining assignment items: read READING_A_CASE.md; May's background source; market-size and competitor sources for the Supplement; VERIFICATION_PLEDGE.md; PDF exports with AI disclaimer; two-page report; public repo
4. Record where the Q4 call transcript PDF came from
5. Remove the duplicate Q3 release PDF from `case-study/` (identical copy is in `sources/financial/`); awaiting author OK
6. Licensed full texts withheld (Dec. 16): moved to git-ignored `sources/_private/`, stubs left in place, git history rewritten; backup bundle in `sources/_private/`. Still to do: author force-pushes; trim the two May-passages files to the quotes the case uses; quote licensed sources only in short excerpts

*Last session: 2026-12-16 (Session 2). See ai-usage-log.md for the full record.*
