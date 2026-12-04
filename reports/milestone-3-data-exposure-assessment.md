# Milestone 3 — Data Exposure Assessment

## Assessment details

- **Programme:** NetworkWalks Academy
- **Batch:** B084
- **Week:** 4
- **Assessment:** Authorized black-box penetration testing
- **Target:** Mediroza General Hospital (simulated training environment)
- **Report status:** Sanitized draft for instructor review
- **Evidence handling:** Original evidence retained privately; no confidential source files are included in this repository.

## 1. Executive summary

During the authorized simulated assessment, reconnaissance and document-metadata analysis provided information that led to the discovery of a database backup in a web-accessible location. The backup was downloaded during the exercise and inspected. Its SQL structure and inserted data showed that it contained staff and shareholder information, including personal, contact, employment, salary, and corporate ownership data.

This demonstrates a sensitive-file exposure in the simulated environment. The exposed backup could allow an unauthenticated visitor who can reach the file to obtain confidential organizational information. The finding is assessed as **High severity, provisional**, pending instructor validation and confirmation of the assessment conditions.

A separate information-disclosure observation was identified in PDF metadata. The metadata contained internal application details and a comment referring to a database backup location. This information helped guide further investigation.

No actual names, contact details, national identifiers, salaries, shareholder identities, passwords, hashes, or original confidential files are reproduced in this public report.

## 2. Scope and authorization

Testing was performed as part of the NetworkWalks B084 Week 4 practical exercise against the simulated Mediroza General Hospital environment.

The report documents only the activities and observations described for that authorized exercise. It is not authorization to test any live or third-party system.

## 3. Methodology and discovery timeline

### 3.1 Public reconnaissance with robots.txt

The assessment retrieved the site's `robots.txt` file using `curl`. The file listed several paths, including an `/old/` path, as disallowed for web crawlers.

**Interpretation:** A robots exclusion entry is public information and is not an access-control mechanism. Its presence does not, by itself, prove that a directory or file is accessible. It can, however, provide useful reconnaissance context.

### 3.2 PDF metadata inspection

ExifTool was used to inspect metadata from a PDF included in the exercise. The metadata disclosed:

- The document's author field contained an internal username.
- The creator field identified the hospital's CMS product and version.
- A document comment referred to a database backup having been moved to an old web location.
- Other metadata described the document's general report type.

The public report intentionally omits the internal username and patient-related document metadata.

**Security significance:** Metadata can unintentionally disclose internal usernames, software details, operational comments, and file-location clues. Such information can assist subsequent reconnaissance.

### 3.3 Manual inspection of the moved-data location

After the PDF metadata comment referred to a database backup moved to an old web location, the assessor manually opened the `/old/` path in a browser to check the moved data. The web server returned an auto-generated directory index titled `Index of /old/`. The listing exposed the file `mediroza_db_backup_2019.sql`, with a displayed last-modified time of `2026-09-04 02:02` and displayed size of `7k`. The listed file was then accessed and downloaded for assessment.

This was a direct manual browser check, not the use of a directory-enumeration utility. The directory index and listed filename establish that directory listing exposed the backup's presence and location. The public report records the path and filename but does not reproduce the backup contents.

### 3.4 Backup inspection

The downloaded SQL backup was inspected to identify its structure and the categories of information it contained.

The backup defined two tables:

| Table | Record count in supplied dump | Data categories |
|---|---:|---|
| Staff | 30 | Employee identity, role, department, contact, national identification, salary, and employment dates |
| Shareholders | 10 | Shareholder identity, ownership percentage, share quantity, and share class |

The original SQL file contains confidential records and is not included in this repository. The record counts and categories above are provided only as a sanitized description of the supplied evidence.

## 4. Findings

### Finding 1 — Directory listing exposed a sensitive database backup

- **Severity:** High (provisional)
- **Status:** Exposure demonstrated in the supplied exercise evidence
- **Affected asset:** Simulated hospital web server, `/old/` directory index, and `mediroza_db_backup_2019.sql`
- **Discovery method:** Reconnaissance, document-metadata review, manual browser inspection of `/old/`, and retrieval of the listed backup

**Description**

