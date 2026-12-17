# Source Registry

Central registry of all source materials for the case study, with quality tier classification.

> **Note**: This file is auto-maintained by `/add-sources`. You do not need to edit it manually.
>
> If you previously used `Source_Links.md`, that file is kept for reference. This registry replaces it.

---

## Source Summary

| Tier | Count | Description |
|------|-------|-------------|
| T1 — Primary | 16 | Full-text source in `sources/` folder |
| T2 — Partial | 0 | Partial text, search-derived, or paywalled |
| T3 — Referenced | 0 | Cited but not in repo; unverified |
| **Total** | **16** | |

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
| 7 | Deere & Co. Q3 2026 Earnings Call, FactSet CallStreet corrected transcript (hosted by Deere: https://s22.q4cdn.com/253594569/files/doc_financials/2026/q3/DE-3Q26-Earnings-Call-Transcript.pdf) | T1 | 2026-08-20 (accessed 2026-12-16) | Seibert (IR), Pulley (IR), Norwood (CFO), Kovar (President, Worldwide Ag & Turf, PPA, Americas & Australia); 13 analysts. **May not on this call** | COMPANY — management's prepared remarks and answers; analysts' questions are independent but the transcript is Deere-hosted | PDF `transcripts/DE-3Q26-Earnings-Call-Transcript.pdf` · text `transcripts/deere-fy26-q3-earnings-call-transcript-capture-2026-12-16.md` | EXTRACTED from a corrected transcript (quotable; FactSet's own [bracket] corrections kept). Kovar: 520M+ engaged acres, ~1.2M connected machines, 190M+ highly engaged acres, 450K+ monthly digital users; See & Spray factory adoption to nearly double (~1/3 of NA sprayers on order); 40%+ of MY27 planters with advanced tech; AI capabilities coming to Operations Center; seed/fertilizer/crop protection ~70% of farmer operating costs. Norwood on FTC settlement: Deere "has always supported" self-repair; settlement "formalize[s]" existing tools (Operations Center PRO Service); Life Cycle Solutions. 2026 = bottom of ag cycle; tariffs ~$1.1B direct, $382M refunds |
| 8 | Deere & Co. Q4 2026 Earnings Call, FactSet CallStreet corrected transcript (user-supplied copy; original web location not recorded) | T1 (access) | 2026-11-25 (accessed 2026-12-16) | Seibert (IR), Pulley (IR), **John C. May (Chairman & CEO)**, Norwood (CFO); 7 analysts | COMPANY — as #7 | PDF `transcripts/DE-4Q26-Earnings-Call-Transcript.pdf` (image-only, re-printed via PDF-XChange Nov. 30) · text `transcripts/deere-fy26-q4-earnings-call-transcript-ocr-capture-2026-12-16.md` | **OCR.** May's passages verified against page images 2026-12-16 → quote May from `transcripts/deere-fy26-q4-may-passages-verified-2026-12-16.md` (VERBATIM). Other speakers still OCR: check page images before quoting. May in his own words on Operations Center data ("richest data set in agriculture" claim, farmer data trust/control) and launch of JD, Deere's first AI assistant (6,000+ users, 76 countries, 10,000+ conversations in first week). Seibert: 530M+ engaged acres, 200M+ highly engaged, 0.5M+ monthly digital users (up ~25%), 1.2M+ connected machines; See & Spray ~12M acres globally in 2026 (US/Canada acres up ~30%); Harvest Settings Automation on 11M acres. FY26 equipment ops margin 12.2% |
| 13 | NBIM "In Good Company" podcast: "John Deere CEO: Farming's Future, Autonomous Tractors and AI in the Field." https://www.youtube.com/watch?v=s05gtY4-YWE (episode page on nbim.no) | T1 (access) | 2026-09-01/02 (accessed 2026-12-16) | **John May (CEO)**; host Nicolai Tangen (CEO, NBIM) | INTERESTED — host runs Norway's sovereign wealth fund, a Deere shareholder (NBIM's page links to "the fund's investments in the company"); friendly, non-adversarial format. May's answers are COMPANY | `transcripts/nbim-in-good-company-john-may-asr-capture-2026-12-16.md` | **ASR.** 10 key May passages verified against the audio by the author 2026-12-16 → quote those from `transcripts/nbim-may-passages-verified-2026-12-16.md` (VERBATIM). Everything else: ASR, bracket convention, never claim verbatim. May's only long-form 2026 interview found. Smart Industrial = reorganizing around production systems ("plant better" vs "best planter"); See & Spray cut herbicide "by 60%" (**conflicts with Deere's own ~50% figures in #2, #7, #8; flag**); nitrogen savings of 2/3 with vision-guided dosing; shift to pay-per-acre/SaaS so smaller farmers can access tech, "take rates double"; fully autonomous US corn production by 2030; right-to-repair answer framed as customer-first values plus the diagnostic tool, no acknowledgment of the lawsuits' claims; data: telematics since 2012, farmer-controlled sharing; 2026 as cycle bottom (underproducing retail); org changes: 11→7 layers, Blue River acquisition, centralization of supply management "may have gone too far"; mechanical-to-software culture shift; China 2004–2007; Caribou, Maine upbringing, Pell Grants |

---

## Financial Sources

| # | Source | Tier | Date | Type | Independence | Local File | Key Data |
|---|--------|------|------|------|--------------|------------|----------|
| 1 | Deere & Company, "Deere Reports Third Quarter Net Income of $1.379 Billion" (FY26 Q3 earnings press release). https://www.deere.com/en-us/john-deere-news/fy26-q3-earnings | T1 | 2026-08-20 (accessed 2026-12-16) | Earnings press release | COMPANY — issued by the case subject; reliable for reported figures and for what management says, not for independent judgment of strategy | `financial/deere-fy26-q3-earnings-release-capture-2026-12-16.md` | VERBATIM. Q3 net income $1.379B ($5.10/sh) vs $1.289B; Q3 net sales & revenues $12.608B (+5%); 9-month net income $3.808B; FY26 net income guidance $4.75–5.00B; John C. May quotes incl. "increasing customer adoption of our advanced technologies" and 2026 as "bottom of the current ag equipment cycle"; risk factors name Smart Industrial Operating Model, Leap Ambitions, precision tech, right-to-repair, AI/ML. No segment tables (those are in the linked PDF, not captured) |
| 5 | Deere & Company, "Deere Reports Net Income of $1.051 Billion for Fourth Quarter, $4.860 Billion for Fiscal Year" (FY26 Q4/full-year earnings release, PDF). https://s22.q4cdn.com/253594569/files/content_files/DE-4Q26-News-Release.pdf | T1 | 2026-11-25 (accessed 2026-12-16) | Earnings press release | COMPANY — as #1 | PDF `financial/DE-4Q26-News-Release.pdf` · text `financial/deere-fy26-q4-earnings-release-capture-2026-12-16.md` | EXTRACTED (pdftotext -layout). FY26 net income $4.860B ($17.95/sh) vs $5.027B; net sales & revenues $47.704B (+4%). PPA FY26 net sales $15.682B (-9%), operating profit $1.778B (-33%); Q4 PPA sales $4.018B (-15%), OP $406M (-33%), margin 10.1%. R&D $2.360B. Tenna acquisition $439M. FY27 net income outlook $4.50–5.25B incl. $0.25–0.40B pension charge; FY27 PPA sales up 5–15%. May: FY26 "proved the strength of our Smart Industrial operating model"; investments paying off "as digital engagement and technology utilization continue to expand." New risk factor on laws restricting use of machine/agronomic data. Charts are images, not in text |
| 6 | Deere & Company, "Deere Reports Third Quarter Net Income of $1.379 Billion" — full PDF version of Source #1. https://johndeere.widen.net/s/rqghjs27xx/deere-3q26-earnings-release | T1 | 2026-08-20 (accessed 2026-12-16) | Earnings press release (full, with tables) | COMPANY — as #1 | PDF `financial/deere-3q26-earnings-release.pdf` · text `financial/deere-fy26-q3-earnings-release-pdf-capture-2026-12-16.md` | EXTRACTED (pdftotext -layout). Adds what the web page (#1) lacks: Q3 PPA net sales $3.998B (-6%), OP $527M, margin 13.2%; 9-month PPA OP $1.372B (-34%); FY26 segment outlook (PPA down ~10%); full financial statements. File differs from the in-browser preview checked earlier (different rendition, same text on p.1) |

---

## News Coverage

| # | Source | Tier | Date | Publication | Author | Independence | Key Content |
|---|--------|------|------|-------------|--------|--------------|-------------|
| 4 | "Proof Before Purchase: Farmers Want to Know if Technology Will Pay Off Before Buying In." https://www.dtnpf.com/agriculture/web/AG/equipment/article/2026/08/07/proof-purchase-farmers-want-know-pay. File: `news/dtn-farmers-tech-adoption-survey-capture-2026-12-16.md` | T1 | 2026-08-07 (accessed 2026-12-16) | DTN / Progressive Farmer | Katie Micik Dehlinger, Editor-in-Chief | INDEPENDENT on Deere's portrayal (Deere not named in the text), with caveats: survey of Progressive Farmer's own subscribers (n=258, self-selected, not a random sample of farmers); John Deere Financial ads ran on the page | VERBATIM. Farmers' tech adoption habits: nearly half "fast followers"; 62% rank ROI/payback most important; 44% name up-front cost as biggest barrier; most common reason to stop using a tech is complexity. Farmer Jeff Olson (Iowa) on losing a planting day when a GPS subscription didn't renew. Purdue's Chad Fiechter: most technologies don't broadly improve farm financial efficiency except automated guidance and yield monitors with soil grid sampling |
| 9 | "Deere Settled for $99 Million Over Repair Costs. Farmers Are Still Worried." https://www.wsj.com/business/deere-settled-for-99-million-over-repair-costs-farmers-are-still-worried-4a9dfd34. PDF + text: `news/wsj-2026-04-19-deere-99m-repair-settlement-farmers-worried.pdf`, `news/wsj-deere-99m-repair-settlement-capture-2026-12-16.md` | T1 | 2026-04-19 (accessed 2026-12-16) | The Wall Street Journal | Bob Tita | INDEPENDENT | EXTRACTED (watch paragraph order on p.5; see capture header). Right-to-repair class action (filed 2022): Deere pledged $99M and expanded diagnostic-software access, no admission of wrongdoing, pending court approval at time of writing. Farmer Guy Mills (NE, 4,000 acres): $500K+ repairs over 8 years, $73K harvester repair in 2023. NFU president Rob Larew: promised software less thorough than dealers'; "same promise" for 10 years. Farmer Walter Schweitzer (MT) on reboots needing dealer techs. Deere's argument: authorized repair → durability, resale value; opposes software access for engine/emissions changes. NAEDA CEO Brett Davis: dealers depend on repair/parts revenue. 200,000+ farmers may claim; plaintiffs estimate $190M–$387M overcharge. Tractors ~$500K, harvesters up to $1M. **Personal-use copy: remove or reduce before repo goes public** |
| 10 | "Deere Launches AI Assistant Named JD to Guide Farmers’ Choices." PDF + text: `news/bloomberg-2026-09-01-deere-launches-ai-assistant-jd.pdf`, `news/bloomberg-deere-jd-ai-assistant-capture-2026-12-16.md` | T1 | 2026-09-01 (accessed 2026-12-16) | Bloomberg | Michael Hirtzer | INDEPENDENT (reporting); Deere quotes are COMPANY | EXTRACTED. JD AI assistant in Operations Center mobile app; free for app users; paired with a "farmer data commitment" (growers control their data, Deere never sells it). Deanna Kovar (titled here "worldwide president of agriculture and turf"): "hundreds of decisions" a season; JD as "the researcher for the farmer — the data analyst"; "pivot-point opportunity." Context: farmers wary of sharing data; less willing to buy premium new machinery after tough years. **Ignore the "Takeaways by Bloomberg AI" bullets (machine-generated).** **Subscriber copy: remove or reduce before repo goes public** |
| 14 | "Will ag machinery companies rethink their AI strategies in 2027?" https://www.agnavigator.com/Article/2026/12/09/oems-invested-in-ai-in-2026-did-it-payoff/ · `news/agnavigator-oem-ai-strategies-2027-capture-2026-12-16.md` | T1 | 2026-12-09 (accessed 2026-12-16) | AgNavigator (William Reed) | Ryan Daily | INDEPENDENT (analysis/opinion) | VERBATIM. **Directly on the case decision.** Argues AI investment across Deere, CNH and AGCO has shown "unclear returns" and not fixed farmer economics; tractors aren't selling because of farm economics, not lack of AI; precision ag sold as a subscription is easy to switch off; OEMs will quietly slow AI/platform work in 2027 and R&D budgets "could be put under the microscope." Competitor data: AGCO Q3 2026 net sales −8.6%, CNH −1%; CNH R&D $755M, 23% to precision ag. Deere: See & Spray 12M acres, JD launch. Opinion piece: attribute as the author's view |

---

## Industry & Analyst Reports

| # | Source | Tier | Date | Publisher | Independence | Local File | Key Data |
|---|--------|------|------|-----------|--------------|------------|----------|
| 15 | McFadden, Njuki & Griffin, "Precision Agriculture in the Digital Era: Recent Adoption on U.S. Farms," EIB-248. https://www.ers.usda.gov/publications/105893 | T1 | Feb. 2023 (data 1996–2019; accessed 2026-12-16) | USDA Economic Research Service (peer reviewed) | INDEPENDENT — federal statistical agency; no commercial stake. Mentions Deere only as an example | PDF `reports/usda-ers-eib-248-precision-ag-adoption-2023.pdf` · text `reports/usda-ers-eib-248-capture-2026-12-16.md` | EXTRACTED. Auto-steer/guidance on well over 50% of major row-crop acreage (corn 5.3% in 2001 → 58% in 2016); adoption rises steeply with farm size (corn guidance 10% smallest quintile vs 73% largest); measured profit effects small (net returns +1.8% maps, +1.5% guidance, +1.1% VRT, per Schimmelpfennig 2016); AI/ML "little evidence" of productivity gains because not deployed at scale; annual fees/"unlock codes" and bundling make tech costs hard to see; notes a Deere FMIS marketed with zero subscription fee (2021); caveats on data collected by input firms ("e.g., Bayer, John Deere"); 5–10% of acreage opted out of third-party data sharing; autonomous robots could be scale-neutral. **Data end 2019; dated for 2026 claims** |
| 16 | Erickson & Lowenberg-DeBoer, "2025 Precision Agriculture Dealership Survey." https://ag.purdue.edu/idaas/_docs/croplife-purdue-precision-dealer-full-report-2025.pdf | T1 | July 2025 (survey Feb.–Mar. 2025; some questions from 2024; accessed 2026-12-16) | Purdue University; sponsored by CropLife Magazine & Purdue | INDEPENDENT of Deere (academic authors). Caveat: sponsor CropLife (Meister Media) is a trade publisher that also republishes Deere releases (#2, #12); input dealers have their own interest in selling precision services | PDF `reports/croplife-purdue-precision-dealer-survey-2025.pdf` · text `reports/croplife-purdue-dealer-survey-2025-capture-2026-12-16.md` | EXTRACTED. n=93 field-crop input dealers, mostly Midwest. Machine-vision weed detection on ~5% of market-area acres (2% in 2023); robotics 2–4%, autonomous grain cart 5%; "robotics automation have not yet materialized to any extent on U.S. row crop farms"; precision-ag growth "stagnated or decreased" in recent years. Barriers: farm-income pressure 55%, cost > benefit 36%, data privacy 33%. 44% of dealers offering machine-vision weed detection not breaking even (2024). Dealers have historically overestimated planned precision offerings. 45% expect AI to improve recommendations; few expect it to cut labor or costs |

---

## Other Sources

| # | Source | Tier | Date | Type | Independence | URL/File | Key Content |
|---|--------|------|------|------|--------------|----------|-------------|
| 2 | Deere & Company press release, "John Deere Customers Use See & Spray Technology Across Five Million Acres in 2025," as republished by CropLife (byline "Deere & Co.") | T1 | Deere release 2025-11-04; CropLife 2025-11-06 (accessed 2026-12-16) | Company press release (trade-press republication) | COMPANY — Deere's own performance claims; yield research was Deere-sponsored (disclosed in the release's footnote) | https://www.croplife.com/smart-tech/john-deere-customers-use-see--spray-technology-across-five-million-acres-in-2025/ · `news/deere-see-spray-5m-acres-croplife-capture-2026-12-16.md` | VERBATIM as republished; not compared to Deere's original (original URL now redirects). See & Spray on 5M+ acres in 2025; ~50% average reduction in non-residual herbicide; ~31M gallons of mix saved; Deere-sponsored trials in 7 states: +2 bu/A average soybean yield (up to 4.8); Application Savings Guarantee ($1/fallow acre, $5/in-crop acre, pay only on savings); Unlimited Annual License for 2026. Quotes from Joshua Ladd, Marketing Manager for Application |
| 3 | U.S. Federal Trade Commission press release, "FTC, States Secure Settlement with Deere & Company, Advancing Farmers’ Right to Repair" | T1 | 2026-07-08 (accessed 2026-12-16) | Government press release | INDEPENDENT of Deere but a party to the case: the FTC was the plaintiff and describes its own settlement; its account of the complaint states allegations, not findings | https://www.ftc.gov/news-events/news/press-releases/2026/07/ftc-states-secure-settlement-deere-company-advancing-farmers-right-repair · `reports/ftc-deere-right-to-repair-settlement-capture-2026-12-16.md` | VERBATIM. 10-year stipulated order (FTC + IL, AZ, MI, MN, WI) requiring Deere to give farmers and independent repairers dealer-equivalent repair resources incl. software (fault codes, reprogramming/pairing, limp-mode restart, manuals); future tools once at >50% of US dealers; dealers must not retaliate. Quote from FTC Bureau of Competition Director Daniel Guarnera. Commission vote 2-0. Deere's response not included |
| 11 | Deere & Company press release, "Deere & Company Reaches Settlement in Repair Services Antitrust Litigation" (via PR Newswire) | T1 | 2026-04-06 (accessed 2026-12-16) | Company press release | COMPANY — Deere's own framing of the class-action settlement | https://www.prnewswire.com/news-releases/deere--company-reaches-settlement-in-repair-services-antitrust-litigation-302735143.html · `reports/deere-repair-settlement-release-prnewswire-capture-2026-12-16.md` | VERBATIM. Settles 2022 multidistrict right-to-repair class action "with no finding of wrongdoing"; class settlement fund (amount not stated in the release); continued access to tools, manuals, diagnostic software; promotes Operations Center PRO Service. Quotes: Denver Caldwell, VP Aftermarket & Customer Support. Pair with #9 WSJ (farmers' reaction) and #3 FTC |
| 12 | Deere press release, "John Deere Introduces JD, the AI Assistant That Helps Farmers Put Their Data to Work," incl. the full ten-point Farmer Data Commitment (CropLife republication, byline "Deere & Co.") | T1 | Deere announcement 2026-09-01; CropLife 2026-09-03 (accessed 2026-12-16) | Company press release (trade-press republication) | COMPANY — Deere's own pledges about its data practices; says what Deere promises, not whether it complies | https://www.croplife.com/smart-tech/john-deere-introduces-jd-the-ai-assistant-that-helps-farmers-put-their-data-to-work/ · `news/deere-jd-farmer-data-commitment-croplife-capture-2026-12-16.md` | VERBATIM as republished. JD AI assistant in Operations Center; example farmer questions; early access then broader rollout; future turf/construction/forestry versions. Full text of the ten principles (farmer controls data; Deere doesn't sell it; no use for commodity trading; can switch off third-party sharing; etc.). Quotes: Jahmy Hindman (CTO); Deanna Kovar, titled here "President, Worldwide Ag & Turf Division: Production and Precision Ag, Americas and Australia" |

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

*Updated by `/add-sources`. Last updated: 2026-12-16.*
