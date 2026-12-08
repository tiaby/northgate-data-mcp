# Monitor SEC EDGAR filings and ClinicalTrials.gov study changes

Use SEC EDGAR Signals when an analyst needs to follow public filings and Clinical Trials Intel when a research team needs to follow changes in registered studies. Both can run from the same Apify MCP connection. Use separate state stores and preserve the source links so every alert can be checked against the official record. [MCP setup](../README.md#mcp-quickstart) · [Pricing and availability](../pricing.md)

## SEC EDGAR signals by issuer or search phrase

Start with known stock tickers or 10-digit SEC Central Index Keys (CIKs) in `tickers`. To follow a theme or issuer without a ticker, use `searchQueries` with an empty `tickers` array. A filing’s accession number identifies the submission, including amendments filed as separate records. Read the filing itself before interpreting extracted event tags. [SEC EDGAR API documentation](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) · [SEC EDGAR Signals](https://apify.com/northgate-data/sec-edgar-signals)

```json
{
  "tickers": ["AAPL", "MSFT"],
  "formTypes": ["8-K", "4", "D"],
  "maxFilingsPerCompany": 8,
  "deltaMode": true,
  "stateName": "weekly-edgar-watch"
}
```

- **8-K** reports current events. Read the item numbers and exhibits to understand the disclosure.
- **Form 4** reports changes in beneficial ownership. Check the transaction code before interpreting an insider transaction.
- **Form D** is a notice of an exempt securities offering. Use full-text search as appropriate for issuers without a listed ticker and verify the offering details in the filing.

On later runs, the Actor skips accession numbers already delivered to the same state store. Persist the accession number and official URL in your destination as well so a replay of the same dataset updates the existing alert. A newly delivered filing in delta mode can cost $0.004 at the listed base rates ($0.0025 per filing plus $0.0015 for the delta). Issuer summaries are separate.

## ClinicalTrials.gov study changes

Use ClinicalTrials.gov API v2 study records for sponsor, phase, and recruiting information. The Actor tracks changes in status, last posted update, and primary completion date across runs. Preserve the NCT identifier and registry link alongside each observation. [ClinicalTrials.gov API](https://clinicaltrials.gov/data-api/api) · [Clinical Trials Intel](https://apify.com/northgate-data/clinical-trials-intel)

```json
{
  "queries": ["obesity"],
  "statuses": [],
  "maxStudiesPerQuery": 10,
  "deltaMode": true,
  "stateName": "weekly-trial-watch"
}
```

An empty `statuses` list includes all statuses. This helps a study remain eligible for the sample after it moves out of recruiting. Keep your terms and filters stable across runs and size the sample so it covers the studies you intend to monitor. A newly delivered or changed study in delta mode can cost $0.0045 at the listed base rates ($0.0025 per study plus $0.0020 for the delta). Query summaries are separate.

## Run a recurring check

Record the first completed run as your baseline. On each later check, compare new filings by accession number and study updates by NCT ID and observed change. Keep an observation timestamp separate from the source’s filing or update date. When collection fails, report the gap. If only delivery fails, retry from the original dataset. If you change the query or sample scope, create a new baseline so weekly reports remain comparable.
