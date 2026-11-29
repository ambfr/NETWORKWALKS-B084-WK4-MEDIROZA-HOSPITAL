# Mediroza General Hospital — Penetration Testing Report

> ⚠️ Conducted under written authorization as part of a controlled educational
> exercise (NetworkWalks Cybersecurity Internship, Batch B083). Testing was limited
> strictly to the agreed scope — no social engineering, no denial of service, no
> testing outside the target domain.

---

## 1. Executive Summary

A black-box penetration test was conducted against Mediroza General Hospital's
web infrastructure (`https://medirozahospital.com`) over a 5-day engagement.
The assessment identified **7 findings ranging from Medium to Critical severity**.

The overall risk to the client is rated **Critical**. Multiple weaknesses —
including an authentication bypass on the patient portal and an unauthenticated,
publicly accessible database backup — combined to expose confidential medical
records, employee compensation data, national identification numbers, and
corporate ownership information to any unauthenticated visitor.

---

## 2. Scope & Methodology

- **Target:** `https://medirozahospital.com`
- **Type:** Full black-box penetration test
- **Rules of engagement:** Testing limited to the target domain only. No social
  engineering, no denial-of-service testing, no testing outside agreed scope.
- **Authorization:** Written authorisation provided by the client for security
  testing on their web infrastructure.

**Tools used:** `whois`, `whatweb`, `nslookup`, `curl`, `wafw00f`, `dnsrecon`,
`gobuster`, manual SQL injection testing, `pdf2john`, `pikepdf`, `john`, `qpdf`.

**Approach:**
1. Passive reconnaissance to fingerprint the target's infrastructure, hosting,
   and exposed paths
2. Directory enumeration to identify hidden/unlinked application paths
3. Authentication testing on login forms (username enumeration, SQL injection)
4. Exploitation of discovered access to retrieve and decrypt confidential files
5. Metadata and backup analysis to identify further exposure
6. Documentation of all findings with proof-of-exploitation

**Limitations:** Assessment was time-boxed to 5 days and restricted to the web
application layer only (no network/infrastructure pentest, no social engineering).

---

## 3. Findings & Proof of Exploitation

### 3.1 Reconnaissance Summary

Initial footprinting was performed using multiple Kali tools to profile the
target before any active testing began.

![whois](w4-whois.png)
![nslookup](w4-nslookup.png)
![curl headers](w4-curl.png)
![wafw00f](w4-waoof.png)
![dnsrecon](w4-dnsrecon.png)
![gobuster](w4-gobuster.png)
![robots.txt](w4-curl-robots.png)

Directory enumeration via `gobuster` revealed hidden paths (`/staff/`, `/old/`,
`/patient/`), later confirmed as unauthenticated directory listings.

![staff directory listing](w4-staffpage.png)
![old directory listing](w4-oldpage.png)

---

### 3.2 SQL Injection — Authentication Bypass (Critical)

The patient portal login was vulnerable to a classic SQL injection
authentication bypass. Submitting the following in the username field, with
any value in the password field, granted unauthenticated access:

```
admin'-- -
```

The application's query was unsanitized and interpreted the trailing comment
as commenting out the password check entirely, returning a valid authenticated
session. This directly led to unauthorized access to 3 confidential patient
lab report PDFs.

![login form fields](w4-curl-login.png)
![successful login bypass](w4-pateintlogiin.png)

---

### 3.3 Username Enumeration (Medium)

The login form returned distinct error messages depending on whether a
submitted username existed in the database:
- Unknown username → `"Username not found"`
- Valid username, wrong password → `"Password incorrect"`

This allows an attacker to confirm valid usernames (e.g., `admin`) prior to
launching a targeted brute-force or injection attack, significantly narrowing
the attack surface.

---

### 3.4 Verbose SQL Error Disclosure (Medium)

During injection testing, the application returned a raw MySQL error directly
to the browser:

```
Warning: mysqli_query(): You have an error in your SQL syntax; check the manual
that corresponds to your MySQL server version for the right syntax to use near ''#' at line 1
```

Exposing database engine errors to end users leaks internal query structure
and confirms the application is vulnerable to injection-based attacks, aiding
further exploitation.

---

