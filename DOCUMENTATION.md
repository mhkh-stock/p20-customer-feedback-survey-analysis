# P20 — Customer Feedback Survey Analysis: Full Documentation

I am Muhammad Hashir. I built this project as a sample delivery for a service I offer retail, clinic, salon, and service businesses: take their customer feedback survey, work out whether customers would recommend them, and say in numbers what to fix first.

This document explains the whole project in order. It covers the problem, the data, the build, the NPS and driver calculations, the checks, and the limits. Every number in this document comes from the code or the sample data in this repo. I checked each number before writing it.

One warning first. The store in this sample, "CityMart", is fictional. All 350 survey responses are SAMPLE data. I generated them with a script in this repo. No real store, branch, or customer is involved. The analysis method is the real product here. The numbers only prove that the method works.

## 1. Overview

This project turns a customer feedback survey export into a fix-first report.

The input is one CSV file. Each row is one survey response, with its date, branch, channel, recommend score, overall satisfaction, five driver ratings, one open-text comment, and the comment's theme tag. The outputs are:

- A 2-page PDF report with the headline NPS, branch and channel tables, a driver table, detractor complaint themes, a monthly trend, and 3 recommendations.
- An Excel workbook with 7 sheets and live formulas, so the owner can re-run it on next month's survey.
- A markdown findings report and a machine-readable JSON summary with every figure.
- Five processed CSV files: all responses enriched with their NPS segment, plus summaries by branch, channel, driver, and month.
- Two chart images: monthly NPS and driver ratings ranked by fix-first score.

The sample covers 6 months, Thursday 1 January to Tuesday 30 June 2026, which is 181 days. There are 350 responses across 3 branches and 3 channels.

The key design choice is that the headline is a recommendation score, not an average. NPS separates customers who would recommend the store from customers who would not. Average satisfaction sits beside it, but it does not lead. A store can average 4.03 out of 5, as this sample does, and still have 81 detractors out of 350 customers. The average hides them. The NPS count does not.

The second design choice is the fix-first ranking. Each of the five drivers gets a score that combines two things: how low it is rated, and how strongly it moves with overall satisfaction. A driver ranks first only if it is both weak and important. Section 7 gives the formula and the worked numbers.

The third design choice is that the same logic exists twice, and the two must agree. The Python in `src/analyze.py` and the workbook's live formulas compute the same totals from the same raw file. `src/checks.py` runs 226 checks across both. A mistake in either path shows up as a failure.

Every number in the outputs is recomputed from the raw CSV by the scripts. Nothing is typed into the report by hand. The store name and a few labels are written into the scripts for the sample, and section 12 states that plainly.

The tools are plain on purpose:

- Python 3.12 with openpyxl 3.1.2 for the workbook, reportlab 5.0.1 for the PDF, matplotlib 3.8.4 for the charts, and numpy 1.26.4 for the correlations, pinned in `requirements.txt`.
- CSV data from a survey export, such as Google Forms or Typeform. The scripts never log in to any survey account.
- No database. This is an Excel-led project, and section 6 explains the tabular design instead.

There is no server, no paid service, and no external API in this project.

## 2. Business problem

A store owner watches the average satisfaction score. The average cannot tell them whether customers would actually recommend the store. It also cannot tell them which of the five things the store does — product quality, price, delivery speed, staff service, store cleanliness — is holding that recommendation back.

So the owner guesses. The guess usually fixes the wrong thing: a price cut when the real problem is slow delivery, or staff training when customers keep finding empty shelves. Meanwhile the answer sits in the survey file nobody has analysed properly.

Averages also hide the unhappy minority. In this sample the average satisfaction is 4.03 out of 5, which sounds healthy. Underneath it, 81 of 350 customers scored the store 0 to 6 on recommend. Those 81 customers will not recommend the store to anyone. An owner who only watches the average never sees them as a group.

The business question behind this project is:

> "Would our customers recommend us — and what should we fix first?"

That gave me five requirements for the build:

1. **Score recommendation, not just satisfaction.** NPS overall, by branch, and by channel, because "where is the problem" is a branch and channel decision before it is anything else.
2. **Rank the drivers by where effort pays.** Not the lowest-rated driver alone, and not the most correlated driver alone. Both together, in one stated formula.
3. **Count what the detractors actually complain about.** Complaint themes counted from their comments, so "stock-outs" is a measured count, not an impression.
4. **Show the trend.** Month by month, as measured, never smoothed, so the owner can see whether fixes are working and whether one bad month breaks the climb.
5. **End with fixes in priority order.** Three recommendations, each with its number attached. A data dump with no order is not advice.

One more requirement sits under all five: the client must be able to re-run the workbook on next month's survey themselves. That is why the workbook is live formulas over the responses, not pasted values.

## 3. What it delivers

The deliverables are a 2-page PDF report and a live Excel workbook, backed by a markdown report, a JSON summary, five processed CSV files, and two chart images.

An honest note on where the files live. The PDF, the workbook, and the chart images are binary files. They are built by the scripts and they exist in my local copy, but they are not committed to this GitHub repo. The repo carries the raw data, the processed CSV files, the markdown report, the JSON summary, and every script needed to rebuild the rest. Section 10 gives the rebuild steps, and section 13 lists exactly what is in the repo and what is local-only.

**The PDF report** (`outputs/feedback_report.pdf`, built locally, 2 pages, A4) carries, in order:

- **Headline.** 350 customers surveyed, NPS 16.29. 138 promoters (39.43%), 131 passives, and 81 detractors (23.14%). Average satisfaction 4.03 out of 5.
- **NPS by branch table.** Lahore — Gulberg leads at NPS 34.62 on 130 responses. Rawalpindi — Saddar is last at 4.05 on 74 responses. The gap is 30.57 points.
- **NPS by channel table.** In-store is best at NPS 23.26. Online is worst at 8.18.
- **Driver table and chart.** Delivery speed is the fix-first driver: 3.84 out of 5, correlation 0.725 with satisfaction, fix-first score 0.843.
- **Detractor themes table.** Stock-outs lead with 18 of 81 detractors, 22.22%.
- **Month-by-month table and chart.** NPS rose 28.67 points from January (−4.08) to June (24.59), with a dip to −1.35 in May.
- **3 recommendations**, each built from the computed numbers.
- **Method note.** The NPS bands, the fix-first formula, and the limits, stated in the report itself.

