# Week 1 Project – Data Analysis with Vibe Coding

**Kevin Velasquez**  
**Path C:** Build Your Own Vibe-Coded App  
**Project:** GSC SEO Performance Dashboard

---

## Project overview

For Week 1 I wanted to build something I’d actually use in client / web work — not just recreate the sample stock app.

I vibe-coded a Streamlit dashboard that takes a real Google Search Console export and turns it into something you can explore quickly: clicks, impressions, CTR, position, top queries, pages, countries, devices, and trends over time. The idea is simple — instead of digging through a spreadsheet every time a client asks “how’s organic doing?”, you open the app, filter, and get to the insight faster.

I built this with Cursor as my AI coding partner. I didn’t hand-write the whole app from scratch. We planned the scope together, inspected the data first, then generated and iterated on the Streamlit UI until it felt demo-ready.

| Item | Detail |
|---|---|
| Builder | Kevin Velasquez |
| Path | Path C — own app |
| Coding assistant | Cursor |
| Stack | Python, Streamlit, pandas, Plotly, openpyxl |
| Dataset | antarestech.com GSC Performance on Search export (Excel) |
| Repo | https://github.com/KVBuilds/gsc-week1-dashboard |
| Video demo | *add Loom link* |

---

## Problem statement

Google Search Console data is useful, but the default workflow is still pretty manual. You export performance data, open Excel, sort columns, and try to figure out what’s actually moving — which queries are winning, which pages get impressions but weak CTR, where traffic is coming from by country or device.

For web / B2B work, that slowdown matters. Clients want a quick read on performance and opportunities, not a 30-minute spreadsheet hunt. So the problem I scoped for Week 1 was:

**How do I take a real GSC export and turn it into a fast, visual performance dashboard using an AI coding workflow?**

---

## Dataset

I used a real Search Console export for **antarestech.com**.

| Item | Detail |
|---|---|
| File | `antarestech.com-Performance-on-Search-2025-09-14.xlsx` |
| Source | Google Search Console → Performance on Search |
| Search type | Web |
| Date window | Jun 1, 2025 – Aug 31, 2025 |
| Core metrics | Clicks, Impressions, CTR, Position |

Sheets in the workbook:

- **Queries** — 1,000 rows  
- **Pages** — 1,000 rows  
- **Countries** — 242 rows  
- **Devices** — Desktop / Mobile / Tablet  
- **Search appearance** — product snippets, merchant listings, translated results  
- **Dates** — 92 daily rows  
- **Filters** — export metadata (search type + date range)

One important note: GSC doesn’t give you one giant joined table. Each sheet is its own cut of the data. That shaped how filters work in the app.

---

## What I built

A Streamlit app called **GSC SEO Performance Dashboard** with:

1. **Dataset upload** — required first step; upload your own GSC Performance on Search `.xlsx` (no dataset is bundled in the repo)  
2. **Overview** — totals for the selected period, trend charts, top snapshots, and CTR opportunity candidates  
3. **Queries** — search + top-N chart + full table  
4. **Pages** — same pattern for landing pages  
5. **Countries** — geo performance  
6. **Devices** — desktop vs mobile vs tablet  
7. **Search Appearance** — how rich results / appearance types performed  
8. **Time Series** — daily clicks and impressions  

Sidebar controls:

- File uploader for GSC Excel exports (app starts blank until you upload)  
- Date range (for overview / time series)  
- Top N for ranking charts  
- Search boxes for queries, pages, and countries  

If someone uploads the wrong workbook shape, the app explains which sheets are missing. If a filter returns nothing, it shows a clear empty state instead of breaking.

### Screenshots

*(Paste screenshots here before submitting)*

- [ ] App Overview tab with KPI cards and charts  
- [ ] Queries tab (include a search example if possible)  
- [ ] Pages tab  
- [ ] Devices or Countries tab  
- [ ] Sidebar filters  
- [ ] Cursor / vibe-coding session screenshot  

---

## How I built it (vibe coding workflow)

This was the part Week 1 is really about — collaborating with an AI coding assistant instead of grinding everything alone.

### Step-by-step

1. **Scoped the week correctly.** Week 1 is a data visualization app. Week 2 is RAG. I kept those separate on purpose, even though both can use GSC data later.  
2. **Chose Path C** so I could use a dataset tied to real SEO / web work.  
3. **Dropped the Antares GSC Excel file into the project** and inspected every sheet before writing UI.  
4. **Worked in Cursor** to plan the views, generate the Streamlit app, and wire up pandas + Plotly.  
5. **Iterated** on filters, chart readability, weighted average position, and a CTR opportunity section so the dashboard wasn’t just charts for charts’ sake.  
6. **Ran the app locally** with `streamlit run app.py` and walked the tabs to make sure the demo path was clean.

### Prompts / collaboration trail (examples)

These are the kinds of prompts and direction I used with Cursor while building:

1. “Help me understand Week 1 vs Week 2. I want Week 1 to be a Streamlit dashboard on GSC data, and keep RAG for Week 2.”  
2. “Inspect this Antares Search Console Excel export — list the sheets, columns, row counts, and date range.”  
3. “Build a Streamlit + pandas + Plotly dashboard for this workbook with Overview, Queries, Pages, Countries, Devices, Search Appearance, and Time Series.”  
4. “Add sidebar filters, empty states, and a CTR opportunity view for high-impression / lower-CTR queries.”  
5. “Write submission documentation I can paste into Google Docs, separate from our internal working notes.”

I treated Cursor like a build partner: clarify the problem, inspect the data, generate the app, then keep pushing on the parts that made the demo stronger.

---

## Iterations

| Iteration | What changed | Why it mattered |
|---|---|---|
| 1 | Loaded the full multi-sheet `.xlsx`, not a single CSV | That’s how real GSC exports come through |
| 2 | Date filter tied to the Dates / overview / time-series views | Query and page sheets are already rolled up for the export window |
| 3 | Used impression-weighted average position | A plain average would distort the story |
| 4 | Added CTR opportunity candidates | Makes the app useful for decisions, not just reporting |
| 5 | Split internal notes vs shareable submission doc | Keeps instructor-facing writing clean |

---

## Learnings and observations

- **Inspect the data before you generate the UI.** Once the sheet structure was clear, vibe coding moved a lot faster and with fewer wrong assumptions.  
- **GSC exports are multiple tables.** If you pretend it’s one flat CSV, your filters will lie to you.  
- **A good Week 1 demo doesn’t need every possible feature.** Overview + queries/pages + trends already tells a strong story.  
- **AI coding works best when you still own the product decisions.** Cursor generated the app, but choices like Path C, Antares data, and the opportunity view came from the use case.  
- **Write the submission as you go.** Separating “notes for us” from “doc for instructors” made the final write-up much easier.

---

## How to run the app

```bash
cd gsc-week1-dashboard
python3 -m pip install -r requirements.txt
streamlit run app.py
```

---

## Submission checklist

- [x] Working Streamlit app  
- [x] Dataset used locally for the demo (export kept out of GitHub on purpose)  
- [ ] This write-up copied into Google Docs + screenshots added  
- [ ] Video demo recorded (5 minutes or less)  
- [x] Code pushed to GitHub: https://github.com/KVBuilds/gsc-week1-dashboard  
- [ ] Form submitted with Google Doc, video, and GitHub links  

**Submission form:** https://forms.gle/eboNdqzE5MwtVYJW8  
**Builder of the Week deadline:** Sunday, December 13, 2026, 11:59pm PT
