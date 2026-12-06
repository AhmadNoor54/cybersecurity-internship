# WEB APPLICATION PENETRATION TESTING REPORT

## Basic Information

| Field | Details |
|---|---|
| Prepared By | Ahmad Noor |
| Program/Batch | B084-Networkwalks |
| Date | 3 December 2026 |
| Target Organization | Mediroza Hospital (Networkwalks) |

## Risk Analysis

| # | Vulnerability | Location | Risk Level |
|---|---|---|---|
| 1 | Username Enumeration on Login Page | `patient/login.php` | Medium |
| 2 | SQL Injection Login Bypass | `patient/login.php` | Critical |
| 3 | Encrypted PDFs Accessible After Login Bypass | `patient/reports/` | High |
| 4 | Weak PDF Passwords Crackable Using a Wordlist | `patient_report_*.pdf` | High |
| 5 | Sensitive Metadata Exposed in Patient PDF Files | `patient_report_3.pdf` | Medium |
| 6 | Forgotten Backup Folder with Directory Listing Enabled | `old/` | Critical |
| 7 | Confidential Staff Salaries and Shareholder Data Stored in Plain Text | `old/mediroza_db_backup_2019.sql` | Critical |

## Vulnerability Assessment Evidence

