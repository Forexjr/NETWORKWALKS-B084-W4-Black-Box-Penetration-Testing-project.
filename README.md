# NETWORKWALKS B084 – Black-Box Penetration Testing project.

## Web Application Security Assessment & PDF Password Security Analysis
  
### Project Overview

This project documents my practical cybersecurity experience during the Networkwalks B083 Final Practical Assessment.

The assessment involved examining a patient portal, testing its login security, analyzing password-protected PDF documents, extracting password hashes, and performing dictionary-based password auditing using Networkwalks tools and Kali Linux.

The purpose of this documentation is to demonstrate the tools, techniques, practical experience, and security lessons gained during the assessment.

**Note:** This is a sanitized portfolio report. No patient records, personal information, recovered passwords, password hashes, credentials, or confidential hospital information are included.

---

## Objectives

- Examine web application login security.
- Understand SQL injection and its security implications.
- Analyze password-protected PDF documents.
- Extract PDF password hashes.
- Perform dictionary-based password auditing.
- Compare different password-cracking tools.
- Understand PDF decryption and document protection.
- Identify security weaknesses and recommend improvements.

## Tools and Technologies Used

| Tool | Purpose |
|---|---|
| Kali Linux | Penetration testing environment |
| SQL Injection | Login security testing |
| Networkwalks Hash Calculator | PDF hash extraction |
| Networkwalks Password Cracker | Dictionary-based PDF password auditing |
| John the Ripper | Password auditing using a larger wordlist |
| RockYou Wordlist | Password dictionary |
| QPDF | PDF decryption |
| Firefox | Web application access and testing |

## Assessment Methodology

### 1. Web Application Login Testing

The first stage involved examining the Mediroza patient portal login functionality.

SQL injection was used to bypass the login mechanism during the practical exercise.

This demonstrated the security risks associated with improperly handled user input and insufficient SQL query protections.

### 2. Password-Protected PDF Identification

After accessing the portal, three password-protected PDF reports were obtained for the exercise.

The documents required passwords before their contents could be accessed.

### 3. PDF Hash Extraction

I used the Networkwalks Hash Calculator to analyze all three PDF documents and extract their password hashes.

The extracted hashes were prepared for password auditing.

### 4. Password Auditing – First Two PDFs

I used the Networkwalks Password Cracker to perform dictionary-based password testing against the first two PDF hashes.

The tool used its built-in dictionary containing 100 password entries.

Both passwords were successfully recovered during the exercise.

### 5. Password Auditing – Third PDF

The Networkwalks Password Cracker's built-in dictionary did not find a match for the third PDF.

I therefore moved to Kali Linux and used **John the Ripper** with a larger RockYou wordlist.

The password was successfully recovered.

This demonstrated the importance of wordlist selection and the limitations of small password dictionaries.

### 6. PDF Decryption

After recovering the passwords, I used QPDF to decrypt the three PDF documents.

This completed the document password-auditing workflow.

---

## Results Summary

| Assessment Activity | Result |
|---|---|
| Login security testing | SQL injection login bypass demonstrated |
| PDF documents examined | 3 |
| PDF hash extraction | 3 hashes extracted |
| Networkwalks password auditing | First 2 passwords recovered |
| John the Ripper password auditing | Third password recovered |
| PDF decryption | Completed for all 3 documents |

## Security Lessons Learned

Through this practical exercise, I gained experience and understanding of:

- The risks of SQL injection in web applications.
- The importance of secure authentication mechanisms.
- The security implications of password-protected documents.
- PDF password hash extraction and analysis.
- Dictionary-based password auditing.
- The limitations of small wordlists.
- Using John the Ripper for password security testing.
- Using QPDF for PDF document security operations.

## Security Recommendations

1. Implement parameterized SQL queries and prepared statements.
2. Apply proper input validation and secure authentication controls.
3. Conduct regular web application security assessments.
4. Use strong, unique passwords for sensitive documents.
5. Avoid relying on weak or predictable passwords.
6. Apply appropriate access controls to sensitive documents.
7. Monitor authentication attempts and suspicious activities.
8. Protect sensitive patient information through appropriate security controls.

## Disclaimer

This repository contains sanitized educational documentation of a cybersecurity practical assessment.

It does not contain patient information, confidential documents, recovered passwords, password hashes, credentials, or exploit payloads.

The publication of this documentation does not imply permission to access, test, or disclose information belonging to any third-party system. Security testing should only be conducted within an explicitly authorized scope.

---

**Training:** Networkwalks Academy  
**Assessment:** B083 Final Practical Assessment  
**Focus:** Web Application Security, SQL Injection, PDF Security Analysis and Password Auditing

*Learning, practicing, and building towards a career in Cybersecurity.*
