# Elastic threat-hunting queries

These examples help investigate T-Pot telemetry in Kibana. Field names vary by
T-Pot and Elastic version, so confirm them in **Discover** before using a query.
Start with a narrow time range and replace example values with data from your
own lab.

## Common searches

### Cowrie login attempts

```kql
type: "Cowrie" and eventid: ("cowrie.login.failed" or "cowrie.login.success")
```

### Commands entered in Cowrie sessions

```kql
type: "Cowrie" and eventid: "cowrie.command.input"
```

### File downloads or uploads

```kql
type: "Cowrie" and eventid: ("cowrie.session.file_download" or "cowrie.session.file_upload")
```

### Events from a source IP

```kql
src_ip: "203.0.113.10"
```

`203.0.113.10` is a documentation-only address. Substitute an IP observed in
your dataset.

### Suricata alerts by severity

```kql
type: "Suricata" and alert.severity <= 2
```

## Useful visualizations

- Count events by `src_ip` to find the most active sources.
- Count events by `dest_port` to identify frequently targeted services.
- Break down Cowrie events by `username.keyword` and `password.keyword` to
  review credential spraying patterns.
- Plot events over time and split by sensor type to spot bursts of activity.
- Map `geoip.location` only when GeoIP enrichment is present.

Treat honeypot data as untrusted. Do not click captured URLs or execute commands
or files on a production workstation.
