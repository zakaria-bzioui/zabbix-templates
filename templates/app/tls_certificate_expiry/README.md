# TLS certificate expiry by Zabbix agent 2

Warns before a TLS certificate expires. Requires Zabbix agent 2 (item `web.certificate.get`).

## Macros
| Macro | Default | Purpose |
|-------|---------|---------|
| `{$CERT.HOST}` | `example.com` | Host to check |
| `{$CERT.PORT}` | `443` | TLS port |
| `{$CERT.EXPIRY.WARN}` | `30` | Warning threshold in days |
| `{$CERT.EXPIRY.CRIT}` | `7` | High severity threshold in days |

## Triggers
- `WARNING` below the warning threshold, depends on the high one
- `HIGH` below the critical threshold
