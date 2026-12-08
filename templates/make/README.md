# Northgate Data template for Make

[Download the ATS Jobs Delta blueprint](ats-jobs-delta-blueprint.json) to route new postings and hiring summaries to Slack.

1. Create a Make scenario and choose **Import blueprint**.
2. In **Run ATS Jobs Delta**, use an API key keychain restricted to `https://api.apify.com`. Choose Header placement with name `Authorization`, prefix `Bearer`, and your Apify API token as the private credential value.
3. Edit the sample `targets` and assign a unique `stateStoreName`. In both Slack modules, select a Slack connection and a destination channel.
4. Choose **Run once** and inspect both routes. Enable scenario error notifications and set the scenario schedule when the test is complete.

The first delta can include existing jobs. Reuse the same store for the same watchlist and keep runs sequential. If delivery fails, recover from the completed Actor run’s dataset. [ATS pricing and limits](../../pricing.md) · [Make blueprints](https://help.make.com/blueprints)
