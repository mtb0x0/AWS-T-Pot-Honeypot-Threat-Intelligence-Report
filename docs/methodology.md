# Methodology

## Overview

This document explains the methodology used to collect, analyze, validate, and report on attacker activity observed in the AWS-hosted T-Pot CE honeypot environment.

The goal of the project was to safely observe real-world attacker behavior against internet-facing decoy services and convert that telemetry into actionable threat intelligence.

---

## Environment

The lab was deployed using **T-Pot CE** on an **AWS EC2** instance.

T-Pot CE provides a multi-honeypot platform that runs several sensors designed to emulate commonly targeted services. These sensors collect attacker telemetry across protocols such as SSH, Telnet, HTTP, SMB, FTP, and other exposed services.

Primary sensors used during analysis included:

| Sensor                   | Purpose                                                                                   |
| ------------------------ | ----------------------------------------------------------------------------------------- |
| Cowrie                   | Captures SSH/Telnet login attempts, commands, sessions, and file upload/download activity |
| Dionaea                  | Captures malware delivery attempts and exploit-based payloads                             |
| Suricata                 | Provides IDS-style network alerting and signature-based detections                        |
| Honeytrap                | Captures generic TCP/UDP probing and attack activity                                      |
| Additional T-Pot sensors | Provide broader protocol coverage and decoy service emulation                             |

---

## Collection Scope

The honeypot was intentionally exposed to the public internet to collect unsolicited attacker activity.

Collected telemetry included:

* Source IP addresses
* Destination ports
* Protocols
* Usernames
* Passwords
* Session IDs
* Command input
* File names
* File hashes
* HTTP URLs
* HTTP request paths
* IDS alerts
* GeoIP data
* ASN data
* Event timestamps

---

## Analysis Platform

Telemetry was analyzed using **Elastic/Kibana** through the T-Pot log indices.

Primary index pattern:

```text id="r9tclv"
logstash-*
```

Elastic/Kibana was used to:

* Search raw honeypot events
* Filter by honeypot type
* Identify events containing file hashes
* Review Cowrie session activity
* Extract attacker commands
* Identify top usernames and passwords
* Review source IPs
* Analyze GeoIP and ASN enrichment
* Identify suspicious HTTP requests
* Pivot from hashes into malware reputation tools

---

## Field Selection

The following fields were reviewed during analysis:

```text id="pebcpd"
src_ip
src_port
dest_ip
DestPort
geoip.country_name
geoip.asn
geoip.location
Type
eventid
protocol
alert.signature
alert.category
alert.severity
tags
username
password
input
session
duration
ttylog
http.url
payload
filename
connection.type
request_method
request_uri
@timestamp
shasum
attack_connection.payload.sha512_hash
attack_connection.payload.md5_hash
files.md5
fileinfo.md5
proxy_connection.payload.md5_hash
```

These fields were selected because they support investigation of attacker infrastructure, credential attacks, command execution, malware delivery, and suspicious HTTP activity.

---

## Investigation Workflow

The analysis followed this workflow:

```text id="vjj6od"
1. Review available fields in Elastic/Kibana.
2. Identify honeypot event types containing attacker activity.
3. Query for authentication attempts, usernames, and passwords.
4. Review Cowrie command input and session data.
5. Search for file upload and download events.
6. Extract malware hashes from honeypot telemetry.
7. Validate hashes using VirusTotal.
8. Review HTTP request paths for suspicious activity.
9. Analyze source IPs using GeoIP and ASN enrichment.
10. Document IOCs and observed behaviors.
11. Convert findings into defensive recommendations.
```

---

## Credential Analysis

Cowrie authentication events were reviewed to identify common usernames and passwords attempted by attackers.

The analysis focused on:

* High-frequency usernames
* High-frequency passwords
* Default credential patterns
* Service-account style usernames
* Weak passwords
* Repeated authentication attempts
* Brute-force and password spraying behavior

This data was used to understand what credential patterns attackers commonly target against exposed services.

---

## Command Analysis

Cowrie command input was reviewed to identify post-authentication behavior.

The analysis focused on commands related to:

* System discovery
* Process discovery
* Payload staging
* Permission changes
* Malware execution
* Miner activity
* Cleanup behavior

Observed command examples included:

```bash id="evxp8i"
uname -s -v -n -r -m
ps | grep trinity
chmod 0755 /data/local/tmp/nohup
chmod 0755 /data/local/tmp/trinity
/data/local/tmp/nohup su -c /data/local/tmp/trinity
pm path com.ufo.miner
pm install /data/local/tmp/ufo.apk
am start -n com.ufo.miner/com.example.test.MainActivity
rm -f /data/local/tmp/ufo.apk
rm -rf /data/local/tmp/*
```

These commands were mapped to likely attacker objectives such as reconnaissance, payload execution, miner deployment, and artifact cleanup.

---

## Malware Analysis

Malware-related events were identified by searching for hash fields and file upload/download activity.

