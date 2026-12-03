# NETWORKWALKS B084 – WEEK 4
# Black-Box Penetration Testing

### Web Application Security Assessment & PDF Password Security Analysis

![Platform](https://img.shields.io/badge/Platform-Kali%20Linux-blue)
![Assessment](https://img.shields.io/badge/Assessment-Black--Box%20Penetration%20Testing-red)
![Training](https://img.shields.io/badge/Training-NetworkWalks-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

## Project Overview

This repository documents my practical cybersecurity experience during the NetworkWalks B084 Week 4 Black-Box Penetration Testing assessment.

The assessment involved testing a simulated hospital web application, examining its authentication mechanism, demonstrating SQL injection, identifying password-protected PDF documents, extracting PDF password hashes, performing dictionary-based password auditing, and decrypting the documents within the authorized training environment.

The project demonstrates practical experience in web application security testing, password auditing, Kali Linux, evidence handling, and security remediation.

**Confidentiality Notice:** Original assessment screenshots, confidential PDF documents, patient information, employee information, recovered passwords, and password hashes are intentionally excluded from this public repository.

## Assessment Objectives

- Assess the security of a simulated web application.
- Examine login functionality and authentication security.
- Demonstrate SQL injection vulnerabilities.
- Identify password-protected PDF documents.
- Extract PDF password hashes.
- Perform dictionary-based password auditing.
- Compare password-auditing tools and wordlists.
- Decrypt the assessed PDF documents.
- Document security observations and remediation recommendations.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Penetration-testing environment |
| Firefox | Web application access |
| NetworkWalks Hash Calculator | PDF password hash extraction |
| NetworkWalks Password Cracker | Dictionary-based password auditing |
| John the Ripper | Password auditing with a larger wordlist |
| RockYou Wordlist | Password dictionary |
| QPDF | PDF decryption |

**Technique:** SQL injection for authentication security testing.

## Assessment Methodology

### 1. Web Application Login Testing

I examined the login functionality of the simulated Mediroza General Hospital patient portal.

During the authorized practical exercise, SQL injection was used to demonstrate a login bypass.

This demonstrated the security risks associated with insecure SQL query construction and inadequate authentication protection.

### 2. PDF Document Discovery

After gaining access to the portal within the exercise scope, I identified and obtained three password-protected PDF reports.

These documents were selected for password-security assessment.

### 3. PDF Password Hash Extraction

I used the NetworkWalks Hash Calculator to analyze the three PDF documents and extract their password hashes.

The extracted hashes were prepared for dictionary-based password auditing.

### 4. Password Auditing – First Two PDFs

I used the NetworkWalks Password Cracker with its built-in dictionary of 100 password entries.

Both passwords were successfully recovered.

### 5. Password Auditing – Third PDF

The built-in NetworkWalks dictionary did not recover the third PDF password.

I continued the assessment using John the Ripper on Kali Linux with the RockYou wordlist.

The third password was successfully recovered.

This demonstrated the importance of wordlist selection and the limitations of smaller password dictionaries.

### 6. PDF Decryption

After recovering the passwords, I used QPDF to decrypt all three PDF documents as part of the authorized assessment.

This completed the PDF password-auditing workflow.

## Results Summary

| Assessment Activity | Result |
|---|---|
| Web application login testing | SQL injection login bypass demonstrated |
| PDF documents examined | 3 |
| PDF password hashes extracted | 3 |
| NetworkWalks password auditing | 2 passwords recovered |
| John the Ripper password auditing | 1 password recovered |
| PDF decryption | Completed for all 3 documents |

## Security Observations and Recommendations

### Finding 1: SQL Injection

**Observation:** SQL injection was successfully demonstrated against the simulated application's login functionality.

**Potential impact:** Inadequate SQL injection protection may allow unauthorized access and compromise application data.

**Recommendations:**
- Implement parameterized SQL queries and prepared statements.
- Apply server-side input validation.
- Enforce secure authentication mechanisms.
- Apply least-privilege database permissions.
- Conduct regular web application security assessments.

### Finding 2: Weak PDF Passwords

**Observation:** Dictionary-based password auditing successfully recovered the passwords protecting all three assessed PDF documents.

**Potential impact:** Weak or predictable document passwords may expose sensitive information if documents are obtained by unauthorized parties.

**Recommendations:**
- Use strong, unique document passwords.
- Avoid predictable and commonly used passwords.
- Apply appropriate document access controls.
- Protect sensitive documents during storage and transmission.
- Review document encryption and password policies.

## Skills Demonstrated

- Black-box penetration testing
- Web application security assessment
- SQL injection testing
- Authentication security testing
- PDF password hash extraction
- Dictionary-based password auditing
- John the Ripper
- Kali Linux command-line operations
- QPDF document security operations
- Security documentation and remediation

## Evidence and Confidentiality

Due to the confidential nature of the assessment evidence, original screenshots and extracted documents are retained privately and are not included in this public repository.

The methodology and results are documented in sanitized form.

No patient records, employee information, confidential PDF contents, credentials, recovered passwords, or password hashes are intentionally published here.

## Disclaimer

This repository documents an educational penetration-testing assessment conducted within the authorized scope of a simulated training environment.

The techniques and results are presented for educational and professional portfolio purposes.

Security testing should only be conducted against systems for which explicit authorization has been granted.

---

**Training Provider:** NetworkWalks Academy  
**Batch:** B084  
**Assessment:** Week 4 – Black-Box Penetration Testing  
**Target:** Mediroza General Hospital (Simulated Training Environment)

*Learning through practice. Building practical cybersecurity skills.*
