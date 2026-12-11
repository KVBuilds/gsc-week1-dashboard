# GSC SEO Performance Dashboard (Week 1)

Path C vibe-coded Streamlit app for exploring a Google Search Console Performance on Search export.

## Dataset

GSC export files live locally in `data/` and are **not** published to GitHub.

- Expected local file: `data/antarestech.com-Performance-on-Search-2025-09-14.xlsx`
- Property used in the demo build: antarestech.com
- Export window from that file: Jun 1, 2025 – Aug 31, 2025
- Sheets: Queries, Pages, Countries, Devices, Search appearance, Dates, Filters

See `data/README.md` for where to drop your export before running the app.

## Run locally

```bash
cd gsc-week1-dashboard
# add your GSC .xlsx into data/ first
python3 -m pip install -r requirements.txt
streamlit run app.py
```

## What the app includes

- Upload your own GSC Performance on Search `.xlsx` (or use a local file in `data/`)
- Overview metrics and trend charts for the selected date range
- Queries / Pages / Countries searchable tables and top-N charts
- Devices and Search Appearance breakdowns
- Time series daily views
- CTR opportunity candidates (high impressions, lower CTR)

## Course

Gen Academy Week 1 — Data Analysis with Vibe Coding (Path C: build your own).
