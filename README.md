# College-Town Home Sales: A Housing Market Report

This project is an interactive report about residential sale prices in U.S. college towns. It examines how sale prices vary across cities and campus areas, how price extremes affect averages and rankings, and how sale timing, property taxes, bedrooms, budgets, and distance from campus relate to the housing market.

**Live website:** [College-Town Home Sales Report](https://yuechen-li-bonnie.github.io/Website-Project---College-Town-Home-Sales/)

The report uses the College-Town Home Sales Dataset, Version 1.0 (2026), provided by the University of Illinois–Deloitte Foundation Center for Business Emerging Technologies. It contains **35,442 recorded sales across 18 cities and 11 campus areas**. Each row represents one recorded sale.

## Analytical questions

The report answers ten questions:

1. Which city has the highest median sale price?
2. Which city’s mean sale price is furthest above its median?
3. Which cities change rank when sale-price means use valid prices instead of all rows?
4. How did campus-area median sale prices change from 2024 to 2025?
5. Which campus areas have the slowest and fastest median days on market?
6. Which campus areas have the highest and lowest annual property-tax burden relative to sale price?
7. For an exact bedroom count, which city has the lowest median sale price?
8. For a selected price range, which city has the shortest median days on market?
9. How many sales closed in each month for a selected city and year?
10. For a selected campus, budget, and minimum bedroom count, what is the median distance to campus?

Each question has its own report section, written result, and chart. The first six use their stated full-dataset rules. Q7–Q10 have independent controls and update their results as selections change.

Where required, valid sale prices run from $10,000 to $5,000,000, inclusive. Q2 uses all sale prices, and Q9 counts all rows with a sale date. Days on market uses contract date minus list date.

## Interactive features and supporting material

The **Explore the Housing Market** section combines campus, city, year, bedroom, price, distance, and garage filters. It updates matching-sale counts, median prices, a city chart, a map, and a sortable city summary table. Filters can be shared through the URL or reset. **Compare Two Markets** compares selected cities or campus areas independently of Explore filters. A saved light/dark theme preference, responsive navigation, and mobile-friendly controls are available throughout the report.

The **Insights** section contains the approved reflections on extreme sale prices and the development workflow, with a supporting comparison table and visual summaries. **Data and Methods** documents the source, analysis scope, calculations, missing-value treatment, and interactive analyses.

## Implementation and development

The site is a static HTML, CSS, and JavaScript project. The browser reads the original CSV and computes the report’s statistics from its records. Leaflet provides the interactive map, with OpenStreetMap tiles. GitHub Pages publishes the repository root; no application server or build step is required. To preview a local checkout, serve the repository over HTTP so the browser can fetch the CSV.

The website was developed with ChatGPT Codex Cloud, GPT-6 Luna (Medium reasoning effort), through iterative prompting, pull-request review, testing, and refinement. The user supplied the requirements, reviewed and merged pull requests, and manually checked the live site; Codex implemented the site and ran the checks recorded in the pull requests. The repository’s [agent log](AGENT_LOG.md) records the development rounds and review corrections.

## Data source and documentation

- [Download the original CSV dataset](data/college_town_home_sales.csv)
- [Read the data description sheet](docs/data_description_sheet.md)
- [GitHub Pages deployment workflow](.github/workflows/pages.yml)
