# Public evidence

This directory contains sanitized, redacted screenshots from the assessment, explicitly cleared for public release.

## Included images

| File | Shows |
|---|---|
| `pdf1_hash.png` | Hash Calculator extracting a crackable hash from `patient_report_1.pdf` (hash redacted) |
| `pdf1_crack.png` | Password Cracker running the built-in dictionary against PDF 1 (recovered password + hash redacted) |
| `pdf1_cracked.png` | Password Cracker reporting success for PDF 1 (recovered password + hash redacted) |
| `pdf_1.png` | PDF viewer password prompt for `patient_report_1.pdf` (password field masked, nothing to redact) |
| `pdf2_hash.png` | Hash Calculator extracting a crackable hash from `patient_report_2.pdf` (hash redacted) |
| `pdf2_crack.png` | Password Cracker running the built-in dictionary against PDF 2 (recovered password + hash redacted) |
| `pdf2_cracked.png` | Password Cracker reporting success for PDF 2 (recovered password + hash redacted) |
| `pdf2.png` | PDF viewer password prompt for `patient_report_2.pdf` (password field masked, nothing to redact) |
| `pdf3_crack.png` | Password Cracker's built-in dictionary attempt against PDF 3, still running (hash redacted) |
| `pdf3_denied.png` | Password Cracker reporting the built-in dictionary exhausted with no match for PDF 3 (hash redacted) |
| `JTP.png` | John the Ripper, using the RockYou wordlist, recovering the PDF 3 password in a terminal session (recovered password redacted in both places it appears) |
| `pdf3.png` | PDF viewer password prompt for `patient_report_3.pdf` (password field masked, nothing to redact) |

Every image has been checked against the screenshot checklist in [`../README.md`](../README.md) before being added here: no patient or employee names, no national IDs or salaries, no recovered passwords or decryption keys in plaintext, no full PDF password hashes, and no internal usernames exposed in metadata output.

Do not add any further screenshot to this folder without checking it against that list first.
