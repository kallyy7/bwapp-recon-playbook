# bWAPP 05 — Web Vulnerability Scanning (Nikto)

**Type:** Active reconnaissance / automated vulnerability scanning
**Target:** `http://localhost:8080/` (bWAPP in Docker)
**Date:** 2026-12-03

---

## 1. What is it?

<!-- In your own words: what Nikto is, how an automated web scanner differs from
     manual enumeration, why it is very noisy/active, and its limitation (false positives) -->

---

## 2. Hypothesis (before running)

We already found manually (B02–B04): outdated Apache 2.4.7 / PHP 5.5, directory
listing, `/admin/`, `phpinfo.php`, backup files, missing security headers.

**My prediction:** Nikto will confirm most of these automatically, and may add ...
<!-- fill in what else you expect it to catch -->

---

## 3. How did I do it?

```bash
nikto -h http://localhost:8080/ -o nikto-root.txt
```

Flags:
- `-h` host/URL to scan
- `-o` save the report to a file (format inferred from extension; `.html`, `.csv`, `.xml` also work)
- `-Tuning` can limit test types (e.g. `-Tuning 1234` for specific checks)

---

## 4. What did I find, and why does it matter?

Raw report: `raw/nikto-root.txt` (git-ignored).

### A) Confirmed what we already found manually

| Nikto finding | We found it in |
|---------------|----------------|
| PHP 5.5.9 and Apache 2.4.7 outdated | B02 (headers), B03 (nmap) |
| Directory indexing on `/images/`, `/passwords/`, `/documents/`, `/apps/`, `/db/`, `/stylesheets/` | B02, B04 |
| robots.txt entries (`/admin/`, `/passwords/`, ...) returning 200 | B02 |
| `PHPSESSID` cookie without `HttpOnly` | B04 (login headers) |
| `web.config` accessible | B02, B04 |
| `phpinfo.php` output found | B04 |
| `install.php` found | B04 |
| `/admin/` login section | B02 |
| Missing security headers (CSP, X-Content-Type-Options, HSTS, ...) | B04 |

→ Nikto validated our manual work in seconds. Good as a fast cross-check.

### B) New things Nikto found that we missed

| Nikto finding | Why it's useful |
|---------------|-----------------|
| `/update.php` sets cookies `admin`, `secret`, `top_security`, `movie_genre`, ... (no HttpOnly) | We saw `update.php` in gobuster but it was empty (size 0) and we skipped it. Nikto triggered it and revealed **bWAPP's security cookies** — all client-side, all without HttpOnly. Worth investigating. |
| `/admin/phpinfo.php` | A **second** phpinfo page, inside `/admin/`. We only checked the root one. |
| `/icons/README` | Apache's default file — minor version/info disclosure we didn't look for. |

### C) ⚠️ False positives — why manual verification matters

| Nikto claim | Reality |
|-------------|---------|
| `/test.php` vulnerable to XSS (CVE-2002-1455, "OmniHTTPD") | **False positive.** Nikto matched the *filename* `test.php` to a 2002 OmniHTTPD bug. Our gobuster showed `test.php` is empty (size 0) — not OmniHTTPD at all. |
| `/config.inc` "DotBr 0.1 config with usernames and passwords" (OSVDB-5092) | **Likely false positive** — a filename-signature match, not a real DotBr install. Needs manual check. |
| `/admin/phpinfo.php` "Immobilier allows phpinfo()" | The phpinfo page is **real**, but the "Immobilier" product attribution is a wrong signature match. |

Automated scanners match signatures (often just filenames), so they **guess** at the product. Only manual checking confirms what's real — exactly the judgement our B02–B04 work built.

### D) 🔴 What manual recon caught that Nikto MISSED

Nikto did **not** report the most severe findings:

- `/db/bwapp.sqlite` — the **entire downloadable database** (Nikto saw `/db/` indexing, but not that a full DB sits inside it)
- `heroes.xml`, `wp-config.bak` — **plaintext credentials**
- `portal.bak` — **source-code disclosure**
- the `/soap/` web service, `backdoor.php`
- **credential reuse** between app users and databases

These are *context* and *logic* issues — they need a human who understands what a file means. A scanner that matches signatures can't see that an indexed folder contains the crown jewels.

### Anything manual recon caught that Nikto missed?

Yes — the highest-impact findings (see section D). This is the core lesson of the whole project.

### Security takeaways

- Automated scanners are a fast **cross-check**, not a replacement for thinking.
- Nikto confirmed the noise (versions, headers, indexing) but **missed the crown jewels** (downloadable DB, credentials, source code).
- Every scanner finding needs manual verification — several here were false positives based on filename matching.
- Best practice: run the scanner **and** do manual recon; each catches what the other misses.

---

## 5. Open questions / next steps

- [x] Cross-check Nikto's hits against B02–B04 — mostly confirmed; a few new, a few false positives
- [x] Note false positives — test.php/OmniHTTPD, config.inc/DotBr, Immobilier attribution
- [ ] Investigate `/update.php` and its `admin`/`secret`/`top_security` cookies
- [ ] Check `/admin/phpinfo.php` and `/config.inc`
