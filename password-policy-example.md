# ACME Healthcare   - EXAMPLE
## Password Security and Credential Management Policy  -  Example
**Version:** 1.0  
**Status:** ______  
**Last Updated:** ______  

---

# Table of Contents
1. [Purpose](#1-purpose)  
2. [Scope](#2-scope)  
3. [Related Standards / References](#3-related-standards--references)  
4. [Definitions](#4-definitions)  
5. [Policy Statements](#5-policy-statements)  
6. [Requirements](#6-requirements)  
   - [6.1 Password Complexity Requirements](#61-password-complexity-requirements)  
   - [6.2 Password Rotation & Reuse](#62-password-rotation--reuse)  
   - [6.3 Password Storage Requirements](#63-password-storage-requirements)  
   - [6.4 Account Review & Deactivation](#64-account-review--deactivation)  
   - [6.5 Account Lockout Thresholds](#65-account-lockout-thresholds)  
   - [6.6 Privileged Accounts](#66-privileged-accounts)  
7. [Enforcement & Sanctions](#7-enforcement--sanctions)  
8. [Exceptions](#8-exceptions)  
9. [Review Cycle](#9-review-cycle)  
10. [Policy Approval](#10-policy-approval)  
11. [Author](#11-author)  

---

# 1. Purpose
The purpose of this policy is to establish mandatory password creation, usage, and protection requirements for all ACME Healthcare employees, contractors, and third-party providers.  
This policy aims to prevent unauthorized access to ACME systems and confidential patient information after an internal assessment revealed that **40% of organizational passwords were cracked** within hours.

---

# 2. Scope
This policy applies to:

- All ACME Healthcare employees  
- Contracted personnel  
- Third-party vendors with system access  
- All systems, applications, databases, medical devices, and cloud platforms managed by ACME Healthcare  

---

# 3. Related Standards / References
- **NIST SP 800-63B** – Digital Identity Guidelines  
- **NIST SP 800-53** – AC-2, IA-5  
- **ISO/IEC 27001:2022** – A.5.17, A.8.2, A.8.3  
- **HIPAA Security Rule** – §164.308(a)(5)  
- **CIS Controls v8** – Controls 5 & 6  

---

# 4. Definitions
| Term | Definition |
|------|------------|
| **Password** | A secret string used to authenticate a user. |
| **Privileged Account** | Any account with administrative or elevated access rights. |
| **Inactive Account** | A user account not used for ≥ 30 days. |
| **Orphaned Account** | An account assigned to a user no longer employed or contracted by ACME. |
| **MFA** | Multi-factor authentication using two or more verification factors. |

---

# 5. Policy Statements
All users must comply with the password creation, storage, and usage requirements defined within this policy.  
Passwords must be strong, unique, and protected at all times.  
Sharing, reusing, or improperly storing passwords is **strictly prohibited**.

---

# 6. Requirements

## 6.1 Password Complexity Requirements
All ACME passwords must meet the following minimum standards:

- Minimum length: **12 characters**  
- Must include:  
  - Uppercase letters  
  - Lowercase letters  
  - Numbers  
  - Special characters  
- Must not contain personal information (names, birthdates, employee IDs)  
- Must not include dictionary words or predictable sequences  
- **MFA is required** for all remote access, VPN, cloud applications, and systems containing PHI  


## 6.2 Password Rotation & Reuse
- Passwords must be changed every **90 days**  
- Users may not reuse any of their last **8 passwords**  
- New passwords must pass the ACME password strength checker  


## 6.3 Password Storage Requirements
- Passwords must be stored only using approved modern hashing algorithms (bcrypt, PBKDF2, scrypt, Argon2)  
- **Plaintext password storage is strictly prohibited**  
- Systems must use salted hashing and secure credential storage mechanisms  


## 6.4 Account Review & Deactivation
To reduce credential exposure and minimize attack surface, ACME shall maintain strict lifecycle management for all user accounts.

- Regular identification of **inactive, unused, or orphaned** accounts  
- Timely **deactivation and removal** of such accounts  
- Enforcement of **least-privileged access** throughout the lifecycle  
- **Quarterly access reviews**, including validation of roles, privileges, and necessity  
- Applies to on-premise, cloud, and directory systems  


## 6.5 Account Lockout Thresholds
- After **5 failed login attempts**, the account will lock for **15 minutes**  
- Repeated lockouts must be reported as potential security incidents  


## 6.6 Privileged Accounts
- Administrators must use **separate privileged accounts**  
- Privileged account passwords must be changed every **60 days**  
- **MFA is mandatory** for all admin-level accounts  


# 7. Enforcement & Sanctions
Non-compliance may result in:

- Mandatory security/password hygiene training  
- Formal written warnings  
- Temporary suspension of network or system access  
- Revocation of privileged rights  
- Supervisor reauthorization requirements  
- Suspension pending investigation  
- Termination for severe or intentional violations  

Employees, contractors, and third parties may also face **legal consequences** under HIPAA, GDPR, or other regulations if violations involve unauthorized access or disclosure of PHI.

ACME reserves the right to escalate violations to regulatory authorities or law enforcement when required.


# 8. Exceptions
Any exception to this policy must be approved by the **Information Security Manager**, documented, justified, and assigned an expiration date.

---

# 9. Review Cycle
This policy will be reviewed annually or upon significant environmental, regulatory, or security changes.

---

# 10. Policy Approval
This policy has been reviewed and approved by:

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Information Security Manager | __________________ | — | __________ |
| Compliance Office | __________________ | — | __________ |

**Effective Date:** ____________  
**Next Review Date:** ____________

---

# 11. Author
**Dor Amihai — Advocate & Cybersecurity Specialist**  
LinkedIn: https://www.linkedin.com/in/dor-amihai-3b141a9b  
GitHub: https://github.com/cyb3rDor
