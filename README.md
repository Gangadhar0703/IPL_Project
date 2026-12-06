# SkillScope prototype

A dependency-free, offline-friendly prototype of the AI Skill Demand–Supply Forecasting Engine described in `IPL_PPT.pptx`.

## Run it

Open `index.html` in a modern browser. No installation, server, or network connection is required. All data processing stays in the browser.

## Try it

- The initial view uses explicitly labeled synthetic demo data.
- Use **Forecast studio** to explore the per-skill linear regression forecast, change the 1–6 month horizon, compare a 3-month moving-average baseline, and export a CSV.
- Use **Curriculum gaps** to inspect curated keyword matches against the sample syllabus.
- Use **Data sources** to import job-history CSV (`date` and `description` or `skills` columns), supply CSV (`skill` and `monthly_supply` columns), and plain-text syllabus files.
- The supported skill taxonomy is visible in the dashboard. Job descriptions are matched with curated aliases; supply rows use a canonical skill name or alias.

## Notes

Job history is aggregated into monthly skill mentions, with unobserved skill/month combinations filled as zero. The forecast is ordinary least-squares linear regression; the backtest holds out the last three observed months and compares against a trailing moving average. Supply coverage compares monthly skill mentions with monthly candidate-skill estimates, so provide supply data on that same monthly basis.

This is a prototype, not a validated labour-market model. Keyword coverage does not measure syllabus depth; PDF parsing, external job APIs, semantic matching, and persistent storage are not included.
