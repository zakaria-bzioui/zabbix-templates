# zabbix-templates

Zabbix 7.0 templates for supervision work: availability, certificates and service health. Each template ships with a README listing its macros and triggers.

![validate](https://github.com/zakaria-bzioui/zabbix-templates/actions/workflows/validate.yml/badge.svg)

## Templates
| Template | Needs | Folder |
|----------|-------|--------|
| HTTP service health by HTTP agent | Nothing on the target | `templates/app/http_service_health` |
| TLS certificate expiry by Zabbix agent 2 | Zabbix agent 2 | `templates/app/tls_certificate_expiry` |

## Import
Data collection > Templates > Import, pick the YAML file. Then link the template to a host and set its macros.

## Design rules
- Alerts need a reason to exist: severities are explicit, triggers carry tags and dependencies.
- Thresholds live in macros so they can be tuned per host.
- No data from real environments in this repository.

See `CONTRIBUTING.md` for conventions. Licensed under MIT.
