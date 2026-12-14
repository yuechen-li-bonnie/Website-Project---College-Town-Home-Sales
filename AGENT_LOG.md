# Agent log

Add a dated entry each time you work with your AI coding agent, with the newest entry at the bottom. Each entry records what you asked the agent, what it produced, and what you checked or changed. Paste your key prompts in exactly as you typed them. Include at least one time the agent got something wrong, and how you caught it.

Copy this outline for each entry:

```markdown
## YYYY-MM-DD: What you worked on

- **Asked:** "Paste your prompt here."
- **Agent produced:** What it made or changed.
- **Checked or changed:** How you checked it, and what you fixed.
```
## 2026-11-19: College-Town Housing Market Dashboard

- **Asked:** I used ChatGPT Codex (GPT-6 Luna). My initial prompt was:

  Read AGENTS.md and docs/data_description_sheet.md first.

  Then replace the placeholder index.html with a clean, modern, responsive College-Town Housing Market Dashboard based on data/college_town_home_sales.csv.

  The webpage should include:
  1. A clear title and short introduction explaining the dataset.
  2. Summary statistics, including the total number of home sales and the number of cities.
  3. A bar chart comparing the median home sale price across cities, sorted from highest to lowest.
  4. A table showing each city's median sale price and number of sales.

  Exclude sales under $10,000 from the price analysis, and clearly state this rule on the webpage. Format all prices as whole US dollars.

  Use HTML, CSS, and JavaScript compatible with the existing GitHub Pages setup. Make the design visually appealing and easy to read on desktop and mobile.

  Do not modify the original files in the data/ folder. Verify that the calculations and webpage work correctly.

- **Agent produced:** Codex created a responsive dashboard showing 35,442 home sales across 18 cities, including summary statistics, a median price bar chart, and a city sales table.

- **Checked or changed:** I reviewed the code changes and confirmed that only index.html was modified. I checked the median price calculations, the $10,000 exclusion rule, and the displayed chart and table. My second prompt was:

  "Looks good. Commit this change on a new branch, push it to GitHub, and open a pull request into main."

  Codex created Pull Request #1. I merged it into main, confirmed successful GitHub Pages deployment, and verified that the public repository and website were accessible.

## 2026-12-14: Part 2 — expand the report and refine the website

- **Asked:** Selected key prompts, quoted verbatim from the requests:

  - `For the next round, add Q3 through Q6 to the existing report. Preserve Q1, Q2, the current visual style, and persistent light/dark mode.`
  - `For the next round, add Q7 through Q10 as interactive sections. Preserve all existing sections, calculations, visual styling, and persistent light/dark mode.`
  - `For the next round, add a new section titled “Explore the Housing Market” after Q10 and before the footer.`
  - `For the next round, implement required features 2, 6, and 7 of the assignment.`
  - `Begin the first dedicated design iteration, focusing on typography, navigation, and layout.`
  - `Begin the second dedicated design iteration, focusing on data visualization, readability, and user experience.`
  - `Begin the third dedicated design iteration, focusing on responsive layouts, mobile usability, and final accessibility improvements.`
  - `For the final documentation round, update README.md and AGENT_LOG.md only.`

- **Agent produced:** Implemented Part 2 in the merged pull requests and commits below:

  - PR #2 (`cc7d4dd`) replaced the starter dashboard with the CSV-backed Q1–Q2 report. PR #3 (`f546386`) added persistent light and dark themes.
  - PR #4 (`1a39608`, `bfa7452`) added Q3–Q6, including rank comparisons, year-over-year median changes, days on market, and property-tax burden.
  - PR #5 (`ed44c78`, `9e036a0`) added interactive Q7–Q10. Q8 shows all cities, including cities with no matching sales; Q10 distinguishes qualifying sales from rows with recorded campus distance.
  - PR #6 (`8d605ad`, `ea1e2ce`) added Explore filters, synchronized distance controls, URL sharing, copy-link and reset actions, and the four-state garage filter (`has_garage`: 1 = Yes, 0 = No, missing = Unknown).
  - PR #7 (`171d77d`, `9ba57c1`) added the Leaflet city map, sortable Explore table, and independent city/campus comparison. PR #8 (`e6a768c`) added the approved P1 and P2 Insights, comparison table, and Data and Methods section.
  - **Design Iteration 1 — Typography, navigation, and layout:** PR #9 (`547c700`) added the locally hosted Source Serif 4 and Inter fonts, responsive anchor navigation, and standardized report layout.
  - **Design Iteration 2 — Data visualization, readability, and user experience:** PR #10 (`049cdbe`) added Insights summaries and the P2 workflow graphic; reorganized methods cards; and improved chart labels, currency display, tables, comparison cards, and interaction feedback.
  - **Design Iteration 3 — Responsive layout, mobile usability, and accessibility:** PR #11 (`fb4389b`, `afed228`) added collapsible mobile navigation, responsive charts and table cards, focus and touch improvements, and exact distance-input synchronization. PR #12 (`4099340`) fixed the mobile Explore sort-button grid.

- **Checked or changed:** Codex computed report statistics from the CSV and ran the browser, interaction, and viewport checks described in the pull request records. The user supplied the requirements, reviewed the pull requests, and merged them after checking the live site; user-reported manual checks included theme and filter behavior, map and table interactions, and responsive layouts, including Chrome DevTools testing at 400px for PR #11 and visual verification of the mobile sort controls after PR #12.

  User review also caught several implementation defects, which Codex corrected in the existing pull requests:

  - For PR #4, the first Q5 implementation required both dates but omitted the valid-price condition. The user caught this in review: “The assignment’s valid-price rule also applies to Q5. Currently, the days-on-market calculation checks for both list_date and contract_date but does not require a valid sale price.” Codex added `validPrice` to the condition and clarified the Q5 methodology and tooltips in `bfa7452`.
  - For PR #5, the user found that Q8 omitted cities with no matching sales and requested a check for qualifying Q10 sales with missing `miles_to_campus`. Codex updated Q8 to show all cities and Q10 to report both qualifying and distance-eligible counts in `9e036a0`.
  - For PR #6, the user asked: “Allow visitors to type complete decimal values naturally without the input being prematurely clamped or rewritten while typing.” Codex changed the inputs and synchronization behavior in `ea1e2ce` and supported equal slider endpoints. In PR #11, the user later asked to “Ensure that the number inputs, slider positions, actual filtering calculations, and shareable URL parameters remain synchronized without silently rounding manually entered values.” This caught a rounding regression caused by a `0.1` slider step; Codex restored `step="any"` and retained exact manual values in `afed228`.
  - For PR #7, the user found that the City sort key used a nonexistent `city` property although summary objects store the name in `label`. Codex fixed the comparator in `9ba57c1`.
  - For PR #12, the user found that desktop percentage widths and `overflow-wrap:anywhere` made mobile sort buttons extremely narrow. Codex reset header-cell widths and restored normal word wrapping in `4099340`, retaining the two-column layout, visible arrows, sorting behavior, and 44px touch targets.

  The user also asked the agent to verify that Q1–Q10 and approved reflection writing stayed unchanged through later design updates. The final README describes the project and its development; no website content or calculations were changed for this documentation round.
