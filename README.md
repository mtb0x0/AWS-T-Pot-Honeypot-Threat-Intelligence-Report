# AWS T-Pot Honeypot: Threat Intelligence Case Study

An isolated AWS EC2 honeypot investigation examining unsolicited activity against internet-facing decoy services. T-Pot CE sensor telemetry was analyzed in Elastic/Kibana and enriched with GeoIP, ASN and historical VirusTotal reputation data to identify practical defensive priorities.

## Executive assessment

The lab recorded repeated credential attacks, post-authentication command input, file uploads, cloud metadata probing and scanning against multiple emulated protocols. The evidence supports restricting public administration services and developing contextual detections for suspicious authentication, payload staging and credential discovery.

A retained dashboard displays **approximately 138,000 honeypot attacks** during a seven-day view spanning March 2026. This is a historical, rounded dashboard observation, not a count of unique attackers, sessions, compromises or confirmed exploitation.

## Scope and evidence

| Item | Documented evidence |
| --- | --- |
| Environment | T-Pot CE on an isolated AWS EC2 lab instance |
| Sensors | Cowrie, Dionaea, Suricata, Honeytrap and other decoys |
| Analysis | Elastic/Kibana; `logstash-*` index pattern |
| Evidence | Dashboard and event screenshots, queries, six distinct SHA-256 indicators, analysis and control recommendations |
| Observation window | Dashboard's "Last 7 days" filter; chart labels span 19–26 March 2026 |
| Safety | No production credentials were stored on the honeypot. No malware binaries are included in this repository. |

### Quantified observations

| Dashboard metric | Displayed count |
| --- | ---: |
| Honeypot attacks (all sensors) | 138k |
| Dionaea | 51k |
| Cowrie | 47k |
| Honeytrap | 35k |
| Tanner | 3k |

Source: [T-Pot dashboard overview](screenshots/Aws%20honeypot.jpg). These are the original display values; counts may include multiple events from one connection or session. They should not be summed to reconstruct an exact total.

