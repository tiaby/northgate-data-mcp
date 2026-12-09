# Northgate Data Pay-Per-Event pricing

Last updated: December 2026

Currency is USD. Each price applies to one occurrence of the listed event. Actor rental is $0/month. A run can incur several events, including base and additive delta events. Apply your Apify pricing tier to each event, then add the charges. A free-plan sample cap limits input or output per run. Available credits and your plan affect what you pay. Confirm live rates and any separately billed usage on the Actor’s Store pricing page before running a schedule. [Apify Pay-Per-Event documentation](https://docs.apify.com/actors/monetize/pay-per-event)

## Verification and free-plan caps

Public API pricing was checked on December 9, 2026. Nine Actors (`ats-jobs-delta` through `clinical-trials-intel`) are publicly listed and verified against the public Store API, using live tiered rates below and input schemas for free-plan caps. `sec-edgar-signals` is pending Apify publisher identity verification (required above nine public Actors) and currently returns HTTP 404 on the public API; its rates below are the flat prices declared in the Actor’s pricing configuration and are shown unchanged across tiers until published. Confirm its live Store listing and rates before purchase.

| Actor slug | Free-plan cap per run | Pricing evidence |
| --- | --- | --- |
| [ats-jobs-delta](https://apify.com/northgate-data/ats-jobs-delta) | 3 targets × 15 jobs per company | Public API |
| [short-video-intel](https://apify.com/northgate-data/short-video-intel) | 5 video URLs | Public API |
| [google-ads-intel](https://apify.com/northgate-data/google-ads-intel) | 2 targets × 10 creatives per target | Public API |
| [youtube-channel-outliers](https://apify.com/northgate-data/youtube-channel-outliers) | 2 channels × 9 videos per channel | Public API |
| [app-reviews-intel](https://apify.com/northgate-data/app-reviews-intel) | 2 apps × 10 reviews per app | Public API |
| [news-brand-monitor](https://apify.com/northgate-data/news-brand-monitor) | 3 sources, 20 headlines total | Public API |
| [site-seo-tech-intel](https://apify.com/northgate-data/site-seo-tech-intel) | 3 URLs | Public API |
| [podcast-intel](https://apify.com/northgate-data/podcast-intel) | 2 shows total × 5 episodes per show | Public API |
| [clinical-trials-intel](https://apify.com/northgate-data/clinical-trials-intel) | 10 studies per query | Public API |
| [sec-edgar-signals](https://apify.com/northgate-data/sec-edgar-signals) | 8 filings per company and 10 results per search | Actor configuration, pending publisher verification |

Public price records for [ATS Jobs Delta](https://api.apify.com/v2/acts/northgate-data~ats-jobs-delta), [Short Video Intel](https://api.apify.com/v2/acts/northgate-data~short-video-intel), [Google Ads Intel](https://api.apify.com/v2/acts/northgate-data~google-ads-intel), [YouTube Channel Outliers](https://api.apify.com/v2/acts/northgate-data~youtube-channel-outliers), [App Reviews Intel](https://api.apify.com/v2/acts/northgate-data~app-reviews-intel), [News Brand Monitor](https://api.apify.com/v2/acts/northgate-data~news-brand-monitor), [Site SEO Tech Intel](https://api.apify.com/v2/acts/northgate-data~site-seo-tech-intel), [Podcast Intel](https://api.apify.com/v2/acts/northgate-data~podcast-intel), [Clinical Trials Intel](https://api.apify.com/v2/acts/northgate-data~clinical-trials-intel).

## USD per event by tier

| Actor slug | Event ID | Event | FREE | BRONZE | SILVER | GOLD | PLATINUM | DIAMOND |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `ats-jobs-delta` | `job-extracted` | Normalized job extracted | 0.002 | 0.0018 | 0.0016 | 0.0014 | 0.0014 | 0.0014 |
| `ats-jobs-delta` | `job-delta` | Job delta event detected | 0.003 | 0.0027 | 0.0024 | 0.0021 | 0.0021 | 0.0021 |
| `ats-jobs-delta` | `company-resolved` | Company ATS board resolved | 0.005 | 0.0045 | 0.004 | 0.0035 | 0.0035 | 0.0035 |
| `ats-jobs-delta` | `hiring-signal-summary` | Company hiring-signal summary | 0.01 | 0.009 | 0.008 | 0.007 | 0.007 | 0.007 |
| `short-video-intel` | `video-transcript-extracted` | Video transcript & metadata extracted | 0.003 | 0.0027 | 0.0024 | 0.0021 | 0.0021 | 0.0021 |
| `short-video-intel` | `script-intel-generated` | Script hook & pacing intelligence | 0.004 | 0.0036 | 0.0032 | 0.0028 | 0.0028 | 0.0028 |
| `short-video-intel` | `llm-script-breakdown` | Optional LLM script breakdown | 0.01 | 0.009 | 0.008 | 0.007 | 0.007 | 0.007 |
| `google-ads-intel` | `ad-creative-extracted` | Ad creative extracted | 0.002 | 0.0018 | 0.0016 | 0.0014 | 0.0014 | 0.0014 |
| `google-ads-intel` | `ad-creative-delta` | Ad creative change detected | 0.003 | 0.0027 | 0.0024 | 0.0021 | 0.0021 | 0.0021 |
| `google-ads-intel` | `ad-creative-detail` | Ad creative detail lookup | 0.004 | 0.0036 | 0.0032 | 0.0028 | 0.0028 | 0.0028 |
| `google-ads-intel` | `advertiser-intel-summary` | Competitor ad intel summary | 0.01 | 0.009 | 0.008 | 0.007 | 0.007 | 0.007 |
| `youtube-channel-outliers` | `channel-video-extracted` | Channel video analyzed | 0.002 | 0.0018 | 0.0016 | 0.0014 | 0.0014 | 0.0014 |
| `youtube-channel-outliers` | `channel-strategy-summary` | Channel strategy summary | 0.01 | 0.009 | 0.008 | 0.007 | 0.007 | 0.007 |
| `youtube-channel-outliers` | `outlier-video-flagged` | Viral outlier flagged (2x+) | 0.003 | 0.0027 | 0.0024 | 0.0021 | 0.0021 | 0.0021 |
| `app-reviews-intel` | `app-review-extracted` | App review extracted | 0.001 | 0.0009 | 0.0008 | 0.0007 | 0.0007 | 0.0007 |
| `app-reviews-intel` | `app-review-new` | New app review (delta) | 0.0015 | 0.00135 | 0.0012 | 0.00105 | 0.00105 | 0.00105 |
| `app-reviews-intel` | `app-intel-summary` | App complaint & version summary | 0.01 | 0.009 | 0.008 | 0.007 | 0.007 | 0.007 |
| `news-brand-monitor` | `news-item-extracted` | News item extracted | 0.0015 | 0.00135 | 0.0012 | 0.00105 | 0.00105 | 0.00105 |
| `news-brand-monitor` | `news-item-new` | New news item (delta) | 0.002 | 0.0018 | 0.0016 | 0.0014 | 0.0014 | 0.0014 |
| `news-brand-monitor` | `brand-signal-summary` | Brand event-signal summary | 0.01 | 0.009 | 0.008 | 0.007 | 0.007 | 0.007 |
| `site-seo-tech-intel` | `site-audited` | Site audit | 0.008 | 0.0072 | 0.0064 | 0.0056 | 0.0056 | 0.0056 |
| `site-seo-tech-intel` | `site-delta-changed` | Changed site in delta mode | 0.004 | 0.0036 | 0.0032 | 0.0028 | 0.0028 | 0.0028 |
| `site-seo-tech-intel` | `audit-summary` | Portfolio audit summary | 0.005 | 0.0045 | 0.004 | 0.0035 | 0.0035 | 0.0035 |
| `podcast-intel` | `podcast-episode` | Podcast episode | 0.002 | 0.0018 | 0.0016 | 0.0014 | 0.0014 | 0.0014 |
| `podcast-intel` | `new-episode-delta` | New episode in delta mode | 0.001 | 0.0009 | 0.0008 | 0.0007 | 0.0007 | 0.0007 |
| `podcast-intel` | `podcast-summary` | Podcast show summary | 0.005 | 0.0045 | 0.004 | 0.0035 | 0.0035 | 0.0035 |
| `clinical-trials-intel` | `clinical-study` | Clinical study record | 0.0025 | 0.00225 | 0.002 | 0.00175 | 0.00175 | 0.00175 |
| `clinical-trials-intel` | `study-delta-change` | New or changed study (delta) | 0.002 | 0.0018 | 0.0016 | 0.0014 | 0.0014 | 0.0014 |
| `clinical-trials-intel` | `therapeutic-summary` | Therapeutic area summary | 0.005 | 0.0045 | 0.004 | 0.0035 | 0.0035 | 0.0035 |
| `sec-edgar-signals` | `sec-filing` | SEC filing | 0.0025 | 0.0025 | 0.0025 | 0.0025 | 0.0025 | 0.0025 |
| `sec-edgar-signals` | `new-filing-delta` | New filing in delta mode | 0.0015 | 0.0015 | 0.0015 | 0.0015 | 0.0015 | 0.0015 |
| `sec-edgar-signals` | `issuer-signal-summary` | Issuer signal summary | 0.005 | 0.005 | 0.005 | 0.005 | 0.005 | 0.005 |

## Monthly cost examples

These are gross Actor event estimates at FREE column unit rates, before Apify account subscription, credits, taxes, or separately billed services. They are usage scenarios, so samples can require a paid account even when the reference rates come from the FREE column. Initial baselines, retries, optional detail events, and changes above the assumed volumes affect the total.

| Monitoring pattern | Monthly events and calculations | Estimated monthly PPE |
| --- | --- | ---: |
| 10 competitors weekly, four weeks | ATS: 40 resolutions × $0.005 + 80 job changes × $0.003 + 40 summaries × $0.010. Ads: 40 changes × $0.003 + 40 summaries × $0.010. SEO: 40 audits × $0.008 + 8 changes × $0.004 + 4 portfolio summaries × $0.005. News: 120 new items × $0.002 + 40 summaries × $0.010. | $2.37 |
| 4 apps checked weekly, four weeks | 80 new reviews × $0.0015 + 16 app summaries × $0.010. | $0.28 |
| 20 captioned videos weekly, four weeks | 80 video rows × $0.003 + 80 script intelligence rows × $0.004. Optional LLM enrichment is off. | $0.56 |
| Weekly filings and study watchlist, four weeks | 24 filings × ($0.0025 + $0.0015) + 12 issuer summaries × $0.005 + 16 changed studies × ($0.0025 + $0.0020) + 8 therapeutic summaries × $0.005. | $0.268 |

Google Ads detail pricing applies to an authorized optional lookup, which can return no detail. For podcasts, clinical studies, and filings, add the delta surcharge to the base result when both events apply. YouTube’s outlier event is also additive to the delivered video row. [Competitor watchlist setup](guides/competitor-intelligence-stack.md)
