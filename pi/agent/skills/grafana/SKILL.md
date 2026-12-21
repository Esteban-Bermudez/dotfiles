---
name: grafana
description: Query Grafana datasources (Mimir/PromQL, Loki/LogQL, Tempo/TraceQL) to investigate metrics, logs, and traces. Use when the user asks about production metrics, log queries, trace lookups, dashboard data, or when debugging issues that need observability data. Also use when the user pastes a Grafana URL or references a dashboard.
---

# Grafana datasource queries

Query Mimir, Loki and Tempo through Grafana's datasource proxy at
`https://grafana.pavedint.com`, which is reachable only over Cloudflare WARP.

## Setup

Agent shells don't inherit `GRAFANA_TOKEN`. Load that one line from `~/.zshenv`
(sourcing the whole file hangs) and define a helper, in the same bash call as
the queries. Keep the token out of all output.

```bash
eval "$(grep -m1 'GRAFANA_TOKEN=' ~/.zshenv)"
gq() { # gq <path> [curl args...]
  local path=$1; shift
  curl -sS -G -m 60 -H "Authorization: Bearer $GRAFANA_TOKEN" "https://grafana.pavedint.com/api/$path" "$@"
}
MIMIR=datasources/proxy/uid/mimir/api/v1
LOKI=datasources/proxy/uid/loki/loki/api/v1
TEMPO=datasources/proxy/uid/tempo/api
```

`gq org -o /dev/null -w '%{http_code}\n'` checks access: `200` is good, `000` or
a hang means WARP is off (ask the user to connect it), `401`/`403` means a bad
token. `gq datasources | jq -r '.[] | "\(.uid)\t\(.type)"'` lists the other
datasources.

## Queries

Pass every parameter with `--data-urlencode`, and select fields with `jq` so raw
JSON stays out of context. `date -u -v-1H +%s` is one hour ago on macOS; for an
incident, use its actual start and end.

```bash
# Metric now
gq $MIMIR/query --data-urlencode 'query=sum(rate(sidekiq_job_count{job="public_app"}[5m]))' | jq '.data.result'

# Metric over time (epoch seconds; step in seconds)
gq $MIMIR/query_range --data-urlencode 'query=...' --data-urlencode "start=$(date -u -v-1H +%s)" \
  --data-urlencode "end=$(date -u +%s)" --data-urlencode step=60 | jq '.data.result'

# Log lines (epoch NANOseconds; always set a limit)
gq $LOKI/query_range --data-urlencode 'query={service_name="public_app", deployment_environment="production"} |= "timeout"' \
  --data-urlencode "start=$(date -u -v-1H +%s)000000000" --data-urlencode "end=$(date -u +%s)000000000" \
  --data-urlencode limit=100 | jq -r '.data.result[].values[][1]'

# Count from logs
gq $LOKI/query --data-urlencode 'query=sum by (service_name) (count_over_time({deployment_environment="production"} | detected_level="error" [1h]))' | jq '.data.result'

# Find traces (epoch seconds), then open one
gq $TEMPO/search --data-urlencode 'q={resource.service.name="public_app" && status=error}' \
  --data-urlencode "start=$(date -u -v-1H +%s)" --data-urlencode "end=$(date -u +%s)" --data-urlencode limit=20 | jq '.traces'
gq $TEMPO/traces/<traceID> | jq '.batches[].scopeSpans[].spans[] | {name, status, attributes}'
```

## Names in our data

- **Metrics**: `sidekiq_job_count` (labels `job`, `worker`, `status="failure"`,
  `deployment_environment`), `sidekiq_job_duration_bucket` (histogram),
  `target_info` (count it for active instances per `job`).
- **Loki stream labels**, the only ones allowed inside `{}`: `service_name`,
  `deployment_environment`, `service_instance_id`, `cloud_availability_zone`,
  `__stream_shard__`. `gq $LOKI/labels` shows the current set.
- **Loki structured metadata** is filtered after the selector with `|`:
  `detected_level` (lowercase: `| detected_level=~"error|warn"`; `severity >=` is
  a syntax error) and `instrumentation_scope_name` (`paved.sidekiq`,
  `paved.app_events`).
- **Trace attributes**: `resource.service.name`,
  `resource.deployment.environment`, `span.http.method` (web requests),
  `span.mcp.method` (MCP tool calls), `duration > 5s`.

Logs can contain customer PII (names, emails, Stripe IDs). Redact it before
quoting them in tickets or chat.