**The Excel workbook** (`outputs/customer_feedback_report_SAMPLE.xlsx`, built locally) has 7 sheets: Dashboard, Responses, By Branch, By Channel, By Driver, Monthly Trend, and Method. Every KPI and summary number is a live formula over the Responses sheet. The Dashboard also has a monthly NPS chart and best/worst branch and channel cells. Section 8 describes each sheet.

**The markdown report** (`outputs/feedback_report.md`, in this repo) holds the same findings as text tables, in 7 numbered sections.

**The JSON summary** (`outputs/summary.json`, in this repo) holds every figure in machine-readable form: the overall KPIs, branches, channels, drivers, months, detractor themes, and the 3 actions. The PDF is built from this file.

**The processed CSV files** (`data/processed/`, in this repo) hold all 350 responses with their NPS segment and flags attached, plus one summary file each for branch, channel, driver, and month.

**Checks.** `src/checks.py` runs 226 checks over the raw data, the JSON, the processed CSV files, the workbook formulas, a LibreOffice recalculation of the workbook, the PDF, and the markdown report. All 226 pass on the sample. Section 9 lists what they cover.

**Package note.** `PACKAGE-NOTE.md` describes how I sell this as a service, with three tiers. That file is about the offer, not the build, so I only mention it here and in the file list.

What this project does not deliver is just as clear. It does not collect survey responses or chase customers to answer. It does not run the store or retrain staff. It is not a live dashboard that updates itself. Section 12 covers these limits in full.

## 4. Data

The data file is `data/raw/survey_responses_SAMPLE.csv`. It is in this repo. It holds 350 SAMPLE survey responses for the fictional store CityMart, dated 1 January to 30 June 2026. The responses fall on 151 distinct days inside the 181-day window.

I generated the file with `src/generate_data.py`. The script uses random seed 20261116. Re-running it reproduces the identical CSV. I verified this in a clean copy: the regenerated file is byte-identical to the one in the repo. Anyone can regenerate the data and get the same numbers I report here.

The generator is built to behave the way a real store's survey usually behaves, so the analysis has a realistic shape to find. The design, stated openly:

- **3 branches with different behaviour.** Lahore — Gulberg gets positive offsets on all five drivers, so it is the strong branch. Karachi — Clifton gets no offset. Rawalpindi — Saddar gets negative offsets, worst on delivery speed (−0.7) and staff service (−0.4), so it is the weak branch. The intended volume weights are 40%, 35%, and 25%. The realised counts are 130, 146, and 74, so Karachi ended up largest despite the lower weight. That is random variation, and I state it rather than hide it.
- **3 channels with small effects.** In-store, Online, and Phone, with intended weights of 55%, 30%, and 15%. Online carries a −0.4 offset on delivery speed, because online orders feel the delivery problem most. Phone carries a small positive offset on staff service. The realised counts are 172, 110, and 68.
- **One latent visit quality per response.** Each response starts from one underlying "how good was this visit" draw. The five drivers move together with it, plus branch and channel offsets and noise, clamped to 1 to 5. Overall satisfaction is the average of the five drivers plus noise. The recommend score is twice satisfaction plus noise, clamped to 0 to 10. So the driver correlations with satisfaction are real in the file, not asserted. They are also built in by construction, and section 12 says what that means.
- **A month effect.** Each month shifts the latent quality a little: January −0.20, rising to April +0.15, dipping in May at −0.25, then June +0.05. So the monthly NPS trend has a real shape, including the May dip.
- **Comments from a fixed phrase bank.** 17 phrases in total: 6 promoter phrases, 5 passive, and 6 detractor. Each response gets one phrase, chosen by its NPS segment, and the phrase carries a theme tag: delivery, price, staff, stock, cleanliness, quality, or overall. No free text is invented beyond the bank. All 17 phrases appear in the file.

I state the generator's shape openly for a reason. The sample is designed so Lahore — Gulberg comes out best, Rawalpindi — Saddar worst, Online the weakest channel, and May dips. The analysis then finds that pattern. On a real client's export, the pattern will be whatever their data says, and the same code will report it. The method is the product. The pattern in the sample is illustrative, not evidence about any real store.

One more honesty point about the sample. Because satisfaction is built from the drivers and recommend is built from satisfaction, the correlations and the NPS segments are tidier than a real survey's would be. The sample proves the pipeline counts and ranks correctly. It does not prove any driver causes satisfaction. Section 12 repeats this, because it matters.

The CSV has 14 columns:

| Column | Meaning |
|---|---|
| `response_id` | Response key, R-0001 to R-0350, in date order. Unique. |
| `survey_date` | Date answered, `YYYY-MM-DD`. |
| `month` | Month key, `YYYY-MM`. Always matches the date prefix. |
| `branch` | Lahore — Gulberg, Karachi — Clifton, or Rawalpindi — Saddar. |
| `channel` | In-store, Online, or Phone. |
| `recommend` | "How likely are you to recommend us?", integer 0 to 10. |
| `satisfaction` | Overall satisfaction, integer 1 to 5. |
| `product_quality` | Driver rating, integer 1 to 5. |
| `price` | Driver rating, integer 1 to 5. |
| `delivery_speed` | Driver rating, integer 1 to 5. |
| `staff_service` | Driver rating, integer 1 to 5. |
| `store_cleanliness` | Driver rating, integer 1 to 5. |
| `comment` | One phrase from the fixed bank, chosen by NPS segment. |
| `theme` | The comment's theme tag, one of 7 themes. |

Totals across the 350 responses, recomputed from the CSV: 138 promoters (39.43%), 131 passives (37.43%), 81 detractors (23.14%), NPS 16.29, average satisfaction 4.03 out of 5, and average recommend score 7.84 out of 10. The recommend distribution runs from 2 to 10, with no 0 or 1 scores in the sample: 83 customers scored 10 and 55 scored 9, while the largest detractor score is 6, with 41 customers. Satisfaction runs from 2 to 5, with no 1 ratings: 103 customers rated 5 and 166 rated 4. Every branch has at least 74 responses, every channel at least 68, and every month at least 47, so no headline NPS rests on a tiny base. The smallest base is February, with 47 responses.

