# Scout — Opportunity Finder

**Helping people discover opportunities that fit their goals, whatever their background or qualifications.**

[Explore Scout](https://scoutnow.online) · [Creator's GitHub profile](https://github.com/thabigfish)

## Latest release — Scout v42 (29 Dec 2026)

Scout now recognises more ways providers describe placements, grants and summer programmes. For example, an engineering student can find vacation training under Internship even when a provider calls it an experience programme. The directory has 112 entries, including closed rounds and provider directories. Check the source for current availability.

## Scout v41 (29 Dec 2026)

[scoutnow.online](https://scoutnow.online) is the canonical address. Scout preserves the previous search and results when returning from an opportunity, broadens research and travel grant discovery, and improves coverage of humanities, law and related disciplines without adding extra filters. Aggregate, privacy-aware usage statistics help improve discovery and usability; private search histories and individual identities are not published. The source remains private.

## Shorter filters in Scout v39

The menus open with 12 opportunity types, 10 fields, 10 programmes, 8 education levels and 4 funding choices. Search for “student job” or “campus job” and select **Job** to see listings even when employers use different wording. Check the eligibility details on each listing.

For a specialist role such as a garden worker, type the role in the opportunity type menu. You can still combine choices, enter a custom programme and search for cities or countries worldwide.

## Compact search in Scout v38

Start with **Opportunity type**, **Field of interest** and **Location**, in that order. The same order works in Scout Agent, Lite and Basic. Programme, education level and funding sit in one panel that opens by default and can be collapsed.

With the panel open, the first result card moved up by 599 pixels in a 375-pixel-wide phone preview. The shorter heading and controls keep more of the screen available for opportunities while retaining 44-pixel tap targets.

The primary website is now [scoutnow.online](https://scoutnow.online).

## The problem

Finding relevant opportunities often requires searching dozens of university, government, company and foundation websites. Scout brings discovery, eligibility checks and application planning into one interface.

## What Scout offers

- Search scholarships, bursaries, internships, graduate traineeships, apprenticeships, jobs, medical electives, clinical rotations, research opportunities and summer programmes.
- Discover student competitions, mathematics olympiads, coding and data science competitions, hackathons, datathons, finance and business case challenges, innovation and research contests. Search dedicated contest platforms and distinguish prizes from ordinary paid work.
- Find sports trials, athlete development, coaching, vocational training, trades, welding, household and garden work, general employment, creative arts, modelling, fashion and pageants. Education options include non-degree and vocational routes.
- Screen every listing for warning signs such as recruitment fees, suspicious payment requests and premature requests for credentials. The standalone scam checker processes pasted text locally; no result guarantees legitimacy.
- Open original opportunity listings and specific public social posts directly, including Instagram, Facebook, TikTok and indexed public WhatsApp channels where available. Scout Lite is a text-first option with reduced downloads and progressive search.
- Explore multiple locations, funding options and opportunity types together. Use programme and field of interest as optional preferences, with additional context available in Scout Agent.
- Refine by education level and funding. Provider age, gender and study-year requirements stay on listings rather than narrowing searches. Earlier application rounds appear automatically for planning.
- Review ranked opportunity cards, official source links and explanations of fit. Save leads and track application progress locally.
- Use a responsive, accessible search layout with visible, collapsible filters, removable selections and adaptive option ordering.

## Engineering approach

Scout uses Python to build its search and interface components, JavaScript for interactive client-side features, and HTML/CSS for the responsive experience. Its relevance system combines eligibility checks, weighted match evidence, geographical context and optional browser-local search history. Multiple selections within a category are alternatives; optional academic preferences match either selected field or programme, exclude known discipline conflicts, and retain broad or unspecified opportunities. The web discovery service prioritises public source pages within a bounded search budget.

Automated regression checks cover ranking, filters and search behaviour. Browser layouts have been checked at mobile and desktop widths. The site does not guarantee exhaustive coverage of the internet or social media, and its fit score is not a probability of being accepted. Always confirm the organisation, contact information, eligibility, deadlines and fees directly through independently found official channels. Scam screening identifies signals in available text; it does not independently verify employers or organisers.

## Development journal

| Date | Public update |
| --- | --- |
| 29 Dec 2026 | Scout v42 improves matching for academic, creative and vocational searches. Full and Lite use the same subject rules. The programme picker now includes Mechatronics Engineering, Graphic Design and Fashion Design. |
| 27 Dec 2026 | Responsive filter redesign; optional academic preferences; context-sensitive ranking and local personalisation; improved results navigation. |
| 26 Dec 2026 | Medical elective and clinical rotation discovery; flexible multi-select filters and clear-selection controls. |
| 27 Dec 2026 | Public portfolio launched; application source remains private. |
| 27 Dec 2026 | Competition and hackathon discovery expanded with 19 event types, eight dedicated source indexes, registration/submission deadline extraction, prize filtering and regression checks. |
| 27 Dec 2026 | Live competition-search quality refined to prefer registration and submission signals and reduce recap, explainer and unrelated job results. |
| 27 Dec 2026 | Expanded into four dedicated sports, vocational, household/service and creative/fashion pathways; added 16 specialist source indexes, non-degree education choices and per-listing safety screening with a standalone local scam checker. |
| 28 Dec 2026 | Low-bandwidth release: Scout Lite, direct social and application links, compressed/cacheable assets, bounded city autocomplete and incremental results. Local initial compressed transfer fell from 177.4 KB to 108.4 KB (full) and 10.8 KB (Lite); actual load times depend on network conditions. |
| 28 Dec 2026 | Mobile filter compatibility improved after user feedback: direct touch handlers, browser-independent multi-select panel, keyboard-aware sizing, focus restoration and clear/cancel controls. Added automated regression coverage for six simulated viewport configurations, including missing native dialog support. Scout Lite remains unchanged. |

## Repository scope

This repository is a public product showcase and development journal, not the application source. Implementation, credentials, private research notes and private user data are excluded. Future application updates will be reflected here with public-safe release notes.


## Browser compatibility — 28 Dec 2026

Scout now includes [Scout Basic](https://scoutnow.online/basic/), a server-rendered search that works without JavaScript and uses native controls. Full and Lite Scout retain their existing workflows. Compatibility fallbacks replace browser-specific modal and selector dependencies. Live Chrome multi-selection, results and detail views passed; JavaScriptCore picker logic and six simulated viewport configurations passed local checks. Cross-engine Chromium, Firefox and WebKit regression tests are being added to the private repository; physical handset testing remains separate.


**Verification:** All three real browser-engine jobs (Chromium, Firefox and WebKit) passed at 320, 375, 390, 768 and 1440 CSS pixels, including a native form search with JavaScript disabled. The full regression suite also passed; the tested changes were merged into the private main branch. The automated suite runs on subsequent pull requests and main-branch updates. These engine tests are not a guarantee for every physical device or historical browser version.


## Filter recall — 28 Dec 2026

Scout v28 improves the chance of discovering opportunities that could genuinely fit. Age ranges intersect inclusively (18–24 and 23–34 overlap at 23–24), programme months match overlapping calendar windows, and application rounds with multiple deadlines are retained. Unknown deadlines remain visible by default, with an optional confirmed-only setting. Study-year alternatives, funding, education level, location and access are handled conservatively; public search queries are broader and confirmed fit is ranked ahead of unknown information. The existing Python-built interface, saved lists and tracker remain. Local regression checks passed, and the compressed initial Lite payload remains about 11.7 KB. Confirm eligibility and deadlines on the source website; Scout cannot guarantee exhaustive coverage.

**v29 follow-up:** Fit explanations now report the actual matching month and intermediate study year within a range, not merely the first selected value. When a different application round matches the chosen dates, Scout displays that round's deadline. Extended regression tests passed locally.


## Local job discovery and geographical precision — 28 Dec 2026

Scout v30 enforces selected locations before ranking. It distinguishes the advertised work site from nationality eligibility, excludes explicitly foreign or locationless leads from local matches, and supports multiple places as alternatives. Explicit worldwide remote opportunities remain eligible where appropriate. Six additional routes cover Jobs Zimbabwe, iHarare Jobs and public Zimbabwe classifieds; local sources are prioritized, and the expanded role vocabulary recognizes maids, domestic staff, gardeners and groundskeepers. Short employer adverts are accepted while job-seeker ads are screened out. Expired rounds remain optional. The local regression suite passed; initial compressed payloads measured 114.5 KB Full and 11.9 KB Lite. Public source availability and completeness remain variable.

**v31 live verification:** Scout retrieved a real school gardener vacancy in Budiriro, Zimbabwe, due 31 December 2026, and a full-time maid listing in Harare whose deadline was 10 December 2026 (shown when past deadlines were included). A follow-up fix eliminated an unrelated graduate-trainee result that mentioned a gardener elsewhere on its page; the regression suite passed again.

## Semantic relevance — 28 Dec 2026

Scout v32 recognizes equivalent opportunity phrases across academic, vocational, sports, creative and employment categories. Mathematics competitions and maths Olympiads share relevant matches, without treating every science Olympiad as a maths competition. Selected subjects now exclude explicit conflicts (e.g. medical-only roles for actuarial science), while related insurance and quantitative roles and open-to-all programmes remain discoverable. Multiple study choices are alternatives. Search queries include subject and role synonyms, and matching uses title, provider eligibility and structured evidence rather than incidental mentions. Local regression tests passed, including crawler fixtures and Full/Lite payload checks. The vocabulary is curated and extensible, not exhaustive; verify eligibility with each provider.

## Bookmark persistence and source provenance — 28 Dec 2026

Scout v33 fixes a storage validation bug that rejected saved-only data when no applications were tracked. Saved and tracked entries retain local snapshots and Full/Lite share the same browser data. Official provider domains are recognised separately from scam indicators and page-inspection scope; lookalike domains and unverified third-party posts are not treated as official. Source identity does not confirm that a specific vacancy is current or safe. Local regression tests passed, and initial compressed Full/Lite downloads remain below established budgets. Browser-local data is not synced across devices; clearing site data or private/in-app browser storage may remove saved items.

## Broader discovery and neutral source routing — 28 Dec 2026

Scout v34 replaces fixed university-first bursary discovery with a shared, geographically relevant source planner across Full, Lite and Basic. Separate public search lanes cover university, government, company, trusts/foundations, research institutes, enrichment camps, school-age programmes and earlier application rounds. Finding a directory match no longer suppresses live academic discovery. Added 24 curated programme and funding leads, including ESPR, SPARC, ETH Zurich, IPAM RIPS, Yau Mathcamp and World Science Scholars. School-level choices include primary, middle and secondary school and gap year; previous rounds are labelled as closed rather than assumed to be open. The local regression suite passed. Initial compressed transfers measured 120.8 KB Full and 12.6 KB Lite, with the Full budget increased for coverage. These are initial payload measurements, not network latency or total search traffic. Discovery remains bounded by public indexing, provider access and available evidence; confirm every application with the provider.

## Durable discovery infrastructure — 28 Dec 2026

Scout v35 introduces a persistent crawler frontier, shared worker leases, recursive cross-domain discovery, sitemap and RSS/Atom processing, retry and audit records, conditional revisits and an indexed source that uses existing Scout matching and safety checks. The external asynchronous worker validates DNS destinations, honours robots and rate limits, rejects unsafe/binary URLs and does not bypass authentication. Local fixtures reached 36 pages across 37 domains and recovered an abandoned lease; eight async workers improved simulated I/O throughput. These are controlled tests, not production coverage. The coordinator is deployed but background workers are intentionally inactive; the existing live search continues. No crawler schedules or paid services were activated.

## Simplified search and automatic presentation — 28 Dec 2026

Scout v36 removes age, gender, study-year, keyword and application-deadline controls from interactive search. Programme, education level and funding share one collapsible filter card. Upcoming deadlines are chronological, undated opportunities remain available, and closed rounds follow. Existing saved lists, application tracking, search semantics and safety screening remain. Scout v37 removes persistent Lite and Basic links from the normal homepage; a small bootstrap selects Lite for detected slow/data-saving connections and Basic for missing JavaScript or failed startup. Full mode can be explicitly selected; browser network signals vary. Ranking now uses bounded subject relevance, current preferences and geography, with the displayed coverage separate from deadline ordering. Local regression tests passed and initial compressed transfers were approximately 117.9 KB Full and 12.8 KB Lite. Continuous workers remain inactive.

## Primary domain, search continuity and usage analytics — 29 Dec 2026

Scout v40–v41 establishes the custom domain as the primary entry point and preserves searches on return from external listings. Research and travel grants and humanities/law discovery receive dedicated coverage. Aggregate usage analytics record permitted interaction categories and respect browser privacy signals; no public analytics read endpoint is exposed. The source-of-truth repository removes obsolete Netlify deployment configuration, adapter and build script while retaining automated checks. The local build, search, analytics and crawler regression suite passed. Continuous crawler workers remain inactive.
