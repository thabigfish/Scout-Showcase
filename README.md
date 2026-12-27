# Scout — Opportunity Finder

**Helping people discover opportunities that fit their goals, whatever their background or qualifications.**

[Explore the live website](https://scout-opportunities-rh27.hoverufaropeace.chatgpt.site) · [Creator's GitHub profile](https://github.com/thabigfish)

## The problem

Finding relevant opportunities often requires searching dozens of university, government, company and foundation websites. Scout brings discovery, eligibility checks and application planning into one interface.

## What Scout offers

- Search scholarships, bursaries, internships, graduate traineeships, apprenticeships, jobs, medical electives, clinical rotations, research opportunities and summer programmes.
- Discover student competitions, mathematics olympiads, coding and data science competitions, hackathons, datathons, finance and business case challenges, innovation and research contests. Search dedicated contest platforms and distinguish prizes from ordinary paid work.
- Find sports trials, athlete development, coaching, vocational training, trades, welding, household and garden work, general employment, creative arts, modelling, fashion and pageants. Education options include non-degree and vocational routes.
- Screen every listing for warning signs such as recruitment fees, suspicious payment requests and premature requests for credentials. The standalone scam checker processes pasted text locally; no result guarantees legitimacy.
- Explore multiple locations, funding options and opportunity types together. Use programme and field of interest as optional preferences, with keyword and additional-context search.
- Refine by education level, year of study, age range, gender eligibility and custom deadlines. Include closed rounds to plan for a future application cycle.
- Review ranked opportunity cards, official source links and explanations of fit. Save leads and track application progress locally.
- Use a responsive, accessible search layout with visible, collapsible filters, removable selections and adaptive option ordering.

## Engineering approach

Scout uses Python to build its search and interface components, JavaScript for interactive client-side features, and HTML/CSS for the responsive experience. Its relevance system combines eligibility checks, weighted match evidence, geographical context and optional browser-local search history. Multiple selections within a category are alternatives; optional academic preferences improve ranking rather than exclude results. The web discovery service prioritises public source pages within a bounded search budget.

Automated regression checks cover ranking, filters and search behaviour. Browser layouts have been checked at mobile and desktop widths. The site does not guarantee exhaustive coverage of the internet or social media, and its fit score is not a probability of being accepted. Always confirm the organisation, contact information, eligibility, deadlines and fees directly through independently found official channels. Scam screening identifies signals in available text; it does not independently verify employers or organisers.

## Development journal

| Date | Public update |
| --- | --- |
| 27 Dec 2026 | Responsive filter redesign; optional academic preferences; context-sensitive ranking and local personalisation; improved results navigation. |
| 26 Dec 2026 | Medical elective and clinical rotation discovery; flexible multi-select filters and clear-selection controls. |
| 27 Dec 2026 | Public portfolio launched; application source remains private. |
| 27 Dec 2026 | Competition and hackathon discovery expanded with 19 event types, eight dedicated source indexes, registration/submission deadline extraction, prize filtering and regression checks. |
| 27 Dec 2026 | Live competition-search quality refined to prefer registration and submission signals and reduce recap, explainer and unrelated job results. |
| 27 Dec 2026 | Expanded into four dedicated sports, vocational, household/service and creative/fashion pathways; added 16 specialist source indexes, non-degree education choices and per-listing safety screening with a standalone local scam checker. |

## Repository scope

This repository is a public product showcase and development journal, not the application source. Implementation, credentials, private research notes and private user data are excluded. Future application updates will be reflected here with public-safe release notes.
