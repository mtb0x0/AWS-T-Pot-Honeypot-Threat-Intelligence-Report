# AWS T-Pot Honeypot Threat Intelligence Report

## Executive Summary

This project documents a cloud-hosted threat intelligence lab built with T-Pot
CE on AWS EC2 to collect and analyze real-world attacker behavior targeting
exposed internet-facing services.

The deployment captured automated scanning, credential brute-force attempts,
suspicious HTTP probing, malware upload activity, and post-compromise command
execution attempts. Telemetry was analyzed in Elastic/Kibana, enriched using
GeoIP data, and cross-referenced with VirusTotal to validate captured malware
samples.

The goal was not simply to deploy a honeypot. The goal was to build a realistic
threat intelligence workflow that turns raw attacker telemetry into actionable
security findings.

This report demonstrates:

- Cloud-based honeypot deployment
- Real attacker telemetry collection
- Elastic/Kibana threat hunting
- Cowrie SSH/Telnet session analysis
- Malware capture and reputation review
- Hash extraction and malware validation
- IOC development
- GeoIP analysis
- Defensive recommendations for internet-facing infrastructure

## Project Status

| Category | Technology |
| --- | --- |
| Platform | AWS EC2 |
| Honeypot | T-Pot CE |
| SIEM | Elastic / Kibana |
| Malware reputation | VirusTotal |

## Lab Objective

The lab was designed to answer the following security questions:

1. What attacks do internet-exposed systems receive shortly after deployment?
2. What usernames and passwords are attackers commonly spraying?
3. What commands are executed after successful honeypot authentication?
4. What malware are attackers attempting to upload or execute?
5. Can captured hashes be validated against external intelligence sources?
6. What infrastructure patterns appear across attacking IP addresses?
7. How can the telemetry be converted into defensive recommendations?

## Architecture

```text
Internet
   |
   v
AWS EC2 Instance
   |
   v
T-Pot CE Multi-Honeypot Platform
   |
   +-- Cowrie: SSH/Telnet brute force, commands, and file uploads
   +-- Dionaea: exploit delivery and malware collection
   +-- Suricata: network IDS telemetry and alerting
   +-- Honeytrap: generic TCP/UDP attack collection
   +-- Additional protocol-specific decoys
   |
   v
Elastic / Kibana
   |
   +-- Threat hunting
   +-- Hash and IOC extraction
   +-- Credential analysis
   +-- GeoIP analysis
   |
   v
VirusTotal / External Reputation Analysis
   |
   v
Threat Intelligence Report
```

![AWS honeypot dashboard](screenshots/Aws%20honeypot.jpg)

![AWS honeypot event data](screenshots/AWS%20honeypot%20data.jpg)

## Technologies Used

| Category | Technology |
| --- | --- |
| Cloud provider | AWS EC2 |
| Honeypot platform | T-Pot CE |
| Honeypot sensors | Cowrie, Dionaea, Suricata, Honeytrap, and others |
| Log analysis | Elastic / Kibana |
| Malware reputation | VirusTotal |
| Data enrichment | GeoIP metadata |
| Threat intelligence outputs | Hashes, IPs, URLs, credentials, and commands |
| Reporting | Markdown, screenshots, and threat intelligence report |

## Key Findings

### 1. Exposed Services Were Rapidly Discovered

After the honeypot was exposed to the internet, it began receiving unsolicited
traffic from global sources. Observed activity included SSH and Telnet
brute-force attempts, web probing, metadata endpoint probing, suspicious shell
commands, malware upload attempts, and miner-related payloads.

This reinforces how quickly internet-facing infrastructure is discovered and
targeted by automated scanning infrastructure.

![Destination ports targeted on the honeypot](screenshots/destination%20port%20for%20honeypot.jpg)

### 2. Credential Attacks Targeted Common Usernames and Weak Passwords

Cowrie captured repeated login attempts using common default, service, and weak
credential patterns.

Observed usernames included `anonymous`, `root`, `sa`, `deploy`, `webuser`,
`ftpuser`, `deployer`, `yealink`, and `admin123`.

Observed passwords included `anonymous@`, `anonymous`, `deploy123`, `webuser`,
`Aa@123456`, `123`, `123456`, `yealink`, and `admin123`.