A separate [Cowrie event screenshot](screenshots/query.jpg) records a file upload on **23 March 2026 at 07:40:51.546 UTC**, with its SHA-256 matching an entry in the [IOC register](docs/ioc-summary.md#malware-hashes). Six distinct hashes are published, not an estimate of all captured files.

The exact deployment start/end, dashboard time zone, full event population and unique source/session totals cannot be established from the public artifacts alone.

## Architecture and method

```text
Internet
    |
AWS EC2 / T-Pot CE (isolated decoy environment)
    |-- Cowrie       SSH/Telnet authentication, sessions and files
    |-- Dionaea      exploit and payload-delivery observations
    |-- Suricata     network IDS observations
    |-- Honeytrap    TCP/UDP probing
    |
Elastic / Kibana
    |-- Event review and correlation
    |-- GeoIP / ASN enrichment
    |-- Hash extraction and historical reputation checks
    |
Evidence assessment -> hunting guidance -> defensive controls
```

The investigation reviewed authentication and command events, extracted hashes from file-related telemetry, searched HTTP request paths for suspicious activity and examined source infrastructure. See the [methodology](docs/methodology.md) and [Elastic hunting queries](docs/elastic-queries.md).

## Findings and confidence

Confidence applies to the stated observation, not actor identity or successful production compromise.

| Finding | Evidence and assessment |
| --- | --- |
| Credential attacks | **High** for repeated SSH/Telnet authentication attempts using common default, weak and service-account-style credentials. Accepted decoy authentication does not establish real account compromise. [Usernames](screenshots/usernames.jpg) · [Passwords](screenshots/passwords.jpg) · [Decoy login event](screenshots/Cowrie%20login%20success.jpg) |
| Post-authentication behavior | **High** for captured system/process discovery, staging, miner-related command input and cleanup behavior; **moderate** for inferred intent. Execution success on a real host was not established. [Command evidence](screenshots/input%20honeypot.jpg) |
| Cloud metadata probing | **High** for observed HTTP requests associated with AWS, Azure and Google Cloud metadata services; **moderate** for credential-discovery or SSRF-probing intent. No credential theft was established. [HTTP evidence](screenshots/http%20url.jpg) |
| Payload indicators | **High** for documented file indicators; historical VirusTotal classifications include Linux downloaders, ELF miners, APK miners and trojan-family labels. Labels do not prove execution or definitive malware-family attribution. [Hash and classification table](docs/ioc-summary.md#malware-classification-summary) |
| Source infrastructure | **High** for dashboard source and port observations; **low** for attribution. Cloud, proxy and compromised infrastructure may obscure origin. [Port distribution](screenshots/destination%20port%20for%20honeypot.jpg) · [GeoIP results](screenshots/Geo%20IP%27s.jpg) |

### MITRE ATT&CK mapping (assessed)

| Observed activity | Technique | Qualification |
| --- | --- | --- |
| Repeated login attempts | T1110 – Brute Force | Observed |
| Attempts to use default or weak credentials | T1078 – Valid Accounts | Potential objective, not a real account compromise |
| System and process discovery commands | T1082; T1057 | Command input observed |
| File transfers and staging | T1105 – Ingress Tool Transfer | File-related telemetry observed |
| Cleanup commands | T1070 – Indicator Removal | Inferred objective |
| Miner-related execution attempts | T1496 – Resource Hijacking | Impact not established |
| Metadata probing | T1552 – Unsecured Credentials | Potential objective, not established credential theft |

## Defensive implications

| Priority | Control objective | Proposed validation |
| --- | --- | --- |
| 1 | Restrict SSH/management access to trusted networks; use key-based authentication; do not expose SMB publicly. | Verify effective network policies and allowed administrative authentication. |
| 1 | Enforce IMDSv2 where applicable and maintain least-privilege instance roles. | Review cloud configuration and monitor unexpected workload metadata access. |
| 2 | Detect authentication attacks and anomalous sessions. | Correlate failures, successful logins and subsequent command activity; account for expected automation. |
| 2 | Hunt for payload indicators and suspicious command sequences. | Validate hash matches and process/session context; tune before enforcement. |
| 3 | Enrich network activity using source infrastructure and reputation. | Prioritize recent, repeated activity; revalidate before scoped temporary blocks. |

These are proposed controls derived from lab evidence, not detections validated against production SIEM or EDR telemetry. See [defensive recommendations](docs/defensive-recommendations.md).

### Indicator handling

Use the [IOC summary](docs/ioc-summary.md) as a historical research register, not a ready-made blocklist.

- Exact hashes support retrospective hunting after checking context and current reputation.
- Metadata paths, common credentials and command patterns need corroborating process, session and request context; individual matches may be benign.
- Source IPs and ASNs support enrichment, not actor identity. Do not block whole ASNs or hosting providers based on this dataset.
- Treat captured commands, URLs and credentials as untrusted evidence. Do not execute samples, visit suspicious destinations or reuse credentials for testing.

## Evidence and supporting documents

- [Executive summary](docs/executive-summary.md)
- [Methodology](docs/methodology.md)
- [Elastic hunting queries](docs/elastic-queries.md)
- [Safe malware-analysis workflow](docs/malware-analysis.md)
- [IOC register](docs/ioc-summary.md)
- [Defensive recommendations](docs/defensive-recommendations.md)
- [Deployment guide](docs/deployment-guide.md): illustrative Cowrie/CloudWatch design, not an exact reproduction of the T-Pot/Elastic deployment documented here.
- [Original screenshot evidence](screenshots/): dashboard, source infrastructure, event/query captures and historical VirusTotal results.

## Limitations and next steps

- The dashboard's rounded counts are not a full event export. Unique sources, session counts, exact sensor totals and deployment-to-first-event timing remain unverified.
- The dataset is biased by exposed services, sensor configuration and available observation history. There is no production exposure baseline or compromise-rate measurement.
- Geolocation and reputation are enrichment. Vendor results are historical and not definitive evidence of payload behavior or actor identity.
- Raw timestamped exports, exact software versions and query definitions would improve independent reproducibility.
- Future work: publish a sanitized event summary with explicit UTC boundaries and counting rules; produce validated machine-readable indicators; build detection fixtures and measure false positives against representative authorized telemetry.