### 3.5 Publicly Exposed Database Backup (Critical)

Directory listing was enabled on `/old/`, exposing a legacy database backup
file (`mediroza_db_backup_2019.sql`) with no authentication required:

```
https://medirozahospital.com/old/mediroza_db_backup_2019.sql
```

The backup contained two full database tables:
- `staff` — 30 records including full names, job titles, departments, emails,
  phone numbers, **national ID numbers**, monthly salaries, and dates joined
- `shareholders` — 10 records including shareholder names, share percentages,
  shares held, and share class

![old directory curl](w4-curl-old.png)
![staff table dump](w4-m3-staff1.png)
![staff table dump continued](w4-m3-staff2.png)
![shareholders table](w4-m3-shareholders.png)

---

### 3.6 PII Exposure — National ID Numbers (Critical)

In addition to salary data, the same backup exposed **national identification
numbers** for all 30 staff members — a severe PII leak independent of the
financial data exposure, with implications for identity theft and regulatory
non-compliance (e.g., POPIA in South Africa).

![national ID exposure](w4-m3-staff1.png)

---

### 3.7 Directory Listing Enabled (High)

Multiple application directories had directory listing enabled, allowing
enumeration of files without authentication:

- `/staff/` → revealed `login.php`
- `/old/` → revealed the database backup (see 3.5)
- `/patient/` → revealed login and report paths

![staff listing](w4-staffpage.png)
![old listing](w4-oldpage.png)

---

### 3.8 Weak Passwords on Confidential Patient Documents (High)

The 3 retrieved patient lab report PDFs were password-protected, but all 3
were cracked within seconds using a standard dictionary attack (`rockyou.txt`):

| File | Password |
|---|---|
| `patient_report_1.pdf` | `123456` |
| `patient_report_2.pdf` | `password` |
| `patient_report_3.pdf` | `!@#$%^&` |

Despite encryption being present, trivially weak passwords rendered the
protection ineffective, exposing confidential patient medical data.

![john executable setup](john-exe-file.png)
![johnny GUI](johny.png)
![password crack process](pass-crack.png)
![pdf cracked result](pdfcracked.png)
![pm2 crack attempt](pm2.png)
![pm2 crack result](pm2passcrack.png)
![pdf password cracked confirmation](w4-pdfpasscracked.png)
![report 1 opened](w4-rep1pdf.png)
![report 2 opened](w4-rep2pdf.png)
![report 3 opened](w4-rep3pdf.png)
![cracking evidence](rep-ss.png)

---

## 4. Risk Rating Summary

| # | Finding | Risk |
|---|---------|------|
| 1 | SQL Injection — authentication bypass | **Critical** |
| 2 | Username enumeration | Medium |
| 3 | Verbose SQL error disclosure | Medium |
| 4 | Publicly exposed database backup | **Critical** |
| 5 | PII exposure (national ID numbers) | **Critical** |
| 6 | Directory listing enabled | High |
| 7 | Weak PDF passwords on patient documents | High |

**Overall Risk: Critical**

---

## 5. Recommendations & Remediation

1. **Fix SQL injection (3.2):** Use parameterized queries / prepared statements
   for all database interactions. Never concatenate user input into SQL strings.
2. **Standardize login errors (3.3):** Return a single generic message
   (`"Invalid username or password"`) regardless of which field was wrong.
3. **Disable verbose error output (3.4):** Turn off `display_errors` in production;
   log errors server-side only, never render them to the client.
4. **Remove public backups (3.5):** Delete `/old/` and all legacy backup files
   from the web root entirely; store backups outside the publicly served directory,
   encrypted, with access control.
5. **Minimize PII storage (3.6):** Avoid storing national ID numbers in plaintext
   where not strictly necessary; encrypt sensitive fields at rest.
6. **Disable directory listing (3.7):** Set `Options -Indexes` (Apache) or
   equivalent LiteSpeed configuration across all directories.
7. **Enforce strong password policy (3.8):** Require minimum length/complexity
   for any password-protected document; consider replacing document-level
   passwords with proper access-controlled download links tied to authentication.

---

## Disclaimer

This assessment was conducted strictly within an authorized, controlled training
environment. These techniques must never be applied to any system without
explicit written permission from the owner.
