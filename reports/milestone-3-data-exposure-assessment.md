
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

During the authorized simulated assessment, a SQL injection payload submitted to the patient portal login form bypassed authentication entirely, granting access to the patient portal without a valid password. Separately, password-security auditing of three protected PDF reports led, through metadata inspection of the decrypted files, to the discovery of a database backup in a web-accessible location. The backup was downloaded during the exercise and inspected. Its SQL structure and inserted data showed that it contained two tables: a staff table with personal, contact, employment, and salary data, and a shareholders table with ownership and shareholding data.

This demonstrates two distinct, confirmed security issues in the simulated environment: a SQL injection authentication bypass in the login form, and a sensitive-file exposure reachable without authentication. The exposed backup could allow an unauthenticated visitor who can reach the file to obtain confidential organizational information. The authentication bypass and the backup-exposure finding are both assessed as **Critical severity**, provisional pending instructor validation of severity ratings against the assessment conditions.

No actual names, contact details, national identifiers, salaries, shareholder identities, passwords, hashes, or original confidential files are reproduced in this public report.

## 2. Scope and authorization

Testing was performed as part of the NetworkWalks B084 Week 4 practical exercise against the simulated Mediroza General Hospital environment.

The report documents only the activities and observations described for that authorized exercise. It is not authorization to test any live or third-party system.

## 3. Methodology and discovery timeline

The sequence below reflects the order in which the activities actually occurred during the exercise.

### 3.0 Evidence summary — step by step

| Step | Action | Observed result |
|---|---|---|
| 1 | ExifTool run against all 3 decrypted PDFs (from Milestone 2) | Metadata disclosed an internal author username and CMS product/version on all 3 files |
| 2 | Metadata of `patient_report_3.pdf` inspected specifically | Comments field contained: "DB backup moved to /old before site migration, do not delete" |
| 3 | Manually browsed to `/old/` in a standard browser (no enumeration tool) | Server returned an auto-generated "Index of /old/" directory listing |
| 4 | Directory listing inspected | Exposed filename: `mediroza_db_backup_2019.sql`; displayed last-modified `2026-09-04 02:02`; displayed size `7k` |
| 5 | File downloaded and opened | Contained two unencrypted SQL tables: `staff` (30 records) and `shareholders` (10 records) |
| 6 | Backup file's own header inspected | States an internal backup date of `2019-08-27` — distinct from, and more reliable than, the directory listing's displayed timestamp in Step 4 |

This table reflects the same evidence narrated in Sections 3.1–3.6 below; it is provided as a quick-reference trail from first clue to final confirmation.

### 3.1 Authentication testing

The assessor tested the simulated patient portal login form. An initial attempt with a guessed username (`bob`) returned "Username not found," and an attempt with the username `admin` and a guessed password returned "Incorrect password" — confirming that `admin` is a valid account and that usernames and passwords are validated separately.

The assessor then submitted a SQL injection payload (`admin'--`) in the username field, with an arbitrary password. The payload is designed to terminate the intended query string and comment out the remainder of the query, including the password check. This attempt succeeded: the application returned the authenticated "My lab reports" portal view, with no valid password ever supplied.

**Security significance:** This confirms the login form is vulnerable to a SQL injection authentication bypass. Input from the username field is not safely parameterized or validated server-side, allowing an attacker to authenticate as an existing account without knowing its password. This is tested and reported independently of the data-exposure finding below, though in this exercise it was also the method used to reach the three password-protected PDF reports referenced in Milestone 1.

### 3.2 PDF password-hash extraction and dictionary auditing

Three password-protected PDF reports were identified in the patient portal. The NetworkWalks Hash Calculator was used to extract a crackable hash from each PDF (PDF R3, 128-bit encryption, pdf2john/hashcat-compatible format).

The NetworkWalks Password Cracker, using its built-in 100-entry dictionary, recovered the passwords for the first two PDFs. The same dictionary did not recover the third password. John the Ripper on Kali Linux, using the RockYou wordlist, subsequently recovered the third password.

### 3.3 PDF decryption

QPDF was used to decrypt all three PDFs with the recovered passwords.

### 3.4 PDF metadata inspection

ExifTool was run against the decrypted PDFs. Metadata disclosed:

- The document's author field contained an internal username.
- The creator field identified the hospital's CMS product and version.
- On one report, a comment referred to a database backup having been moved to an old web location before a site migration.
- Other metadata described the document's general report type.

