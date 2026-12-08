
# Milestone 2 — Data Extraction

## Assessment details

- **Programme:** NetworkWalks Academy
- **Batch:** B084
- **Week:** 4
- **Assessment:** Authorized black-box penetration testing
- **Target:** Mediroza General Hospital (simulated training environment)
- **Milestone objective:** Crack the encryption on all 3 retrieved files.
- **Report status:** Sanitized draft for instructor review

## 1. Summary

The three password-protected PDF lab reports retrieved in [Milestone 1](milestone-1-initial-access.md) were each encrypted with user-level PDF passwords (PDF R3, 128-bit encryption). Two of the three passwords were recovered using a small, commonly-used password dictionary; the third required escalating to a larger, well-known password list. All three files were successfully decrypted. This finding is documented in full in [Milestone 4](milestone-4-penetration-testing-report.md), Finding 4 (High severity); it is presented here with its complete evidence trail as the Milestone 2 deliverable.

## 2. Approach

Different files did not all yield to the same technique — this is documented explicitly below, since the assignment brief calls out that a single approach should not be assumed to work for all three files.

1. Extracted a crackable password hash from each PDF using the NetworkWalks Hash Calculator.
2. Attempted a dictionary attack on all three hashes using the NetworkWalks Password Cracker's built-in wordlist.
3. Where the built-in wordlist failed, escalated to John the Ripper with the RockYou wordlist on Kali Linux.
4. Decrypted each PDF using its recovered password with QPDF.

## 3. Evidence — per file

### File 1 — `patient_report_1.pdf`

| Step | Result |
|---|---|
| Hash extraction | Successful — PDF R3, 128-bit, pdf2john/hashcat-compatible hash obtained |
| Cracking method | NetworkWalks Password Cracker, built-in 100-entry dictionary |
| Outcome | **Password recovered** on first attempt ("PASSWORD CRACKED SUCCESSFULLY") |
| Decryption | Successful via `qpdf --decrypt` using the recovered password |

![Hash extraction for patient_report_1.pdf, hash value redacted](../evidence/redacted/m2-file1-hash.png)
![Password cracker in progress for file 1, recovered password redacted](../evidence/redacted/m2-file1-crack-progress.png)
![Password cracked successfully for file 1, password and hash redacted](../evidence/redacted/m2-file1-cracked-result.png)
![PDF password entry dialog for patient_report_1.pdf](../evidence/redacted/m2-file1-decrypt-dialog.png)

### File 2 — `patient_report_2.pdf`

| Step | Result |
|---|---|
| Hash extraction | Successful — PDF R3, 128-bit, pdf2john/hashcat-compatible hash obtained |
| Cracking method | NetworkWalks Password Cracker, built-in 100-entry dictionary |
| Outcome | **Password recovered** ("PASSWORD CRACKED SUCCESSFULLY") |
| Decryption | Successful via `qpdf --decrypt` using the recovered password |

![Hash extraction for patient_report_2.pdf, hash value redacted](../evidence/redacted/m2-file2-hash.png)
![Password cracker in progress for file 2, recovered password redacted](../evidence/redacted/m2-file2-crack-progress.png)
![Password cracked successfully for file 2, password and hash redacted](../evidence/redacted/m2-file2-cracked-result.png)
![PDF password entry dialog for patient_report_2.pdf](../evidence/redacted/m2-file2-decrypt-dialog.png)

### File 3 — `patient_report_3.pdf`

| Step | Result |
|---|---|
| Hash extraction | Successful — PDF R3, 128-bit, pdf2john/hashcat-compatible hash obtained |
| Cracking method (1st attempt) | NetworkWalks Password Cracker, built-in 100-entry dictionary |
| Outcome (1st attempt) | **Failed** — "ACCESS DENIED. Not cracked with this wordlist. Load a larger wordlist and run the attack again." (all 100 entries tried, no match) |
| Cracking method (2nd attempt) | John the Ripper on Kali Linux, using the RockYou wordlist |
| Outcome (2nd attempt) | **Password recovered** — "1 password hash cracked, 0 left" |
| Decryption | Successful via `qpdf --decrypt` using the recovered password |

![Password cracker mid-attempt for file 3, built-in dictionary, hash redacted](../evidence/redacted/m2-file3-crack-progress.png)
![Built-in dictionary exhausted with no match for file 3, hash redacted](../evidence/redacted/m2-file3-denied.png)
![John the Ripper terminal successfully cracking file 3 with RockYou, recovered password redacted](../evidence/redacted/m2-file3-johntheripper.png)
![PDF password entry dialog for patient_report_3.pdf](../evidence/redacted/m2-file3-decrypt-dialog.png)

All three recovered passwords were then used to decrypt their respective files with QPDF:

![Terminal showing qpdf --decrypt commands for all three files, passwords redacted](../evidence/redacted/m2-qpdf-decrypt-commands.png)

## 4. Why this matters

All three documents' confidentiality protections were defeated using only commodity, publicly available wordlists — no custom or targeted password guessing was required. This indicates the chosen passwords were not sufficiently strong or unique for the sensitivity of the data they protected. It does not, on its own, indicate a flaw in the PDF encryption algorithm itself — see [Milestone 4, Finding 4](milestone-4-penetration-testing-report.md) for the full risk rating and recommendations.

## 5. Deliverable

- **Recovered contents of all 3 files**, confirmed by successful decryption of each with QPDF.
- **Proof of successful access:** the per-file cracking and decryption trail above, showing which method succeeded for each file and why the approach differed for File 3.
- Recovered passwords themselves are withheld from this public repository per the evidence-handling policy; decrypted file contents are not reproduced here as they contain patient-identifying information.

---

**Confidentiality notice:** This is a sanitized public-facing report. No recovered passwords, password hashes, or decrypted document contents are reproduced here. The original assessment evidence remains in an approved private location.
