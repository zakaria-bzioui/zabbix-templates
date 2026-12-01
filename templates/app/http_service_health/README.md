# HTTP service health by HTTP agent

Agentless availability check for a web endpoint.

## What it does
- Fetches response headers from `{$HC.URL}` with an HTTP agent item
- Extracts the status code with a dependent item
- Alerts on error status codes and on missing data

## Macros
| Macro | Default | Purpose |
|-------|---------|---------|
| `{$HC.URL}` | `https://localhost/` | URL to check |
| `{$HC.INTERVAL}` | `1m` | Check interval |
| `{$HC.TIMEOUT}` | `10s` | Request timeout |
| `{$HC.FAIL.COUNT}` | `3` | Consecutive failures before alert |
| `{$HC.STATUS.MAX}` | `400` | First status code treated as an error |
| `{$HC.NODATA}` | `5m` | No-data window |

## Triggers
- `HIGH` error status on consecutive checks
- `HIGH` endpoint unreachable

Format: Zabbix 7.0 YAML export. Import on a test instance before production.
