# AWS Honeypot

An AWS honeypot investigation using Cowrie and Elastic to observe login
attempts, source IPs, targeted ports, submitted URLs, and downloaded malware.

See the [deployment and monitoring guide](docs/deployment-guide.md) for setup
instructions.

## Honeypot Overview

![AWS honeypot dashboard](screenshots/Aws%20honeypot.jpg)

![AWS honeypot event data](screenshots/AWS%20honeypot%20data.jpg)

![Cowrie successful login event](screenshots/Cowrie%20login%20success.jpg)

## Elastic Investigation

### Queries

![Elastic query](screenshots/query.jpg)

![Elastic query 2](screenshots/query2.jpg)

![Elastic query 3](screenshots/query3.jpg)

![Elastic query 4](screenshots/query4.jpg)

### Useful Fields and Findings

| Selected fields | Updated selected fields |
| --- | --- |
| ![Useful Elastic fields](screenshots/AWS%20Honeypot%20usefull%20fields.jpg) | ![Updated selected fields](screenshots/updated%20selected%20fields.jpg) |

| Source IPs | Destination ports |
| --- | --- |
| ![Source IP addresses](screenshots/src%20ip%27s.jpg) | ![Destination ports](screenshots/destination%20port%20for%20honeypot.jpg) |

| Usernames | Passwords |
| --- | --- |
| ![Attempted usernames](screenshots/usernames.jpg) | ![Attempted passwords](screenshots/passwords.jpg) |

| Submitted input | HTTP URLs |
| --- | --- |
| ![Honeypot input](screenshots/input%20honeypot.jpg) | ![HTTP URLs](screenshots/http%20url.jpg) |

![GeoIP results](screenshots/Geo%20IP%27s.jpg)

![File MD5 hashes](screenshots/files.md5%20hash.jpg)

## Malware Analysis

![Searching for malware with browser developer tools](screenshots/Dev%20Tools%20searching%20for%20malware.jpg)

| Sample 1 | Sample 2 |
| --- | --- |
| ![Malware analysis sample 1](screenshots/Malware%201.jpg) | ![Malware analysis sample 2](screenshots/Malware%202.jpg) |

| Sample 3 | Sample 4 |
| --- | --- |
| ![Malware analysis sample 3](screenshots/malware%203.jpg) | ![Malware analysis sample 4](screenshots/Malware%204.jpg) |

| Sample 5 | Sample 6 |
| --- | --- |
| ![Malware analysis sample 5](screenshots/malware%205.jpg) | ![Malware analysis sample 6](screenshots/malware6.jpg) |

![Malware analysis sample 7](screenshots/malware%207.jpg)
