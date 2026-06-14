# IOC Summary

## Overview

This document summarizes the indicators of compromise identified during analysis of the AWS-hosted T-Pot CE honeypot deployment.

Indicators were extracted from honeypot telemetry in Elastic/Kibana and validated where possible using VirusTotal. The IOC categories include malware hashes, suspicious cloud metadata paths, attacker command activity, credential patterns, and source infrastructure observations.

This repository does **not** include malware binaries. Only hashes, paths, commands, and analysis notes are documented.

---

## IOC Categories

| IOC Type              | Source                      |  Confidence | Use Case                                               |
| --------------------- | --------------------------- | ----------: | ------------------------------------------------------ |
| Malware hashes        | Cowrie, Dionaea, VirusTotal |        High | EDR/SIEM hash detection and retrospective search       |
| Suspicious HTTP paths | HTTP telemetry              | Medium/High | WAF, web log detection, SSRF/cloud metadata monitoring |
| Attacker commands     | Cowrie                      |        High | Linux command-line detection and threat hunting        |
| Usernames             | Cowrie                      |      Medium | Credential attack detection                            |
| Passwords             | Cowrie                      |      Medium | Password spraying/default credential detection         |
| Source IPs            | Elastic/Kibana              |  Medium/Low | Short-term blocking, enrichment, and hunting           |
| GeoIP/ASN data        | Elastic/Kibana              |         Low | Trend analysis and infrastructure enrichment           |

---

## Malware Hashes

The following hashes were extracted from honeypot telemetry and reviewed in VirusTotal.

```text
14599c8078954c4255076b866a6e0c302bf9e643875a77e1c4d315f3905d65bc
25b72e5d0b32b3758d8fb1e3ccdd5401a274caf5f56d5ec06da3a77cb16cd09f
d7188b8c575367e10ea8b36ec7cca067ef6ce6d26ffa8c74b3faa0b14ebb8ff0
76ae6d577ba96b1c3a1de8b21c32a9faf6040f7e78d98269e0469d896c29dc64
0d3c687ffc30e185b836b99bd07fa2b0d460a090626f6bbbd40a95b98ea70257
26e72314a3c85dcd726ce1119d35279cb252d296cbe95504addd948ad32da9cc
```

---

## Malware Classification Summary

| Hash                                                               |            File Type | VirusTotal Detection | Classification                  |
| ------------------------------------------------------------------ | -------------------: | -------------------: | ------------------------------- |
| `14599c8078954c4255076b866a6e0c302bf9e643875a77e1c4d315f3905d65bc` |         Shell script |        21/62 vendors | Linux downloader / shell trojan |
| `25b72e5d0b32b3758d8fb1e3ccdd5401a274caf5f56d5ec06da3a77cb16cd09f` |           ELF 64-bit |        38/65 vendors | Linux miner / trojan            |
| `d7188b8c575367e10ea8b36ec7cca067ef6ce6d26ffa8c74b3faa0b14ebb8ff0` |              ELF ARM |        37/65 vendors | Coinminer / ELF malware         |
| `76ae6d577ba96b1c3a1de8b21c32a9faf6040f7e78d98269e0469d896c29dc64` |              ELF ARM |        40/64 vendors | Android/Linux miner dropper     |
| `0d3c687ffc30e185b836b99bd07fa2b0d460a090626f6bbbd40a95b98ea70257` |                  APK |        41/60 vendors | Android coinminer / trojan      |
| `26e72314a3c85dcd726ce1119d35279cb252d296cbe95504addd948ad32da9cc` | Unknown/small binary |        13/59 vendors | Trojan/SAgnt family             |

---

## Suspicious Cloud Metadata Paths

The following metadata-style paths were observed in HTTP telemetry.

```text
/latest/meta-data/identity-credentials/ec2/security-credentials/ec2-instance
/latest/meta-data/iam/security-credentials/
/metadata/instance?api-version=2017-04-02
/computeMetadata/v1/instance/id
/computeMetadata/v1/instance/machine-type
```

### Why These Matter

Cloud metadata endpoints may expose temporary credentials or instance identity information if protections are misconfigured. Attempts to access these paths may indicate cloud credential discovery, SSRF testing, or automated scanning for vulnerable cloud workloads.

### Recommended Detection Use

Monitor web, proxy, WAF, and workload logs for requests containing:

```text
/latest/meta-data/
/latest/meta-data/iam/security-credentials/
/latest/meta-data/identity-credentials/
/metadata/instance
/computeMetadata/v1/
169.254.169.254
```

---

## Credential Indicators

Cowrie captured repeated authentication attempts using common usernames and weak passwords.

### Usernames Observed

```text
anonymous
root
sa
deploy
webuser
ftpuser
deployer
yealink
admin123
```

### Passwords Observed

```text
anonymous@
anonymous
deploy123
webuser
Aa@123456
123
123456
yealink
admin123
```

### Detection Use

These values can be used to detect:

* Default credential attempts
* Password spraying
* Brute-force activity
* Service account targeting
* IoT or appliance credential abuse
* Login attempts against fake or canary accounts

Recommended alerts:

