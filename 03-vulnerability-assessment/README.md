# Vulnerability Assessment with Nmap and GVM

## Overview

This project demonstrates a hands-on vulnerability assessment performed using Nmap, the Vulners NSE script, and Greenbone Vulnerability Management (GVM).

The objective was to identify exposed services, discover potential vulnerabilities, analyze CVE references, evaluate their severity, and configure a dedicated vulnerability scanning environment.

## Lab Environment

- **Testing machine:** Kali Linux
- **Target machine:** Ubuntu Linux
- **Target IP:** 10.6.6.23
- **Virtualization:** VMware
- **Network:** Isolated private lab network
- **Tools:** Nmap, Vulners NSE, GVM/OpenVAS

> All security testing was performed within an authorized and controlled virtual lab environment.

## Objectives

- Identify exposed network services and software versions
- Perform operating system fingerprinting
- Discover potential vulnerabilities using Nmap NSE
- Analyze CVE identifiers and CVSS scores
- Prioritize security findings
- Configure a dedicated vulnerability scanning platform

## 1. Service and Version Detection

An initial service enumeration scan was performed against the target machine.

```bash
nmap -sV 10.6.6.23
```

![Service and version detection](images/01-service-detection.png)

The scan identified 15 open TCP ports and several running services.

| Port | Identified Service |
|---|---|
| 25/tcp | Postfix SMTP |
| 53/tcp | ISC BIND |
| 80/tcp | Apache HTTP Server 2.4.52 |
| 389/tcp | OpenLDAP |
| 3000/tcp | Grafana |
| 8080/tcp | Nginx 1.25.5 |
| 8090/tcp | Apache HTTP Server 2.4.52 |
| 9200/tcp | Elasticsearch |

The results provided an initial overview of the target's attack surface and helped identify services requiring further security investigation.

## 2. Operating System Detection

Operating system fingerprinting was performed using Nmap.

```bash
sudo nmap -O 10.6.6.23
```

![Operating system detection](images/02-os-detection.png)

Nmap identified Linux kernel versions 4.15–5.19 among its possible operating system matches.

OS fingerprinting provides additional context for vulnerability assessment, although its results should be treated as estimates rather than definitive identification.

## 3. Vulnerability Identification

The Vulners NSE script was used to correlate detected service versions with publicly documented vulnerabilities.

```bash
nmap -sV -p 80,8080,8090,9200 --script vulners --script-args mincvss=4 10.6.6.23
```

![Nmap vulnerability assessment](images/03-vulnerability-scan.png)

The scan associated Apache HTTP Server 2.4.52 with multiple potential vulnerabilities, including entries with critical CVSS scores.

## 4. CVE Analysis

One vulnerability was selected for further analysis and prioritization.

| Attribute | Details |
|---|---|
| CVE Identifier | CVE-2022-22720 |
| Associated Software | Apache HTTP Server |
| Detected Version | 2.4.52 |
| Vulnerability Type | HTTP Request Smuggling |
| CVSS v3.1 Score | 9.8/10 |
| Severity | Critical |
| Status | Potential vulnerability — requires validation |

Reference: [NIST National Vulnerability Database — CVE-2022-22720](https://nvd.nist.gov/vuln/detail/CVE-2022-22720)

### Security Analysis

This vulnerability is associated with improper handling of HTTP requests, potentially affecting the security of communications between HTTP components.

However, identifying a CVE through service version matching does not automatically confirm that the target is vulnerable.

Distribution-specific security patches and backported fixes must be considered before confirming the finding.

## 5. GVM/OpenVAS Configuration

Greenbone Vulnerability Management was installed and configured to prepare a dedicated vulnerability scanning environment.

The installation was verified using:

```bash
sudo gvm-check-setup
```

![GVM installation verification](images/04-gvm-setup.png)

The setup verification reported that GVM 25.04.0 was correctly installed. A warning regarding the password policy was also identified.

The Greenbone Security Assistant interface was subsequently accessed.

**Assessment status:** GVM installation and initial configuration were completed. A full vulnerability scan report has not yet been generated.

## Key Findings

| Finding | Assessment |
|---|---|
| 15 open TCP ports | Expanded network attack surface |
| Multiple exposed web services | Requires security review |
| Apache-related CVE matches | Requires vulnerability validation |
| CVE-2022-22720 | Critical severity if applicable |
| GVM password policy warning | Configuration hardening required |

## Security Recommendations

- Verify installed package versions and security patch levels.
- Review vendor security advisories before confirming vulnerabilities.
- Apply applicable security updates.
- Disable unnecessary network services.
- Restrict access to management and monitoring interfaces.
- Configure an appropriate password policy for GVM.
- Complete a dedicated vulnerability scan to validate and correlate findings.

## Conclusion

This project demonstrates the transition from network reconnaissance to vulnerability identification and security risk analysis.

The assessment highlights the importance of correlating service information with vulnerability databases, prioritizing findings based on severity, and distinguishing potential vulnerabilities from confirmed security weaknesses.

## Skills Demonstrated

- Network vulnerability assessment
- Nmap Scripting Engine (NSE)
- Service and OS fingerprinting
- CVE research and analysis
- CVSS severity interpretation
- Vulnerability prioritization
- GVM/OpenVAS configuration
- Security remediation recommendations
