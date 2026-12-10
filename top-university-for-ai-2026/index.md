---
layout: default
report: true
title: "Which University Is Top for AI? A Facet-by-Facet Scorecard (December 2026)"
date: "2026-12-10"
summary: "No single university leads AI on every measure. Carnegie Mellon is the most consistent leader across rankings, research and teaching; Tsinghua leads the world on research volume; MIT tops the global reputation ranking."
---

*Published 2026-12-10. Every factual claim links to the source it came from. [All research](https://pete-builds.github.io/research/)*


> **Research question:** Which university is the top university for AI, across all facets: research, reputation, teaching AI as a degree, AI for every student, compute, money, federal institutes, startups and talent?

## TL;DR

No university wins every facet, and anyone who names one without saying which measure they used is reporting a ranking, not a fact. Across the most facets at once, **Carnegie Mellon** is the best single answer: No. 1 in U.S. News graduate and undergraduate AI, No. 1 in the U.S. on CSRankings' combined AI areas, the first U.S. undergraduate AI degree, and third in academia for notable AI models. On raw research output **Tsinghua** leads the world, and on global reputation **MIT** is No. 1 in QS's data science and AI ranking. Pick the university by the facet that matters to you, using the scorecard below.

## Current Status

- **Research volume:** Tsinghua is No. 1 worldwide on CSRankings' AI areas, and Chinese universities hold most of the world top 10. Restricted to the last six years, no U.S. school makes the top 10.
- **U.S. rankings:** CMU is No. 1 for graduate AI (U.S. News 2026) and undergraduate AI (U.S. News 2027 Best Colleges), by its own announcements of those rankings.
- **Global reputation:** QS 2026 Data Science and AI puts MIT 1st, Stanford 2nd, NUS 3rd, NTU 4th, CMU 5th, Tsinghua 10th.
- **Notable models:** Over the past decade Tsinghua (26), Stanford (26) and CMU (25) built the most notable AI models in academia, but industry now produces 91.2% of them; academia produced two in 2025 against industry's 93.
- **AI for every student:** Ohio State (Class of 2029) and Purdue (beginning fall 2026) have made AI fluency or competency part of graduation; the University of Florida tops one AI-readiness index among the largest public universities, an index built from publicly available information such as institutional announcements.
- **Talent:** China now trains and employs more of the world's top AI researchers than the U.S., and Peking University is the No. 1 institution in the Carnegie Endowment's 2025 talent tracker.
- **Unresolved:** U.S. News graduate AI ranks 2 to 4 and undergraduate AI ranks 2 to 5 could not be confirmed from an opened source.

## Table of Contents

- [TL;DR](#tldr)
- [Current Status](#current-status)
- [Findings](#findings)
  - [The scorecard](#the-scorecard)
  - [Research output: China leads volume, CMU leads the U.S.](#research-output-china-leads-volume-cmu-leads-the-us)
  - [Research impact and notable models](#research-impact-and-notable-models)
  - [Reputation rankings](#reputation-rankings)
  - [Teaching AI as a degree](#teaching-ai-as-a-degree)
  - [AI for every student](#ai-for-every-student)
  - [Compute](#compute)
  - [Money, institutes and federal funding](#money-institutes-and-federal-funding)
  - [Startups and talent](#startups-and-talent)
  - [What this means for you](#what-this-means-for-you)
- [Confidence Assessment](#confidence-assessment)
- [Open Questions](#open-questions)
- [Sources](#sources)
- [Update History](#update-history)

## Findings

### The scorecard

Each row names the leader on that facet and the evidence. "Self-reported" means the claim comes from the university's own announcement.

| Facet | Leader | Runner-up(s) | Evidence |
|---|---|---|---|
| Research volume, world (CSRankings AI areas, 2016 to 2026) | Tsinghua | Peking, Zhejiang, SJTU | Recomputed from CSRankings data; press coverage of the published ranking agrees on No. 1 |
| Research volume, U.S. | Carnegie Mellon | UIUC, Cornell | Recomputed from CSRankings data |
| Notable AI models, academia, past decade | Tsinghua and Stanford (26 each) | CMU (25) | Stanford AI Index 2026 |
| Top-100 most-cited AI papers, 2024 | Stanford (7, tied with Google) | Chinese Academy of Sciences (5) | Stanford AI Index 2026 |
| Global reputation (QS Data Science and AI 2026) | MIT | Stanford, NUS | QS via VnExpress |
| U.S. News graduate AI (2026) | Carnegie Mellon | not confirmed | CMU announcement |
| U.S. News undergraduate AI (2027) | Carnegie Mellon | not confirmed | CMU announcement |
| First dedicated AI bachelor's degree | Carnegie Mellon (2018, U.S.) | Penn (first in Ivy League, 2024) | University announcements |
| AI for every graduate | Ohio State, Purdue | University of Florida | University announcements |
| Academic GPU compute | UT Austin (over 5,000 GPUs, self-reported) | Harvard Kempner (1,144 GPUs) | University announcements |
| Federal NSF AI Institutes led | UIUC (3) | Georgia Tech, Ohio State (2 each) | NITRD FY25 report, tallied here |
| VC-backed founders (all fields, not AI-only) | UC Berkeley | Stanford, Harvard | PitchBook via Berkeley |
| Top AI talent produced (2025) | Peking University | KAIST (3rd) | Carnegie Endowment talent tracker |

### Research output: China leads volume, CMU leads the U.S.

**CSRankings** counts faculty papers at the top conferences in each area. The live site renders in JavaScript, so this report recomputed it from the site's own published data (last data commit 2026-12-07) using the site's scoring method: per-area adjusted paper counts, combined by a smoothed geometric mean, over the default ten-year window ([data](https://raw.githubusercontent.com/emeryberger/CSrankings/gh-pages/generated-author-info.csv), [method](https://raw.githubusercontent.com/emeryberger/CSrankings/gh-pages/csrankings.js), [site](https://csrankings.org/)).

- **World, all five AI areas (AI, vision, machine learning, NLP, web and information retrieval), 2016 to 2026:** Tsinghua, Peking, Zhejiang, Shanghai Jiao Tong, NTU Singapore, Chinese Academy of Sciences, CMU, USTC, Nanjing, UIUC. CMU, USTC and Nanjing are separated by less than half a point (93.3, 93.2, 93.0), so 7th to 9th is effectively a tie. Further down: KAIST 13th, NUS 15th, Stanford 25th, MIT 30th, Berkeley 35th, Oxford 59th, ETH Zurich 63rd, Toronto 66th, Cambridge 77th ([data](https://raw.githubusercontent.com/emeryberger/CSrankings/gh-pages/generated-author-info.csv)).
- **U.S., same areas:** CMU, UIUC, Cornell, Maryland, UC San Diego, Stanford, Georgia Tech, MIT, Michigan, Berkeley ([data](https://raw.githubusercontent.com/emeryberger/CSrankings/gh-pages/generated-author-info.csv)). CMU is first in the U.S. in four of the five AI areas; UIUC leads web and information retrieval.
- **Machine learning alone (ICML, NeurIPS, ICLR, KDD), world:** CMU narrowly leads Tsinghua, then MIT, KAIST, Berkeley and Stanford ([data](https://raw.githubusercontent.com/emeryberger/CSrankings/gh-pages/generated-author-info.csv)).
- **The trend:** narrowing the window to 2021 to 2026 leaves no U.S. school in the world top 10, which is all Chinese universities plus NTU and KAIST ([data](https://raw.githubusercontent.com/emeryberger/CSrankings/gh-pages/generated-author-info.csv)).

Independent press coverage of the January 2026 CSRankings agrees on the top spot: "Tsinghua University has been ranked the world's top institution for artificial intelligence in the newly released 2026 CSRankings," with Peking second ([source](https://e.vnexpress.net/news/tech/tech-news/china-s-tsinghua-university-named-world-s-best-for-ai-5011098.html)). That article put CMU third and KAIST tenth, against seventh and 13th in this December recomputation; the differences are consistent with data added since January or a different area selection, and are not resolved here.

CSRankings measures volume at top venues by current faculty. It says nothing about teaching, citation impact or industry influence.

### Research impact and notable models

The Stanford AI Index 2026 gives the clearest impact measures ([source](https://hai.stanford.edu/assets/files/ai_index_report_2026_chapter_1_research_development.pdf)):

- "Within academia, Tsinghua University (26), Stanford University (26), and Carnegie Mellon University (25) have been the most prolific over the past decade" in notable AI models.
- Among the top 100 most-cited AI papers, "In 2024, Stanford University and Google led with seven publications each, and the Chinese Academy of Sciences and Microsoft followed closely, with each contributing five."
- At the country level, "China leads in publication volume, citations, and patent grants, while the U.S. retains higher-impact patents and produced 59 notable models in 2025 to China's 35."

The same report shows why "top university for AI" is a narrower title than it sounds. Industry's share of notable models "now represents the largest share by a wide margin (91.2%). In 2025, Epoch AI identified two notable AI models originating from academia, compared to 93 from industry" ([source](https://hai.stanford.edu/assets/files/ai_index_report_2026_chapter_1_research_development.pdf)). Universities lead on papers, people and open research; frontier models are now an industry product.

### Reputation rankings

- **U.S. News graduate AI, 2026 edition:** CMU reports "No. 1 rankings in Programming Language, Artificial Intelligence, and Systems," and first overall in graduate computer science "tied with Massachusetts Institute of Technology (MIT) and Stanford University" ([source](https://www.cmu.edu/news/stories/archives/2026/april/cmu-ranks-no-1-in-2026-us-news-graduate-rankings)). Georgia Tech reports moving to "No. 5 for graduate AI studies" ([source](https://www.cc.gatech.edu/news/georgia-tech-climbs-ai-maintains-national-leadership-graduate-computing)). Ranks 2 to 4 could not be confirmed: the U.S. News page timed out.
- **U.S. News undergraduate AI, 2027 Best Colleges:** CMU reports "No. 1 rankings in Artificial Intelligence" among its undergraduate specialties ([source](https://www.cmu.edu/news/stories/archives/2026/september/carnegie-mellon-university-reaches-historic-high-at-no-14-in-us-news-rankings-takes-no-1-spot-for)).
- **QS World University Rankings by Subject 2026, Data Science and AI:** 1 MIT, 2 Stanford, 3 NUS, 4 NTU, 5 CMU, =6 Oxford, =6 Berkeley, 8 Harvard, 9 Cambridge, 10 Tsinghua, which was "the only Chinese institution in the top 10" ([source](https://e.vnexpress.net/news/tech/tech-news/mit-crowned-world-s-best-for-global-data-science-and-ai-5066824.html)). QS's indicators include academic and employer reputation surveys, which CSRankings does not measure at all; that difference in method is the likely reason the two lists read so differently.

### Teaching AI as a degree

- **Carnegie Mellon** created "the new AI degree, the first offered by a U.S. university," starting with "no more than 100 second-, third- and fourth-year students" ([source](https://www.cmu.edu/news/stories/archives/2018/may/ai-undergraduate-degee.html), May 2018). "First" is CMU's own claim.
- **MIT's** Artificial Intelligence and Decision Making major (6-4) has 315 primary majors in 2026-27, second only to Computer Science and Engineering (510) by primary majors ([source](https://registrar.mit.edu/stats-reports/majors-count)). That ordering is read from the registrar's table; the page does not state it.
- **Penn** introduced a BSE in AI, "the first undergraduate major of its kind among Ivy League universities," beginning fall 2024 ([source](https://almanac.upenn.edu/articles/penn-engineering-first-bse-program-in-artificial-intelligence-in-the-ivy-league)).

### AI for every student

The fastest-moving facet is not AI majors but AI for all majors.

- **Ohio State:** "Beginning with the Class of 2029, every Buckeye graduate will be fluent in AI," with generative AI basics in the required General Education Launch Seminar ([source](https://news.osu.edu/ohio-state-launches-bold-ai-fluency-initiative-to-redefine-learning-and-innovation/), June 2025).
- **Purdue:** trustees approved an "AI working competency" graduation requirement for all undergraduates on its main campuses, starting with students who begin in fall 2026; the same announcement lists Microsoft 365 Copilot adoption and a Google partnership ([source](https://www.purdue.edu/newsroom/2025/Q4/purdue-unveils-comprehensive-ai-strategy-trustees-approve-ai-working-competency-graduation-requirement/), December 2025).
- **University of Florida:** ranked "No. 1 in the country among largest enrollment public universities" by the AIREDEX AI readiness index, with "an overall AI readiness score of 9.7 out of 10," citing its AI Across the Curriculum initiative ([source](https://news.ufl.edu/2026/07/ai-readiness/)). The index "drew on publicly available information such as institutional announcements," so it measures what universities say they do, and should be weighted lightly.
- **Campus-wide tools:** the California State University system gave "more than 460,000 students and over 63,000 staff and faculty" ChatGPT Edu, which OpenAI calls "the largest implementation of ChatGPT by any single organization" ([source](https://openai.com/index/openai-and-the-csu-system/), vendor page, February 2025). Anthropic announced "full campus access agreements with Northeastern University, London School of Economics and Political Science (LSE), and Champlain College" for Claude, with Northeastern as its "first university design partner" ([source](https://www.anthropic.com/news/introducing-claude-for-education), April 2025). Tool access is a procurement decision, not a measure of quality, and it is spreading fast enough that it no longer distinguishes leaders.

### Compute

Every claim here is the university's own, and each uses a different yardstick (GPU count, AI exaflops, "university-owned"), so their superlatives do not conflict so much as measure different things.

- **UT Austin:** "UT has the most AI computing power in academia. In total, the University has amassed more than 5,000 advanced NVIDIA GPUs," including over 4,000 Blackwell GPUs for Horizon, described as "the largest academic supercomputer in the nation, which goes online next year" ([source](https://news.utexas.edu/2025/11/17/ut-eclipses-5000-gpus-to-increase-dominance-in-open-source-ai-strengthen-nations-computing-power/), November 2025). "Next year" meant 2026; whether Horizon is now running was not checked.
- **MIT Lincoln Laboratory:** TX-GAIN, "powered by more than 600 NVIDIA graphics processing unit accelerators," is called "the most powerful AI supercomputer at any U.S. university" ([source](https://news.mit.edu/2025/lincoln-lab-unveils-most-powerful-ai-supercomputer-at-any-us-university-1002), October 2025). Lincoln Laboratory is a federally funded center MIT runs, not a campus lab.
- **Harvard Kempner Institute:** "1,144 GPUs– a mix of H200, H100, A100, and RTX Pro 6000 Blackwell architectures" ([source](https://kempnerinstitute.harvard.edu/kempner-ai-cluster)).
- **University of Florida:** HiPerGator 4, "the country's fastest university-owned supercomputer," with "a total of 504 GPUs" ([source](https://news.ufl.edu/2025/10/hipergator-4-unveiling/)).
- **Stanford Marlowe:** "31 NVIDIA DGX H100 servers," each with "8 x NVIDIA H100 80GB," or 248 H100s ([source](https://marlowe-research.stanford.edu/documentation/specs/)).

### Money, institutes and federal funding

- **MIT:** "Gift of $350 million establishes the MIT Stephen A. Schwarzman College of Computing, an unprecedented, $1 billion commitment," billed as "the single largest investment in computing and AI by an American academic institution," with 50 new faculty positions ([source](https://news.mit.edu/2018/mit-reshapes-itself-stephen-schwarzman-college-of-computing-1015), 2018).
- **Harvard:** the Kempner Institute is "funded by a $500 million gift from Priscilla Chan and Mark Zuckerberg" ([source](https://news.harvard.edu/gazette/story/2021/12/new-harvard-institute-to-study-natural-artificial-intelligence/), 2021).
- **NSF National AI Research Institutes:** the federal program has "funded 25 AI institutes" ([source](https://nitrd.gov/pubs/FY25-National-AI-Institutes.pdf)). Tallying the lead institution named for each in that report, UIUC leads three, Georgia Tech and Ohio State two each, and the rest one each. That report predates the July 2025 round below. The July 2025 $100 million round renewed institutes led by UT Austin, Colorado Boulder and UIUC and added new ones led by Cornell and Brown ([source](https://www.nsf.gov/news/nsf-announces-100-million-investment-national-artificial)).

### Startups and talent

- **Founders:** PitchBook's 2025 university rankings placed Berkeley first "with 1,650 companies founded" by undergraduate alumni and 1,804 founders, followed by Stanford, Harvard, Penn and MIT ([source](https://news.berkeley.edu/2025/09/15/no-1-again-uc-berkeley-generates-more-startups-and-founders-than-any-other-university/)). This covers all venture-backed startups, not AI alone; no AI-specific founder ranking was found.
- **Global talent pipeline:** the Carnegie Endowment's tracker, based on NeurIPS 2025 authors, finds "the share of Chinese-origin AI talent, defined as those who received undergraduate degrees in China, increased 11 percentage points to 57 percent in 2025, while the U.S. share fell to 13 percent," yet "the United States saw a net gain of +2,145 researchers in 2025" ([source](https://carnegieendowment.org/features/whos-ahead-in-the-global-ai-talent-race)). Its 2025 figures list Peking University as "The #1 institution for AI talent among the top 30" (Google held that spot in 2022), with NUS 13th and NTU 16th ([source](https://carnegieendowment.org/features/whos-ahead-in-the-global-ai-talent-race)). It reports "KAIST leapt twelve places since 2022 to now rank as the third-highest institution in terms of producing top AI talent," and "ETH Zurich and University of Oxford have both fallen off the top institutions ranking in 2025" ([source](https://carnegieendowment.org/features/whos-ahead-in-the-global-ai-talent-race)). Where that talent works has also shifted: the tracker's "Share of AI talent working in the United States vs. working in China" reads 41% China and 34% U.S. in 2025, against 46% U.S. and 27% China in 2022 ([source](https://carnegieendowment.org/features/whos-ahead-in-the-global-ai-talent-race)). In short: China now both trains and employs more of the top researchers, while the U.S. still wins on net migration.

### What this means for you

- **Choosing a U.S. program to study AI itself:** Carnegie Mellon is the strongest single pick on every U.S. measure found here.
- **Judging research leadership globally:** treat Tsinghua as the volume leader and CMU, Stanford and MIT as the impact and reputation leaders. Any claim that one of them is simply "the best" depends on the ranking chosen.
- **Judging how well a university prepares all students for AI:** look at graduation requirements (Ohio State, Purdue) and curriculum-wide programs (Florida), not rankings, which barely measure this yet.

## Confidence Assessment

| Claim | Confidence | Why |
|---|---|---|
| Tsinghua is No. 1 worldwide on CSRankings AI areas | Medium | Recomputed from the site's data and reported by the press in January 2026, but both rest on the same CSRankings data |
| CMU is the U.S. leader on CSRankings AI areas | Medium | Recomputed from the site's data; no second source opened |
| Exact CSRankings positions below the top spot | Medium | Depend on year range and area selection, which shift the order |
| Tsinghua 26, Stanford 26, CMU 25 notable models; industry 91.2% | Medium | One source (AI Index, drawing on Epoch AI data), quoted from the PDF text |
| CMU No. 1 in U.S. News graduate and undergraduate AI | Medium | CMU's own announcements; the U.S. News page could not be opened |
| MIT No. 1 in QS Data Science and AI 2026 | Medium | One secondary source quoting QS; QS page not opened |
| CMU first U.S. undergraduate AI degree | Medium | CMU's own claim |
| Ohio State and Purdue graduation requirements | Medium | Primary university sources; Purdue's text checked only through a summarizing fetch |
| Compute figures for UT Austin, MIT LL, Harvard, Florida, Stanford | Medium | Primary sources, self-reported, using differing metrics |
| UIUC leads the most NSF AI Institutes | Medium | Tallied here from the NITRD report; not a count the source states |
| Berkeley leads in VC-backed founders | Medium | Berkeley's summary of PitchBook; not AI-specific |
| Carnegie Endowment talent shares and Peking No. 1 | Medium | One primary source, quoted from page text |

## Open Questions

- U.S. News graduate AI ranks 2 to 4 and undergraduate AI ranks 2 to 5: likely MIT, Stanford and Berkeley, but unconfirmed.
- Times Higher Education's 2026 computer science subject top 5: the table loads only in JavaScript and could not be read.
- Tsinghua's place in the Carnegie Endowment institution ranking, which lives in interactive charts (Peking's No. 1 is stated in the page text).
- Princeton's December 2026 Schmidt-funded Blackwell cluster and its 2024 H100 cluster: the announcement pages blocked automated access, so they are left out of the compute comparison.
- Oxford's 2025 ChatGPT Edu rollout: the Oxford pages returned errors.
- No independent per-institution count of NeurIPS, ICML and ICLR papers, and no AI-specific founder ranking, was found.

## Sources

**Research rankings and data**
- [CSRankings](https://csrankings.org/)
- [CSRankings author data (GitHub)](https://raw.githubusercontent.com/emeryberger/CSrankings/gh-pages/generated-author-info.csv)
- [CSRankings scoring code (GitHub)](https://raw.githubusercontent.com/emeryberger/CSrankings/gh-pages/csrankings.js)
- [VnExpress: China's Tsinghua University named world's best for AI (Jan 2026)](https://e.vnexpress.net/news/tech/tech-news/china-s-tsinghua-university-named-world-s-best-for-ai-5011098.html)
- [Stanford AI Index 2026, Chapter 1: Research and Development (PDF)](https://hai.stanford.edu/assets/files/ai_index_report_2026_chapter_1_research_development.pdf)

**Reputation rankings**
- [CMU: No. 1 in 2026 U.S. News graduate rankings](https://www.cmu.edu/news/stories/archives/2026/april/cmu-ranks-no-1-in-2026-us-news-graduate-rankings)
- [Georgia Tech: climbs in AI, graduate computing](https://www.cc.gatech.edu/news/georgia-tech-climbs-ai-maintains-national-leadership-graduate-computing)
- [CMU: No. 1 in undergraduate AI, 2027 U.S. News](https://www.cmu.edu/news/stories/archives/2026/september/carnegie-mellon-university-reaches-historic-high-at-no-14-in-us-news-rankings-takes-no-1-spot-for)
- [VnExpress: MIT crowned world's best for data science and AI (QS 2026)](https://e.vnexpress.net/news/tech/tech-news/mit-crowned-world-s-best-for-global-data-science-and-ai-5066824.html)

**Teaching and students**
- [CMU: first U.S. undergraduate AI degree (2018)](https://www.cmu.edu/news/stories/archives/2018/may/ai-undergraduate-degee.html)
- [MIT Registrar: majors count](https://registrar.mit.edu/stats-reports/majors-count)
- [Penn Almanac: BSE in AI](https://almanac.upenn.edu/articles/penn-engineering-first-bse-program-in-artificial-intelligence-in-the-ivy-league)
- [Ohio State: AI Fluency initiative](https://news.osu.edu/ohio-state-launches-bold-ai-fluency-initiative-to-redefine-learning-and-innovation/)
- [Purdue: AI working competency requirement](https://www.purdue.edu/newsroom/2025/Q4/purdue-unveils-comprehensive-ai-strategy-trustees-approve-ai-working-competency-graduation-requirement/)
- [University of Florida: AI readiness ranking](https://news.ufl.edu/2026/07/ai-readiness/)
- [OpenAI: OpenAI and the CSU system](https://openai.com/index/openai-and-the-csu-system/)
- [Anthropic: Introducing Claude for Education](https://www.anthropic.com/news/introducing-claude-for-education)

**Compute**
- [UT Austin: more than 5,000 GPUs](https://news.utexas.edu/2025/11/17/ut-eclipses-5000-gpus-to-increase-dominance-in-open-source-ai-strengthen-nations-computing-power/)
- [MIT News: Lincoln Laboratory TX-GAIN](https://news.mit.edu/2025/lincoln-lab-unveils-most-powerful-ai-supercomputer-at-any-us-university-1002)
- [Harvard Kempner AI cluster](https://kempnerinstitute.harvard.edu/kempner-ai-cluster)
- [University of Florida: HiPerGator 4](https://news.ufl.edu/2025/10/hipergator-4-unveiling/)
- [Stanford Marlowe tech specs](https://marlowe-research.stanford.edu/documentation/specs/)

**Money, institutes and federal funding**
- [MIT News: Schwarzman College of Computing (2018)](https://news.mit.edu/2018/mit-reshapes-itself-stephen-schwarzman-college-of-computing-1015)
- [Harvard Gazette: Kempner Institute (2021)](https://news.harvard.edu/gazette/story/2021/12/new-harvard-institute-to-study-natural-artificial-intelligence/)
- [NITRD: FY25 National AI Research Institutes (PDF)](https://nitrd.gov/pubs/FY25-National-AI-Institutes.pdf)
- [NSF: $100 million for AI Institutes (July 2025)](https://www.nsf.gov/news/nsf-announces-100-million-investment-national-artificial)

**Startups and talent**
- [Berkeley News: PitchBook 2025 rankings](https://news.berkeley.edu/2025/09/15/no-1-again-uc-berkeley-generates-more-startups-and-founders-than-any-other-university/)
- [Carnegie Endowment: Who's Ahead in the Global AI Talent Race?](https://carnegieendowment.org/features/whos-ahead-in-the-global-ai-talent-race)

## Update History

| Date (ET) | Change |
|---|---|
| 2026-12-10 5:30 PM ET | Independent verification pass re-read all 28 cited URLs and reproduced every CSRankings position. Fixed: the talent summary (China, not the U.S., now employs the larger share of top AI talent); added Peking University's No. 1 talent ranking; removed an uncited Mila claim; softened the QS weighting claim; noted CMU's near-tie and the KAIST discrepancy; flagged Horizon's stale "next year"; lowered three single-source confidence labels to Medium; fixed the U.S. News open-ranks wording and the Florida index qualifier. |
| 2026-12-10 5:23 PM ET | First version: research rankings, reputation rankings, teaching, AI for all students, compute, funding, startups and talent. |

<!-- rev: 9c46b4d3bab7 -->
