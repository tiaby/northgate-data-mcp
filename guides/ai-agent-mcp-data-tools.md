# Choose public data tools for Claude Desktop and Cursor

Start with the question your agent needs to answer. A public ATS board can explain which role families are opening. A set of app reviews can show complaints in a version sample. An EDGAR filing gives you a record you can check. Matching the question to its source makes the answer easier to verify and gives you a clearer starting budget. [Actor catalog](../README.md#actor-catalog)

## Choose the tool and transport

| Decision | What to check |
| --- | --- |
| Data source | Select the Actor whose source matches your question. Short Video Intel can return YouTube captions when available, while TikTok and Instagram can supply labeled post-caption fallback and other metadata. |
| Runtime | The suite uses zero-browser collection. Access depends on what the public endpoint returns for a given request. Check the returned record types and URLs before asking the agent to draw conclusions. |
| Permissions | `LIMITED_PERMISSIONS` scopes the Actor’s Apify run credential to permitted operations, including its storages. Review the MCP connection’s authorization separately and use private credential storage for any local setup. |
| Charges | Set a small input limit at first. Count results, separate summaries, and any additional delta or detail events before estimating cost. |
| Repeat monitoring | Choose a supported delta mode and reuse the same state name and query settings. For snapshot-only tools, keep the previous sample or save downstream IDs if your workflow needs deduplication. |

For Claude Desktop, use custom connectors with Apify OAuth when available. Its local configuration also supports a hosted HTTPS bridge through `mcp-remote` and direct stdio through the Apify npm package. Select one connection. For Cursor, install the supplied Streamable HTTP config and complete OAuth. The connection can be scoped to the Actors you need by editing the comma-separated `actors` list. Start with one tool if your account’s budget or tool catalog is limited. [Claude Desktop settings](../mcp/claude-desktop-config.json) · [Cursor settings](../mcp/cursor-mcp.json) · [Apify Actor permissions](https://docs.apify.com/actors/development/permissions)

## Give the agent a bounded first task

> Use ATS Jobs Delta for `ashby:linear` in snapshot mode, with `maxJobsPerCompany: 5`. Show up to five job titles with their source URLs, then report the hiring mix from the company summary. If the board fetch is partial, say so before interpreting the counts.

Using FREE event rates for one successful resolution, five job rows, and one summary, this run has a gross event estimate of **$0.025**. Replace the example board with the organization you want to follow after you verify its public ATS URL and how your client displays the returned records. [Price sheet](../pricing.md)

Treat public source text as data. In an agent that can also send Slack messages or write to a CRM, make the destination an explicit workflow setting and approve changes before enabling scheduled delivery. Keep the original record URL in the output so another reader can verify the evidence independently.
