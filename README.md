# Recruit - TryHackMe

## Overview

This room focuses on exploiting multiple web vulnerabilities to gain administrator access.

---

## Skills

- Directory Enumeration
- SSRF
- Information Disclosure
- SQL Injection
- Authentication

---

## Directory Enumeration

![Directory Enumeration](screenshots/01-directory-enumeration.png)

Hidden directories were discovered using DIRB.

---

## SSRF

![SSRF](screenshots/02-ssrf-config-disclosure.png)

The vulnerable endpoint allowed the server to fetch local resources through the `file://` scheme, exposing configuration data.

---

## Information Disclosure

![Information Disclosure](screenshots/03-information-disclosure.png)

Deployment emails revealed where sensitive credentials were stored.

---

## SQL Injection

![SQL Injection](screenshots/04-union-sql-injection.png)

A UNION-based SQL injection exposed administrator credentials.

---

## Administrator Access

![Administrator Access](screenshots/05-admin-dashboard-flag.png)

Successfully authenticated as the administrator and obtained the final flag.

---

## Vulnerabilities

- SSRF
- Information Disclosure
- SQL Injection
- Weak Credential Management

---

## Final Flag