The processed files in `data/processed/` are derived from this file by `src/analyze.py`: `survey_responses_enriched.csv` with all 350 responses plus segment and flags, and four summary files with 3 branch rows, 3 channel rows, 5 driver rows, and 6 month rows.

`data/README.md` in this repo holds the data dictionary and the known quirks. This section repeats the essentials so the document stands alone.

For a real client, I replace this CSV with their survey export in the same 14 columns. Branches, channels, and months are taken from the file itself, so a client with different branch or channel names does not need the lists edited. The five driver columns, the theme tags, and the store name do need care, and sections 10 and 12 explain this plainly.

## 5. Architecture / pipeline

The pipeline has four small scripts. Each script does one job.

```text
src/generate_data.py ──▶ data/raw/survey_responses_SAMPLE.csv
        (seed 20261116)             │
                                    ▼
                        src/analyze.py ──▶ data/processed/*.csv (5 files)
                               │            outputs/summary.json
                               │            outputs/feedback_report.md
                               ▼
                        src/build_workbook.py ──▶ outputs/customer_feedback_
                               │                  report_SAMPLE.xlsx
                               │                  (local-only, 7 sheets)
                               ▼
                        src/build_report.py ──▶ outputs/monthly_nps.png
                                                outputs/driver_ratings.png
                                                outputs/feedback_report.pdf
                                                (local-only, 2 pages)
src/checks.py ──▶ 226 checks over the data, JSON, CSVs, workbook,
                  LibreOffice recalc, PDF, and markdown
```

**Step 1: generate.** `src/generate_data.py` writes the SAMPLE CSV and prints the response count, date range, promoter and detractor counts, NPS, and average satisfaction. It is only needed to reproduce the sample. A real client's export takes its place, and this step is skipped.

**Step 2: analyse.** `src/analyze.py` reads the raw CSV and recomputes every figure: the headline KPIs, NPS by branch and by channel, driver averages, correlations, and the fix-first ranking, detractor themes, the monthly trend, and the 3 recommendations. It writes the five processed CSV files, `outputs/summary.json`, and `outputs/feedback_report.md`. It prints the headline as a quick sanity check. If the raw file is missing or empty, it stops with a clear error naming the file.

**Step 3: build the workbook.** `src/build_workbook.py` reads the raw CSV and builds the 7-sheet workbook. The Responses sheet holds the data. Every other sheet is live formulas over it. Section 8 describes the sheets.

**Step 4: build the report.** `src/build_report.py` reads `outputs/summary.json`, draws the two charts with matplotlib, and assembles the 2-page PDF with reportlab. It does not read the raw CSV itself. The JSON is its single source, so the PDF can never disagree with the analysis. If the JSON is missing, it stops and says to run the analysis first.

**Step 5: check.** `src/checks.py` recomputes everything from the raw CSV and compares the JSON, the processed CSV files, the workbook formulas, a LibreOffice recalculation, the PDF, and the markdown report against that recompute. It exits with a failure code if any check fails. Section 9 gives the details.

One design point runs through the build. The report text is assembled from computed values, not typed around them. The headline figures, the tables, and the numbers inside the recommendations all come from variables the scripts calculated from the CSV. The recommendation wording itself follows the data: which driver is fix-first, whether it is the lowest-rated, the most tied to satisfaction, or both, its worst branch and channel, how many drivers trail at the worst branch, and what the top detractor theme is. If the data changes, the report changes with it.

There are honest exceptions, and I name them here rather than bury them. The store name "CityMart", the SAMPLE labels, and the seed note are written into the scripts for the sample. Two pieces of advice wording are also sample-shaped: the first recommendation says "Start with delivery promises at that branch" when delivery speed is the fix-first driver, and the second says to copy what the best branch does "on staffing and stock". Both fit this sample and must be checked against a real client's data. Section 12 repeats this.

## 6. Database design

There is no database in this project, and that is a deliberate choice, not a gap. The data is one flat survey export. The working report is the Excel workbook. Nothing needs a database server, and `data/README.md` states this plainly: "No .db is shipped."

What the project has instead is a tabular design with a clear grain, keys, and derived columns. I describe it here so the shape is still documented.

**The raw table** is `data/raw/survey_responses_SAMPLE.csv`, one row per survey response, 350 rows in the sample. `response_id` is the key. It is unique and runs R-0001 to R-0350 in date order. The other 13 columns are listed in section 4. Branch, channel, and month are the grouping columns. Recommend, satisfaction, and the five drivers are the measures. Comment and theme carry the open text and its tag.

**The enriched table** is `data/processed/survey_responses_enriched.csv`, the same 350 rows with 4 derived columns attached:

| Derived column | Rule |
|---|---|
| `nps_segment` | Promoter if recommend is 9–10, Passive if 7–8, Detractor if 0–6. |
| `promoter` | 1 if the segment is Promoter, else 0. |
| `passive` | 1 if the segment is Passive, else 0. |
| `detractor` | 1 if the segment is Detractor, else 0. |

The flags are the working columns. Every NPS in the project is a sum of promoter flags minus a sum of detractor flags, divided by the response count. The workbook rebuilds the same four columns as live formulas, so the segment rule exists in exactly two places that must agree: the Python and the sheet.

**The summary tables** are one row per group. `branch_summary.csv` has 3 rows, `channel_summary.csv` 3 rows, and `monthly_summary.csv` 6 rows. Each carries the same columns: responses, promoters, passives, detractors, promoter and detractor percentages, NPS, average satisfaction, and the five average driver ratings. The monthly file adds the month-on-month NPS change, blank for January. `driver_summary.csv` has 5 rows, one per driver, ranked fix-first first, with average rating, correlation, gap to 5, fix-first score, and rank.

Two design points matter.

First, branch, channel, and month groups come from the file, not from a fixed list. The scripts keep a preferred display order for the sample labels, append any other label in first-appearance order, and drop labels with no responses. So a real export with different branch names, a fourth channel, or different months groups correctly without code edits. The checks still pin the sample's labels, as section 9 states.

