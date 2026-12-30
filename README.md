# Language Interpreter Service Performance Analysis

**MTL-SOLO-DA-076 · Mettelo Solo Project · Data Analytics · Beginner–Intermediate · 7–10 days (15–25 hours) · One participant**

## 1. What you are building

A language-service manager needs to distinguish fulfilment failures from cancelled requests and identify service types deserving investigation.

**Decision owner:** Justice language-service operations manager at a fictional organisation.

**Commissioned decision:** Which service/request segments or quarters should be investigated for lower fulfilment and increasing off-contract dependence?

This is a simulated professional engagement using public data, not a real client commission. No paid tools, AI model or team is required. You are responsible for analysis, validation and recommendations; no production deployment.

## 2. Start here: get the data

**Download first:** [Data download and access guide](data/DOWNLOAD_GUIDE.md) — direct file links, alternate publisher routes, exact file choices, large-file handling and first data check.

- [Q3 2026 statistical tables ODS (375 KB)](https://assets.publishing.service.gov.uk/media/6b1939909155be4b7811ec2e/ccsq_publication_tables_2026_Q3.ods)
- [Language services Excel tool (283 KB)](https://assets.publishing.service.gov.uk/media/6b1820332272dd0224bc7f5b/interpreters_tool.xlsx)



**Official dataset:** [Ministry of Justice Criminal court statistics quarterly, Q3 2026](https://www.gov.uk/government/statistics/criminal-court-statistics-quarterly-july-to-september-2026)

Download the ODS tables and the 'Language interpreter and translation services tool' XLSX (283 KB); use L1 request fulfilment, L2 complaints, L3 off-contract requests. Read the guide linked on publication page and report https://www.gov.uk/government/statistics/criminal-court-statistics-quarterly-july-to-september-2026/criminal-court-statistics-quarterly-july-to-september-2026 .

**Required scope:** Latest eight completed quarters Q4 2024–Q3 2026; whole MoJ language services; one supported service breakdown only if comparable. No court-level linkage.

**Fields to locate:** quarter; completed requests; successful/unsuccessful requests; cancelled requests; complaints; off-contract requests; service type if available. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

**Licence and attribution:** MoJ Crown copyright / OGL 3.0 unless otherwise stated; cite release and L1–L3. Do not commit downloaded raw data unless Mettelo has separately verified the file-level licence and permission. No personal data, scraping behind access controls or claimed client endorsement.

Read [data guidance](data/README.md) and [Getting started](project/GETTING_STARTED.md). Raw files are not included in this master repository.

## 3. Questions your work must answer

1. What is the completed-request fulfilment trend?
2. Is cancellation trend changing independently?
3. Which quarters or comparable service segments merit investigation?

## 4. How to complete it

1. Extract L1–L3, preserve separate grains. Check published definitions of success and cancellations.
2. Compare same quarter and same scope. Compute rates from counts only when component denominators are defined.
3. Otherwise retain official rate. Chart success and cancellations separately.
4. Avoid multiplying complaint/off-contract counts by unmatched request bases..

**First checkpoint:** A populated source manifest, a small filtered preview with field mapping and a manually calculated metric from the approved data. Tools: Excel/LibreOffice or Python. See [local setup](project/LOCAL_BUILD_GUIDE.md).

## 5. What you must submit

| ID | Artifact | Required evidence |
|---|---|---|
| D1 | `data/metadata/SOURCE_MANIFEST.md`, `docs/01-discovery/requirements.md` | Exact files, source dates, scope, unit, cohort inclusion/exclusion, field mapping, licence, business question and stakeholder. |
| D2 | `analysis/analysis.sql`, `analysis/analysis.ipynb` or `analysis/analysis.xlsx` | Editable, repeatable preparation and calculation; retain raw data unmodified; document excluded and missing records. |
| D3 | `outputs/service_summary.csv`, `outputs/data_quality.csv`, `outputs/report.pdf` or editable report | Summary columns: quarter,scope,completed_requests,successful_requests,success_rate_pct,cancelled_requests,cancellation_pct,complaints,off_contract_requests. Quality table: check, input count, retained count, excluded/missing count, reason, unit. Fulfilment and cancellations trend lines in separate panels plus complaints/off-contract counts. |
| D4 | `docs/03-validation/test_results.csv` | All 5 scenario-specific tests recorded with actual/expected, evidence and disposition. At least five traceable source spot checks; resolve material failures or explicitly block affected conclusions. |
| D5 | `docs/04-handover/recommendation.md` | Three investigation actions with specific period, metric, owner and additional operational evidence; do not infer cancellations caused failed trials. Each recommendation links to a figure/table, scope, proposed next step, owner and measure to evaluate. |
| D6 | `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md` | Exact commit/tag, artifact links, reproduction instructions, limitations, assistance disclosure. |

## 6. How you know you have finished

- success rate = successful/completed eligible requests as publisher defines
- cancellation rate = cancelled/(completed+cancelled) where consistent with published denominator
- complaint count
- off-contract request count

- No cancellations in success denominator.
- successful<=completed.
- published rates reconcile within displayed rounding.
- same quarters and scope.
- five source cells checked..

**Example (invented solely to demonstrate calculation):** Illustrative: 96 successes out of 100 completed =96%; 20 separately cancelled means 20/120=16.7% cancellation rate if definition matches.

Success means transparent, reproducible evidence, not a predetermined finding or achieved operational benefit. If a metric is unsupported, explain why and use the bounded fallback in the brief rather than fabricate results.

## 7. Detailed project pack

| Stage | Documents |
|---|---|
| Start | [Getting started](project/GETTING_STARTED.md) · [Business case](project/BUSINESS_CONTEXT.md) · [Project brief](project/PROJECT_BRIEF.md) |
| Data | [Data guide](data/README.md) · [Source register](data/SOURCE_REGISTER.md) · [Manifest](data/metadata/SOURCE_MANIFEST.md) |
| Build | [Build guide](project/LOCAL_BUILD_GUIDE.md) · [Deliverables](project/DELIVERABLES.md) · [Repository structure](project/REPOSITORY_STRUCTURE.md) |
| Review | [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md) · [Success metrics](project/SUCCESS_METRICS.md) · [Rubric](project/ASSESSMENT_RUBRIC.md) · [Traceability](project/REQUIREMENTS_TRACEABILITY.md) |
| Submit | [Submission guide](submission/SUBMISSION_GUIDE.md) · [Final template](submission/FINAL_SUBMISSION.md) |

## 8. Submit your own work

Create a personal delivery repository named `MTL-SOLO-DA-076-<your-handle>` or the assigned Mettelo repository. Follow the [contribution standard](CONTRIBUTIONS.md). Invite the designated reviewer if required; do not publish restricted materials. Tag your reviewed commit `v1.0-mettelo-submission` and submit the URL. Do not submit work to this master challenge repository.

---
**Mettelo — Built for What's Next**