![Attempted usernames](screenshots/usernames.jpg)

![Attempted passwords](screenshots/passwords.jpg)

![Successful Cowrie login event](screenshots/Cowrie%20login%20success.jpg)

### 3. Post-Authentication Command Activity Was Captured

Cowrie captured command input associated with attacker activity after
successful interaction with the SSH/Telnet honeypot. The commands indicate
attempts to identify the operating system, inspect running processes, stage
executables, install miner payloads, launch packages, and remove temporary
artifacts.

![Captured honeypot command input](screenshots/input%20honeypot.jpg)

### 4. Suspicious Cloud Metadata Probing Was Observed

HTTP telemetry showed attempts to access metadata-style endpoints associated
with cloud credential discovery, including:

```text
/latest/meta-data/identity-credentials/ec2/security-credentials/ec2-instance
/latest/meta-data/iam/security-credentials/
/metadata/instance?api-version=2017-04-02
/computeMetadata/v1/instance/id
/computeMetadata/v1/instance/machine-type
```

This behavior is significant because cloud metadata endpoint abuse can expose
temporary credentials when systems are misconfigured or IMDS protections are
weak.

![Suspicious HTTP URLs](screenshots/http%20url.jpg)

## Elastic / Kibana Threat Hunting

Elastic/Kibana was used to search T-Pot log indices and identify events
containing malware hashes, attacker commands, usernames, passwords, source IPs,
and suspicious URLs.

### Query Development

![Elastic query development](screenshots/query.jpg)

![Elastic query results](screenshots/query2.jpg)

![Elastic query results](screenshots/query3.jpg)

![Elastic query results](screenshots/query4.jpg)

### Selected Fields Reviewed

The investigation focused on fields such as:

```text
src_ip, src_port, dest_ip, DestPort, geoip.country_name, geoip.location,
type, eventid, protocol, alert.signature, alert.category, alert.severity,
username, password, input, session, duration, http.url, payload, filename,
request_method, request_uri, @timestamp, shasum, files.md5, fileinfo.md5
```

![Useful Elastic fields](screenshots/AWS%20Honeypot%20usefull%20fields.jpg)

![Updated selected fields](screenshots/updated%20selected%20fields.jpg)

### GeoIP and Source IP Analysis

Attacker source IPs were reviewed using GeoIP enrichment inside Elastic.
Analysis focused on top source IPs, source countries, hosting infrastructure,
repeated infrastructure patterns, and possible botnet activity.

The dataset showed globally distributed scanning and attack traffic, with a
heavy concentration from cloud, VPS, hosting, and compromised infrastructure.

![Top source IP addresses](screenshots/src%20ip%27s.jpg)

![GeoIP results](screenshots/Geo%20IP%27s.jpg)

## Malware Analysis

Multiple malware artifacts were captured through honeypot telemetry and reviewed
using VirusTotal. Observed themes included Linux shell downloaders, ELF miners,
Android APK miners, trojan-family payloads, dropper behavior, self-deletion,
and miner installation attempts.

![Searching for malware with browser developer tools](screenshots/Dev%20Tools%20searching%20for%20malware.jpg)

![File MD5 hash results](screenshots/files.md5%20hash.jpg)

### VirusTotal Findings

![VirusTotal malware analysis sample 1](screenshots/Malware%201.jpg)

![VirusTotal malware analysis sample 2](screenshots/Malware%202.jpg)

![VirusTotal malware analysis sample 3](screenshots/malware%203.jpg)

![VirusTotal malware analysis sample 4](screenshots/Malware%204.jpg)

![VirusTotal malware analysis sample 5](screenshots/malware%205.jpg)

![VirusTotal malware analysis sample 6](screenshots/malware6.jpg)

![VirusTotal malware analysis sample 7](screenshots/malware%207.jpg)

## Indicators of Compromise

### Malware Hashes

```text
14599c8078954c4255076b866a6e0c302bf9e643875a77e1c4d315f3905d65bc
25b72e5d0b32b3758d8fb1e3ccdd5401a274caf5f56d5ec06da3a77cb16cd09f
d7188b8c575367e10ea8b36ec7cca067ef6ce6d26ffa8c74b3faa0b14ebb8ff0
76ae6d577ba96b1c3a1de8b21c32a9faf6040f7e78d98269e0469d896c29dc64
0d3c687ffc30e185b836b99bd07fa2b0d460a090626f6bbbd40a95b98ea70257
26e72314a3c85dcd726ce1119d35279cb252d296cbe95504addd948ad32da9cc
```

