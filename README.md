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

This repository documents my **NetworkWalks B084 Week 4 Black-Box Penetration Testing** practical assessment. The exercise covered authentication testing of the simulated Mediroza General Hospital patient portal and password-security analysis of three password-protected PDF reports.

The assessment demonstrated an SQL injection login bypass in the training application. The three PDFs were then assessed through hash extraction, dictionary-based password auditing, and decryption. This README summarizes the reported methodology and outcomes without publishing exploit payloads or confidential evidence.

## Scope and authorization

- **Target:** Mediroza General Hospital — simulated training environment
- **Assessment:** NetworkWalks B084, Week 4 practical assessment
- **Approach:** Black-box application and document-security assessment
- **Use:** Educational portfolio documentation

The described activity was performed within the authorized practical exercise. This report does not grant permission to test any other system.

## Assessment workflow

1. **Login security testing** — Examined the simulated patient portal login and demonstrated an SQL injection login bypass during the exercise.
2. **PDF discovery** — Identified three password-protected PDF reports within the exercise scope.
3. **Hash extraction** — Used the NetworkWalks Hash Calculator to extract password hashes from the three PDFs. Hash values are not published.
4. **Dictionary auditing: first two PDFs** — Used NetworkWalks Password Cracker and its built-in 100-entry dictionary; both passwords were recovered during the exercise.
5. **Dictionary auditing: third PDF** — The built-in dictionary did not find a match. John the Ripper on Kali Linux, using the RockYou wordlist, recovered the third password.
6. **PDF decryption** — Used QPDF to decrypt all three PDFs as part of the exercise. The original documents and decrypted files are not included here.

## Tools and techniques

| Tool or technique | Use in the assessment |
|---|---|
| Kali Linux | Assessment environment |
| Firefox | Access to the simulated web application |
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
| Password-protected PDFs assessed | 3 |
| PDF password hashes extracted | 3; values withheld |
| NetworkWalks Password Cracker | 2 passwords recovered |
| John the Ripper with RockYou | 1 password recovered |
| QPDF decryption | Completed for all 3 PDFs during the exercise |

These are outcomes reported from the practical exercise, not a claim that the same results apply to other systems or documents.

## Security observations and recommendations

### SQL injection and authentication

**Observation:** SQL injection was used to demonstrate a login bypass in the simulated application.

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
- Assess document protection against the organization’s security requirements.

## Evidence and confidentiality

Only sanitized, non-sensitive supporting material is appropriate for this public repository. **No confidential evidence is published here.** Original screenshots, patient or employee information, PDF files or contents, recovered passwords, password hashes, credentials, and other sensitive assessment artifacts must remain private and out of Git history.

See [`evidence/README.md`](evidence/README.md) for the public evidence policy and the safe directory layout. The `evidence/private/` path is excluded by `.gitignore` as a precaution; do not put confidential assessment files into this repository, even if ignored.

### Milestone 3 — Data Exposure Assessment

**Status:** Pending final review and instructor approval.

Assessment documentation is being prepared for private instructor review. No confidential database records, personal information, credentials, or sensitive findings are included in this public repository.

Any findings will be published only if the instructor explicitly authorizes their disclosure.

Any findings will be published only if the instructor explicitly authorizes their disclosure.

## Milestone 4 — Final Penetration Testing Report

**Status:** Report preparation and final review.

The final assessment report will consolidate the authorized testing activities, methodology, findings, supporting evidence, risk assessments, and remediation recommendations.

The private instructor submission will contain the detailed evidence required for assessment. Confidential records and sensitive artifacts are excluded from this public repository.

## Repository structure

## Repository structure

```text
.
├── README.md
├── .gitignore
└── evidence/
    ├── README.md
    └── public/
        └── README.md
```

## Skills demonstrated

- Black-box security assessment in an authorized simulated environment
- Web application authentication testing
- SQL injection risk identification
- PDF password-hash extraction and dictionary auditing
- Use of NetworkWalks assessment tools, John the Ripper, Kali Linux, and QPDF
- Sanitized technical reporting and remediation recommendations
- Confidential evidence handling

## Disclaimer

This repository is a sanitized educational portfolio report of the NetworkWalks B084 Week 4 practical assessment. It contains no patient records, employee information, confidential documents, recovered passwords, password hashes, credentials, exploit payloads, or sensitive screenshots.

Security testing must only be performed on systems for which explicit authorization has been granted. Do not use this documentation as authorization to access, test, or disclose information from any third-party system.

---

**Training provider:** NetworkWalks Academy  
**Batch:** B084  
**Assessment:** Week 4 — Black-Box Penetration Testing  
**Target:** Mediroza General Hospital (simulated training environment)

*Learning through practice. Building practical cybersecurity skills.*