Second, there are no joins and no foreign keys to break. Every summary is a filter and an aggregate over the one enriched table. The honest cost is that nothing enforces the column rules at load: a recommend score of 11 or a satisfaction of 0 in a client file would load and be counted, because the analysis trusts the export's ranges. The checks verify the ranges on the sample. A real file needs the same check before the numbers are trusted, and section 12 notes this.

## 7. Transformation & analysis logic

This section lists every calculation the scripts make, so the logic can be checked against the CSV.

### NPS segments and the NPS score

Every respondent answers "How likely are you to recommend us?" on a 0–10 scale:

| Segment | Recommend score | What it means |
|---|---|---|
| Promoter | 9–10 | Would recommend the store |
| Passive | 7–8 | Satisfied but not enthusiastic |
| Detractor | 0–6 | Would not recommend the store |

NPS = 100 × (promoters − detractors) / responses. It runs from −100 to +100. Passives count in the denominator and nowhere else.

Worked example, the headline: 100 × (138 − 81) / 350 = 100 × 57 / 350 = 16.29.

NPS is a recommendation score, not a satisfaction score. A customer can be fairly satisfied, 3 out of 5, and still be a detractor, because 0–6 all count as "would not recommend". The report states this wherever the score appears, because clients confuse the two.

### Group statistics

For every group — overall, each branch, each channel, each month — the analysis computes the same set: response count, promoter, passive, and detractor counts, promoter and detractor shares as percentages rounded to 2 decimals, NPS rounded to 2 decimals, average satisfaction, and the five average driver ratings. One shared function computes all of them, so no group is calculated differently from another.

Branches and channels are ranked by NPS for the best and worst labels. The branch table in the reports is sorted best-first. The processed branch CSV keeps the preferred display order instead: Lahore — Gulberg, Karachi — Clifton, Rawalpindi — Saddar. The channel CSV keeps In-store, Online, Phone. The order difference is presentation only. The numbers are the same.

Months also carry the month-on-month change in NPS, in points. January has no previous month, so its change is blank. The headline trend is June minus January: 24.59 − (−4.08) = +28.67 points. The months in between are shown as measured, never smoothed. May breaks the climb, falling 25.42 points to −1.35, and the report shows that fall instead of hiding it.

### Driver correlations and the fix-first score

Each driver's Pearson correlation with overall satisfaction is computed with numpy over all 350 responses. The workbook recomputes the same correlations with the `CORREL` function. The checks verify the two agree to 0.002.

Fix-first score = (5 − average driver rating) × correlation with overall satisfaction.

The first half is the room to improve: the gap between the driver's average and a perfect 5. The second half is how much the driver matters: its correlation with satisfaction. A driver ranks high only if both halves are large.

Scores are computed from the unrounded average and correlation, ranked on the unrounded score, then rounded for display. Multiplying the rounded table values can differ in the third decimal. I state this in the README so nobody "corrects" the table by hand and gets a different rank.

| Driver | Avg rating | Correlation | Gap to 5 | Fix-first score | Rank |
|---|---|---|---|---|---|
| Delivery speed | 3.84 | 0.725 | 1.16 | 0.843 | 1 |
| Product quality | 4.02 | 0.677 | 0.98 | 0.662 | 2 |
| Price | 3.99 | 0.652 | 1.01 | 0.661 | 3 |
| Store cleanliness | 3.99 | 0.641 | 1.01 | 0.646 | 4 |
| Staff service | 4.06 | 0.688 | 0.94 | 0.644 | 5 |

Two honest details in this table. First, ranks 2 and 3 are nearly tied: product quality's unrounded score is 0.6616 and price's is 0.6614, a difference of about 0.0002. The ranking between them is real arithmetic, but no owner should treat it as a strong signal. Second, staff service ranks last on fix-first even though its correlation, 0.688, is the second highest. It is the highest-rated driver at 4.06, so there is little room left to gain. Last on fix-first means "already doing well", not "does not matter". The report says this in words.

If a driver never varies, its correlation is undefined. The Python guards that case and uses 0. The workbook's `CORREL` would show an error instead. Section 12 notes the difference.

### Detractor themes

Themes are counted from the theme tags on detractor responses only. There are 7 themes. A detractor counts once, under the one theme their comment carries, so the theme counts sum to the 81 detractors exactly.

| Theme | Detractors | Share of detractors |
|---|---|---|
| stock | 18 | 22.22% |
| price | 16 | 19.75% |
| staff | 16 | 19.75% |
| quality | 15 | 18.52% |
| delivery | 9 | 11.11% |
| cleanliness | 7 | 8.64% |
| overall | 0 | 0.0% |

The overall theme is 0 among detractors by construction: no detractor phrase carries it. It appears among promoters and passives instead. I state that rather than let the zero look like a finding.

Note the split with the driver table. Delivery is the fix-first driver by the ratings, but stock is the top complaint in the words, and delivery is only fifth among detractor themes at 9. Both are true. The ratings say what moves satisfaction. The comments say what detractors remember. The recommendations act on both, in that order.

One limit to state here, because it shapes the method. The analysis counts the theme tag column. It does not read the comment text and classify it. In the sample the tag comes from the phrase bank, so it is always right. On a real export, someone or something must tag each comment first, or the theme counts are only as good as the tags supplied. Section 12 repeats this.

### The three recommendations

The recommendations are built from the computed numbers, in this order:

1. **Fix the fix-first driver.** The top-ranked driver, with its average, correlation, score, worst branch, and worst channel. In the sample: delivery speed, 3.84 out of 5, correlation 0.725, score 0.843, worst at Rawalpindi — Saddar at 3.3 out of 5 and in the online channel, where delivery averages 3.49 out of 5.
2. **Close the branch gap.** The best and worst branches by NPS, with counts, the point gap, and how many of the five drivers are lower at the worst branch. In the sample: Lahore — Gulberg at 34.62 on 130 responses against Rawalpindi — Saddar at 4.05 on 74, a 30.57-point gap, with every driver lower at Rawalpindi.
3. **Fix the top detractor theme.** The theme with the highest detractor count, with its share. In the sample: stock, 18 of 81 detractors, 22.22%. If a file had no detractors at all, this recommendation changes to protecting whatever is working.

