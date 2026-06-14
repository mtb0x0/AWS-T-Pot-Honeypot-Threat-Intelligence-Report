# AWS Honeypot Deployment and Monitoring Guide

This project documents how to deploy an AWS-based honeypot for detecting and monitoring malicious activity without exposing production systems.

## Disclaimer and Safety

- Use this only for defensive monitoring, research, and education.
- Do not run a honeypot in the same VPC/subnet as production resources.
- Never store sensitive data on the honeypot.
- Follow your local laws and your organization's policy.

## Objective

Deploy an internet-facing decoy host in AWS, capture attacker behavior, centralize logs, and alert on suspicious activity.

## High-Level Architecture

- `AWS Account (separate or isolated security account preferred)`
- `VPC dedicated to honeypot`
- `Public subnet` containing one EC2 honeypot instance
- `Security Group` exposing only decoy ports (for example: `22`, `80`, `443`)
- `CloudWatch Agent` for log shipping
- `CloudWatch Logs` for storage and search
- `SNS` for email/SMS alerts
- Optional:
- `S3 + Athena` for long-term log analytics
- `GuardDuty` for threat intelligence findings
- `AWS WAF` (if you front HTTP decoys with ALB)

## Honeypot Technology Choice

Recommended options:

1. `Cowrie` (SSH/Telnet honeypot) for credential stuffing and shell interaction attempts.
2. `T-Pot` (multi-honeypot platform) if you want broader protocol coverage.

This guide uses `Cowrie` on Ubuntu for a clean and controllable deployment.

## Prerequisites

- AWS account with permissions for: EC2, VPC, IAM, CloudWatch, SNS, S3 (optional), Athena (optional), GuardDuty (optional)
- AWS CLI configured locally (`aws configure`)
- Basic Linux/SSH familiarity
- A dedicated alert email address

## Step 1: Build an Isolated Network

1. Create a new VPC (example CIDR: `10.200.0.0/16`).
2. Create one public subnet (example CIDR: `10.200.1.0/24`).
3. Attach an Internet Gateway and route `0.0.0.0/0` to it.
4. Do **not** peer this VPC with production.

## Step 2: Create Security Controls

### Security Group (honeypot-sg)

Inbound rules (example):

- TCP `22` from `0.0.0.0/0` (decoy SSH)
- TCP `80` from `0.0.0.0/0` (optional web decoy)
- TCP `443` from `0.0.0.0/0` (optional web decoy)

Outbound rules:

- Restrict to required update/log destinations where possible.
- At minimum, allow outbound HTTPS (`443`) for package updates and CloudWatch.

### NACLs

- Keep defaults unless you need additional controls.
- If hardened, ensure return traffic works for your exposed ports.

## Step 3: Launch EC2 Honeypot Host

1. Launch `Ubuntu Server 22.04 LTS` in the honeypot subnet.
2. Instance type: `t3.small` (or `t3.micro` for low-volume testing).
3. Attach `honeypot-sg`.
4. Assign public IPv4.
5. Add 30-50 GB GP3 storage.
6. Use an IAM role with:
- `CloudWatchAgentServerPolicy`
- Optional S3 write policy for log archive

## Step 4: Install and Configure Cowrie

SSH to the instance and run:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git python3-venv python3-pip libssl-dev libffi-dev build-essential authbind

sudo adduser --disabled-password --gecos "" cowrie
sudo su - cowrie

