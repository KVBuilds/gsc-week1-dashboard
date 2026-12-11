# GSC SEO Performance Dashboard (Week 1)

Path C vibe-coded Streamlit app for exploring a Google Search Console Performance on Search export.

## Dataset

No GSC export is bundled in the repo (on purpose). The app starts blank — upload your own Performance on Search `.xlsx` in the sidebar.

Expected workbook sheets: Queries, Pages, Countries, Devices, Search appearance, Dates, Filters.

## Run locally

```bash
cd gsc-week1-dashboard
python3 -m pip install -r requirements.txt
streamlit run app.py
```

Then upload a GSC Performance on Search `.xlsx` in the sidebar.

## What the app includes

- Upload your own GSC Performance on Search `.xlsx` (required — nothing preloaded)
- Overview metrics and trend charts for the selected date range
- Queries / Pages / Countries searchable tables and top-N charts
- Devices and Search Appearance breakdowns
- Time series daily views
- CTR opportunity candidates (high impressions, lower CTR)

## Course

Gen Academy Week 1 — Data Analysis with Vibe Coding (Path C: build your own).