The titles and numbers are computed. Some advice wording around them is written for the sample, as sections 5 and 12 state.

### The same logic in the workbook

The workbook computes the same totals with live formulas: `COUNTIFS` for group response counts, `SUMIFS` over the promoter, passive, and detractor flag columns for segment counts, `AVERAGEIFS` for group averages, and the NPS formula `100*(promoters-detractors)/responses` on each group row. The By Driver sheet uses `AVERAGE` for driver ratings, `CORREL` against satisfaction for correlations, `5-average` for the gap, gap × correlation for the fix-first score, and `RANK` for the rank. Best and worst branch and channel use `INDEX`/`MATCH` over the group NPS column. Best and worst branch NPS among branches with 50 or more responses use `MAXIFS` and `MINIFS`, written with the `_xlfn.` prefix so both Excel and LibreOffice calculate them. The plain form shows an error in LibreOffice.

## 8. Outputs

The project produces eleven output files. Two are in this repo. The rest are built locally by the scripts and are not committed, because they are binary or rebuildable. I state which is which for every file, so nobody clones the repo and wonders where the PDF is.

**In this repo:**

- **`outputs/feedback_report.md`** — the findings report as markdown. Headline, branch, channel, driver, detractor theme, and monthly tables, then the 3 recommendations. Every number is written by `src/analyze.py` from the data.
- **`outputs/summary.json`** — the machine-readable summary. The overall KPIs, branches, channels, drivers, fix-first top three, months, detractor themes, and actions. The PDF is built from this file.
- **Five processed CSV files** in `data/processed/` — `survey_responses_enriched.csv` (350 responses with segment and flags), `branch_summary.csv` (3 rows), `channel_summary.csv` (3 rows), `driver_summary.csv` (5 rows, fix-first first), and `monthly_summary.csv` (6 rows). These sit under `data/`, but they are outputs of the analysis, so I list them here as well as in the file structure.

**Built locally, not in this repo:**

- **`outputs/feedback_report.pdf`** — the deliverable. 2 pages, A4, about 90 KB in my local copy. It carries the SAMPLE warning, headline, branch and channel tables, driver table and chart, detractor theme table, monthly table and chart, 3 recommendations, and method note. I confirmed the page count from the file itself.
- **`outputs/customer_feedback_report_SAMPLE.xlsx`** — the working report, about 46 KB in my local copy. Seven sheets:
  - *Dashboard* — 13 KPI formulas (total responses, NPS, promoters, passives, detractors, promoter and detractor percentages, average satisfaction, and the five driver averages), best and worst branch and channel cells, the top fix-first driver, best and worst branch NPS among branches with 50 or more responses, a monthly NPS trend table with a total row, and an NPS-by-month bar chart.
  - *Responses* — all 350 responses in 18 columns: the 14 input columns as values, then NPS segment and the three flags as live formulas. Header row frozen.
  - *By Branch* — 3 branches plus a total row, live `COUNTIFS`, `SUMIFS`, and `AVERAGEIFS` over Responses, with NPS and all five driver averages per branch.
  - *By Channel* — 3 channels plus a total row, same shape.
  - *By Driver* — 5 drivers with average rating, `CORREL` correlation, gap to 5, fix-first score, and `RANK`, all live. The rows stay in the fixed driver order, product quality first, not in rank order. The rank column carries the ranking.
  - *Monthly Trend* — 6 months plus a total row, same shape as By Branch, with a month-on-month NPS change column. January shows an em dash.
  - *Method* — how to read the workbook, the NPS bands, the fix-first formula, the limits, and how to re-verify.
- **`outputs/monthly_nps.png`** — the monthly NPS bar chart on its own, 1200 × 480 pixels, green bars at or above zero and red below. The same chart is embedded in the PDF.
- **`outputs/driver_ratings.png`** — driver average ratings ranked by fix-first score, 1200 × 540 pixels, red for fix-first, amber for the next two, green for the rest. The same chart is embedded in the PDF.
- **`outputs/.recalc/customer_feedback_report_SAMPLE.xlsx`** — a LibreOffice-recalculated copy of the workbook. It exists only so the checks can read the calculated formula values. The `.gitignore` excludes it. It is a verification artefact, not a deliverable.

One gap in the outputs, stated plainly: the workbook has no detractor themes sheet. Theme detail lives in the JSON, the markdown report, and the PDF table. The Responses sheet carries the theme column, so the owner can filter detractors and count themes by hand, but no sheet does it for them.

## 9. Data-quality checks

`src/checks.py` holds 226 checks. I ran it on the sample and all 226 pass. The expected values are recomputed from the raw CSV at the top of the script, and every other artefact is compared against that recompute. If the data changes, the checks fail loudly instead of silently disagreeing with the report.

The checks fall into eight groups.

**Raw file shape and integrity (22 checks).** 350 rows. Dates span 2026-01-01 to 2026-06-30. Exactly 6 months, 3 branches, and 3 channels, matching the expected lists. Response IDs unique and in R-#### form. Month matches the date prefix on every row. Recommend in 0 to 10, satisfaction and all five drivers in 1 to 5 throughout. Every branch has at least 50 responses, every channel at least 50, and every month at least 40, so no NPS rests on a tiny base. Every comment comes from the 17-phrase bank, promoter comments are only promoter phrases, detractor comments are only detractor phrases, and every theme is one of the 7 bank themes.

**Recomputed headline numbers (29 checks).** Promoters + passives + detractors equals the total. NPS recomputes from the segments and is 16.29. Promoters 138, passives 131, detractors 81, average satisfaction 4.03. Best branch is Lahore — Gulberg at 34.62, worst is Rawalpindi — Saddar at 4.05, gap 30.57. Best channel is In-store, worst is Online. Branch, channel, and monthly response counts each sum to 350. January is the worst month, February the best, the January-to-June trend is +28.67, and May dips below April. Each branch and channel NPS recomputes from its own segment counts.

**Drivers and themes (13 checks).** Delivery speed is the lowest-rated driver at 3.84 and has the highest correlation at 0.725. Fix-first ranks 1 to 3 are delivery speed, product quality, and price. The delivery fix-first score is 0.843. All correlations sit between 0.5 and 0.9. Rawalpindi delivery at 3.30 is far below Lahore at 4.18. The top detractor theme is stock with 18, and the theme counts sum to 81.

