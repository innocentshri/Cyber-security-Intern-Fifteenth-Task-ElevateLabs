# Tak 15 - Vulnerability Assessment & Risk Prioritization

## Objective
The objective of  this task is to identify system vulnerabilities, analyze their severity using CVE and CVSS scoring, classify risks based on impact, and prioritize remediation actions.

---

## Tools Used
- Nessus Essentials
- OpenVAS
- CVE Database
- CVSS Scoring System

---

## What is Vulnerability Assessment?
Vulnerability assessment is the process of identifying, analyzing, and evaluation secuity weakness in systems, networks or applications.

It helps organizations fix security issues before attackers exploit them.

---

## Assessment Methodology 

### 1. Scope Definition 
Defined:
- Target systems
- Network range
- Applications included

Purpose: Ensure focused and authorized scanning.

---

### 2. Scanner Configuration 
Configured: 
- Scan intensity
- Port scanning
- Vulnerability checks
- Credential scanning

Pupose: Accurate vulnerability detection.

---

### 3. Vulnerability Scan Execution 
Ran vulnerabiility scan and monitored:
- Scan progress
- Network response
- System impact

---

### 4. Reviewing Identified Vulnerabilities 
Analyzed:
- Vulnerability name
- Severity level
- Affected systems
- Potential attack impact

---

## CVE and CVSS Mapping 

### What is CVE?
CVE is a unique identifier for publicly known vulnerabilities.

Example:

---

### What is CVSS?
CVSS (Common Vulnerability Scoring System) measures severity from 0 to 10.

| Score Range | Severity |
|---|---|
| 0 – 3.9 | Low |
| 4 – 6.9 | Medium |
| 7 – 8.9 | High |
| 9 – 10 | Critical |

---

## Risk Classification

| Risk Level | Description |
|---|---|
| Critical | Immediate exploitation risk |
| High | Serious security exposure |
| Medium | Needs monitoring |
| Low | Minor risk |

---

## Risk Priority List (Sample)

| Vulnerability | CVE | CVSS | Priority |
|---|---|---|---|
| Remote Code Execution | CVE-XXXX | 9.8 | Critical |
| Authentication Bypass | CVE-XXXX | 8.5 | High |
| Information Disclosure | CVE-XXXX | 6.5 | Medium |
| Misconfiguration | CVE-XXXX | 3.2 | Low |

---

## Risk Prioritization Strategy
Prioritized based on:
- CVSS score
- Exploit availability
- Asset importance
- Exposure level

---

## Remediation Recommendations

| Risk | Action |
|---|---|
| Critical | Immediate patching |
| High | Patch within maintenance window |
| Medium | Monitor and schedule fix |
| Low | Fix in routine update cycle |

---

## Security Benefits
- Prevents exploitation
- Improves system security posture
- Supports compliance
- Helps incident prevention

---

## Ethical Considerations
All assessment activities performed:
- On authorized systems only
- For educational purposes
- Without impacting production systems

---

## Summary
This task improved understanding of:
- Vulnerability assessment workflow
- CVE and CVSS scoring
- Risk classification
- Security prioritization strategies

---

## Final Outcome
Developed ability to analyze vulnerabilities and prioritize remediation effectively.

---

## Sources & References

1. CVE Database  
https://cve.mitre.org/

2. CVSS Official Documentation  
https://www.first.org/cvss/

3. Nessus Documentation  
https://docs.tenable.com/

4. OpenVAS Documentation  
https://www.openvas.org/

5. NIST Vulnerability Management  
https://nvd.nist.gov/

