# webhook-repo
# SkyBrief: Weather Forecasting App (Product Case Study)

A product management case study on a consumer weather utility: from discovery and teardown, to MVP definition, to REST API integration requirements.

**Goal:** give anyone the answer to *"What should I expect from the weather today?"* in under five seconds, in plain language, with detail available only when asked for.

---

## Documents

| Document | Description |
|---|---|
| [Product Teardown (PDF)](docs/SkyBrief_Product_Teardown.pdf) | UX analysis of an existing weather app: information-overload audit, heuristic evaluation, competitive benchmark and gap analysis |
| [Product Requirements Document (PDF)](docs/SkyBrief_Product_Requirements_Document.pdf) | Complete PRD: personas, MVP scope, functional requirements, dashboard spec, API integration, metrics, release plan and risks |

---

## The Problem

Mainstream weather apps pile radar, health indices, media and ads on top of a few simple user needs. On a typical home screen, a user scans roughly 25 to 30 data points to answer four questions:

1. What is it like right now?
2. Will it rain, and when?
3. What does today look like?
4. What does the week look like?

Only about five data points are needed for most daily decisions.

## What I Did

### 1. Product Discovery and UX Analysis
- Evaluated the existing app interface to find usability gaps and information overload
- Walked through five core tasks and estimated taps and time-to-answer
- Rated the app against Nielsen's 10 usability heuristics
- Benchmarked against four widely used weather apps

### 2. MVP Definition and Prioritisation
- Scored each weather metric on reach, impact and feasibility
- Defined a single-screen dashboard with five primary metrics above the fold
- Used MoSCoW to separate MVP scope from later releases
- Wrote user stories with acceptance criteria

### 3. Technical Requirements and API Integration
- Specified REST API integration for real-time weather updates (current, hourly, daily, geocoding, air quality)
- Mapped API fields to dashboard elements
- Defined caching, refresh, error-handling and offline strategies
- Recommended a thin backend-for-frontend layer to keep API keys off the device and allow provider swaps

### 4. Product Experience
- Translated user needs into interface requirements and functional requirements
- Balanced information accessibility, usability and technical feasibility

---

## MVP at a Glance

**In scope:** dashboard hero (temperature, condition, feels-like, high/low, rain chance), rain summary line, 24-hour hourly strip, 7-day outlook, key metric cards (wind, humidity, UV, air quality) with plain-language tips, city search and saved locations, unit toggle, last-updated stamp, offline cache and error states.

**Out of scope (later):** interactive radar, push notifications, user accounts, advertising.

## Design Principles

1. **Answer first:** the key answer is visible without scrolling
2. **Decide, don't decode:** every metric comes with plain-language meaning
3. **Progressive disclosure:** secondary data on request only
4. **Earn trust:** show freshness and handle failure gracefully
5. **Speed is a feature:** show cached data instantly and refresh in the background

## Success Metrics (planning targets)

| Metric | Target |
|---|---|
| Sessions with a primary answer within 5 seconds | 70% |
| Task success in usability testing | 90%+ |
| Median time to first meaningful content | under 2 s |
| Day-7 / Day-30 retention | 25% / 12% |
| Crash-free sessions | 99.5%+ |

## Tech Stack (proposed)

- **Client:** cross-platform mobile app (iOS and Android)
- **Backend:** lightweight BFF / API gateway with server-side caching
- **Data:** third-party REST weather API (OpenWeatherMap-style endpoints used as the reference)
- **Analytics:** event-based instrumentation for the metrics above

## Repository Structure

```
.
├── README.md
└── docs/
    ├── SkyBrief_Product_Teardown.pdf
    └── SkyBrief_Product_Requirements_Document.pdf
```

## Note

This is a portfolio case study. Figures such as data-point counts, timing estimates and metric targets are illustrative planning assumptions from heuristic review, and would be validated through usability testing and beta data before being treated as measured results.

**Your Name**
Product Management | [LinkedIn](https://linkedin.com/in/your-profile) | [Email](mailto:you@example.com)
