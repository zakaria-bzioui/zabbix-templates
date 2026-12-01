# Conventions

- One template per folder under `templates/<category>/<name>/`, with its own README.
- Export format: Zabbix 7.0 YAML. Keep UUIDs stable between edits.
- Prefix macros with a short namespace (`{$HC.*}`, `{$CERT.*}`) and give each a description when the purpose is not obvious.
- Every trigger has a priority, tags (`scope`) and, where relevant, a dependency to avoid alert storms.
- No hostnames, IPs or credentials from real environments.
- Check that the file imports on a clean Zabbix instance before opening a pull request.