### Credential Indicators

```text
Usernames: anonymous, root, sa, deploy, webuser, ftpuser, deployer, yealink, admin123
Passwords: anonymous@, anonymous, deploy123, webuser, Aa@123456, 123, 123456, yealink, admin123
```

## Defensive Recommendations

| Priority | Recommendation | Rationale |
| --- | --- | --- |
| Critical | Disable password-based SSH authentication | Prevents brute-force and credential-stuffing compromise |
| Critical | Restrict SSH access to VPN or trusted IP ranges | Removes SSH from internet-wide scanning exposure |
| Critical | Block SMB from the public internet | Prevents common exploit delivery and malware propagation |
| High | Enforce IMDSv2 and cloud metadata protections | Reduces metadata credential theft risk |
| High | Monitor metadata endpoint access from workloads | Detects suspicious cloud credential discovery |
| High | Ingest honeypot IOCs into SIEM and EDR tooling | Operationalizes threat intelligence |
| Medium | Enrich source IPs with ASN and reputation data | Helps identify attacker infrastructure |
| Medium | Use GuardDuty or equivalent cloud-native detections | Adds independent AWS activity detection |
| Medium | Maintain malware hash blocklists | Enables detection across security controls |
| Medium | Review default credentials across exposed services | Reduces commodity botnet exposure |

## MITRE ATT&CK Mapping

| Observed Behavior | ATT&CK Technique |
| --- | --- |
| SSH brute-force attempts | T1110 - Brute Force |
| Use of default or weak credentials | T1078 - Valid Accounts |
| System discovery commands | T1082 - System Information Discovery |
| Process discovery | T1057 - Process Discovery |
| File and directory cleanup | T1070 - Indicator Removal |
| Downloading payloads with shell utilities | T1105 - Ingress Tool Transfer |
| Miner execution attempts | T1496 - Resource Hijacking |
| Cloud metadata probing | T1552 - Unsecured Credentials |

## Skills Demonstrated

- AWS cloud security and T-Pot CE operations
- Linux administration and honeypot deployment
- Elastic/Kibana threat hunting
- Malware hash extraction and VirusTotal analysis
- IOC development and attacker behavior reconstruction
- SSH brute-force and cloud metadata abuse detection
- GeoIP analysis and security reporting
- Defensive control recommendations

## Safety Notice

This repository does not contain malware binaries. It includes only sanitized
screenshots, malware hashes, analysis notes, and defensive recommendations.
Captured malware samples should remain isolated in restricted storage and
should never be uploaded directly to GitHub.

## Limitations

- Source IP geolocation may not represent the true attacker location.
- VPS, proxy, and compromised hosts may obscure attribution.
- VirusTotal detections may vary over time.
- Honeypot data is biased toward exposed services and sensor configuration.
- Malware samples were validated through reputation and static indicators, not
  executed in this repository.

## Future Improvements

- Export IOCs in STIX 2.1 format
- Add Sigma and Suricata rules for observed behaviors
- Automate IOC extraction from Elastic
- Build dashboards for ASNs, countries, credentials, and malware families
- Add automated IOC-format validation
- Map additional observed activity to MITRE ATT&CK techniques

## Deployment Guide

See the [AWS honeypot deployment and monitoring guide](docs/deployment-guide.md)
for implementation details.

## Investigation Guides

- [Elastic threat-hunting queries](docs/elastic-queries.md)
- [Safe malware-analysis workflow](docs/malware-analysis.md)

## Summary

This lab demonstrates an end-to-end threat intelligence workflow using a
cloud-hosted honeypot environment:

```text
Honeypot telemetry
   -> Elastic/Kibana threat hunting
   -> Hash and IOC extraction
   -> VirusTotal validation
   -> Attacker behavior reconstruction
   -> Defensive recommendations
```

Internet-exposed systems are rapidly discovered and targeted by automated
infrastructure. By collecting and analyzing honeypot telemetry, defenders can
identify common attack patterns, validate malware indicators, enrich detection
logic, and improve the security posture of production environments.