**JSON summary (25 checks).** The JSON total, NPS, promoters, detractors, and average satisfaction match the recompute. Best and worst branch and channel match. Branches, channels, drivers, months, trend, and detractor themes match row by row. The JSON holds 3 actions. The first names the fix-first driver and quotes its worst-branch average. The second names both branches and its driver claim matches the branch averages. The third's title matches the top theme. The fix-first list is delivery, product quality, price. The JSON branches and months are exactly the ones in the raw file, no more and no fewer.

**Processed CSV files (16 checks).** The enriched CSV has 350 rows, its segments match the recommend scores throughout, its promoter and detractor flags match the segments, and its first row is R-0001. The branch, channel, driver, and monthly CSVs have 3, 3, 5, and 6 rows. Their NPS values and fix-first ranks match the recompute. The driver CSV's first row is delivery speed. The monthly CSV's January change is blank and June's change is +25.94.

**Workbook formulas (48 checks).** The 7 sheet names in order. Responses has 351 rows including the header and 18 columns. The segment and flag formulas are the expected `IF` formulas, on the first row and on every row. Dashboard KPIs are the expected `COUNTA`, NPS, flag-sum, and `AVERAGE` formulas. Best and worst branch and channel cells are `INDEX`/`MATCH` formulas. The 50-or-more-responses cells use `_xlfn.MAXIFS` and `_xlfn.MINIFS`. The monthly table uses `COUNTIFS` and `SUMIFS` and its total row uses `SUM`. The Dashboard has a chart. Group sheets use `COUNTIFS`, the NPS formula, and `AVERAGEIFS` on every branch, channel, and month row, with `SUM` total rows. The By Driver sheet uses `AVERAGE`, `CORREL`, gap, fix-first, and `RANK` formulas on every driver row. The Monthly Trend change column starts with an em dash and then subtracts the previous month. The Method sheet mentions the `_xlfn.` prefix, the NPS bands, and the fix-first formula. No formula anywhere contains an unexpanded placeholder.

**LibreOffice recalculated values (61 checks).** A recalculated copy of the workbook is read with values, not formulas. Dashboard totals are 350 responses, NPS about 16.29, 138 promoters, 131 passives, 81 detractors, promoter and detractor percentages matching, average satisfaction about 4.03, and average delivery speed about 3.84. Best branch is Lahore — Gulberg and worst is Rawalpindi — Saddar, with matching NPS values. Best channel is In-store, worst is Online. The top fix-first driver is Delivery speed with a matching score. The 50-or-more-responses best and worst branch NPS values are 34.62 and 4.05 with the right branch names. January and June monthly NPS match, and the monthly total is 350 responses at the overall NPS. Branch, channel, driver, and monthly sheets match the recompute, including every driver correlation against numpy to 0.002 and every fix-first rank. Response flags sum to 138 promoters and 81 detractors. No cell in any sheet holds an error value.

**PDF and markdown agreement (12 checks).** The PDF exists, has exactly 2 pages, and its text contains the total responses, the NPS, both extreme branch names, the fix-first driver, and the top theme. The markdown report exists and contains the NPS, the fix-first driver, and exactly 3 recommendations.

Beyond the script, I verified a few things by hand for this document. I rebuilt the whole project from a clean copy holding only the files in this repo: generate, analyse, build the workbook, build the report, recalculate in LibreOffice. The regenerated raw CSV, all five processed CSV files, the JSON, and the markdown report came out byte-identical to the copies in the repo. The rebuilt PDF is 2 pages. All 226 checks passed in the clean copy too.

What the checks do not cover, I should state. They pin the SAMPLE's expected values, including the branch, channel, and month lists, the comment bank, and headline numbers like NPS 16.29, so on a real client's file they fail by design until the expected values are updated. They need the local-only files: without the workbook built first, the checks stop with a clear error, and without the LibreOffice recalc copy they run 165 checks instead of 226 and print a note saying the recalc checks were skipped. If the PDF is missing, its 7 content checks are skipped and only the existence check fails. They check that the PDF exists, has 2 pages, and contains six key strings. They do not read every number in the PDF. And they cannot check the method against real customer behaviour, because the sample was generated with the patterns built in.

## 10. How to run / reproduce

From a fresh clone of this repo, five steps reproduce the sample:

1. Clone the repo and move into its folder: `git clone https://github.com/mhkh-stock/p20-customer-feedback-survey-analysis` then `cd p20-customer-feedback-survey-analysis`. The clone already contains the raw SAMPLE CSV, the processed CSV files, the JSON, and the markdown report. It does not contain the PDF, workbook, or chart images. Those are built in step 3.
2. Install the pinned dependencies: `python3 -m pip install -r requirements.txt` (openpyxl 3.1.2, reportlab 5.0.1, matplotlib 3.8.4, numpy 1.26.4, verified with Python 3.12).
3. Run the pipeline: `python3 src/analyze.py`, then `python3 src/build_workbook.py`, then `python3 src/build_report.py`. This rebuilds the processed files, the 7-sheet workbook, the two charts, and the 2-page PDF. To also regenerate the SAMPLE data itself, run `python3 src/generate_data.py` first. Seed 20261116 makes the CSV identical to the one in the repo.
4. Recalculate the workbook in LibreOffice, so the checks can read formula values: `soffice --headless --calc --convert-to xlsx --outdir outputs/.recalc outputs/customer_feedback_report_SAMPLE.xlsx`. Without this step the checks still pass, but they run 165 checks and skip the 61 recalc checks.
5. Run the checks: `python3 src/checks.py`. Expect "226/226 checks passed". Then open `outputs/feedback_report.pdf`. The headline shows 350 responses and NPS 16.29. The checks also use the `pdfinfo` and `pdftotext` command-line tools to inspect the PDF, so those must be installed.

