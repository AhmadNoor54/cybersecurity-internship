# WEB APPLICATION PENETRATION TESTING REPORT

## Basic Information

| Field | Details |
|---|---|
| Prepared By | Ahmad Noor |
| Program/Batch | B084-Networkwalks |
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

### 1. Curl Evidence
This screenshot demonstrates the use of the Curl command-line tool to send HTTP requests and inspect the server's response during web application testing.

![Curl Evidence](Curl-Wget/curl.jpeg)

### 2. Invalid Password Testing
This screenshot shows an attempt to log in using an incorrect password. It helps assess how the application handles invalid login credentials and whether its error messages reveal useful information.

![Entering Wrong Password](Patient_portal/wrong_password.jpeg)

### 3. SQL Injection Testing
This screenshot demonstrates SQL injection testing on the login page to check whether user input is properly validated and whether the authentication mechanism is vulnerable to injection attacks.

![SQL Injection Testing](Patient_portal/sql_injection.jpeg)

### 4. Patient Portal Access
This screenshot shows the patient portal interface and documents the application's accessible functionality during the security assessment.

![Patient Portal](Patient_portal/Patient_Portal.jpeg)

### 5. Password Security Testing
This screenshot documents the password security assessment, focusing on evaluating the strength of PDF passwords and their resistance to wordlist-based guessing.

![Password Security Testing](Patient_data/passwords.jpeg)

### 6. ExifTool Metadata Analysis
This screenshot demonstrates the use of ExifTool to inspect metadata embedded in PDF files and identify potentially exposed sensitive information.

![ExifTool Evidence](Curl-Wget/exiftool.jpeg)