Relevant fields included:

```text id="npuk7d"
shasum
sha256
sha512
md5
filename
outfile
url
payload
```

Captured hashes were reviewed using **VirusTotal** to determine:

* Detection ratio
* File type
* Malware family labels
* Vendor classifications
* Associated behaviors
* Related files or URLs where available

Malware binaries were not committed to this repository.

Only safe artifacts were documented, including:

* Hashes
* Detection summaries
* Screenshots
* Analysis notes
* Defensive recommendations

---

## HTTP and Metadata Path Analysis

HTTP telemetry was reviewed to identify suspicious requests and cloud metadata probing.

The analysis focused on requests containing:

```text id="7cu6s6"
/latest/meta-data/
/latest/meta-data/iam/security-credentials/
/latest/meta-data/identity-credentials/
/metadata/instance
/computeMetadata/v1/
169.254.169.254
```

These paths are significant because cloud metadata services can expose temporary credentials or instance identity information if protections are misconfigured.

Metadata probing was treated as a cloud credential discovery behavior and included in the defensive recommendations.

---

## Source IP, GeoIP, and ASN Analysis

Source IPs were reviewed to identify attacker infrastructure patterns.

The analysis used fields such as:

```text id="s29yze"
src_ip
geoip.country_name
geoip.asn
geoip.location
```

The purpose of this analysis was to identify:

* High-volume source IPs
* Country-level trends
* ASN and hosting provider patterns
* VPS or cloud-hosted attacker infrastructure
* Possible proxy, botnet, or compromised host activity

Source IPs were treated as useful for enrichment and short-term blocking, but not as strong attribution evidence.

---

## IOC Development

Indicators of compromise were extracted from the analyzed telemetry.

IOC categories included:

| IOC Type              | Source                       |
| --------------------- | ---------------------------- |
| Malware hashes        | Cowrie, Dionaea, VirusTotal  |
| Suspicious HTTP paths | HTTP telemetry               |
| Attacker commands     | Cowrie                       |
| Usernames             | Cowrie authentication events |
| Passwords             | Cowrie authentication events |
| Source IPs            | Elastic/Kibana               |
| GeoIP and ASN data    | Elastic/Kibana enrichment    |

Each IOC was assigned practical defensive use cases, including SIEM detection, EDR retrospective search, WAF monitoring, firewall enrichment, and cloud security alerting.

---

## Validation Process

Findings were validated through a combination of:

* Direct observation in Elastic/Kibana
* Event field correlation
* Session-level Cowrie review
* Hash extraction from telemetry
* VirusTotal malware reputation checks
* Screenshot evidence
* Cross-checking related fields such as source IP, event ID, timestamp, command input, and hash values

The strongest findings were those supported by both honeypot telemetry and external malware validation.

---

## Reporting Process

The final report was organized into the following sections:

* Executive Summary
* Methodology
* Elastic Queries
* IOC Summary
* Defensive Recommendations
* Screenshots and Evidence

The goal of the reporting structure was to make the project understandable to both technical and non-technical audiences.

The executive summary provides leadership-level findings, while the supporting documents provide technical details, queries, IOCs, and recommended controls.

---

## Safety Considerations

Because honeypots collect malicious activity, the following safety precautions were followed:

* The honeypot was isolated from production systems.
* No production credentials were stored on the honeypot.
* Captured malware binaries were not uploaded to GitHub.
* Only hashes and screenshots were documented.
* Source IPs were treated carefully and not used for definitive attribution.
* Malware was not executed in the repository environment.
* Findings were used only for defensive research and education.

---

## Limitations

This analysis has several limitations:

* Honeypot data represents activity against emulated services, not production compromise.
* Source IP geolocation may not reflect the true attacker location.
* Attackers may use proxies, VPNs, Tor, VPS providers, or compromised systems.
* VirusTotal detection results may change over time.
* Some malware classifications are based on vendor labels and may not be fully precise.
* The dataset is influenced by the honeypot configuration, exposed services, and monitoring period.
* Source IPs should not be used alone for attribution.

---

## Reproducibility

To reproduce this methodology at a high level:

```text id="dv8mr6"
1. Deploy an isolated AWS EC2 instance.
2. Install and configure T-Pot CE.
3. Expose selected honeypot services to the internet.
4. Allow telemetry to collect over a defined monitoring period.
5. Analyze events in Elastic/Kibana.
6. Query for credentials, commands, URLs, hashes, and source IPs.
7. Validate malware hashes with VirusTotal.
8. Document IOCs and observed attacker behavior.
9. Develop defensive recommendations.
10. Publish sanitized findings without malware binaries or sensitive data.
```

---

## Summary

This methodology combines cloud honeypot deployment, Elastic/Kibana threat hunting, malware hash validation, IOC development, and defensive reporting.

The process demonstrates how raw honeypot telemetry can be transformed into practical threat intelligence that supports detection engineering, cloud hardening, incident response readiness, and security awareness.