The public report intentionally omits the internal username and patient-related document metadata.

![ExifTool metadata output for report 1, patient name redacted](../evidence/redacted/m3-exiftool-report1.png)
![ExifTool metadata output for report 2, patient name redacted](../evidence/redacted/m3-exiftool-report2.png)
![ExifTool metadata output for report 3, internal username and patient name redacted, showing the backup-location comment](../evidence/redacted/m3-exiftool-report3.png)

**Security significance:** Metadata can unintentionally disclose internal usernames, software details, operational comments, and file-location clues. In this exercise, inspecting metadata on the decrypted PDFs is what produced the lead to the exposed backup — this was a consequence of the password-auditing work above, not an independent early reconnaissance step.

### 3.5 Manual inspection of the moved-data location

After the PDF metadata comment referred to a database backup moved to an old web location, the assessor manually opened the `/old/` path in a browser to check the moved data. The web server returned an auto-generated directory index titled `Index of /old/`. The listing exposed the file `mediroza_db_backup_2019.sql`, with a displayed last-modified time of `2026-09-04 02:02` and displayed size of `7k`. The listed file was then accessed and downloaded for assessment.

![Browser showing the Index of /old/ directory listing exposing mediroza_db_backup_2019.sql](../evidence/redacted/m3-directory-listing.png)

This was a direct manual browser check, not the use of a directory-enumeration utility. The directory index and listed filename establish that directory listing exposed the backup's presence and location. The public report records the path and filename but does not reproduce the backup contents.

Note: the displayed last-modified time reflects the directory listing, not the backup's original creation date. The backup file's own header states an internal backup date of `2019-08-27`.

### 3.6 Backup inspection

The downloaded SQL backup was inspected to identify its structure and the categories of information it contained.

