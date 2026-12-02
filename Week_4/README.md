# Web Application Penetration Testing

**Networkwalks – Week 4 Pentest Project**

## Project Overview

This project involved an educational web application security assessment of **Mediroza General Hospital** as part of the Networkwalks Week 4 Pentest Project.

The assessment focused on identifying authentication weaknesses, SQL injection, insecure document protection, sensitive metadata exposure, and publicly accessible database backups.

The objective was to understand common web application vulnerabilities, analyse security risks, document findings, and recommend appropriate remediation measures.

## Project Details

| Detail | Information |
|---|---|
| Project | Web Application Penetration Testing |
| Organisation | Networkwalks |
| Week | Week 4 |
| Batch | B084B |
| Submitted By | Malini S |
| Target | `https://medirozahospital.com` |
| Assessment Type | Educational Security Assessment |

## Objectives

- Identify common web application vulnerabilities.
- Evaluate authentication and access control weaknesses.
- Understand SQL injection risks.
- Analyse PDF encryption and password security.
- Inspect document metadata for sensitive information.
- Identify exposed directories and database backups.
- Prepare a professional vulnerability assessment report.

## Methodology

The assessment followed these phases:

1. Reconnaissance
2. Authentication Testing
3. SQL Injection Testing
4. PDF Password Analysis
5. Metadata Inspection
6. Backup Exposure Analysis
7. Database Information Review
8. Vulnerability Reporting

## Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Security testing environment |
| curl | HTTP request analysis |
| wget | File retrieval |
| John the Ripper | Password security analysis |
| qpdf | PDF encryption analysis |
| ExifTool | Metadata inspection |
| Enscript | Document conversion |
| ps2pdf | PDF generation |

## Vulnerabilities Identified

A total of **7 security findings** were documented.

| No. | Vulnerability | Severity |
|---:|---|---|
| 1 | Username Enumeration | Medium |
| 2 | SQL Injection Login Bypass | Critical |
| 3 | Encrypted PDF Exposure | High |
| 4 | Weak PDF Passwords | High |
| 5 | Sensitive PDF Metadata | Medium |
| 6 | Forgotten Backup Directory | Critical |
| 7 | Database Information Exposure | Critical |

## Risk Summary

| Severity | Findings |
|---|---:|
| Critical | 3 |
| High | 2 |
| Medium | 2 |
| **Total** | **7** |

## Database Analysis

The exercise database backup, `mediroza_db_backup_2019.sql`, contained the following tables:

| Table | Records | Information |
|---|---:|---|
| staff | 30 | Job title, department and salary |
| shareholders | 10 | Share percentage and share class |

Sensitive personal identifiers and contact information were excluded from the assessment report.

## Key Recommendations

- Implement prepared statements to prevent SQL injection.
- Use generic login error messages to prevent username enumeration.
- Remove publicly accessible database backups.
- Disable directory listing.
- Enforce server-side document access controls.
- Improve PDF password protection.
- Remove sensitive metadata from distributed documents.

## Learning Outcomes

Through this project, I gained practical exposure to:

- Web application reconnaissance.
- Authentication security testing.
- SQL injection concepts.
- PDF encryption and password analysis.
- Metadata investigation.
- Database backup exposure risks.
- Vulnerability classification and severity assessment.
- Security reporting and remediation recommendations.

## Project Deliverable

**Web Application Penetration Testing Report**

The final report documents the assessment scope, methodology, tools, vulnerability findings, supporting evidence, database analysis, overall risk assessment, and remediation recommendations.

## Disclaimer

This project was conducted for educational and cybersecurity training purposes as part of the Networkwalks internship.

All testing and findings are documented within the scope of the assigned exercise and supplied learning materials. This repository does not contain patient records, employee personal information, credentials, or confidential database contents.

No unauthorised access or testing outside the authorised educational scope is intended.

## Author

**Malini S**

Cybersecurity Student | Aspiring Cybersecurity Analyst
****
