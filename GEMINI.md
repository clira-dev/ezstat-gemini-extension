# EzStat

The `ezstat` MCP server records and reads this user's metrics in EzStat.

- Record: `track_metric` with `stat` plus `count` (counter) or `value` (measurement).
- Discover: `list_stats` before reading if you don't know the names.
- Read one stat: `read_stat`. Open questions across stats: `ask_ezstat`.
- Alerts (Indie plan and up): `create_alert`, `list_alerts`, `delete_alert`. Webhook or
  Slack delivery; email alerts are coming soon.

Stat names use letters, numbers, `_`, `-` and `.`. A name keeps its kind (counter or
value). Timestamps are Unix seconds. For detailed guidance load the `ezstat-metrics`
skill. Docs: https://ezstat.dev/docs?ref=gemini-extension