![Text editor showing the SQL backup's header and staff table schema (structure only — no data rows shown)](../evidence/redacted/m3-sql-backup-structure.png)

The backup defined two tables:

| Table | Record count in supplied dump | Data categories |
|---|---:|---|
| `staff` | 30 | Employee identity, job title, department, contact (email, phone), national ID, monthly salary, and date joined |
| `shareholders` | 10 | Shareholder identity, ownership percentage, shares held, and share class |

The shareholder records include a mix of named individuals and at least one corporate entity and one family trust, across two share classes (Ordinary and Preferential).

The original SQL file contains confidential records and is not included in this repository. The structure and counts above are provided only as a sanitized description of the supplied evidence.

## 4. Findings

### Finding 1 — SQL injection authentication bypass in the login form

- **Severity:** Critical
- **Status:** Confirmed — authentication bypass demonstrated
- **Affected asset:** Simulated hospital patient portal login form (`/patient/login.php`)
- **Discovery method:** Manual authentication testing

**Description**

The patient portal login form was found to accept a SQL injection payload (`admin'--`) in the username field, with an arbitrary password value. This payload terminates the intended query string and comments out the remainder of the query, including the password check. Submitting it returned the authenticated patient portal view ("My lab reports") without any valid password being supplied, confirming that the backend concatenates user input directly into a SQL authentication query rather than using parameterized queries.

Prior to this, the assessor confirmed that the form distinguishes between an unknown username ("Username not found") and a known username with a wrong password ("Incorrect password"), which also constitutes a user-enumeration weakness in its own right.

**Potential impact**

This is a complete authentication bypass: an unauthenticated user can log in as an arbitrary known account without any valid credential. In this exercise, this was the method used to reach the restricted patient portal and the three password-protected PDF reports. In a real deployment this could allow full account takeover, and depending on the underlying query, may permit further SQL injection to read or modify other data in the database.

**Justification for Critical rating:** the vulnerability requires no authentication, no user interaction beyond form submission, and directly results in full access to a restricted area and its confidential contents — the defining characteristics of a critical-severity finding.

**Recommendations**

1. Use parameterized queries or prepared statements for all database access.
2. Apply server-side input validation and output encoding.
3. Implement a single generic error message (e.g. "Invalid username or password") for both unknown-username and wrong-password cases, to prevent user enumeration.
4. Include SQL injection testing in the regular security testing lifecycle.
5. Enforce account lockout or rate-limiting on repeated failed login attempts.

### Finding 2 — Directory listing exposed a sensitive database backup

- **Severity:** Critical

*(Note: Milestone 4 documents this same underlying issue as two separate, more granular findings — Finding 6, the directory listing itself, and Finding 7, the sensitivity of the exposed data — both independently rated Critical. This report consolidates them into one finding for milestone-level reporting; the severity here is aligned to match.)*

- **Status:** Exposure demonstrated in the supplied exercise evidence
- **Affected asset:** Simulated hospital web server, `/old/` directory index, and `mediroza_db_backup_2019.sql`
- **Discovery method:** PDF password auditing, PDF metadata review, manual browser inspection of `/old/`, and retrieval of the listed backup

**Description**

The `/old/` directory index exposed the filename `mediroza_db_backup_2019.sql`. The assessor opened the listed file and downloaded it during the authorized exercise. Inspection of the SQL dump confirmed that it contained a staff table with confidential personal, employment, and salary information, and a shareholders table with confidential ownership and shareholding information.

The ability to retrieve the backup through the web server indicates that the file was not adequately protected from web access in the simulated environment.

**Potential impact**

If accessible to an unauthorized party, the backup could result in:

- Disclosure of employee personal and contact information.
- Exposure of national identification information.
- Disclosure of confidential salary and employment details.
- Disclosure of shareholder identities and ownership structure.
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

### Finding 3 — Internal information disclosed through PDF metadata

- **Severity:** Medium
- **Status:** Metadata disclosure observed
- **Affected asset:** PDF document metadata in the simulated environment, inspected after decryption
- **Tool:** ExifTool

**Description**

Inspection of PDF metadata, performed after the documents were decrypted, revealed an internal username, CMS product/version information, and a comment describing the location of a database backup. This information was not necessary for an external document recipient and provided useful reconnaissance clues that directly led to Finding 2.

**Potential impact**

Metadata disclosure may help an attacker identify internal users, technology in use, document workflows, or sensitive file locations. In this exercise, the backup-location comment directly guided the discovery in Finding 2.

**Recommendations**

1. Remove internal comments, usernames, paths, and unnecessary metadata before publishing or distributing documents.
2. Apply a document sanitization process to exported PDFs.
3. Review metadata generated by reporting systems and content-management applications.
4. Limit public access to internal operational documentation.

## 5. Evidence handling and limitations

- Original SQL backup and source PDFs are confidential and are not committed to this repository.
- No personal records, identifiers, contact information, salaries, shareholder identities, credentials, passwords, hashes, or unredacted screenshots are reproduced here.
- The directory index identified the backup file under the `/old/` directory on the target server; the full URL is withheld from this public report. The discovery method was manual browser inspection of `/old/`, where the server displayed a directory index. The displayed last-modified time and size are directory-listing metadata, not proof of when the backup was originally created; the backup's own header states a 2019-08-27 backup date.
- The existence and contents of the retrieved backup are demonstrated by the supplied assessment evidence. The full extent of exposure to other parties is not established by the file alone.
- Severity ratings are provisional and should be validated against the instructor's rubric and the confirmed access conditions.

## 6. Overall conclusion

The exercise confirmed two independent, high-impact security issues. The login form was found to be vulnerable to a SQL injection authentication bypass, allowing access to the restricted patient portal without any valid password — a critical finding in its own right, and also the route used to reach the three password-protected PDF reports. Separately, password-security auditing and document-metadata review of those PDFs led to the discovery of a database backup retrievable from a web-accessible directory, containing confidential staff and shareholder information.

Hardening the login form against injection, removing sensitive metadata from distributed documents, and ensuring backups are never stored in publicly accessible locations would together address the issues identified during this exercise.

## 7. Remediation priorities

| Priority | Action |
|---|---|
| Immediate | Remediate the SQL injection vector in the login form (parameterized queries) |
| Immediate | Remove the exposed backup from web-accessible storage |
| Immediate | Restrict access to backup files and review server access logs |
| High | Move backups to dedicated, access-controlled storage |
| High | Encrypt backups and protect encryption keys |
| High | Implement parameterized queries across the application |
| Medium | Sanitize PDF metadata before distribution |
| Medium | Review CMS backup and document-generation configurations |
| Ongoing | Conduct periodic access-control reviews and security testing |

---

**Confidentiality notice:** This is a sanitized public-facing report. The original assessment evidence must remain in an approved private location and be submitted to the instructor only through the authorized private submission channel.
