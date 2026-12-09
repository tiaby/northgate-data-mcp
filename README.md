# Northgate Data MCP Suite

> Northgate Data MCP Suite is a catalog of ten zero-browser Apify Actors for B2B, creator, SEO, clinical, and SEC intelligence. Connect them through Apify’s official Model Context Protocol server at mcp.apify.com to fetch public records, compare samples, and monitor changes. The Actors use Pay-Per-Event pricing with no monthly Actor rental.

Last updated: December 2026

Ask where a competitor is hiring, which ads it has kept visible, or whether a sponsor changed a study’s recruiting status. The suite’s reported December 2026 benchmark is typically 3–10 seconds for an Actor run. Runtime varies with inputs and upstream response times.

## Actor catalog

Starting prices are the lowest configured event rates at the FREE pricing tier. A run can emit several chargeable event types. Free-plan caps apply per run, and as of December 9, 2026, nine Actors (`ats-jobs-delta` through `clinical-trials-intel`) are publicly listed and verified against the public Store API while `sec-edgar-signals` is pending Apify publisher verification. If a Store page is unavailable, omit that Actor from the connection until its listing is public. [Exact prices and verification status](pricing.md)

| Actor name | Apify Store | Primary data source | Starting PPE (USD/event) | Free-plan cap per run | Use case |
| --- | --- | --- | ---: | --- | --- |
| ATS Jobs Delta | [ats-jobs-delta](https://apify.com/northgate-data/ats-jobs-delta) | Greenhouse, Lever, Ashby, SmartRecruiters, Workable | $0.0020 | 3 targets × 15 jobs per company | Track openings, updates, closures, and hiring mix. |
| Short Video Intel | [short-video-intel](https://apify.com/northgate-data/short-video-intel) | YouTube, TikTok, Instagram | $0.0030 | 5 video URLs | Compare available captions, opening hooks, pacing, and calls to action. |
| Google Ads Intel | [google-ads-intel](https://apify.com/northgate-data/google-ads-intel) | Google Ads Transparency Center | $0.0020 | 2 targets × 10 creatives per target | Compare creative formats and observe changes and longevity. |
| YouTube Channel Outliers | [youtube-channel-outliers](https://apify.com/northgate-data/youtube-channel-outliers) | Public YouTube channel uploads | $0.0020 | 2 channels × 9 videos per channel | Find uploads with 2× or 5× the channel sample median views. |
| App Reviews Intel | [app-reviews-intel](https://apify.com/northgate-data/app-reviews-intel) | Apple App Store and Google Play | $0.0010 | 2 apps × 10 reviews per app | Track new feedback, recurring complaints, and sampled ratings by version. |
| News Brand Monitor | [news-brand-monitor](https://apify.com/northgate-data/news-brand-monitor) | Google News, Substack, and public RSS | $0.0015 | 3 sources, 20 headlines total | Follow new mentions, coverage patterns, and source summaries. |
| Site SEO Tech Intel | [site-seo-tech-intel](https://apify.com/northgate-data/site-seo-tech-intel) | Public websites, sitemaps, robots.txt, llms.txt, and RDAP | $0.0040 | 3 URLs | Check indexability signals, crawler directives, and visible technology changes. |
| Podcast Intel | [podcast-intel](https://apify.com/northgate-data/podcast-intel) | Apple Podcasts search and public RSS | $0.0010 | 2 shows total × 5 episodes per show | Track new episodes and find sponsor, promo-code, and guest cues. |
| Clinical Trials Intel | [clinical-trials-intel](https://apify.com/northgate-data/clinical-trials-intel) | NIH ClinicalTrials.gov API v2 | $0.0020 | 10 studies per query | Follow sponsor activity, recruiting status, and milestone changes. |
| SEC EDGAR Signals | [sec-edgar-signals](https://apify.com/northgate-data/sec-edgar-signals) | SEC EDGAR submissions and full-text search | $0.0015 | 8 filings per company and 10 results per search | Find new 8-K, Form 4, and Form D filings. |

## MCP quickstart

Use the Apify-hosted server with OAuth if your client supports it. The URL selects the suite’s ten Actor IDs. Sign in to Apify, check the tools your client discovers, and approve your first small run. [Apify MCP documentation](https://docs.apify.com/mcp)

[Install in Cursor](https://cursor.com/install-mcp?name=northgate-apify&config=eyJ1cmwiOiJodHRwczovL21jcC5hcGlmeS5jb20vP2FjdG9ycz1ub3J0aGdhdGUtZGF0YS9hdHMtam9icy1kZWx0YSxub3J0aGdhdGUtZGF0YS9zaG9ydC12aWRlby1pbnRlbCxub3J0aGdhdGUtZGF0YS9nb29nbGUtYWRzLWludGVsLG5vcnRoZ2F0ZS1kYXRhL3lvdXR1YmUtY2hhbm5lbC1vdXRsaWVycyxub3J0aGdhdGUtZGF0YS9hcHAtcmV2aWV3cy1pbnRlbCxub3J0aGdhdGUtZGF0YS9uZXdzLWJyYW5kLW1vbml0b3Isbm9ydGhnYXRlLWRhdGEvc2l0ZS1zZW8tdGVjaC1pbnRlbCxub3J0aGdhdGUtZGF0YS9wb2RjYXN0LWludGVsLG5vcnRoZ2F0ZS1kYXRhL2NsaW5pY2FsLXRyaWFscy1pbnRlbCxub3J0aGdhdGUtZGF0YS9zZWMtZWRnYXItc2lnbmFscyJ9) · [Install in VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522northgate-apify%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fmcp.apify.com%252F%253Factors%253Dnorthgate-data%252Fats-jobs-delta%252Cnorthgate-data%252Fshort-video-intel%252Cnorthgate-data%252Fgoogle-ads-intel%252Cnorthgate-data%252Fyoutube-channel-outliers%252Cnorthgate-data%252Fapp-reviews-intel%252Cnorthgate-data%252Fnews-brand-monitor%252Cnorthgate-data%252Fsite-seo-tech-intel%252Cnorthgate-data%252Fpodcast-intel%252Cnorthgate-data%252Fclinical-trials-intel%252Cnorthgate-data%252Fsec-edgar-signals%2522%257D)

### Claude Desktop

Open **Customize → Connectors → Add custom connector** if your account supports custom connectors. Paste the Streamable HTTP URL below and complete Apify OAuth. For a local configuration, merge one of the two entries from the supplied JSON into `claude_desktop_config.json` and restart the app. The HTTPS option starts `mcp-remote` with Node.js and opens a browser for sign-in. The stdio option runs the official Apify npm package and reads `APIFY_TOKEN` from the Claude Desktop process environment or its private local settings. Choose one entry so the same tools appear once. [Claude Desktop configuration](mcp/claude-desktop-config.json) · [Apify’s Claude Desktop guide](https://docs.apify.com/integrations/claude-desktop)

### Cursor

Merge the supplied entry into `.cursor/mcp.json` for the current workspace, or open the install link above. Connect the server from Cursor’s MCP settings and approve Apify’s OAuth prompt. [Cursor configuration](mcp/cursor-mcp.json) · [Apify’s editor integration guide](https://docs.apify.com/integrations/cursor)

### VS Code

Use the install link above or merge the supplied configuration into `.vscode/mcp.json`. It uses the `servers` key and sets the transport to `http`. Start the server from the MCP server list and sign in to Apify. Enable the server’s tools in agent mode. [VS Code configuration](mcp/vscode-mcp.json) · [VS Code MCP documentation](https://code.visualstudio.com/docs/agent-customization/mcp-servers)

### Streamable HTTP

Paste this URL into any MCP client that accepts a Streamable HTTP server. Complete OAuth, or use your client’s private credential settings to supply an Apify Bearer credential if it lacks OAuth support.

```text
https://mcp.apify.com/?actors=northgate-data/ats-jobs-delta,northgate-data/short-video-intel,northgate-data/google-ads-intel,northgate-data/youtube-channel-outliers,northgate-data/app-reviews-intel,northgate-data/news-brand-monitor,northgate-data/site-seo-tech-intel,northgate-data/podcast-intel,northgate-data/clinical-trials-intel,northgate-data/sec-edgar-signals
```

For a first run, use ATS Jobs Delta in snapshot mode for `ashby:linear` with `maxJobsPerCompany: 5`. Ask for job titles, source links, and the hiring mix. For recurring checks, enable delta mode and assign the watchlist its own state store.

## Automation templates and buyer guides

- [n8n templates](templates/n8n/) include ATS Slack alerts, a weekly Google Ads digest, and a short-video webhook that returns a hook library.
- [Make template](templates/make/) sends new job postings and hiring summaries to separate Slack routes.
- [Competitor intelligence stack](guides/competitor-intelligence-stack.md) combines hiring, Google Ads, SEO, and brand news in a weekly watchlist with itemized costs.
- [AI agent MCP data tools](guides/ai-agent-mcp-data-tools.md) helps you choose a transport, budget a first run, and keep collection scoped.
- [Public filings and clinical trials API guide](guides/public-filings-and-clinical-trials-api.md) shows how to track SEC filings and ClinicalTrials.gov study changes from official records.
- [Machine-readable catalog](llms.txt) links directly to pricing, configurations, buyer guides, and every Store listing.

## Frequently asked questions

### Do I pay monthly for each Actor?

Actor rental is $0/month. Apify charges for the configured events your run produces, such as a delivered job change, a source summary, or an authorized creative detail lookup. Some delta tools charge an additional event on top of the base result. Start by multiplying each event count by its unit price. Your Apify plan, credits, and any separately billed services determine the amount you actually pay. [Pricing and worked examples](pricing.md)

### What does LIMITED_PERMISSIONS protect?

It scopes the Actor’s run credentials to operations Apify allows, including the Actor’s storages and records it generates. A named state store from a previous run can remain accessible so weekly comparisons work. The MCP client’s connection has its own authorization. Review that grant and keep sensitive data out of tool inputs. [Apify Actor permissions](https://docs.apify.com/actors/development/permissions)

### How does delta mode deduplicate records?

A supported Actor stores previously seen records or a comparison baseline in a named key-value store. Reuse the same store and query parameters when checking the same watchlist. Hiring and ads can report changes between samples, while app reviews and filings can suppress previously delivered IDs. The first run establishes the baseline and can return existing records as new. Use a separate store for each independent watchlist.

### Can I use the data in my own reports or products?

Check the relevant source terms, privacy obligations, and rights for your intended use. Public access does not in itself grant redistribution rights. When summarizing, retain the source URL and observation date, and verify the original record before publishing a material claim. For clinical studies and filings, link directly to the registry record or filing. [Apify legal terms](https://docs.apify.com/legal)

### What can I try on the free plan?

Caps vary by Actor. An ATS run can sample up to 15 jobs per company for three targets, while a short-video run can process up to five URLs. These quantities describe how much a run can sample. The FREE column in the pricing sheet lists event prices in dollars, so a capped run can still consume your available Apify credits. [All per-run caps](pricing.md)

### What should I do if a monitored source returns fewer rows than expected?

Check the sample limit and source link before interpreting the result. A public feed can change, a source request can fail, or a run can exhaust its budget. Review the run status and any partial-fetch fields before posting alerts. If the Actor succeeds but Slack delivery fails, recover the completed run’s dataset so its changes are still available downstream.