```text
Multiple failed logins from one source IP
Same password attempted across multiple usernames
Login attempts against disabled or fake accounts
Successful login after repeated failures
Use of default credentials such as root/root, admin/admin, admin123, or anonymous
```

---

## Attacker Command Indicators

Cowrie captured command input associated with post-authentication activity.

```bash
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

### Command Interpretation

| Command / Pattern      | Interpretation                                         |                                                                       |
| ---------------------- | ------------------------------------------------------ | --------------------------------------------------------------------- |
| `uname -s -v -n -r -m` | System and architecture discovery                      |                                                                       |
| `ps                    | grep trinity`                                          | Process discovery, likely checking for existing malware/miner process |
| `chmod 0755`           | Preparing payloads for execution                       |                                                                       |
| `/data/local/tmp/`     | Temporary staging directory commonly abused by malware |                                                                       |
| `pm path`              | Android package discovery                              |                                                                       |
| `pm install`           | Android APK installation attempt                       |                                                                       |
| `am start`             | Android application launch attempt                     |                                                                       |
| `rm -f` / `rm -rf`     | Artifact cleanup and evidence removal                  |                                                                       |

### Detection Use

Monitor for suspicious command chains such as:

```text
system discovery + process discovery + chmod + execution from temp directory
wget/curl/tftp + chmod + execution
payload execution from /tmp, /var/tmp, /dev/shm, or /data/local/tmp
miner process checks followed by file cleanup
```

---

## Suspicious Directories and Execution Paths

The following paths are commonly associated with malware staging and execution attempts:

```text
/tmp
/var/tmp
/dev/shm
/data/local/tmp
```

### Detection Use

Alert when binaries, scripts, or unknown executables are launched from temporary directories, especially when preceded by download utilities or permission changes.

---

## Source IP Indicators

Source IPs were observed in Elastic/Kibana using fields such as:

```text
src_ip
geoip.country_name
geoip.asn
geoip.location
```

### Confidence Note

Source IPs should be treated as lower-confidence indicators because attacker infrastructure is often temporary, proxied, cloud-hosted, or compromised.

Source IPs are useful for:

* Short-term blocking
* Rate limiting
* SIEM enrichment
* Threat hunting pivots
* ASN trend analysis
* Correlating repeated activity

Source IPs should **not** be used alone for attribution.

---

## GeoIP and ASN Indicators

GeoIP and ASN enrichment was used to identify infrastructure patterns.

Common infrastructure categories included:

```text
VPS providers
Cloud hosting providers
Residential ISP space
Potential botnet nodes
Proxy or anonymization infrastructure
Compromised hosts
```

### Detection Use

ASN and GeoIP data can help prioritize investigation when combined with:

* High request volume
* Repeated failed logins
* Malware delivery attempts
* Metadata probing
* Known malicious reputation
* Shared SSH fingerprints or repeated command patterns

---

## IOC Confidence Ratings

| Indicator           |  Confidence | Notes                                                        |
| ------------------- | ----------: | ------------------------------------------------------------ |
| Malware hashes      |        High | Validated through VirusTotal detections                      |
| Captured commands   |        High | Directly observed in Cowrie telemetry                        |
| Metadata paths      | Medium/High | Strong signal for cloud credential discovery or SSRF probing |
| Usernames/passwords |      Medium | Useful for detection, but common across many attacks         |
| Source IPs          |  Medium/Low | Useful for short-term defense, weak for attribution          |
| GeoIP country       |         Low | Useful for trends only                                       |
| ASN                 |      Medium | Useful for infrastructure pattern analysis                   |

---

## Recommended IOC Usage

### SIEM

Ingest:

```text
malware hashes
suspicious metadata paths
attacker command patterns
credential spray values
high-confidence attacker IPs
```

Use for:

```text
correlation searches
threat hunting
alert enrichment
brute-force detection
metadata probing detection
malware staging detection
```

### EDR

Use malware hashes and command patterns for:

```text
hash-based searches
retrospective file searches
execution chain detection
temporary directory execution alerts
miner behavior investigation
```

### Firewall / WAF

Use suspicious paths and high-confidence IPs for:

```text
temporary blocks
rate limiting
metadata path blocking
admin path blocking
alert-only monitoring
```

### Cloud Security

Use metadata paths and source process context to detect:

```text
SSRF attempts
unexpected workload metadata access
container metadata abuse
cloud credential discovery
suspicious cloud API activity after metadata access
```

---

## Safety Notice

Do not commit malware binaries to this repository.

Safe to include:

```text
hashes
paths
queries
screenshots
analysis notes
detection logic
defensive recommendations
```

Do not include:

```text
malware samples
private keys
cloud account IDs
production IP addresses
internal hostnames
sensitive logs
credentials
live C2 access details
```

---

## Summary

The IOCs collected from this honeypot provide useful threat intelligence for detection engineering, threat hunting, and defensive hardening.

The highest-confidence indicators are the malware hashes and directly captured attacker commands. Metadata probing paths and credential patterns are valuable for building detections, while source IPs and GeoIP data are best used for enrichment and short-term blocking.

These indicators should be operationalized across SIEM, EDR, firewall, WAF, and cloud security tooling to improve visibility into brute-force attempts, malware staging, miner activity, and cloud credential discovery behavior.
