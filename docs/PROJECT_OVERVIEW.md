# Week 1 Project Overview — GSC SEO Performance Dashboard

**Course:** Gen AI — Week 1: Data Analysis with Vibe Coding  
**Path:** Path C — Build Your Own Vibe-Coded App  
**Project title:** GSC SEO Performance Dashboard  
**Stack:** Streamlit + pandas + Plotly + openpyxl  
**AI coding assistant:** Cursor

---

## 1. Problem statement

SEO and web teams often export Google Search Console performance data into spreadsheets, then spend time manually sorting queries, pages, and countries to find what matters. This project turns a real GSC Performance on Search export into an interactive dashboard so someone can filter a date range, inspect top queries and pages, compare devices and countries, and spot CTR opportunities quickly.

---

## 2. Goal

Ship a working Streamlit data application that loads an Antares Tech GSC export and visualizes SEO performance across queries, pages, countries, devices, search appearance, and daily trends — built through an AI-assisted (vibe coding) workflow.

---

## 3. Dataset

| Item | Detail |
|---|---|
| Source | Google Search Console → Performance on Search export |
| File | `antarestech.com-Performance-on-Search-2025-09-14.xlsx` |
| Property | antarestech.com |
| Search type | Web |
| Date window | Jun 1, 2025 – Aug 31, 2025 |
| Sheets | Queries (1,000), Pages (1,000), Countries (242), Devices (3), Search appearance (3), Dates (92), Filters (2) |
| Core metrics | Clicks, Impressions, CTR, Position |

---

## 4. What was built

Interactive Streamlit dashboard with:

1. **Overview** — filtered period totals, clicks/impressions trends, CTR/position trends, top snapshots, CTR opportunity candidates  
2. **Queries** — search, top-N chart, full sortable table  
3. **Pages** — search, top-N chart, full sortable table  
4. **Countries** — search, top-N chart, table  
5. **Devices** — clicks and CTR by device  
6. **Search Appearance** — product snippets / merchant listings / translated results  
7. **Time Series** — daily clicks and impressions for the selected date range  

Global sidebar controls: date range (for time-based views), Top N, and text search for queries/pages/countries. Empty filter results show a clear message.

---

## 5. How it was built (vibe coding workflow)

### Step-by-step

1. Reviewed the Week 1 brief and chose **Path C** so the app could use a real client-relevant GSC export (and later connect conceptually to the Week 2 RAG project).  
2. Placed the Antares GSC `.xlsx` export into the project `data/` folder.  
3. Inspected all Excel sheets and columns with Python/pandas to confirm schema and date range.  
4. Used Cursor to scaffold a Streamlit app (`app.py`), `requirements.txt`, and project docs.  
5. Implemented multi-sheet loading, sidebar filters, metric cards, Plotly charts, and tables.  
6. Iterated on UX: tabbed views, weighted average position, CTR opportunity section, empty states, and readable page labels on charts.  
7. Verified the app loads the workbook and renders views locally with `streamlit run app.py`.

### Example prompts / collaboration notes used with the AI coding assistant

- Clarify Week 1 vs Week 2 scope and lock Path C with GSC data.  
- Inspect the Excel workbook sheets/columns and propose dashboard views.  
- Generate a Streamlit + pandas + Plotly app for this GSC export.  
- Add filters, empty states, opportunity table, and project documentation suitable for submission.

*(Add screenshots of the vibe-coding session and any extra prompt iterations here before submitting the Google Doc.)*

---

## 6. Iterations

| Iteration | Change | Why |
|---|---|---|
| 1 | Multi-sheet workbook loader instead of a single CSV assumption | GSC exports arrive as `.xlsx` with separate dimension sheets |
| 2 | Date filter applied to Dates/overview/time series only | Query/page/country sheets are already aggregated for the full export window |
| 3 | Weighted average position by impressions | Simple mean of position would misrepresent larger pages/queries |
| 4 | CTR opportunity candidates | Makes the dashboard decision-oriented, not only descriptive |

---

## 7. Learnings / observations

- Vibe coding is fastest when the dataset schema is inspected first; the AI can then generate accurate views instead of guessing columns.  
- GSC “Performance on Search” workbooks are multiple fact tables, not one joined table — filters must respect that.  
- A small set of strong views (overview + queries/pages + trends) is enough for a clear demo.  
- Documenting prompts and iterations while building makes the Week 1 Google Doc much easier to finish.

---

## 8. How to run

```bash
python3 -m pip install -r requirements.txt
streamlit run app.py
```

---

## 9. Deliverables checklist

- [x] Working Streamlit app  
- [x] Dataset included in repo `data/`  
- [ ] Google Doc (copy from this overview + screenshots)  
- [ ] ≤5 minute Loom / screen recording  
- [ ] GitHub repo link in submission form  
