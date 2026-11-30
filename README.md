# Super CFO KPI Explorer – Version 1

This is a browser-based interactive frontend prototype using fictional manufacturing KPI data.

## Run it
1. Extract the ZIP file.
2. Open `index.html` in Chrome, Edge, or Firefox.
3. No installation or internet connection is required.

## What works
- Company and reporting-period selectors (demo-only selection)
- KPI summary counts and overall health
- KPI perspective wheel with clickable categories
- All / On Track / Off Track filters
- Clickable KPI rows and calculation detail panel
- Responsive layout

## Important limitations
- The company and period selectors currently change the selected label only; the underlying sample KPI values are not recalculated.
- KPI results are hard-coded illustrative values, not computed from a trial balance.
- KPI status thresholds are illustrative and should be configured by business, industry and reporting period.
- No login, database, accounting integration, AI, or production security is included.
- This is Version 1 frontend practice, not a production financial application.

## Suggested next development steps
1. Learn the HTML structure and CSS styling.
2. Learn the JavaScript KPI data array and rendering functions.
3. Move KPI formulas and target evaluation into a Python financial engine.
4. Add CSV/Excel import and validation.
5. Add API and database integration.
6. Add authenticated multi-company access and AI commentary.
