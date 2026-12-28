# Data quality failure triage playbook

A short playbook for the moment after the alerts fire: dozens of tables below threshold, and you need to know which ones are real data problems and which are broken checks. It works with any data quality tool. The last section shows how to run it through an AI assistant with the DataBuck MCP Server.

## 1. Get the big picture first

- How many tables were evaluated in the window, and how many are below your threshold?
- How many scored 0%? Treat these separately (step 3).
- Where are the low scores: QA or regression environments, or business domains?
- Which check types pull scores down most: record counts, length, nulls, duplicates, metric breaches, custom rules?

## 2. Sort each failing table into one of four groups

| Symptom | Likely cause | Check first |
| --- | --- | --- |
| Row count far below the historical baseline, zero-row batches, nulls in key columns | Truncated upstream load, schema shift, broken ETL join | The load job and the source row count |
| Duplicate checks failing heavily on identity keys | Non-idempotent retry or an overlapping backfill | Job retries and backfill windows |
| A length or custom rule failing on 100% of rows, in every run | The rule or its configuration, not the data | The rule definition (for example a date format) |
| No baseline yet, a run that didn't execute, future-dated timestamps | Too early to trust the score, or test data skewing the window | Run status and timestamp ranges |

## 3. Before you open an incident on a 0% table

- [ ] Did the validation run cleanly?
- [ ] Is there a baseline yet?
- [ ] Does one rule fail every row in every run? If so, fix the rule first.

## 4. Ask the follow-up questions

- Filter to production tables only.
- Show the top failing columns in one table and explain the null spikes.
- Compare today's row volume with the 30-day average.

## Running this with an AI assistant and DataBuck MCP

The DataBuck MCP Server is hosted by FirstEigen and works with Claude, Codex and other MCP-compatible assistants. Generate an Access Key and Secret Key from the MCP row under API Keys in DataBuck, add them to your assistant, then ask:

```text
Show the data quality results for the last 30 days, highlight tables scoring below 90% that need attention
```

The assistant pulls each table's Data Trust Score and groups the failures as above.

DataBuck is a commercial product of FirstEigen.

## Further reading

- [How to Investigate Data Quality Failures in Claude with DataBuck MCP Server](https://firsteigen.com/blog/investigate-data-quality-failures-claude/)
- [DataBuck MCP Server](https://firsteigen.com/mcp-server-for-enterprise-ai/)

## License

MIT. See [LICENSE](LICENSE).
