# Northgate Data templates for n8n

| Template | Trigger | Output |
| --- | --- | --- |
| [ATS jobs to Slack](ats-jobs-delta-slack-alerts.json) | Every 24 hours in UTC | New job rows and hiring summaries |
| [Google Ads digest](google-ads-winning-creatives-digest.json) | Mondays at 09:00 UTC | New creatives, emitted creatives with at least 30 days between first and last observed showings, and advertiser summaries |
| [Short-video hook library](short-video-hook-library-sync.json) | Authenticated POST or manual test | Available script hooks sent to Slack and returned to the caller as JSON |

1. Import the chosen JSON as an inactive workflow. In its **Run** HTTP node, select an HTTP Header Auth credential with header name `Authorization` and a value consisting of `Bearer ` followed by your Apify API token.
2. For Slack, point the HTTP URL expression to your private webhook setting. The template reads `NORTHGATE_SLACK_WEBHOOK_URL` on self-hosted n8n instances that allow environment access. You can use an External Secrets reference where available, or configure Slack’s **Send a message** node with a private connection.
3. Edit the sample watchlist. For ATS and Google Ads, assign a unique `stateStoreName` and keep runs using that store from overlapping. For the short-video webhook, bind a separate Header Auth credential in **Receive video URLs**. Send a body such as `{"urls":["https://www.youtube.com/watch?v=dQw4w9WgXcQ"]}`.
4. Select an n8n error workflow in **Workflow settings**. Include the execution link in the notification and omit credentials. Test in a private Slack channel before publishing the workflow.

The short-video webhook accepts 1 to 25 supported public URLs, subject to the Actor’s plan limit. Start with one URL. It returns `400` for invalid input, `502` for processing or delivery failure, and `{"hooks":[]}` on a successful run without script results. The Google Ads digest reports the time span observed in the public Transparency Center. The dataset has no spend or conversion metrics.

If Slack delivery fails after a delta run succeeds, recover the failed delivery from that Actor run’s dataset in Apify Console. A new run can advance from the previous baseline. Slack retries can duplicate messages. [Actor pricing](../../pricing.md) · [n8n error handling](https://docs.n8n.io/flow-logic/error-handling/)