For a real client, replace `data/raw/survey_responses_SAMPLE.csv` with their survey export in the same 14 columns and skip `generate_data.py`. Branches, channels, and months are taken from the file, and the recommendations are worded from the computed numbers, so the pipeline runs unchanged on a file with different branch or channel names. Then update the written-in sample values before trusting the outputs: the store name "CityMart" and the SAMPLE labels in the workbook and report scripts, the seed note, the sample-shaped advice wording, and the expected values in the checks. Two columns need real care. The five driver columns must be the client's five drivers in the same positions, or the labels must be edited to match. And the theme column must already tag each comment, because the analysis counts tags and does not classify comment text itself. Until the checks' expected values are updated, they will fail on client data by design. That failure is the reminder to update them, not a sign the analysis is wrong.

One workbook caution for re-use. The workbook's formula ranges cover exactly the rows the builder wrote, 350 responses in the sample. Pasting a larger export into the Responses sheet by hand leaves the extra rows outside every formula, and a new branch or month label gets no row of its own. The honest route for a new survey is to put the export in the CSV and rebuild the workbook with `src/build_workbook.py`. The Method sheet's wording about pasting is looser than this, and section 12 states it.

## 11. Results

These results describe the SAMPLE data. They show what the analysis surfaces. They are not claims about any real store, and the generator was shaped so these patterns could appear, as section 4 states openly.

**Positive, but not strong.** NPS is 16.29: 138 promoters (39.43%) against 81 detractors (23.14%), with 131 passives (37.43%) in between. Average satisfaction is 4.03 out of 5 and the average recommend score is 7.84 out of 10. The satisfaction average sounds comfortable. The NPS says more than one customer in five would not recommend the store, and the largest group after promoters is passives who are satisfied but not enthusiastic. Moving passives is the quiet opportunity in this data.

**The branch gap is the story.** Lahore — Gulberg scores NPS 34.62 on 130 responses, with 66 promoters against 21 detractors and average satisfaction 4.25. Karachi — Clifton, the largest branch at 146 responses, scores only 6.16. Rawalpindi — Saddar scores 4.05 on 74 responses, with 23 promoters against 20 detractors and average satisfaction 3.73. The gap between best and worst is 30.57 points on the same survey. Every driver is lower at Rawalpindi than at Lahore, delivery speed most of all: 3.30 against 4.18, a gap of 0.88 on a 5-point scale. That is recommendation 2: copy what Lahore does before opening a new branch. One caution sits beside it. Rawalpindi's 74 responses carry a wider margin of error than Karachi's 146, so its exact NPS is less certain. The ranking is still clear, but the precise gap should not be over-read.

**Online is the weakest channel.** In-store scores NPS 23.26 on 172 responses. Phone scores 11.76 on 68. Online scores 8.18 on 110, with the lowest average satisfaction, 3.90, and the lowest delivery speed average, 3.49. The same store sells through all three channels, so the online gap points at the delivery experience customers feel when they never set foot in the store. It lines up with the driver result below.

**Delivery speed is the fix-first driver, on both halves of the formula.** It is the lowest-rated driver at 3.84 out of 5 and the most strongly correlated with satisfaction at 0.725, giving a fix-first score of 0.843, well clear of the next driver at 0.662. Product quality and price follow, effectively tied at 0.662 and 0.661. Store cleanliness is fourth at 0.646. Staff service is last at 0.644, not because staff do not matter — its correlation is 0.688, the second highest — but because it is already the highest-rated driver at 4.06. There is little room left to gain there. That is recommendation 1, and it is first for a reason: start with delivery promises at Rawalpindi — Saddar, where delivery averages 3.3, before spending on anything else.

**Stock-outs are what detractors remember.** Stock is the most common detractor theme at 18 of 81 detractors, 22.22%. Price and staff follow at 16 each, then quality at 15, delivery at 9, and cleanliness at 7. Nearly one detractor in four says the item they wanted was not there. Note the split with the driver table: delivery moves satisfaction most in the ratings, but stock is the top complaint in the words. Both are true, and the recommendations act on both. Fix delivery first, then availability. That is recommendation 3.

**The trend improves, with one bad month.** NPS rose from −4.08 in January to 24.59 in June, a move of +28.67 points. February was the best month at 34.04, though on only 47 responses. March and April held around 24 to 25. May then fell 25.42 points to −1.35, on 74 responses, the largest count of the half year, so it is not a small sample wobbling. June recovered to 24.59. The report shows May as measured. An owner reading only January and June would think the improvement was smooth. It was not, and May is worth asking about.

**The analysis held up two ways.** All 226 checks pass. The Python and the workbook formulas agree on every total, including the correlations. A clean rebuild from the repo files reproduced the data and every text output byte-identically.

If this were a real client's report, my reading would be: fix delivery speed first, starting at Rawalpindi — Saddar and in the online channel; close the branch gap by copying Lahore — Gulberg's practice before expanding; stop the stock-outs behind the detractors; and ask what happened in May. The next question would be whether the May dip had a cause, like a courier change or a stock shortage. Survey data alone cannot answer that, and I would not pretend it can.

## 12. Limitations & honest notes

I keep this section blunt. A client should know the edges before paying, not after.

