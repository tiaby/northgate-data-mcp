# Monitor 10 competitors weekly for under $5 in Actor event charges

Run four checks each week to see where competitors are hiring, which ad creatives changed, what their sites expose to crawlers, and what the press is covering. With the sample volumes below, four weekly checks of ten competitors cost an estimated **$2.37 in Actor events**, using FREE column rates as a reference. The calculation excludes your Apify subscription and any separately billed services. Some Actors limit free-plan runs to two or three targets, so check your account’s allowances before setting up a ten-target batch. [Pricing and availability](../pricing.md)

## Set up one watchlist

For each competitor, record the public ATS board, advertiser domain or ID, canonical site URL, and an unambiguous brand query. Connect to [Apify MCP](../README.md#mcp-quickstart), then test each available Actor with a small sample. Schedule the calls in a workflow that runs once per week. Keep an independent state store for each watchlist and record the dates of both observations when reporting a change.

| Weekly check | Inputs for the recurring run | What to keep |
| --- | --- | --- |
| [ATS Jobs Delta](https://apify.com/northgate-data/ats-jobs-delta) | Supply public `targets` such as `ashby:linear`. Set `mode` to `delta`, `emitOnlyChanges` to true, and `includeHiringSignals` to true. Reuse `stateStoreName`. | Links for new, updated, or closed jobs plus the company summary. Review partial fetches before reporting closures. |
| [Google Ads Intel](https://apify.com/northgate-data/google-ads-intel) | Supply `targets` and keep `region` and `adFormats` consistent. Use `mode: "delta"`, `emitOnlyChanges: true`, and `includeCreativeDetails: false`. Reuse `stateStoreName`. | Creative URLs, format, and the span between observed showings. Use these to track activity and check reported changes against the source. |
| [Site SEO Tech Intel](https://apify.com/northgate-data/site-seo-tech-intel) | Supply `urls`. Enable `deltaMode`, `checkSitemap`, and `checkLlmsTxt`. Reuse `stateName`. | Changes to crawl directives, sitemap observations, available `llms.txt` files, and visible technologies. These show what the site publishes for crawlers to find. |
| [News Brand Monitor](https://apify.com/northgate-data/news-brand-monitor) | Supply `queries` and optionally `rssUrls` or `substackUrls`. Set `mode: "delta"` and pin `timeframe`, language, country, and `stateStoreName`. | New headlines and publisher links. Confirm material news against the original article or announcement. |

Keep the first run as a baseline. In subsequent digests include the collection date, competitor, change and source link. Mark missing or failed upstream responses as incomplete. Store the Actor run ID with the report so an interrupted delivery can be rebuilt from the completed dataset.

## Example monthly budget

| Actor | Events assumed over four weeks | USD |
| --- | --- | ---: |
| ATS | 40 resolutions × $0.005 + 80 changes × $0.003 + 40 summaries × $0.010 | $0.84 |
| Google Ads | 40 creative changes × $0.003 + 40 summaries × $0.010 | $0.52 |
| Site SEO | 40 audits × $0.008 + 8 changed audits × $0.004 + 4 portfolio summaries × $0.005 | $0.372 |
| Brand news | 120 new items × $0.002 + 40 summaries × $0.010 | $0.64 |
| **Total** | **$2.372 before rounding** | **$2.37** |

Four weeks are a budgeting convention. A five-check month at the same weekly volumes would cost about $2.97. A busy week and the first baseline can emit more results. Use the caps in each Actor’s input and inspect billed events before extending the schedule. Start with the [ATS-to-Slack](../templates/n8n/ats-jobs-delta-slack-alerts.json) and [weekly ads digest](../templates/n8n/google-ads-winning-creatives-digest.json) templates for those two checks.
