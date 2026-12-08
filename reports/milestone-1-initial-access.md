
# Milestone 1 — Initial Access

## Assessment details

- **Programme:** NetworkWalks Academy
- **Batch:** B084
- **Week:** 4
- **Assessment:** Authorized black-box penetration testing
- **Target:** Mediroza General Hospital (simulated training environment)
- **Milestone objective:** Attack the website and retrieve the 3 confidential patient PDF lab reports.
- **Report status:** Sanitized draft for instructor review

## 1. Summary

Testing of the patient portal login form identified a SQL injection vulnerability that completely bypassed authentication. Submitting a crafted username with no valid password granted direct access to the restricted patient portal, which listed three password-protected PDF lab reports. This finding is rated **Critical** and is documented in full in [Milestone 4](milestone-4-penetration-testing-report.md), Finding 2; it is presented here with its complete evidence trail as the Milestone 1 deliverable.

## 2. Approach

1. Conducted reconnaissance on the target patient portal login form (`patient/login.php`), including checking the site's `robots.txt` for disallowed paths.

![robots.txt output listing /patient/, /staff/, and /old/ as disallowed](../evidence/redacted/m1-robots-txt-recon.png)

**Note:** a robots.txt disallow entry is public information intended for web crawlers, not an access-control mechanism. It does not by itself prove a path is protected or even reachable, but the `/old/` entry here provided early reconnaissance context later connected to the Milestone 3 finding.

2. Tested the authentication mechanism's behavior with a deliberately invalid username, to observe how the application responds to unknown accounts.
3. Tested the authentication mechanism's behavior with a known-pattern username (`admin`) and an incorrect password, to observe how the application distinguishes a valid account from an invalid one.
4. Based on the differing responses, tested whether the username field was vulnerable to SQL injection by submitting a classic authentication-bypass payload.

## 3. Evidence — step by step

### Step 1 — Baseline: unknown username

| Field | Value |
|---|---|
| Username submitted | `bob` |
| Password submitted | (arbitrary) |
| Application response | "Username not found" |

![Login form showing "Username not found" for an unknown username](../evidence/redacted/m1-step1-username-not-found.png)

**Observation:** The application explicitly confirms when a username does not exist in its records.

### Step 2 — Baseline: known username, wrong password

| Field | Value |
|---|---|
| Username submitted | `admin` |
| Password submitted | (incorrect, arbitrary) |
| Application response | "Incorrect password" |

![Login form showing "Incorrect password" for the valid username admin](../evidence/redacted/m1-step2-incorrect-password.png)

**Observation:** A *different* message is returned for a valid username with the wrong password. This confirms `admin` is a real, existing account, and reveals a username-enumeration weakness as a byproduct (documented separately as Finding 1 in Milestone 4).

### Step 3 — SQL injection authentication bypass

| Field | Value |
|---|---|
| Username submitted | `admin'--` |
| Password submitted | (arbitrary — never validated) |
| Application response | Authenticated "My lab reports" portal view |

![Login form with the SQL injection payload admin'-- entered in the username field](../evidence/redacted/m1-step3-sql-injection-bypass.png)

**Observation:** The payload `admin'--` terminates the application's underlying SQL query early and comments out the remainder of the query, including the password check. The application returned the authenticated portal view without ever validating a password. This is a complete authentication bypass.

### Step 4 — Access to restricted content

Upon reaching the authenticated portal view (`patient/portal.php`), three password-protected PDF lab reports were listed, each with its own download link and no further access control:

| # | Report label | Reference | File status |
|---|---|---|---|
| 1 | Pathology report (patient name withheld) | Lab Ref LR-2024-1187 | PDF, encrypted |
| 2 | Pathology report (patient name withheld) | Lab Ref LR-2024-1192 | PDF, encrypted |
| 3 | Pathology report (patient name withheld) | Lab Ref LR-2024-1205 | PDF, encrypted |

![Authenticated portal view listing three password-protected PDF lab reports, patient names redacted](../evidence/redacted/m1-step4-portal-access.png)

All three PDFs were downloaded for further analysis in Milestone 2. Patient names are withheld from this report in line with the evidence-handling policy in this repository; they are visible only in the original, privately held evidence.

**Important distinction:** this authentication bypass made the three PDFs *reachable and downloadable* — it did not defeat their document-level password protection. Each PDF remained independently encrypted after download and required separate password-cracking work (documented in Milestone 2) before its contents could be read.

## 4. Why this matters

This single vulnerability is the root cause of every other finding in this assessment. Because it requires no valid credential and only a single form submission, it provides complete, unauthenticated access to restricted patient data. See [Milestone 4, Finding 2](milestone-4-penetration-testing-report.md) for the full risk rating and justification (Critical).

## 5. Deliverable

- **Proof of access:** the four-step evidence trail above (username-enumeration baseline, confirmed valid account, confirmed SQL injection bypass, confirmed access to restricted content).
- **The 3 retrieved PDF files:** `patient_report_1.pdf`, `patient_report_2.pdf`, `patient_report_3.pdf` — held privately; not included in this public repository per the evidence-handling policy.

---

**Confidentiality notice:** This is a sanitized public-facing report. No patient names, passwords, or original files are reproduced here. The original assessment evidence remains in an approved private location.
