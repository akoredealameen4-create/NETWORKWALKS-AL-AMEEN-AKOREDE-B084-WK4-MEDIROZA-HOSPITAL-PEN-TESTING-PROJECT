# Penetration Testing Report — Mediroza General Hospital

## Project Overview

This project was completed as the Week 4 capstone project during my Networkwalks internship. It involved conducting a black-box penetration test and vulnerability assessment on a simulated healthcare web application.

The objective was to identify security vulnerabilities, demonstrate their real-world impact, and provide practical recommendations for improving the security posture of the application.

**Target:** `https://medirozahospital.com`  
**Assessment Type:** Black-box Web Application Penetration Test  
**Duration:** 5 days  
**Authorization:** The assessment was conducted in a controlled educational environment with written authorization.

Testing was limited to the authorized target domain only. No social engineering, denial-of-service attacks, or testing outside the agreed scope was performed.

---

## Executive Summary

During this penetration testing engagement, I identified a critical authentication weakness that allowed unauthorized access to an administrative account. Using this access, I was able to access a restricted area of the application and download confidential patient PDF lab reports.

The retrieved PDF files were password protected. Through password analysis and cracking techniques, I successfully gained access to the contents of all three documents.

Further analysis of the PDF metadata, embedded objects, and file properties revealed a lead to an additional critical exposure on the server. This led to the discovery of sensitive hospital employee salary information and shareholder details.

The overall risk to the organization is **Critical**, as the identified vulnerabilities could expose confidential patient records, financial information, and corporate data.

---

## Scope and Methodology

### Scope

- Client: Mediroza General Hospital
- Target: `https://medirozahospital.com`
- Assessment type: Black-box web application penetration test
- Duration: 5 days
- Testing boundary: Authorized target domain only

### Methodology

The assessment followed a structured approach:

1. Conducted reconnaissance on the target application.
2. Identified exposed entry points and restricted areas.
3. Analyzed authentication and session-management behavior.
4. Tested access controls and user input handling.
5. Identified and validated security vulnerabilities.
6. Demonstrated unauthorized access to sensitive patient data.
7. Analyzed and cracked the protection on retrieved PDF files.
8. Examined PDF metadata and embedded data for further exposure.
9. Documented findings, impact, risk ratings, and remediation recommendations.

### Tools Used

- Firefox
- Burp Suite
- curl
- Nmap
- WhatWeb
- Dirsearch
- ExifTool
- pdfinfo
- pdfcrack
- John the Ripper
- Binwalk

---

## Findings and Proof of Exploitation

### 1. Unauthorized Administrative Access

**Severity:** Critical

The application contained a weakness in its authentication mechanism that allowed unauthorized access to an administrative account. Once access was gained, restricted administrative functionality became available.

**Impact:**  
An attacker could gain privileged access to the application, access confidential data, and potentially compromise the confidentiality and integrity of hospital records.

**Proof of Exploitation:**  
Screenshots and request/response evidence were captured to demonstrate successful access to the administrative account and restricted area.

---

### 2. Broken Access Control and Patient Data Exposure

**Severity:** Critical

After gaining administrative access, I identified insufficient access-control enforcement around confidential patient PDF lab reports. This allowed the retrieval of restricted patient documents without proper authorization validation.

Using this vulnerability, I was able to download three confidential patient PDF lab reports.

**Impact:**  
Unauthorized access to patient medical records can lead to privacy violations, regulatory risk, reputational damage, and misuse of sensitive healthcare data.

**Proof of Exploitation:**  
Evidence was captured showing the manipulated request, successful access to the restricted area, and the downloaded patient PDF reports.

---

### 3. Weak PDF Password Protection

**Severity:** High

The three retrieved patient PDF reports were protected using password-based encryption. However, the passwords were weak enough to be recovered through targeted password analysis and cracking techniques.

After identifying the appropriate approach for each file, I successfully accessed the contents of all three PDF documents.

**Impact:**  
Weak PDF protection does not adequately secure sensitive medical documents. If an attacker obtains the files, they may be able to decrypt and read confidential patient information.

**Proof of Exploitation:**  
Screenshots and cracking evidence were captured to demonstrate successful access to the protected PDF contents.

---

### 4. Sensitive Metadata and Embedded Data Disclosure

**Severity:** High

Further analysis of the retrieved PDF files revealed sensitive information beyond the visible document content. By examining file properties, metadata, embedded objects, and hidden data, I identified a clue that pointed to an additional critical exposure on the server.

**Impact:**  
Metadata and embedded data can disclose internal paths, usernames, server details, or links to additional sensitive resources. This information can assist an attacker in escalating access or discovering further vulnerabilities.

**Proof of Exploitation:**  
Metadata analysis and embedded-object inspection were used to identify the information that led to the further server-side exposure.

---

### 5. Exposure of Employee Salary and Shareholder Information

**Severity:** Critical

By analyzing the clues obtained from the retrieved PDF files, I identified a further critical exposure on the client server. This exposure led to access to confidential hospital employee salary information and shareholder details.

**Impact:**  
Exposure of employee salary and shareholder information can result in privacy violations, financial fraud, corporate espionage, reputational damage, and legal or regulatory consequences.

**Proof of Exploitation:**  
Evidence was documented showing the exposure and the confidential data that was accessible through the identified weakness.

---

## Risk Rating

| Finding | Severity | Justification |
|---|---|---|
| Unauthorized administrative access | Critical | Provides direct access to privileged functionality and sensitive data |
| Broken access control and patient data exposure | Critical | Allows unauthorized retrieval of confidential patient records |
| Weak PDF password protection | High | Enables decryption of sensitive patient documents |
| Sensitive metadata and embedded data disclosure | High | Reveals information that leads to further server-side exposure |
| Payroll and shareholder data exposure | Critical | Exposes highly sensitive financial and corporate information |

---

## Recommendations and Remediation

### Immediate Actions

- Revoke and rotate compromised credentials.
- Invalidate active sessions and review privileged accounts.
- Remove exposed payroll, shareholder, and other sensitive files from publicly accessible locations.
- Enforce server-side authorization for every request involving patient reports or administrative functions.
- Restrict administrative access to authorized personnel only.
- Review server permissions, backups, and file-sharing configurations.

### Security Improvements

- Implement strong authentication controls and multi-factor authentication.
- Apply rate limiting and account lockout mechanisms.
- Use secure session management and rotate session identifiers after login.
- Enforce the principle of least privilege across all user roles.
- Validate all user input on the server side.
- Use parameterized queries to prevent injection attacks.
- Remove unnecessary metadata, embedded objects, and hidden data from PDF documents.
- Use strong encryption and proper key management for sensitive files.
- Implement logging and monitoring for access to sensitive data.

---

## Conclusion

This assessment demonstrated how weak authentication, broken access control, weak document protection, and sensitive metadata exposure can combine to create a serious security risk.

The most significant impact was the ability to gain unauthorized administrative access, retrieve patient PDF lab reports, crack their protection, and access sensitive employee salary and shareholder information.

Addressing these findings through stronger access controls, secure authentication, proper file handling, metadata sanitization, and continuous monitoring will significantly improve the security posture of the application.

---

## Disclaimer

This project was conducted in a controlled educational environment with written authorization. All sensitive information, credentials, and personal data have been redacted. This report is intended for educational and professional portfolio purposes only.
