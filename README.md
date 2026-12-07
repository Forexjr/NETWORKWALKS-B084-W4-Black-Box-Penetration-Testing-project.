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

This repository documents my **NetworkWalks B084 Week 4 Black-Box Penetration Testing** practical assessment. The exercise covered authentication testing of the simulated Mediroza General Hospital patient portal, PDF password-security analysis, document-metadata review, and a resulting data-exposure assessment.

A SQL injection payload submitted to the simulated patient portal login form bypassed authentication entirely, granting access to the restricted patient portal without a valid password. This access was used to reach three password-protected PDF reports, on which password-hash extraction, dictionary-based password auditing, and PDF decryption were then performed. Metadata inspection of the decrypted PDFs revealed a comment referring to a database backup moved to an `/old/` location. A manual browser check of `/old/` found a directory listing exposing `mediroza_db_backup_2019.sql`, which was retrieved and inspected. The backup contained staff and shareholder information. Sanitized reports for all four project milestones are included in this repository; the original confidential evidence is not.

## Scope and authorization

- **Target:** Mediroza General Hospital — simulated training environment
- **Assessment:** NetworkWalks B084, Week 4 practical assessment
- **Approach:** Black-box application, authentication, document-metadata, and data-exposure assessment
- **Use:** Educational portfolio documentation

The described activity was performed within the authorized practical exercise, as documented in the NetworkWalks Academy project brief (Batch B084, Week 4 — Black-Box Penetration Testing). This report does not grant permission to test any other system.

## Assessment workflow

The steps below are listed in the order they actually occurred during the exercise.

1. **Login security testing** — Submitted a SQL injection payload (`admin'--`) to the simulated patient portal login form, which bypassed authentication and granted access to the restricted patient portal without a valid password.
2. **PDF password-hash extraction** — Identified three password-protected PDF reports in the patient portal and extracted their password hashes with the NetworkWalks Hash Calculator. Hash values are not published.
3. **Dictionary auditing: first two PDFs** — Used the NetworkWalks Password Cracker and its built-in 100-entry dictionary; both passwords were recovered during the exercise.
4. **Dictionary auditing: third PDF** — The built-in dictionary did not find a match. John the Ripper on Kali Linux, using the RockYou wordlist, recovered the third password.
5. **PDF decryption** — Used QPDF to decrypt all three PDFs with the recovered passwords.
6. **PDF metadata inspection** — Used ExifTool on the decrypted PDFs to identify internal document metadata, including a comment referring to a database-backup location.
7. **Manual browser inspection** — Visited the `/old/` path after finding the location clue in PDF metadata; the server displayed an `Index of /old/` directory listing that exposed `mediroza_db_backup_2019.sql`.
8. **Data-exposure assessment** — Downloaded and inspected the SQL backup. Its structure contained a staff table and a shareholders table, both with confidential information. Raw records are not published.

## Tools and techniques

| Tool or technique | Use in the assessment |
|---|---|
| Kali Linux | Assessment environment |
| Firefox | Access to the simulated web application |
| SQL injection testing | Authentication assessment of the login form; payload structure described, not published as an exploit guide |
| NetworkWalks Hash Calculator | PDF password-hash extraction |
| NetworkWalks Password Cracker | Dictionary audit of the first two PDFs using its built-in 100-entry dictionary |
| John the Ripper | Dictionary audit of the third PDF |
| RockYou wordlist | Dictionary used with John the Ripper |
| QPDF | Decryption of the three PDFs during the exercise |
| ExifTool | PDF metadata inspection, performed on the decrypted PDFs |
| Manual browser inspection | `/old/` directory index exposed `mediroza_db_backup_2019.sql` |

## Outcomes

| Activity | Reported outcome |
|---|---|
| Simulated portal login testing | SQL injection authentication bypass confirmed |
| Password-protected PDFs assessed | 3 |
| PDF password hashes extracted | 3; values withheld |
| NetworkWalks Password Cracker | 2 passwords recovered |
| John the Ripper with RockYou | 1 password recovered |
| QPDF decryption | Completed for all 3 PDFs during the exercise |
| PDF metadata review | Backup-location clue identified |
| Database backup assessment | Web-accessible SQL backup retrieved and inspected |
| Data contained in backup | Staff table (30 records) and shareholders table (10 records) confirmed; confidential values withheld |

These are outcomes reported from the practical exercise, not a claim that the same results apply to other systems or documents. The backup was listed under the `/old/` directory on the target server; the full URL is withheld from this public report. The discovery method was manual browser inspection of `/old/`, not a directory-enumeration utility.

## Security observations and recommendations

### SQL injection and authentication

**Observation:** A SQL injection payload (`admin'--`) submitted to the login form of the simulated application bypassed authentication, granting access to the patient portal without a valid password.

**Recommendations:**
- Use parameterized queries or prepared statements for database access.
- Apply server-side input validation and safe error handling.
- Enforce appropriate authentication controls and least-privilege database permissions.
- Include security testing in the application development and maintenance lifecycle.

### PDF password security

**Observation:** Dictionary-based auditing recovered passwords for all three assessed PDFs in this exercise. This indicates that the tested passwords were present in the dictionaries used; it does not, by itself, establish a general weakness in the PDF encryption implementation.

