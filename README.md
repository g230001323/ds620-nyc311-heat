# DS620 Data Visualization Project: NYC 311 Heat Complaints, 2025–26 Heat Season

**Question.** When, where and in which buildings did "no heat / no hot water" complaints concentrate in the 2025–26 heat season, and how often did a complaint end in a violation?
**Audience.** HPD heat-season enforcement managers and the NYC Council Committee on Housing & Buildings.
**Tool.** Python (Jupyter, pandas, Plotly).

## What is in this folder
| Path | What it is |
|---|---|
| `outputs/NYC311_Heat_Dashboard.html` | **The dashboard / visual story.** Self-contained; double-click to open in any browser (works offline). |
| `NYC311_Heat_Analysis.ipynb` | Notebook: data access, cleaning/quality checks, exploration, figure code, dashboard export. |
| `DS620_Project_Report_NYC311_Heat.docx` / `.pdf` | Project report (course template, 8 pages incl. references). |
| `DS620_Presentation_NYC311_Heat.pptx` | Short slide deck for the Week 15 presentation. |
| `TEAM_CONTRIBUTION.md` | Team contribution statement (fill in names). |
| `data/cache/*.csv, data_quality.json` | The data used: server-side aggregates of the 311 slice + daily temperature. |
| `outputs/*.png`, `outputs/screens/*.png` | Static chart exports and dashboard screenshots used in the report. |
| `outputs/*.csv` | Data dictionary, data-quality table, descriptive statistics, outcome table. |
| `dashboard_template.html` | HTML layout that the notebook fills with the charts. |

## Data sources and licences
- City of New York. *311 Service Requests from 2010 to Present* (dataset `erm2-nwe9`), NYC Open Data, https://data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2010-to-Present/erm2-nwe9 — NYC Open Data Terms of Use. Filter: `complaint_type = 'HEAT/HOT WATER'`, `created_date` 2025-10-01 to 2026-05-31 (341,824 requests). Retrieved 29 Nov 2026.
- Open-Meteo Historical Weather API (ERA5), Central Park 40.7789 N, −73.9692 W, daily min/mean temperature (°F) — CC BY 4.0.

## How the data was obtained
The 341,824-row slice is aggregated on the server with SoQL (`GROUP BY` day × borough, outcome × borough, days-to-close, building BBL, community district, etc.). The aggregates are cached as CSVs in `data/cache/`; the notebook asserts every table adds back to 341,824 records. No personal information is included (311 data contain no caller identity; only building addresses appear, for the 94 most-complained buildings).

## How to run
1. Install Python 3.10+ and: `pip install pandas numpy plotly kaleido jupyter` (Anaconda already has most of these).
2. Open the project folder in Jupyter and run `NYC311_Heat_Analysis.ipynb` top to bottom.
   - `LIVE = False` (default): runs offline from `data/cache/`.
   - `LIVE = True`: re-queries NYC Open Data and Open-Meteo (internet needed; a few minutes). Results will change slightly if the city has updated records since 29 Nov 2026.
3. The notebook writes `outputs/NYC311_Heat_Dashboard.html` and the PNG charts (`kaleido` needs Chrome/Chromium installed for PNG export; the HTML does not).

Note: the offline (cache) path was executed end to end. The `LIVE = True` code path mirrors the exact queries used to build the cache but was not re-run from this machine.

## Dashboard interaction
- **Borough selector** (top): updates the headline numbers, the daily trend, the outcomes chart and days-to-close together.
- **Hover** any chart for exact values; **drag** on the time series to zoom, double-click to reset.
