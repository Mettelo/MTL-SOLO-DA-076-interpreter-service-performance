# Data acquisition and preparation

**Start with [Download and access guide](DOWNLOAD_GUIDE.md).** It contains direct/alternative source links and the data readiness gate.


**Official dataset:** [Ministry of Justice Criminal court statistics quarterly, Q3 2026](https://www.gov.uk/government/statistics/criminal-court-statistics-quarterly-july-to-september-2026)

Download the ODS tables and the 'Language interpreter and translation services tool' XLSX (283 KB); use L1 request fulfilment, L2 complaints, L3 off-contract requests. Read the guide linked on publication page and report https://www.gov.uk/government/statistics/criminal-court-statistics-quarterly-july-to-september-2026/criminal-court-statistics-quarterly-july-to-september-2026 .

**Required scope:** Latest eight completed quarters Q4 2024–Q3 2026; whole MoJ language services; one supported service breakdown only if comparable. No court-level linkage.

**Fields to locate:** quarter; completed requests; successful/unsuccessful requests; cancelled requests; complaints; off-contract requests; service type if available. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

## Steps
1. Open publisher landing page, select the specified file and edition using its title; download locally.
2. Confirm the licence notice and read the publisher notes. Place only local unmodified files in raw/.
3. Fill [source manifest](metadata/SOURCE_MANIFEST.md) with source URL, edition, exact filename, sheet/table, actual field mapping, size, hash, acquisition date and licence.
4. Open preview; document grain, types, missingness, exclusions and units. Follow the approved scope and keep quality counts.
5. Save cleaned data locally in processed/; export summary and quality evidence to outputs/. Do not guess missing fields or substitute an unrelated dataset.

## Data governance
MoJ Crown copyright / OGL 3.0 unless otherwise stated; cite release and L1–L3. Do not commit downloaded raw data unless Mettelo has separately verified the file-level licence and permission. No personal data, scraping behind access controls or claimed client endorsement.

## Key validation
- No cancellations in success denominator
- successful<=completed
- published rates reconcile within displayed rounding
- same quarters and scope
- five source cells checked.