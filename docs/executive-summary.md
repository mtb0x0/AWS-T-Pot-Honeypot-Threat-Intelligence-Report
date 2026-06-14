# Executive Summary

This project documents a cloud-hosted threat intelligence lab built with **T-Pot CE on AWS EC2** to observe real-world attacker behavior against internet-facing systems. The honeypot environment emulated commonly targeted services including SSH, Telnet, HTTP, SMB, and other exposed protocols.

Telemetry collected from T-Pot sensors such as **Cowrie**, **Dionaea**, and **Suricata** was analyzed in **Elastic/Kibana** to identify attacker source IPs, credential attempts, command activity, suspicious HTTP requests, malware hashes, and payload delivery behavior. Captured malware indicators were validated using **VirusTotal**.

The lab confirmed that internet-exposed systems are rapidly discovered and continuously targeted by automated attacker infrastructure. Observed activity included SSH/Telnet brute-force attempts, weak credential spraying, cloud metadata endpoint probing, malware upload attempts, miner-related payloads, and post-authentication command execution.

Key findings included:

* Repeated brute-force attempts using common usernames such as `root`, `admin`, `anonymous`, `deploy`, and `webuser`.
* Weak password attempts including `123456`, `anonymous`, `admin123`, and service-account style credentials.
* Captured command activity showing system discovery, process checks, payload staging, miner execution attempts, and cleanup behavior.
* Multiple malware hashes confirmed as malicious through VirusTotal, including Linux downloaders, ELF miners, Android APK miners, and trojan-family payloads.
* Suspicious requests targeting cloud metadata paths such as `/latest/meta-data/` and `/computeMetadata/v1/`, indicating possible credential discovery behavior.

The findings demonstrate the risk of exposing administrative services and cloud workloads directly to the internet. A similarly exposed production system could face unauthorized access, malware execution, cryptomining abuse, cloud credential theft, and increased incident response burden.

Recommended defensive actions include disabling password-based SSH authentication, restricting administrative access to VPN or trusted IP ranges, blocking high-risk services from the public internet, enforcing cloud metadata protections such as IMDSv2, monitoring for suspicious download-and-execute command chains, and ingesting high-confidence IOCs into SIEM, EDR, and firewall tooling.

Overall, this project demonstrates how honeypot telemetry can be transformed into actionable threat intelligence through structured analysis, malware validation, IOC extraction, and practical defensive recommendations.
