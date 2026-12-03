# bWAPP — Reconnaissance Findings Report

**Assessment type:** Reconnaissance & enumeration (no exploitation)
**Target:** bWAPP (buggy web application) — `http://localhost:8080/`, Docker container on a local Kali lab
**Tester:** Kalina Milanova
**Date:** 2026-12-03
**Scope:** The bWAPP container only. All testing performed in an isolated home lab on an intentionally vulnerable application.

> ⚠️ Educational exercise. bWAPP is deliberately insecure by design; the "findings" below are expected and intended for learning. No real system was tested.

---

## 1. Executive summary

Using only reconnaissance and enumeration — no exploitation — it was possible to fully map the application's attack surface and recover sensitive data directly. Within a short assessment, the following were obtained **without any authentication**:

- the **entire application database** as a downloadable file,
- **plaintext credentials** from multiple backup and data files,
- an **administrative page** reachable with no login,
- the application's **source code** and full server configuration.

The root causes are classic and well understood: files left in the web root, directory listing enabled, verbose error/version disclosure, and an end-of-life software stack.

---

## 2. Methodology

| Phase | Activity | Tools |
|-------|----------|-------|
| Environment | Identify the container, ports, interfaces | `docker`, `ss` |
| Information gathering | Headers, robots.txt, tech stack, directory listing | `curl`, `whatweb` |
| Port scanning | Full TCP scan, host vs container | `nmap` |
| Content discovery | Brute-force hidden files/paths | `gobuster` |
| Vulnerability scan | Automated web scan + manual cross-check | `nikto` |

---

## 3. Findings by severity

| # | Finding | Severity |
|---|---------|----------|
| 1 | Entire database downloadable (`/db/bwapp.sqlite`) | 🔴 Critical |
| 2 | Plaintext credentials in web-accessible files | 🔴 Critical |
| 3 | Unauthenticated admin page (`/admin/`) | 🔴 Critical |
| 4 | Full configuration disclosure (`phpinfo.php`) | 🟠 High |
| 5 | Source-code & config disclosure (`portal.bak`, `web.config`) | 🟠 High |
| 6 | Installer and backdoor left in place (`install.php`, `backdoor.php`) | 🟠 High |
| 7 | End-of-life software stack | 🟠 High |
| 8 | Directory listing enabled site-wide | 🟡 Medium |
| 9 | Credential reuse (app accounts = database accounts) | 🟡 Medium |
| 10 | Weak cookie flags & missing security headers | 🟡 Medium |
| 11 | Version/information disclosure (banners, robots.txt, /icons) | 🔵 Low |

---

## 4. Detailed findings

### 1. 🔴 Entire database downloadable
**Evidence:** `/db/` has directory listing enabled and exposes `bwapp.sqlite` (12 KB), the application's full SQLite database.
**Impact:** Any unauthenticated visitor can download every user record and password in a single file — a complete data breach.
**Remediation:** Move the database outside the web root; disable directory listing (`Options -Indexes`).

### 2. 🔴 Plaintext credentials in web-accessible files
**Evidence:** `/passwords/heroes.xml` (6 users, plaintext passwords); `/passwords/wp-config.bak` (MySQL `thor`/`As****`); `/passwords/web.config.bak` and `/web.config` (SQL Server `wolverine`/`Lo****`, host `bee-box`).
**Impact:** Direct credential theft without any attack.
**Remediation:** Remove backup/data files from the web root; never store credentials in plaintext; hash passwords.

### 3. 🔴 Unauthenticated admin page
**Evidence:** `/admin/` opens a settings page with no login, showing security level and static credentials (`bee/b**`).
**Impact:** Broken access control (OWASP Top 10 A01). Configuration and credentials exposed to anonymous users.
**Remediation:** Require authentication/authorization on all admin functions.

