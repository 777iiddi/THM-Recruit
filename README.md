# Recruit - TryHackMe

## Overview

Recruit is a web security room on TryHackMe that demonstrates how multiple vulnerabilities can be chained together to compromise a web application. During this assessment, I performed reconnaissance, identified hidden resources, exploited an SSRF vulnerability to disclose sensitive configuration data, leveraged SQL Injection to retrieve administrator credentials, and successfully obtained administrative access.

---

## Room Information

| Platform | Difficulty | Category |
|----------|------------|----------|
| TryHackMe | Easy | Web Security |

---

## Skills Practiced

- Directory Enumeration
- Server-Side Request Forgery (SSRF)
- Information Disclosure
- SQL Injection (UNION-Based)
- Authentication
- Web Application Security Assessment

---

## Tools Used

- DIRB
- Burp Suite
- Firefox
- SQL Payloads

---

# Attack Chain

```text
Recon
    │
    ▼
Directory Enumeration
    │
    ▼
Information Disclosure
    │
    ▼
SSRF
    │
    ▼
Configuration File Disclosure
    │
    ▼
HR Credentials
    │
    ▼
HR Login
    │
    ▼
SQL Injection
    │
    ▼
Administrator Credentials
    │
    ▼
Administrator Login
    │
    ▼
Flag Captured
```

---

# 1. Directory Enumeration

Used DIRB to enumerate hidden directories exposed by the web server.

**Screenshot**

![Directory Enumeration](Screenshots/01-directory-enumeration.png)

Interesting directories discovered:

- `/mail`
- `/phpmyadmin`
- `/assets`

---

# 2. Information Disclosure

Exploring the mail directory revealed deployment emails containing valuable information about the application.

**Screenshot**

![Information Disclosure](Screenshots/03-information-disclosure.png)

The email indicated:

- HR credentials were stored inside `config.php`
- Administrator credentials were stored in the database

---

# 3. Server-Side Request Forgery (SSRF)

The endpoint accepted user-controlled input that could retrieve local resources using the `file://` URI scheme.

This allowed disclosure of the application's configuration file and exposed the HR password.

**Screenshot**

![SSRF](Screenshots/02-ssrf-config-disclosure.png)

---

# 4. HR Login

Using the credentials obtained from the configuration file, I successfully authenticated as the HR user and accessed the HR dashboard.

---

# 5. SQL Injection

The candidate search functionality was vulnerable to a UNION-based SQL Injection.

By exploiting this vulnerability, administrator credentials were extracted from the backend database.

**Screenshot**

![SQL Injection](Screenshots/04-union-sql-injection.png)

---

# 6. Administrator Access

Using the recovered administrator credentials, I authenticated as the administrator and successfully captured the final flag.

**Screenshot**

![Administrator Access](Screenshots/05-admin-dashboard-flag.png)

---

# Vulnerabilities Identified

- Server-Side Request Forgery (SSRF)
- Information Disclosure
- UNION-Based SQL Injection
- Weak Credential Management

---

# Lessons Learned

This room demonstrates how several medium-severity vulnerabilities can be chained together to fully compromise a web application. It highlights the importance of:

- Restricting server-side URL fetching.
- Protecting sensitive configuration files.
- Preventing information disclosure.
- Using parameterized SQL queries.
- Properly managing application credentials.

---

# Final Flag

```
THM{LOGGED_IN_ADM1N1}
```

---

## Author

**Mehdi Haidi**

- TryHackMe: https://tryhackme.com/p/777iiddi
- GitHub: https://github.com/777iiddi