- **SAMPLE data only.** CityMart is fictional. The 350 responses are generated, seed 20261116, with branch, channel, and month effects built into the generator. The findings show the method working. They are not evidence about any real store.
- **The correlations are built into the sample.** Satisfaction is generated from the five drivers and recommend from satisfaction, so drivers and satisfaction move together by construction. The sample proves the ranking arithmetic. It does not prove the fix-first formula picks the right driver in a real store, where the relationships are messier.
- **Correlation is not cause.** Even on real data, a driver that moves with satisfaction may not cause it. A good visit lifts every rating at once, which inflates all five correlations together. Fixing the top driver first is a judgement about where effort pays most. It is not a promise the score will rise by that amount.
- **NPS from 350 responses is an estimate, not a census.** A branch with 74 responses has a wider margin of error than one with 146, and February's best-month NPS rests on 47 responses. The workbook shows the response count next to every share so the owner can weigh it, but no confidence interval is computed anywhere in the project.
- **Ratings are self-reported.** A 4 out of 5 from one customer is not the same experience as a 4 from another. The drivers are single questions, not measured operations data. Delivery speed here is how fast delivery felt, not how fast it was.
- **The fix-first ranking assumes drivers improve independently.** In practice fixing delivery may also lift staff scores, or neither. The formula also treats a point of gap the same at every level, and ranks 2 and 3 in this sample differ by about 0.0002, which is no basis for choosing between them.
- **Themes are counted from tags, not read from text.** The analysis never classifies the comment column. It counts the theme tag supplied with each response. In the sample the tag is perfect because it comes from the phrase bank. On a real export, untagged or badly tagged comments produce wrong theme counts, and tagging free text is work this project does not do. Each response also carries exactly one theme, so a customer angry about both stock and staff counts once.
- **The comment bank is tidy in a way real comments are not.** 17 fixed phrases, chosen by NPS segment. Real comments contain slang, spelling mistakes, Roman Urdu, and mixed feelings. None of that is in this sample, and no part of the pipeline reads comment language at all.
- **Sample values are written into the scripts.** The store name "CityMart", the SAMPLE labels, and the seed note are constants in the analysis, workbook, and report scripts. The JSON summary's buyer field and trend key name also carry sample wording. Advice phrases like "delivery promises" and "staffing and stock" fit this sample and must be checked on client data. Branch, channel, and month groups do come from the file, so those need no edits.
- **The five drivers are fixed columns.** A client whose survey asks about parking instead of cleanliness, or asks six driver questions, needs the driver list and column positions edited in the scripts before the outputs mean anything.
- **The workbook does not grow by pasting.** Formula ranges cover exactly the rows the builder wrote. Rows pasted below the data fall outside every formula, and a new branch, channel, or month label gets no summary row. The Method sheet says pasting a real export rebuilds the report. That is true only for the same row count and the same labels. Rebuilding from the CSV is the honest route.
- **Ties and small bases in the workbook.** Best and worst branch and channel cells take the first label on a tie. The 50-or-more-responses cells return 0 if no branch reaches 50 responses, and the name lookup beside them can then point at the wrong branch. Driver `RANK` gives tied drivers the same rank and skips the next number.
- **A constant driver breaks the workbook, not the Python.** If every customer rates a driver the same, the Python uses a correlation of 0. The workbook's `CORREL` shows a division error, and the checks' correlation recompute produces a not-a-number value. The three paths disagree in that edge case.
- **No input validation in the analysis.** The analysis trusts the export. A recommend score outside 0 to 10, a rating outside 1 to 5, a duplicated response ID, or a month that disagrees with the date would load and be counted. Missing columns or non-numeric ratings stop the script with a raw error rather than a clean message. The checks verify all of this on the sample, but they pin the sample's values, so they cannot validate a client file unchanged.
- **Checks pin the sample and need local files.** Expected values are the sample's numbers, down to the comment bank. The workbook and PDF must be built before the checks can pass, and the full 226 need the LibreOffice recalc copy. Without it, 165 checks run and the rest are skipped with a printed note.
- **The PDF is 2 pages for this sample's shape.** More branches, channels, or themes would push the tables longer. Nothing in the report builder guarantees 2 pages on a different file.
- **No survey collection.** The client exports their responses from Google Forms, Typeform, or their own system. Building the survey form and chasing customers to answer are separate work. If the export is incomplete or the customers who answered are not typical, the report describes the respondents, not all customers.
- **No themes sheet in the workbook.** Detractor themes are in the PDF, markdown, and JSON. The workbook owner must filter the Responses sheet to recount them.
- **Pinned chart library.** `requirements.txt` pins matplotlib 3.8.4, the oldest 3.8.x release with a Python 3.12 wheel. Older pins fail to install on Python 3.12. The pin is deliberate and the file says why.

None of these limits break the core promise. The owner learns whether customers would recommend the store, where the problem sits, which driver to fix first, and what detractors actually complain about, with every number traceable to the survey file. The limits mark where this project ends and a bigger engagement would begin.

## 13. File structure

The repo on GitHub holds 20 files, including this document. I checked the repo contents directly before writing this list. Five more files exist in my local copy only: the PDF, the workbook, the two chart images, and the LibreOffice recalc copy. They are binary or rebuildable, so they stay out of the repo, and the scripts rebuild them. I mark them local-only below so the list is honest about both places.

```text
p20-customer-feedback-survey-analysis/
├── README.md                  Project summary, headline numbers,
│                              and reproduce steps
├── DOCUMENTATION.md           This document
├── PACKAGE-NOTE.md            Service tiers and what is not included
├── LICENSE                    Licence file
├── requirements.txt           openpyxl, reportlab, matplotlib,
│                              numpy, pinned
├── .gitignore                 Python, database, and recalc-copy rules
├── data/
│   ├── README.md              Data dictionary and known quirks
│   ├── raw/
│   │   └── survey_responses_SAMPLE.csv
│   │                          350 SAMPLE responses, Jan–Jun 2026
│   └── processed/
│       ├── survey_responses_enriched.csv
│       │                          All 350 responses with NPS
│       │                          segment and flags attached
│       ├── branch_summary.csv     3 branch rows
│       ├── channel_summary.csv    3 channel rows
│       ├── driver_summary.csv     5 driver rows, fix-first first
│       └── monthly_summary.csv    6 month rows
├── outputs/
│   ├── feedback_report.md     Findings report, all tables
│   ├── summary.json           Machine-readable summary
│   ├── feedback_report.pdf    The deliverable: 2-page report
│   │                          (local-only, rebuilt by script)
│   ├── customer_feedback_report_SAMPLE.xlsx
│   │                          7-sheet live-formula workbook
│   │                          (local-only, rebuilt by script)
│   ├── monthly_nps.png        Monthly NPS chart
│   │                          (local-only, rebuilt by script)
│   ├── driver_ratings.png     Driver ratings chart
│   │                          (local-only, rebuilt by script)
│   └── .recalc/
│       └── customer_feedback_report_SAMPLE.xlsx
│                              LibreOffice recalculated copy for
│                              the checks (local-only)
└── src/
    ├── generate_data.py       Writes the SAMPLE CSV, seed 20261116
    ├── analyze.py             Recomputes every number; writes the
    │                          processed CSVs, JSON, and markdown
    ├── build_workbook.py      Builds the 7-sheet workbook with
    │                          live formulas
    ├── build_report.py        Builds the charts and 2-page PDF
    │                          from summary.json
    └── checks.py              226 checks over data, JSON, CSVs,
                               workbook, recalc, PDF, and markdown
```
