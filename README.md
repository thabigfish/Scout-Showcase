# Scout — Opportunity Finder

**Helping students discover opportunities that fit their goals, wherever they are.**

[Explore the live website](https://scout-opportunities-rh27.hoverufaropeace.chatgpt.site) · [Creator's GitHub profile](https://github.com/thabigfish)

## The problem

Finding relevant opportunities often requires searching dozens of university, government, company and foundation websites. Scout brings discovery, eligibility checks and application planning into one interface.

## What Scout offers

- Search scholarships, bursaries, internships, graduate traineeships, apprenticeships, jobs, medical electives, clinical rotations, research opportunities and summer programmes.
- Discover student competitions, mathematics olympiads, coding and data science competitions, hackathons, datathons, finance and business case challenges, innovation and research contests. Search dedicated contest platforms and distinguish prizes from ordinary paid work.
- Explore multiple locations, funding options and opportunity types together. Use programme and field of interest as optional preferences, with keyword and additional-context search.
- Refine by study level, year of study, age range, gender eligibility and custom deadlines. Include closed rounds to plan for a future application cycle.
- Review ranked opportunity cards, official source links and explanations of fit. Save leads and track application progress locally.
- Use a responsive, accessible search layout with visible, collapsible filters, removable selections and adaptive option ordering.

## Engineering approach

Scout uses Python to build its search and interface components, JavaScript for interactive client-side features, and HTML/CSS for the responsive experience. Its relevance system combines eligibility checks, weighted match evidence, geographical context and optional browser-local search history. Multiple selections within a category are alternatives; optional academic preferences improve ranking rather than exclude results. The web discovery service prioritises public source pages within a bounded search budget.

Automated regression checks cover ranking, filters and search behaviour. Browser layouts have been checked at mobile and desktop widths. The site does not guarantee exhaustive coverage of the internet or social media, and its fit score is not a probability of being accepted. Always verify deadlines and requirements at the official source.

## Development journal

| Date | Public update |
| --- | --- |
| 27 Dec 2026 | Responsive filter redesign; optional academic preferences; context-sensitive ranking and local personalisation; improved results navigation. |
| 26 Dec 2026 | Medical elective and clinical rotation discovery; flexible multi-select filters and clear-selection controls. |
| 27 Dec 2026 | Public portfolio launched; application source remains private. |
| 27 Dec 2026 | Competition and hackathon discovery expanded with 19 event types, eight dedicated source indexes, registration/submission deadline extraction, prize filtering and regression checks. |
| 27 Dec 2026 | Live competition-search quality refined to prefer registration and submission signals and reduce recap, explainer and unrelated job results. |

## Repository scope

This repository is a public product showcase and development journal, not the application source. Implementation, credentials, private research notes and private user data are excluded. Future application updates will be reflected here with public-safe release notes.
