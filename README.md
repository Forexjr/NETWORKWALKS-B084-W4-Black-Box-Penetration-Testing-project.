# NetworkWalks B084 · Week 4

## Black-Box Penetration Testing Assessment

**Web application security assessment and PDF password-security analysis**

![Assessment](https://img.shields.io/badge/Assessment-Black--Box%20Penetration%20Testing-8A2BE2)
![Training](https://img.shields.io/badge/Training-NetworkWalks%20Academy-orange)
![Batch](https://img.shields.io/badge/Batch-B084-blue)
![Environment](https://img.shields.io/badge/Environment-Simulated-success)
![Evidence](https://img.shields.io/badge/Public%20evidence-Sanitized-lightgrey)

> Sanitized portfolio documentation of an authorized practical assessment in a simulated hospital environment. Confidential source material and sensitive evidence are intentionally not included.

## Overview

This repository documents my **NetworkWalks B084 Week 4 Black-Box Penetration Testing** practical assessment. The exercise covered authentication testing of the simulated Mediroza General Hospital patient portal, reconnaissance and data-exposure assessment, and password-security analysis of three password-protected PDF reports.

The assessment demonstrated an SQL injection login bypass in the training application. The document-security work included password-hash extraction, dictionary-based password auditing, and PDF decryption. During the data-exposure assessment, reconnaissance and PDF metadata analysis led to a manual browser check of the `/old/` path, where the web server displayed an `Index of /old/` listing that exposed `mediroza_db_backup_2019.sql`. The retrieved SQL backup contained staff and shareholder information. A sanitized Milestone 3 report is included in this repository; the original confidential evidence is not.

## Scope and authorization

- **Target:** Mediroza General Hospital — simulated training environment
- **Assessment:** NetworkWalks B084, Week 4 practical assessment
- **Approach:** Black-box application, reconnaissance, document-metadata, and data-exposure assessment
- **Use:** Educational portfolio documentation

The described activity was performed within the authorized practical exercise. This report does not grant permission to test any other system.

## Assessment workflow

1. **Login security testing** — Examined the simulated patient portal login and demonstrated an SQL injection login bypass during the exercise.
2. **Web reconnaissance** — Retrieved the site's `robots.txt` file and reviewed the listed paths as reconnaissance information, not as proof of access.
3. **PDF metadata inspection** — Used ExifTool to identify internal document metadata and a comment referring to a database-backup location.
4. **Manual browser inspection** — Visited the `/old/` path after finding the location clue in PDF metadata; the server displayed an `Index of /old/` directory listing that exposed `mediroza_db_backup_2019.sql`.
5. **Data-exposure assessment** — Downloaded and inspected the SQL backup. Its structure contained staff and shareholder tables with confidential information. Raw records are not published.
6. **PDF password assessment** — Identified three password-protected PDF reports and extracted their password hashes. Hash values are not published.
7. **Dictionary auditing: first two PDFs** — Used NetworkWalks Password Cracker and its built-in 100-entry dictionary; both passwords were recovered during the exercise.
8. **Dictionary auditing: third PDF** — The built-in dictionary did not find a match. John the Ripper on Kali Linux, using the RockYou wordlist, recovered the third password.
9. **PDF decryption** — Used QPDF to decrypt all three PDFs as part of the exercise. The original documents and decrypted files are not included here.

## Tools and techniques

| Tool or technique | Use in the assessment |
|---|---|
| Kali Linux | Assessment environment |
| Firefox | Access to the simulated web application |
| `curl` | Retrieval of public reconnaissance information such as `robots.txt` |
| ExifTool | PDF metadata inspection |
| Manual browser inspection | `/old/` directory index exposed `mediroza_db_backup_2019.sql` |
| SQL injection testing | Login security assessment; no payloads are published |
| NetworkWalks Hash Calculator | PDF password-hash extraction |
| NetworkWalks Password Cracker | Dictionary audit of the first two PDFs using its built-in 100-entry dictionary |
| John the Ripper | Dictionary audit of the third PDF |
| RockYou wordlist | Dictionary used with John the Ripper |
| QPDF | Decryption of the three PDFs during the exercise |

## Outcomes

| Activity | Reported outcome |
|---|---|
| Simulated portal login testing | SQL injection login bypass demonstrated |
| Reconnaissance and metadata review | Backup-location clue identified |
| Database backup assessment | Web-accessible SQL backup retrieved and inspected |
| Data contained in backup | Staff and shareholder tables; confidential values withheld |
| Password-protected PDFs assessed | 3 |
| PDF password hashes extracted | 3; values withheld |
| NetworkWalks Password Cracker | 2 passwords recovered |
| John the Ripper with RockYou | 1 password recovered |
| QPDF decryption | Completed for all 3 PDFs during the exercise |

These are outcomes reported from the practical exercise, not a claim that the same results apply to other systems or documents. The exact backup URL should be confirmed against the private evidence before final instructor submission. The discovery method was manual browser inspection of `/old/`, not a directory-enumeration utility.

## Security observations and recommendations

### SQL injection and authentication

**Observation:** SQL injection was used to demonstrate a login bypass in the simulated application.

**Recommendations:**
- Use parameterized queries or prepared statements for database access.
- Apply server-side input validation and safe error handling.
- Enforce appropriate authentication controls and least-privilege database permissions.
- Include security testing in the application development and maintenance lifecycle.

### Sensitive database backup exposure

**Observation:** A clue in PDF metadata led to a manual browser visit to `/old/`, where the directory index exposed `mediroza_db_backup_2019.sql`; the file was retrieved for assessment. The supplied SQL dump contained staff and shareholder tables with confidential personal, employment, salary, and ownership information.

**Recommendations:**
- Remove database backups from publicly accessible web directories.
- Store backups in dedicated, access-controlled locations.
- Enforce authentication, authorization, and least-privilege access.
- Encrypt backups at rest and during transfer.
- Review web-server access logs and backup-retention procedures.

See the [Milestone 3 Data Exposure Assessment](reports/milestone-3-data-exposure-assessment.md) for the sanitized finding descriptions, impact analysis, evidence limitations, and remediation priorities.

### PDF metadata disclosure

**Observation:** PDF metadata disclosed internal application details and an operational comment referring to a backup location.

**Recommendations:**
- Sanitize document metadata before external distribution.
- Remove internal usernames, comments, paths, and unnecessary software details.
- Review metadata generated by document and reporting systems.

### PDF password security

**Observation:** Dictionary-based auditing recovered passwords for all three assessed PDFs in this exercise. This indicates that the tested passwords were present in the dictionaries used; it does not, by itself, establish a general weakness in the PDF encryption implementation.

**Recommendations:**
- Use long, unique, randomly generated passwords for protected documents.
- Avoid common or predictable passwords and do not reuse passwords.
- Limit access to sensitive documents and protect them in storage and transit.
- Assess document protection against the organization’s security requirements.

## Evidence and confidentiality

Only sanitized, non-sensitive supporting material is appropriate for this public repository. **No confidential evidence is published here.** Original screenshots, patient or employee information, SQL backups, PDF files or contents, recovered passwords, password hashes, credentials, and other sensitive assessment artifacts must remain private and out of Git history.

See [`evidence/README.md`](evidence/README.md) for the public evidence policy and the safe directory layout. The `evidence/private/` path is excluded by `.gitignore` as a precaution; do not put confidential assessment files into this repository, even if ignored.

## Milestone 3 — Data Exposure Assessment

**Status:** Sanitized report added; pending instructor review and approval.

The report documents the exposed database backup and PDF metadata observations without reproducing confidential records. The original SQL backup, source PDF, and any unredacted screenshots remain private and are not part of this repository.

[Read the Milestone 3 Data Exposure Assessment](reports/milestone-3-data-exposure-assessment.md).

## Milestone 4 — Final Penetration Testing Report

**Status:** Report preparation and final review.

The final assessment report will consolidate the authorized testing activities, methodology, findings, supporting evidence, risk assessments, and remediation recommendations. The private instructor submission will contain any detailed evidence required for assessment, using the authorized private submission channel.

## Repository structure

```text
.
├── README.md
├── .gitignore
├── reports/
│   └── milestone-3-data-exposure-assessment.md
└── evidence/
    ├── README.md
    └── public/
        └── README.md
```

## Skills demonstrated

- Black-box security assessment in an authorized simulated environment
- Web reconnaissance and interpretation of `robots.txt`
- PDF metadata inspection with ExifTool
- Directory/file enumeration and sensitive-file discovery
- SQL injection risk identification
- PDF password-hash extraction and dictionary auditing
- Use of NetworkWalks assessment tools, John the Ripper, Kali Linux, and QPDF
- Sanitized technical reporting and remediation recommendations
- Confidential evidence handling

## Disclaimer

This repository is a sanitized educational portfolio report of the NetworkWalks B084 Week 4 practical assessment. It contains no patient records, employee information, confidential documents, SQL backups, recovered passwords, password hashes, credentials, exploit payloads, or sensitive screenshots.

Security testing must only be performed on systems for which explicit authorization has been granted. Do not use this documentation as authorization to access, test, or disclose information from any third-party system.

---

**Training provider:** NetworkWalks Academy  
**Batch:** B084  
**Assessment:** Week 4 — Black-Box Penetration Testing  
**Target:** Mediroza General Hospital (simulated training environment)

*Learning through practice. Building practical cybersecurity skills.*
