# bWAPP 07 — Authenticated Reconnaissance

**Type:** Active reconnaissance, with a valid session
**Target:** bWAPP in Docker (`http://localhost:8080/`)
**Credentials:** bee / b** (default bWAPP creds, found in B02 /admin)
**Date:** 2026-12-03

---

## 1. What is it?

<!-- In your own words: why re-running discovery WITH a logged-in session matters,
     and how it differs from the anonymous recon in B02-B04 -->

---

## 2. Hypothesis (before)

Anonymously, `portal.php` returned `302 -> login.php` (B02). Most of the app is behind the login.

**My prediction:** once logged in, discovery will reveal ...
<!-- what new pages do you expect to appear? -->

---

## 3. How did I do it?

```bash
# 1. Log in and save the session cookie
curl -s -c cookies.txt \
  -d "login=bee&password=bug&security_level=0&form=submit" \
  http://localhost:8080/login.php

# 2. Confirm we're authenticated — portal.php now returns the bug menu, not a redirect
curl -s -b cookies.txt http://localhost:8080/portal.php | grep -c "<option"

# 3. List every vulnerability page bWAPP exposes (the real attack surface)
curl -s -b cookies.txt http://localhost:8080/portal.php \
  | grep -oE "value='[a-z0-9_]+'" | sort -u

# 4. Re-run content discovery WITH the session (compare to anonymous B04)
PHPSESSID=$(awk '/PHPSESSID/{print $7}' cookies.txt)
gobuster dir -u http://localhost:8080/ \
  -w /usr/share/wordlists/dirb/common.txt -x php \
  -c "PHPSESSID=$PHPSESSID; security_level=0"
```

---

## 4. What did I find, and why does it matter?

| View | portal.php | Pages visible |
|------|-----------|---------------|
| Anonymous (B02) | 302 -> login.php | ~0 (locked out) |
| Authenticated | 200, full menu | **150+ vulnerability entries** (IDs 0–156) |

### New pages visible only when authenticated

- Anonymous: `portal.php` → 302 redirect, effectively **0** pages reachable.
- Authenticated (bee/bug): the bug menu renders **150+ entries** — the full bWAPP vulnerability catalogue.
- Note: the dropdown `value='N'` are **numeric bug IDs**, not filenames. The id→name→filename map lives in `bugs.txt` (readable even anonymously — info leak), while the pages themselves need a session.

### Security takeaways

- The entire application surface (150+ pages) is gated behind one login — anonymous recon saw none of it. **Authenticated discovery is essential** or you miss ~100% of the app.
- `bugs.txt` leaks the catalogue of features/pages to anonymous users even though the pages need auth — an information-disclosure finding in its own right.

### Security takeaways

-

---

## 5. Open questions / next steps

- [ ] Does the session ID change after login? (compare pre/post — session fixation, B02 open item)
- [x] Map the vulnerability categories — organised by OWASP Top 10 (A1–A10), ~150 pages
- [ ] Try each security level (0/1/2) — does the page set change?

### Vulnerability catalogue (authenticated portal.php)

The authenticated menu is organised by **OWASP Top 10** — the attack surface maps straight onto a methodology:

| OWASP category | Example bWAPP pages |
|----------------|---------------------|
| A1 Injection | SQLi (many variants), OS command, HTML, iFrame, LDAP, XML/XPath, SSI, mail header |
| A2 Broken Auth & Session Mgmt | insecure login forms, weak/forgotten passwords, logout mgmt, CAPTCHA bypass, password attacks |
| A3 Cross-Site Scripting (XSS) | reflected (GET/POST/AJAX/JSON/XML/eval/custom header/back button…), stored |
| A4 Insecure Direct Object References | IDOR variants |
| A5 Security Misconfiguration | A.I.M. no-auth mode, cross-domain/cross-origin policy files, clear-text HTTP |
| A6 Sensitive Data Exposure | base64 "secret", BEAST/CRIME/BREACH, clear-text credentials |
| A7 Missing Functional Level Access Control | — |
| A8 CSRF | change password / change secret / transfer amount |
| A9 Using Known Vulnerable Components | buffer overflow, Shellshock-era, SAMBA arbitrary file access |
| A10 Unvalidated Redirects & Forwards | open redirect pages |

~150 vulnerability pages total, spanning every OWASP Top 10 category.

> **Full circle:** this catalogue is organised exactly like the OWASP Top 10 that the [web-app-pentest-checklist] project is built around. bWAPP = the practice range; the checklist = the methodology. Each bWAPP page is a place to practise one checklist item.

### bugs.txt — id/name → filename map (readable anonymously)

`curl -s http://localhost:8080/bugs.txt` returns `name,filename` per line, e.g.:

```
OS Command Injection,commandi.php
SQL Injection (GET/Search),sqli_1.php
SQL Injection - Blind - Time-Based,sqli_15.php
XML/XPath Injection (Login Form),xmli_1.php
```

| Finding | Why it matters |
|---------|----------------|
| `bugs.txt` lists the **exact filename** of every vulnerability page | A precise roadmap of the whole app — no brute forcing needed. |
| Readable **without authentication** (200, confirmed in B04) | The catalogue of pages leaks to anonymous users even though the pages need a session — information disclosure. Combined with a stolen/weak session, it's the full map. |
| ~150 entries grouped by OWASP A1–A10 | Direct targets for the next (testing) phase. |

> Save the full map: `curl -s http://localhost:8080/bugs.txt -o raw/bugs.txt` (git-ignored).

