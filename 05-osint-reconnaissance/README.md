# OSINT and External Attack Surface Discovery

## Overview

This project demonstrates hands-on Open Source Intelligence (OSINT) techniques for gathering and analyzing publicly available information during the reconnaissance phase of a security assessment.

The objective was to explore automated intelligence collection, discover externally visible assets, identify publicly accessible web resources, and understand how exposed information contributes to an organization's attack surface.

## Lab Environment

- **Operating system:** Kali Linux
- **Virtualization:** VMware
- **Context:** Cisco Ethical Hacker training
- **Scope:** Educational reconnaissance exercises

> Target identifiers, personal information, and API credentials have been excluded from the public documentation for privacy and security reasons.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| OSINT Framework | Intelligence source identification |
| WhatsMyName | Username discovery |
| SpiderFoot | Automated OSINT collection |
| BuiltWith | Web technology intelligence |
| Hunter.io | Public contact information discovery |
| Recon-ng | Modular reconnaissance |
| HackerTarget | Host and subdomain discovery |
| Recon-web | Intelligence visualization |

## Objectives

- Understand the role of OSINT in penetration testing
- Explore publicly available intelligence sources
- Perform automated domain reconnaissance
- Configure external intelligence integrations
- Discover hostnames and subdomains
- Organize and visualize reconnaissance results
- Identify publicly accessible web resources
- Evaluate information exposure risks

## 1. OSINT Source Exploration

The OSINT Framework was explored to identify tools and intelligence sources organized by information type.

WhatsMyName was subsequently used to understand how usernames can be associated with publicly accessible online profiles.

This exercise demonstrated the importance of digital footprint awareness and the potential privacy implications of publicly available information.

Username search results have been excluded from this repository to protect personal information.

## 2. Automated Reconnaissance with SpiderFoot

SpiderFoot was used to perform automated information gathering against a domain selected for the training exercise.

The Footprint scan profile was selected to investigate information exposed on the Internet.

![SpiderFoot footprint configuration](images/01-spiderfoot-footprint.png)

The collected information was displayed through the SpiderFoot dashboard.

![SpiderFoot reconnaissance results](images/02-spiderfoot-results.png)

The dashboard presented several intelligence categories, including:

- Domain and hostname information
- DNS records
- HTTP headers
- SSL certificate information
- Domain registration information
- Publicly associated Internet resources

At the time of the screenshot, SpiderFoot reported 142 total data elements and 97 unique elements.

The scan was still running and reported 139 errors. These values therefore represent intermediate results rather than a complete reconnaissance assessment.

**Security relevance:** Automated OSINT collection helps identify externally visible information that may require further investigation or exposure reduction.

## 3. External API Integration

SpiderFoot modules were configured to explore additional intelligence sources.

| Integration | Purpose |
|---|---|
| BuiltWith | Collection of web technology information |
| Hunter.io | Discovery of publicly associated contact information |

This exercise demonstrated how external intelligence services can extend the capabilities of an automated reconnaissance platform.

API credentials and configuration screenshots are intentionally excluded from this repository.

Successful configuration does not necessarily confirm successful data retrieval from every integration.

## 4. Modular Reconnaissance with Recon-ng

Recon-ng was used to organize reconnaissance activities through dedicated workspaces and specialized modules.

A separate workspace was created for the assessment.

```bash
workspaces create test
workspaces list
```

The Recon-ng Marketplace was explored to identify and install relevant reconnaissance modules.

### HackerTarget Host Discovery

The HackerTarget module was selected to collect hostname information.

The reconnaissance results were reviewed using:

```bash
dashboard
show hosts
```

![Recon-ng host discovery results](images/03-recon-ng-host-discovery.png)

The module returned nine host records associated with the domain investigated during the training exercise.

The Bing Domain Web module was also explored and executed as an additional reconnaissance source.

No independent additional host count was established for the Bing module.

**Security relevance:** Hostname and subdomain discovery can reveal externally visible infrastructure and help define the scope of subsequent security assessments.

## 5. Intelligence Visualization with Recon-web

Recon-web was used to review the information stored within the Recon-ng workspace through a graphical interface.

![Recon-web dashboard](images/04-recon-web-dashboard.png)

The dashboard displayed nine discovered host records and organized reconnaissance data into categories such as domains, companies, contacts, netblocks, and vulnerabilities.

This demonstrated the importance of structured intelligence management during a security assessment.

## 6. Web Resource Discovery

The Interesting File Finder module was explored to identify web resources located at predictable paths.

Unlike third-party intelligence lookups, this stage involved direct HTTP requests to the selected training target.

![Web resource discovery](images/05-web-resource-discovery.png)

The observed results included:

| Resource | HTTP Status | Result |
|---|---|---|
| robots.txt | 200 | Resource accessible |
| sitemap.xml | 404 | Resource not found |
| sitemap.xml.gz | 404 | Resource not found |

The presence of robots.txt is not inherently a vulnerability. However, publicly accessible resources may provide additional context about a website's structure.

## Key Results

| Activity | Observed Result |
|---|---|
| OSINT source exploration | Completed |
| SpiderFoot reconnaissance | 97 unique elements at capture time |
| External API configuration | BuiltWith and Hunter.io configured |
| HackerTarget reconnaissance | 9 host records discovered |
| Bing Domain Web | Module executed |
| Recon-web visualization | Workspace results reviewed |
| Web resource discovery | robots.txt identified |

## Security Analysis

Publicly available information can help security professionals understand an organization's external exposure.

Potential security concerns include:

- Unnecessary disclosure of infrastructure information
- Exposure of forgotten or unmanaged subdomains
- Public disclosure of employee contact information
- Technology fingerprinting
- Disclosure of internal application structure

These represent potential risks associated with information exposure, not confirmed vulnerabilities in the investigated targets.

OSINT findings should be validated before being used to support security conclusions.

## Security Recommendations

- Maintain an inventory of externally visible assets.
- Review public DNS records and subdomains regularly.
- Remove unnecessary public exposure of internal information.
- Restrict access to sensitive administrative and diagnostic resources.
- Protect API credentials and rotate exposed secrets.
- Review organizational and employee digital footprints.
- Perform periodic external attack surface assessments.

## Conclusion

This project demonstrates how automated and modular OSINT tools can support the reconnaissance phase of a cybersecurity assessment.

Combining SpiderFoot, Recon-ng, and external intelligence sources provided practical experience in collecting, organizing, and interpreting publicly available information.

The exercise strengthened my understanding of external attack surface discovery, intelligence gathering, and responsible handling of reconnaissance data.

## Skills Demonstrated

- Open Source Intelligence (OSINT)
- External attack surface discovery
- Automated reconnaissance
- Host and subdomain enumeration
- API integration
- Intelligence collection and visualization
- Information exposure analysis
- Responsible security documentation