### 4. 🟠 Full configuration disclosure — phpinfo
**Evidence:** `/phpinfo.php` and `/admin/phpinfo.php` output full PHP config: OS/kernel, `DOCUMENT_ROOT=/var/www/html`, run-as user `www-data`, internal IP `172.17.0.2`, session & `security_level` cookies.
**Impact:** Hands an attacker the exact environment needed to plan upload/LFI/RCE attacks.
**Remediation:** Remove all `phpinfo()` pages from production; set `expose_php = Off`.

### 5. 🟠 Source-code & configuration disclosure
**Evidence:** `/portal.bak` returns the PHP source of `portal.php` as text; `web.config` served as plaintext at the root.
**Impact:** Reveals internal structure, logic (user input flowing into a redirect header), and configuration — turns black-box into white-box for an attacker.
**Remediation:** Remove backup files; configure the server not to serve `.bak`/config files.

### 6. 🟠 Installer and backdoor left in place
**Evidence:** `/install.php` (200) and `/backdoor.php` (200) are present and reachable.
**Impact:** Installers can often reset/reconfigure an app; a backdoor file is a direct compromise vector.
**Remediation:** Delete installers after setup; never deploy backdoor/debug files.

### 7. 🟠 End-of-life software stack
**Evidence:** Apache 2.4.7 (2013), PHP 5.5.9 (EOL 2016), MySQL 5.5, Ubuntu 14.04 — confirmed via headers, nmap and the MySQL package string.
**Impact:** Unpatched, publicly documented vulnerabilities.
**Remediation:** Upgrade to supported versions; patch regularly.

### 8. 🟡 Directory listing enabled site-wide
**Evidence:** Indexing on `/passwords/`, `/documents/`, `/images/`, `/apps/`, `/db/`, `/stylesheets/`.
**Impact:** Exposes files never linked from the site, including sensitive ones.
**Remediation:** `Options -Indexes` globally.

### 9. 🟡 Credential reuse
**Evidence:** App users `thor` and `wolverine` (heroes.xml) use the same passwords as the MySQL and SQL Server database accounts.
**Impact:** One leaked credential compromises multiple systems (credential stuffing).
**Remediation:** Unique credentials per system; enforce a password policy.

### 10. 🟡 Weak cookie flags & missing security headers
**Evidence:** `PHPSESSID` and bWAPP cookies (`admin`, `secret`, `top_security`) set without `HttpOnly`; no CSP, X-Content-Type-Options, HSTS, Referrer-Policy.
**Impact:** Easier session theft via XSS; no defense-in-depth against clickjacking/sniffing.
**Remediation:** Set `HttpOnly`, `Secure`, `SameSite`; add standard security headers.

### 11. 🔵 Version / information disclosure
**Evidence:** `Server` and `X-Powered-By` banners on every page; `robots.txt` advertising sensitive paths; `/icons/README` default file.
**Impact:** Low on its own, but accelerates every other attack.
**Remediation:** `ServerTokens Prod`, `ServerSignature Off`, `expose_php = Off`; don't list sensitive paths in robots.txt.

---

## 5. Attack surface summary

Reconnaissance alone (no exploitation) produced:

- **Data exposed:** full database, multiple credential files, application source code
- **Entry points:** unauthenticated `/admin/`, `install.php`, `backdoor.php`, `/soap/` service, file upload (10 MB)
- **Environment known:** run-as `www-data`, docroot `/var/www/html`, Docker network `172.17.0.0/16`, end-of-life stack

## 6. Lesson: manual vs automated

Nikto (automated) confirmed the noisy issues (versions, headers, indexing) in seconds, but **missed every critical finding** — the downloadable database, the credential files, the source disclosure — because those require understanding what a file *means*, not matching a signature. It also produced false positives (e.g. a 2002 OmniHTTPD XSS matched only by the filename `test.php`). **Automated scanning and manual recon are complementary; neither replaces the other.**

---

*Prepared as part of a cybersecurity learning project. All testing confined to an isolated lab.*