git clone https://github.com/cowrie/cowrie
cd cowrie
python3 -m venv cowrie-env
source cowrie-env/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
cp etc/cowrie.cfg.dist etc/cowrie.cfg
```

Edit `etc/cowrie.cfg`:

- Enable JSON logging.
- Set SSH listen port to `2222` (running as non-root user).

Use `iptables` to redirect external `22 -> 2222`:

```bash
sudo iptables -t nat -A PREROUTING -p tcp --dport 22 -j REDIRECT --to-port 2222
sudo apt install -y iptables-persistent
sudo netfilter-persistent save
```

Start Cowrie:

```bash
cd ~/cowrie
bin/cowrie start
bin/cowrie status
```

## Step 5: Send Logs to CloudWatch

Install CloudWatch Agent:

```bash
sudo apt install -y amazon-cloudwatch-agent
```

Create config file `/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json`:

```json
{
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [
          {
            "file_path": "/home/cowrie/cowrie/var/log/cowrie/cowrie.json",
            "log_group_name": "/honeypot/cowrie/json",
            "log_stream_name": "{instance_id}",
            "timezone": "UTC"
          },
          {
            "file_path": "/home/cowrie/cowrie/var/log/cowrie/cowrie.log",
            "log_group_name": "/honeypot/cowrie/text",
            "log_stream_name": "{instance_id}",
            "timezone": "UTC"
          }
        ]
      }
    }
  }
}
```

Start agent:

```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config -m ec2 \
  -c file:/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json -s
```

## Step 6: Create Alerting

1. Create SNS topic: `honeypot-alerts`.
2. Subscribe email/SMS recipients.
3. In CloudWatch Logs, create metric filters on `/honeypot/cowrie/json`.

Example patterns:

- Failed login bursts
- Successful fake login events
- Command execution events
- New source IPs above threshold

4. Create CloudWatch Alarms from those metrics and target SNS.

## Step 7: Improve Visibility

### Enable VPC Flow Logs

- Send to CloudWatch Logs or S3.
- Useful for detecting scanning and connection patterns.

### Enable GuardDuty

- Activate GuardDuty in the account/region.
- Review findings linked to honeypot ENI/IP activity.

### Optional S3 + Athena Pipeline

- Export/ship logs to S3 with lifecycle policies.
- Query attacker trends over time using Athena.

## Step 8: Hardening the Honeypot Host

- Disable password SSH for admin access; use key-based auth.
- Restrict your real admin SSH source IPs in a separate SG rule if possible.
- Patch regularly (`unattended-upgrades` recommended).
- Do not install internal credentials or private keys.
- Keep IAM role permissions minimal.

## Step 9: Validation Checklist

- Confirm ports 22/80/443 are reachable from internet scans.
- Attempt test SSH login to the honeypot and verify Cowrie logs event.
- Confirm logs appear in CloudWatch within 1-2 minutes.
- Trigger known test pattern and verify SNS alert.

## Step 10: Operations Runbook

Daily:

- Review top source IPs, usernames, passwords attempted, and commands.
- Triage high-volume or targeted behavior.

Weekly:

- Patch host and dependencies.
- Rotate/expire old logs as policy requires.
- Review alert noise and tune filters.

Monthly:

- Rebuild the instance from clean image (recommended).
- Compare trend metrics month-over-month.

## Cost Notes

Main cost drivers:

- EC2 runtime
- CloudWatch log ingestion/storage
- SNS notifications
- S3/Athena scans (if enabled)

Use budgets and cost alerts to prevent drift.

## Incident Response Considerations

- Treat any observed payload as potentially malicious.
- Store forensic logs in immutable storage if required.
- Never pivot from honeypot host into internal networks.
- If compromise is suspected, snapshot volumes, isolate instance, and rebuild.

## Example AWS CLI Snippets

Create SNS topic:

```bash
aws sns create-topic --name honeypot-alerts
```

Enable GuardDuty:

```bash
aws guardduty create-detector --enable
```

Create CloudWatch log group:

```bash
aws logs create-log-group --log-group-name /honeypot/cowrie/json
```

## Future Enhancements

- Add additional protocol honeypots (RDP/SMB/HTTP API decoys).
- Forward logs to a SIEM (Splunk, Elastic, Sentinel).
- Add GeoIP enrichment and automatic blocklists for non-honeypot environments.
- Automate deployment with Terraform/CloudFormation.

## Summary

This setup creates an isolated AWS decoy environment designed to attract and log malicious activity safely. The minimum viable stack is:

- `EC2 + Cowrie`
- `CloudWatch Logs`
- `SNS Alerts`

From there, expand with Flow Logs, GuardDuty, and Athena for deeper threat analysis.
