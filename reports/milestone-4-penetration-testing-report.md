
# Milestone 4 — Penetration Testing Report

## Mediroza General Hospital — Black-Box Penetration Test

- **Programme:** NetworkWalks Academy
- **Batch:** B084
- **Week:** 4
- **Client:** Mediroza General Hospital (simulated training environment)
- **Target:** `https://medirozahospital.com`
- **Assessment type:** Full black-box penetration test
- **Duration:** 5 days
- **Authorization:** Written authorization for this engagement is documented in the NetworkWalks Academy project brief (Batch B084, Week 4 — Black-Box Penetration Testing), which confirms the simulated client provided written authorization within the agreed scope
- **Tester name / Student ID:** Ibrahim Muazzam Abubakar
- **Testing date:** 04/12/2026
- **Report status:** Sanitized submission for instructor review

---

## 1. Executive Summary

This engagement was an authorized black-box penetration test against the simulated Mediroza General Hospital patient portal. Testing identified a critical authentication bypass in the patient portal login form, caused by unsanitized SQL input, which provided the pathway to every subsequent finding. Three password-protected PDF lab reports were located and decrypted. Metadata in the decrypted PDFs revealed a backup location, which, when inspected, exposed a publicly accessible database backup containing confidential staff salary and shareholder data.

Three findings are rated **Critical**: the authentication bypass, the exposed directory listing, and the resulting plaintext data disclosure. Overall risk to the client: **Critical**.

## 2. Scope and Methodology

### 2.1 Scope

- **Target:** `https://medirozahospital.com`
- **Approach:** Full black-box penetration test.
- **Rules of engagement:** Target domain only. No social engineering. No denial of service. No testing outside scope.
- **Authorization:** Written authorization documented in the NetworkWalks Academy project brief issued for this assessment.

### 2.2 Tools used

| Tool | Purpose |
|---|---|
| Kali Linux | Assessment environment |
| Firefox | Manual web application testing |
| Manual authentication testing | Login form behavior analysis and SQL injection testing |
| NetworkWalks Hash Calculator | PDF password-hash extraction |
| NetworkWalks Password Cracker | Dictionary attack, built-in 100-entry wordlist |
| John the Ripper | Dictionary attack using RockYou wordlist |
| QPDF | PDF decryption |
| ExifTool | PDF metadata inspection |
| Manual browser inspection | Directory listing discovery and backup retrieval |

### 2.3 Methodology — chronological approach

1. Authentication testing, including username enumeration and SQL injection bypass.
2. Access to the restricted portal, revealing three password-protected PDFs.
3. Password-hash extraction and dictionary-based auditing.
4. PDF decryption using recovered passwords.
5. Metadata inspection revealing a backup location.
6. Manual inspection of that location, uncovering a directory listing.
7. Retrieval and inspection of the exposed database backup.

### 2.4 Limitations

- Time-boxed, 5-day black-box assessment.
- No further exploitation attempted beyond what's described, per agreed scope.
- Severity ratings are provisional pending instructor validation.
- All identifying data withheld from this report.

## 3. Findings and Proof of Exploitation

### Finding 1 — Username enumeration on the login page

- **Location:** `patient/login.php` | **Risk rating:** Medium

**Proof:** `bob` → "Username not found." `admin` + wrong password → "Incorrect password." Differing responses confirm valid-account enumeration.

**Impact:** Enables targeted password attacks.

### Finding 2 — SQL injection login bypass

- **Location:** `patient/login.php` | **Risk rating:** Critical

**Proof:** `admin'--` with any password returned the authenticated portal view with no valid password supplied.

**Impact:** Complete authentication bypass; the method used to reach every other finding.

**Justification:** No auth required, single request, full access granted.

### Finding 3 — Encrypted PDFs accessible after login bypass

- **Location:** `patient/portal.php` | **Risk rating:** High

**Proof:** Three named patient pathology reports (names withheld) were listed and downloadable, no further access control.

**Clarification:** The bypass made these PDFs reachable and downloadable — it did not defeat their document-level password encryption. Each remained encrypted and required separate password-cracking work (Finding 4) before contents were readable. These are two distinct vulnerabilities: broken access control (this finding) and weak document encryption (Finding 4).

**Impact:** Confirms the bypass exposes confidential documents belonging to other individuals.

### Finding 4 — Weak PDF passwords crackable with a wordlist

- **Location:** `patient_report_*.pdf` | **Risk rating:** High

**Proof:** Hashes extracted (PDF R3, 128-bit). 2 of 3 passwords recovered via built-in 100-entry dictionary; the third via John the Ripper + RockYou. All decrypted with QPDF.

**Impact:** Document encryption defeated via commodity wordlists.

### Finding 5 — Sensitive metadata left in patient PDF files

- **Location:** `patient_report_3.pdf` | **Risk rating:** Medium

**Proof:** ExifTool revealed internal username, CMS version, and a comment referencing a backup moved to `/old/`.

**Impact:** Directly led to Finding 6.

### Finding 6 — Forgotten backup folder with directory listing enabled

- **Location:** `old/` | **Risk rating:** Critical

**Proof:** Manual browse to `/old/` returned a directory listing exposing `mediroza_db_backup_2019.sql`.

**Impact:** Unauthenticated discovery of an internal backup file.

**Justification:** Sole gatekeeper protecting Finding 7's data; trivially exploitable.

### Finding 7 — Confidential staff salaries and shareholder data in plain text

- **Location:** `old/mediroza_db_backup_2019.sql` | **Risk rating:** Critical

**Proof:** Backup contained two unencrypted tables — `staff` (30 records: name, job title, department, email, phone, national ID, salary, date joined) and `shareholders` (10 records: name, ownership %, shares held, share class).

**Impact:** Full disclosure of employee and ownership data; identity fraud and reputational risk.

**Justification:** Highly sensitive data, multiple real individuals/entities affected, no authentication or encryption protecting it.

## 4. Risk Rating Summary

| # | Vulnerability | Location | Risk |
|---|---|---|---|
| 1 | Username enumeration on login page | `patient/login.php` | Medium |
| 2 | SQL injection login bypass | `patient/login.php` | Critical |
| 3 | Encrypted PDFs accessible after login bypass | `patient/portal.php` | High |
| 4 | Weak PDF passwords crackable with a wordlist | `patient_report_*.pdf` | High |
| 5 | Sensitive metadata left in patient PDF files | `patient_report_3.pdf` | Medium |
| 6 | Forgotten backup folder with directory listing enabled | `old/` | Critical |
| 7 | Confidential staff salaries and shareholder data in plain text | `old/mediroza_db_backup_2019.sql` | Critical |

**Overall engagement risk: Critical.**

## 5. Recommendations and Remediation

| Priority | Finding(s) | Recommendation |
|---|---|---|
| Immediate | 2 | Use parameterized queries / prepared statements. |
| Immediate | 6, 7 | Remove the `/old/` backup; disable directory listing. |
| Immediate | 7 | Review access logs for prior retrieval. |
| High | 1 | Use a single generic authentication error message. |
| High | 3 | Enforce authorization independently of login state. |
| High | 4 | Use long, unique, randomly generated document passwords. |
| High | 6, 7 | Move backups to access-controlled storage; encrypt at rest. |
| Medium | 5 | Sanitize document metadata before distribution. |
| Ongoing | All | Add SQLi, access-control, and exposure testing to the lifecycle. |

---

**Confidentiality notice:** This is a sanitized public-facing report. No real names, national identifiers, salaries, shareholder identities, passwords, password hashes, or original confidential files are reproduced here.