**Recommendations:**
- Use long, unique, randomly generated passwords for protected documents.
- Avoid common or predictable passwords and do not reuse passwords.
- Limit access to sensitive documents and protect them in storage and transit.
- Assess document protection against the organization's security requirements.

### PDF metadata disclosure

**Observation:** PDF metadata, reviewed after decryption, disclosed internal application details and an operational comment referring to a backup location.

**Recommendations:**
- Sanitize document metadata before external distribution.
- Remove internal usernames, comments, paths, and unnecessary software details.
- Review metadata generated by document and reporting systems.

### Sensitive database backup exposure

**Observation:** A clue in PDF metadata led to a manual browser visit to `/old/`, where the directory index exposed `mediroza_db_backup_2019.sql`; the file was retrieved for assessment. The supplied SQL dump contained a staff table (30 records) with confidential personal, employment, and salary information, and a shareholders table (10 records) with confidential ownership and shareholding information.

**Recommendations:**
- Remove database backups from publicly accessible web directories.
- Store backups in dedicated, access-controlled locations.
- Enforce authentication, authorization, and least-privilege access.
- Encrypt backups at rest and during transfer.
- Disable directory indexing on the web server.
- Review web-server access logs and backup-retention procedures.

See the [Milestone 3 Data Exposure Assessment](reports/milestone-3-data-exposure-assessment.md) for the sanitized finding descriptions, impact analysis, evidence limitations, and remediation priorities.

## Evidence and confidentiality

Only sanitized, non-sensitive supporting material is appropriate for this public repository. **No confidential evidence is published here.** Original screenshots, patient or employee information, SQL backups, PDF files or contents, recovered passwords, password hashes, credentials, and other sensitive assessment artifacts must remain private and out of Git history.

`evidence/public/` contains a set of redacted, cleared screenshots from the PDF password-auditing process (Milestone 2), with recovered passwords and full PDF hashes blacked out before publication. See [`evidence/public/README.md`](evidence/public/README.md) for the full list and what each one shows.

See [`evidence/README.md`](evidence/README.md) for the public evidence policy and the safe directory layout. The `evidence/private/` path is excluded by `.gitignore` as a precaution; do not put confidential assessment files into this repository, even if ignored.

## Milestone 1 — Initial Access

**Status:** Sanitized report added; pending instructor review and approval.

Documents the SQL injection authentication bypass that granted access to the restricted patient portal, with a full step-by-step evidence trail from the initial username-enumeration baseline through to confirmed access to the three password-protected PDF reports.

[Read the Milestone 1 Initial Access report](reports/milestone-1-initial-access.md).

## Milestone 2 — Data Extraction

**Status:** Sanitized report added; pending instructor review and approval.

Documents the password-hash extraction and cracking process for all three retrieved PDFs, with a per-file evidence table showing which method succeeded for each (built-in dictionary vs. John the Ripper with RockYou) and confirming successful decryption of all three.

[Read the Milestone 2 Data Extraction report](reports/milestone-2-data-extraction.md).

## Milestone 3 — Data Exposure Assessment

**Status:** Sanitized report added; pending instructor review and approval.

The report documents the exposed database backup and PDF metadata observations, including a step-by-step evidence trail from the metadata clue through to the confirmed backup contents, without reproducing confidential records. The original SQL backup, source PDFs, and any unredacted screenshots remain private and are not part of this repository.

[Read the Milestone 3 Data Exposure Assessment](reports/milestone-3-data-exposure-assessment.md).

## Milestone 4 — Final Penetration Testing Report

**Status:** Complete — sanitized report added; pending instructor review and approval.

The final assessment report consolidates all authorized testing activities across Milestones 1–3, with methodology, findings, proof of exploitation, risk ratings, and remediation recommendations for each. The private instructor submission contains any detailed evidence required for assessment, using the authorized private submission channel.

[Read the Milestone 4 Penetration Testing Report](reports/milestone-4-penetration-testing-report.md).

## Repository structure

```text
.
├── README.md
├── .gitignore
├── reports/
│   ├── milestone-1-initial-access.md
│   ├── milestone-2-data-extraction.md
│   ├── milestone-3-data-exposure-assessment.md
│   └── milestone-4-penetration-testing-report.md
└── evidence/
    ├── README.md
    └── public/
        ├── README.md
        ├── pdf1_hash.png
        ├── pdf1_crack.png
        ├── pdf1_cracked.png
        ├── pdf_1.png
        ├── pdf2_hash.png
        ├── pdf2_crack.png
        ├── pdf2_cracked.png
        ├── pdf2.png
        ├── pdf3_crack.png
        ├── pdf3_denied.png
        ├── JTP.png
        └── pdf3.png
```

## Skills demonstrated

- Black-box security assessment in an authorized simulated environment
- Authentication testing and SQL injection risk identification
- PDF password-hash extraction and dictionary auditing
- Use of NetworkWalks assessment tools, John the Ripper, Kali Linux, and QPDF
- PDF metadata inspection with ExifTool
- Manual discovery of exposed directory listings and sensitive files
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