The `/old/` directory index exposed the filename `mediroza_db_backup_2019.sql`. The assessor opened the listed file and downloaded it during the authorized exercise. Inspection of the SQL dump confirmed that it contained staff and shareholder tables with confidential personal, employment, salary, and ownership information.

The ability to retrieve the backup through the web server indicates that the file was not adequately protected from web access in the simulated environment.

**Potential impact**

If accessible to an unauthorized party, the backup could result in:

- Disclosure of employee personal and contact information.
- Exposure of national identification information.
- Disclosure of confidential salary and employment details.
- Exposure of shareholder and ownership information.
- Increased risk of identity fraud, targeted social engineering, and organizational or reputational harm.

**Evidence**

The private assessment evidence includes the retrieved SQL backup and the discovery trail. Original records and the raw backup are intentionally excluded from this public repository.

**Recommendations**

1. Remove database backups and other sensitive artifacts from public web roots.
2. Store backups in dedicated storage locations that are not directly web-accessible.
3. Enforce authentication, authorization, and least-privilege access for backup repositories.
4. Disable unnecessary directory indexing and review web-server routing and access rules.
5. Encrypt backups at rest and during transfer, with keys stored separately.
6. Review web-server access logs to determine whether the backup was accessed by other parties.
7. Establish backup retention, secure deletion, and periodic exposure-testing procedures.
8. If exposure occurred outside the controlled exercise, follow the organization's incident-response and privacy-notification procedures.

### Finding 2 — Internal information disclosed through PDF metadata

- **Severity:** Low to Medium (provisional; depends on the sensitivity and exploitability of the disclosed metadata)
- **Status:** Metadata disclosure observed
- **Affected asset:** PDF document metadata in the simulated environment
- **Tool:** ExifTool

**Description**

Inspection of PDF metadata revealed an internal username, CMS product/version information, and a comment describing the location of a database backup. This information was not necessary for an external document recipient and provided useful reconnaissance clues.

**Potential impact**

Metadata disclosure may help an attacker identify internal users, technology in use, document workflows, or sensitive file locations. In this exercise, the backup-location comment helped guide further investigation.

**Recommendations**

1. Remove internal comments, usernames, paths, and unnecessary metadata before publishing or distributing documents.
2. Apply a document sanitization process to exported PDFs.
3. Review metadata generated by reporting systems and content-management applications.
4. Limit public access to internal operational documentation.

## 5. Evidence handling and limitations

- Original SQL backup and source PDF are confidential and are not committed to this repository.
- No personal records, identifiers, contact information, salaries, shareholder identities, credentials, passwords, hashes, or unredacted screenshots are reproduced here.
- The directory index identified the file at `https://medirozahospital.com/old/mediroza_db_backup_2019.sql`. The discovery method was manual browser inspection of `/old/`, where the server displayed a directory index. The displayed last-modified time and size are directory-listing metadata, not proof of when the backup was originally created.
- The existence and contents of the retrieved backup are demonstrated by the supplied assessment evidence. The full extent of exposure to other parties is not established by the file alone.
- Severity ratings are provisional and should be validated against the instructor's rubric and the confirmed access conditions.

## 6. Overall conclusion

The exercise demonstrated that reconnaissance clues in public web resources and document metadata can lead to the discovery of sensitive files. The principal security issue was a database backup retrievable from a web-accessible directory. The backup contained confidential staff and shareholder information, making the exposure a high-priority remediation issue in the simulated environment.

The PDF metadata disclosure was a separate information-leakage observation that assisted the discovery process. Removing sensitive metadata and ensuring that backups are never stored in publicly accessible locations would reduce the likelihood and impact of similar exposures.

## 7. Remediation priorities

| Priority | Action |
|---|---|
| Immediate | Remove the exposed backup from web-accessible storage |
| Immediate | Restrict access to backup files and review server access logs |
| High | Move backups to dedicated, access-controlled storage |
| High | Encrypt backups and protect encryption keys |
| Medium | Sanitize PDF metadata before distribution |
| Medium | Review CMS backup and document-generation configurations |
| Ongoing | Conduct periodic access-control reviews and security testing |

---

**Confidentiality notice:** This is a sanitized public-facing report. The original assessment evidence must remain in an approved private location and be submitted to the instructor only through the authorized private submission channel.
