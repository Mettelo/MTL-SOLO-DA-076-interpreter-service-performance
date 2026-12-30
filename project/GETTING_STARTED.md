# Getting started — guided walkthrough

## Day 1: establish your workspace and decision
Read the [business case](BUSINESS_CONTEXT.md) and [brief](PROJECT_BRIEF.md). Create a delivery repository and clone it using GitHub Desktop or `git clone <your-delivery-repo-url>`. Copy the master templates without overwriting your existing work. Write one sentence answering what decision your analyst will support.

**Official dataset:** [Ministry of Justice Criminal court statistics quarterly, Q3 2026](https://www.gov.uk/government/statistics/criminal-court-statistics-quarterly-july-to-september-2026)

Download the ODS tables and the 'Language interpreter and translation services tool' XLSX (283 KB); use L1 request fulfilment, L2 complaints, L3 off-contract requests. Read the guide linked on publication page and report https://www.gov.uk/government/statistics/criminal-court-statistics-quarterly-july-to-september-2026/criminal-court-statistics-quarterly-july-to-september-2026 .

**Required scope:** Latest eight completed quarters Q4 2024–Q3 2026; whole MoJ language services; one supported service breakdown only if comparable. No court-level linkage.

**Fields to locate:** quarter; completed requests; successful/unsuccessful requests; cancelled requests; complaints; off-contract requests; service type if available. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

Save the files locally in `data/raw/`. Open a small preview first; do not try to load a huge file into a spreadsheet. Record filename, URL, release, date acquired, original column headings, unit, and licence in [source manifest](../data/metadata/SOURCE_MANIFEST.md). If a source is revised, select the specified edition or document the replacement and compare scope before continuing.

## Days 2–3: profile and prepare
Use Excel/LibreOffice or Python. Read publisher notes, inspect rows, identify header/footer and total rows (for published tables), create a field mapping for quarter; completed requests; successful/unsuccessful requests; cancelled requests; complaints; off-contract requests; service type if available. Record the row grain and choose exactly the stated cohort. Keep the raw source unchanged and separate from your cleaned working table. Create a quality table with original, eligible, excluded and missing counts; for published tables count source cells/rows, not respondents.

## Days 4–5: compute your metrics
1. Extract L1–L3, preserve separate grains. Check published definitions of success and cancellations.
2. Compare same quarter and same scope. Compute rates from counts only when component denominators are defined.
3. Otherwise retain official rate. Chart success and cancellations separately.
4. Avoid multiplying complaint/off-contract counts by unmatched request bases..

Pause and calculate one metric manually before charting. Illustrative: 96 successes out of 100 completed =96%; 20 separately cancelled means 20/120=16.7% cancellation rate if definition matches. Work from the actual data rather than the example.

## Day 6: build the charts
Fulfilment and cancellations trend lines in separate panels plus complaints/off-contract counts. Export the table to `outputs/service_summary.csv` with columns quarter,scope,completed_requests,successful_requests,success_rate_pct,cancelled_requests,cancellation_pct,complaints,off_contract_requests. Provide titles, units, dates, denominator and labels; avoid visual ranking of suppressed/unsupported cells. A dashboard is optional; a clearly labelled editable analytical report is sufficient.

## Day 7: validate
1. No cancellations in success denominator.
2. successful<=completed.
3. published rates reconcile within displayed rounding.
4. same quarters and scope.
5. five source cells checked..

Complete [validation log](../docs/03-validation/test_results.csv) with actual and expected results. Re-run your calculations starting from the acquired files. If a required source is blocked, preserve the error and notify the reviewer rather than switching datasets without agreement.

## Days 8–10: communicate and submit
Three investigation actions with specific period, metric, owner and additional operational evidence; do not infer cancellations caused failed trials.

For each finding state measure, period, comparison, source row/table, caveat and next step. Finish the [submission template](../submission/FINAL_SUBMISSION.md) and tag your final work. Ask a reviewer to reproduce one result from the instructions.

## Troubleshooting
- Blank or suppressed values are not zero: leave null and report exclusions.
- If a workbook has merged headings, inspect the table notes, then select the actual header row; do not import summary totals as detail.
- If totals disagree, check dimensions, duplicate keys, units, missingness and publisher rounding before presenting a result.
- If required denominators are unavailable, use the bounded fallback in the brief, and describe conclusions that are not supported.
- For Excel alternatives use [LibreOffice Calc](https://www.libreoffice.org/discover/calc/); for Python use [pandas IO](https://pandas.pydata.org/docs/user_guide/io.html), for SQL see [DuckDB import](https://duckdb.org/docs/stable/data/overview).