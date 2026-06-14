# Executive Summary

## Overview

This report documents a cloud-hosted threat intelligence lab built with **T-Pot CE** on **AWS EC2** to collect, analyze, and operationalize real-world attacker telemetry.

The honeypot environment exposed multiple decoy services to the public internet, including SSH, Telnet, HTTP, SMB, FTP, and other common attack surfaces. Telemetry was collected through T-Pot sensors such as **Cowrie**, **Dionaea**, **Suricata**, and **Honeytrap**, then analyzed in **Elastic/Kibana**.

The purpose of this project was to move beyond basic honeypot deployment and demonstrate a complete threat intelligence workflow:

```text
Internet-exposed honeypot
    → attacker telemetry collection
    → Elastic/Kibana analysis
    → malware hash extraction
    → VirusTotal validation
    → IOC development
    → defensive recommendations
