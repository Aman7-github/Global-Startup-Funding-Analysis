# Global Startup Funding Analysis (2012 - 2025)

A chart-by-chart analysis of a 25,000-startup funding portfolio, presented as a client-ready PowerPoint deck. It explains why each chart was built, what the data shows, and where to focus next.

## Overview

A venture capital partner (a simulated client) wants to know where capital is concentrated, which companies may run out of cash, and where layoffs are highest. This project turns a Power BI dashboard into an 11-slide story with numbers, insights and recommendations.

**Dataset at a glance:** 25,000 startups, 10 domains, 10 countries, $1.49T total funding.

## Purpose of the dashboard

I built this dashboard to turn a raw dataset of 25,000 startups into answers a non-technical investor can act on. The scenario is a practice project: a venture capital partner (a simulated client) holds a large portfolio of startups, with layoffs recorded across 2024 and 2025, and needs to decide where to add, hold or cut funding.

### The business problem

A spreadsheet of 25,000 rows cannot tell an investor where the money is concentrated, which companies are running out of cash, or where layoffs are highest. The dashboard puts those answers on one page.

### Questions it answers

| Question | Chart on the dashboard |
|---|---|
| How big is the portfolio and how healthy is it? | KPI cards (funding, companies, valuation, layoff rate, runway) |
| Where is our capital concentrated? | Funding by domain, top 10 countries by funding |
| Who might run out of cash? | Average runway and at-risk share by country |
| Where are the layoffs? | Layoff rate by domain and country |
| Which startup cohorts raised the most? | Funding by founding year |
| How mature is the portfolio? | Funding stage mix |
| Does AI adoption matter? | AI adoption level |

### What decisions it supports

- Which domains and countries already hold enough capital, and which are worth a closer look
- Which segments show warning signs (for example, the Web3/Crypto layoff rate)
- Which numbers need checking before they go to a client

### Why the presentation exists

A dashboard shows what the numbers are. The deck in this repository explains why each chart was built, what it shows, and what to do next, one chart per slide, so the reasoning is visible and not only the visuals.

### What I wanted to demonstrate

- Cleaning and checking data before analysing it (every number was reconciled between two methods)
- Turning business questions into KPIs, SQL queries and charts
- Being honest about data limits: some figures are modeled, and the dashboard includes closed companies
- Presenting findings and recommendations in plain English for a non-technical reader

## What is in this repository

| File | Description |
|---|---|
| `Startup_Funding_Eternal_Style_Deck.pptx` | The full presentation (11 slides) |
| `README.md` | This file |

## Slide guide

| # | Slide | What it covers |
|---|---|---|
| 1 | Title | Project introduction |
| 2 | KPI cards | Total funding, companies, valuation, layoff rate, runway, burn |
| 3 | Funding by domain | Where the money sits and layoff rate by domain |
| 4 | Top 10 countries | Geographic concentration and layoffs by country |
| 5 | Runway and risk | Share of companies with under 6 months of runway |
| 6 | Funding by founding year | Which startup cohorts raised the most |
| 7 | Funding stage mix | How mature the portfolio is |
| 8 | AI adoption level | AI usage and data completeness |
| 9 | Key insights | Six numbers that explain the portfolio |
| 10 | Recommendations | Evaluate, hold, investigate |
| 11 | Verify and next steps | Data checks and the follow-up plan |

## Key findings

- **Concentration:** Generative AI holds **38.1%** of all funding ($568B) with about 20% of companies. The USA holds **46.4%** of funding.
- **Web3/Crypto layoffs:** the dashboard shows a **52.43%** layoff rate, more than 3x any other domain. A SQL check showed it is domain-wide, not a few large companies: the typical Web3 company cut **56.8%** of staff, and **73.2%** of Web3 companies cut over half their staff, against **6.1%** elsewhere.
- **Cash risk:** about **30%** of companies with a runway have under 6 months left (7,051 of 23,825), and the share is similar in every country. The base is 23,825, not 25,000, because 1,175 bootstrapped (self-funded) companies have no runway value.
- **Vintage effect:** **59.1%** of funding went to companies founded in 2018-2021, peaking with the 2020 cohort ($285B).
- **Maturity:** **60.1%** of companies are Seed or Series A; late-stage companies carry most of the size.

## Recommendations

These are directions to validate, not investment advice.

1. **Evaluate for more capital:** FinTech, ClimateTech and Cybersecurity (higher revenue per funding dollar and lower burn than Generative AI).
2. **Hold, do not add:** Generative AI and the USA (already 38% and 46% of funding).
3. **Investigate before new money:** Web3/Crypto, SpaceTech and EdTech.

## Data notes and limitations

- Headcount for 2026 is calculated (peak minus layoffs), not measured.
- Runway and valuation look modeled, so valuation is not used for any overvalued ranking.
- The dashboard totals include closed and acquired companies (about 20% of the portfolio).
- The dashboard's ARR revenue total appears to be 12 times the true column sum, so revenue values are used only to compare domains, not as absolute amounts.
- 784 rows contain contradictions (for example, founded in 2025 but with a 2023 headcount) and need client confirmation.
- The raw dataset is not included in this repository.

## Tools used

Python (pandas) for data cleaning, PostgreSQL for analysis, Power BI for the dashboard, and PowerPoint for the final presentation.

## Author

**Aman Kumar Shri Mali**, Aspiring Data Analyst
