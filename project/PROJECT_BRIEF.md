# Project brief — MTL-SOLO-DA-076

## Objective
Which service/request segments or quarters should be investigated for lower fulfilment and increasing off-contract dependence?

## Scope and data
**Official dataset:** [Ministry of Justice Criminal court statistics quarterly, Q3 2026](https://www.gov.uk/government/statistics/criminal-court-statistics-quarterly-july-to-september-2026)

Download the ODS tables and the 'Language interpreter and translation services tool' XLSX (283 KB); use L1 request fulfilment, L2 complaints, L3 off-contract requests. Read the guide linked on publication page and report https://www.gov.uk/government/statistics/criminal-court-statistics-quarterly-july-to-september-2026/criminal-court-statistics-quarterly-july-to-september-2026 .

**Required scope:** Latest eight completed quarters Q4 2024–Q3 2026; whole MoJ language services; one supported service breakdown only if comparable. No court-level linkage.

**Fields to locate:** quarter; completed requests; successful/unsuccessful requests; cancelled requests; complaints; off-contract requests; service type if available. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

## Business questions
1. What is the completed-request fulfilment trend?
2. Is cancellation trend changing independently?
3. Which quarters or comparable service segments merit investigation?

## Required output grain
`service_summary.csv`: quarter,scope,completed_requests,successful_requests,success_rate_pct,cancelled_requests,cancellation_pct,complaints,off_contract_requests. Use one row per explicitly defined comparison group/period; add source sheet or record reference where needed. Include missingness and count reconciliation in a separate quality output.

## Analytical workflow
1. Extract L1–L3, preserve separate grains. Check published definitions of success and cancellations.
2. Compare same quarter and same scope. Compute rates from counts only when component denominators are defined.
3. Otherwise retain official rate. Chart success and cancellations separately.
4. Avoid multiplying complaint/off-contract counts by unmatched request bases..

## Metrics
- success rate = successful/completed eligible requests as publisher defines
- cancellation rate = cancelled/(completed+cancelled) where consistent with published denominator
- complaint count
- off-contract request count

## Required visualisations and decision
Fulfilment and cancellations trend lines in separate panels plus complaints/off-contract counts.

Three investigation actions with specific period, metric, owner and additional operational evidence; do not infer cancellations caused failed trials.

## Out of scope
Production deployment, predictive modelling, collecting personal records, expanding to additional years without a documented need, or claiming causation. Latest eight completed quarters Q4 2024–Q3 2026; whole MoJ language services; one supported service breakdown only if comparable. No court-level linkage.

See [deliverables](DELIVERABLES.md) and [acceptance](ACCEPTANCE_CRITERIA.md).