# bWAPP 02 — Light Information Gathering

**Type:** Low-noise active recon (requests a normal visitor would send)
**Target:** `http://localhost:8080/` (bWAPP in Docker)
**Date:** 2026-12-03

---

## 1. What is it?

Before scanning or attacking, collect what the web server tells about itself for free: HTTP response headers, `robots.txt`, and the technology stack. These requests look like ordinary browsing and leave almost no noise.

---

## 2. How did I do it?

```bash
curl -I http://localhost:8080/          # response headers only
curl http://localhost:8080/robots.txt   # crawler rules
whatweb http://localhost:8080/          # technology fingerprinting
```

![HTTP headers](img/curl-headers.png)
![robots.txt](img/robots-txt.png)
![whatweb](img/whatweb.png)

---

## 3. What did I find, and why does it matter?

### HTTP headers

| Header | Value | Why it matters |
|--------|-------|----------------|
| Status | `302 Found` → `Location: portal.php` | The root redirects to `portal.php` (entry point; unauthenticated users likely end up at the login page). |
| `Server` | `Apache/2.4.7 (Ubuntu)` | **Version disclosure.** Exact web server version + OS. Apache 2.4.7 dates from 2013. |
| `X-Powered-By` | `PHP/5.5.9-1ubuntu4.14` | **Version disclosure.** PHP 5.5 has been end-of-life since 2016. The `1ubuntu4.x` package suffix points to **Ubuntu 14.04 (Trusty)**, which is also end-of-life. |

→ An attacker can now search for known vulnerabilities for these exact versions (e.g. `searchsploit`, CVE databases).
→ Fix: `ServerTokens Prod` + `ServerSignature Off` in Apache, `expose_php = Off` in `php.ini`.

### robots.txt

```
User-agent: GoodBot   Disallow:            (everything allowed)
User-agent: BadBot    Disallow: /          (everything blocked)
User-agent: *         Disallow: /admin/
                      Disallow: /documents/
                      Disallow: /images/
                      Disallow: /passwords/
```

| Finding | Why it matters |
|---------|----------------|
| `/admin/`, `/documents/`, `/passwords/` listed as disallowed | `robots.txt` is **not access control** — it's a polite request to search engines. For an attacker it's a **map of interesting directories**. `/passwords/` is an obvious target. |
| GoodBot / BadBot rules | Rules are only honoured by bots that choose to follow them; a malicious crawler ignores them. |

### whatweb

Confirms the header findings automatically: `Apache 2.4.7`, `Ubuntu Linux`, `PHP 5.5.9-1ubuntu4.14`, redirect to `portal.php`.
It also shows `IP[::1]` — `localhost` resolved to the **IPv6 loopback**, consistent with the `[::]:8080` port mapping found in [B01](../bwapp-01-environment/).

### Directories from robots.txt

Opened the "disallowed" paths in the browser.

![/passwords/](img/dir-passwords.png)
![/admin/](img/admin-settings.png)
![/documents/](img/dir-documents.png)

| Path | What I saw | Why it matters |
|------|------------|----------------|
| `/passwords/` | **Directory listing enabled**: `heroes.xml` (1.2K), `web.config.bak` (7.4K), `wp-config.bak` (1.5K) | Anyone can browse the folder. **Backup config files** (`.bak`) are not executed by PHP — the server returns them as plain text, so their contents (often DB hosts, usernames, passwords, keys) can be read directly. `web.config` = IIS/ASP.NET config, `wp-config` = WordPress config. |
| `/admin/` | Settings page opens **without logging in**: Security Level `low`, SMTP server (empty), A.I.M. IP `6.6.6.6` (no-authentication mode for scanners), Evil Bee Mode `0`, static credentials **`bee/bug`** | **Broken Access Control** — an admin page with configuration and credentials is reachable by an anonymous user. |
| `/documents/` | **Directory listing enabled**: 6 movie PDFs + `bWAPP_intro.pdf` (4.8M) | Exposes every file in the folder, including ones never linked from the site. File timestamps (`2022-05-06 17:07`) reveal when the app was deployed/built. |
| All listings | Footer: `Apache/2.4.7 (Ubuntu) Server at localhost Port 8080` | `ServerSignature On` — the version leaks again, this time in error and listing pages. |

→ Fix: `Options -Indexes` in Apache, remove backup files from the web root, require authentication on `/admin/`, `ServerSignature Off`.

### /passwords/heroes.xml

![heroes.xml](img/heroes-xml.png)
![heroes 4 and 5](img/heroes-4-5.png)

> The screenshot shows bWAPP's built-in, publicly known demo data. In a real report, passwords would be redacted.

| id | login | password | secret | movie |
|----|-------|----------|--------|-------|
| 1 | neo | `tr*****` | yes | The Matrix |
| 2 | alice | `lov*******` | yes | Resident Evil |
| 3 | thor | `As****` | yes | Thor |
| 4 | wolverine | `Lo***` | yes | X-Men |
| 5 | johnny | `m3p**********` | yes | Ghost Rider |
| 6 | selene | `m0***` | yes | Underworld |

| Finding | Why it matters |
|---------|----------------|
| User accounts with **plaintext passwords** in a publicly reachable file | No hashing at all — anyone who finds the file has working credentials. |
| Data file stored inside the web root | Application data (logins, secrets) must never be served by the web server. This XML file is likely the data source for bWAPP's XML/XPath Injection pages. |
| Weak passwords tied to the user's theme (`thor` → Asgard, `selene` → moon) | Easy to guess even without the file — a reminder why password policies matter. |
| `johnny` uses leetspeak (`m3ph1st0ph3l3s` = mephistopheles) | Looks complex, but it's a dictionary word with letter→digit swaps. Cracking tools (hashcat/john rules) try these substitutions automatically. |

### /passwords/web.config.bak and wp-config.bak

Read with `curl http://localhost:8080/passwords/<file>` (the browser downloads `.bak` files instead of displaying them). Raw copies are kept in `raw/` (git-ignored).

**web.config.bak** — ASP.NET 3.5 / IIS configuration

| Finding | Detail | Why it matters |
|---------|--------|----------------|
| **Database connection string** | `Data Source=bee-box; Initial Catalog=bWAPP; User ID=wolverine; Password=Lo***` | Full DB credentials in plain text. |
| Internal hostname | `bee-box` | Reveals an internal server name (bee-box is bWAPP's VM distribution). Hostnames help map an internal network. |
| `Persist Security Info=True` | | Keeps the password in the connection object after connecting — bad practice. |
| `culture="nl-BE"` | Dutch (Belgium) | Locale hints at the developer's origin (bWAPP is made by MME BVBA, Belgium). Small OSINT clue. |
| `customErrors` commented out | | Default error handling — detailed errors / stack traces may be shown to users. |
| Technology mismatch | IIS/ASP.NET config on an Apache/PHP server | Leftover or decoy file — either way, it should not be in the web root. |

**wp-config.bak** — WordPress configuration

| Finding | Detail | Why it matters |
|---------|--------|----------------|
| **MySQL credentials** | `DB_NAME=bWAPP`, `DB_USER=thor`, `DB_PASSWORD=As****`, `DB_HOST=localhost` | Database login in plain text. |
| Default secret keys | `AUTH_KEY`, `SECURE_AUTH_KEY`, `LOGGED_IN_KEY` = `put your unique phrase here` | Keys never changed from the template — cookies/sessions could be forged. |
| Default table prefix | `wp_` | Makes SQL injection payloads easier to guess. |

### 🔗 Correlation: password reuse

Two separate config files reuse application passwords from `heroes.xml`:

| Account in `heroes.xml` | Same credentials found in | Used for |
|-------------------------|---------------------------|----------|
| #3 `thor` / `As****` | `wp-config.bak` | MySQL database |
| #4 `wolverine` / `Lo***` | `web.config.bak` | SQL Server connection string (`bee-box`) |

One leaked file confirms the other — and shows **credential reuse** between an application account and the database. In a real attack, every found password is tried everywhere else (credential stuffing).

### /images/

![/images/](img/dir-images.png)
![/images/ (rest)](img/dir-images-2.png)

| Finding | Why it matters |
|---------|----------------|
| **Directory listing enabled** (third folder so far) | Confirms listing is enabled server-wide, not by accident in one folder. |
| `favicon_drupal.ico` | A Drupal favicon on a non-Drupal site — hints that a Drupal component may exist somewhere. Worth checking later. |
| `cc.png`, `free_tickets.png`, `captcha.png` | Image names reveal app features (credit cards, ticket purchase, CAPTCHA) — possible attack surfaces to explore. |
| `netsparker.gif/png`, `zap.png`, `owasp.png`, `nsa.jpg`, `mme.png`, `mk.png`, social icons | Security vendor / author / social logos — branding only, nothing sensitive. |

### login.php headers

![login.php headers](img/login-headers.png)

| Header | Value | Why it matters |
|--------|-------|----------------|
| `Set-Cookie` | `PHPSESSID=...; path=/` | Session cookie **without `HttpOnly`** → JavaScript can read it, so an XSS can steal the session. **No `Secure`** (site is plain HTTP anyway — credentials travel unencrypted). **No `SameSite`** → easier CSRF. |
| Session before login | Cookie is issued on the login page itself | Check later whether the session ID changes after login — if not → **session fixation**. |
| `Expires: 1981`, `Cache-Control: no-store, no-cache...`, `Pragma: no-cache` | PHP's default anti-caching headers | ✅ Good: pages are not cached by browser/proxies. |
| Missing | `X-Frame-Options` / CSP `frame-ancestors`, `Content-Security-Policy`, `X-Content-Type-Options` | No protection against **clickjacking** or content sniffing; no CSP to limit XSS. |
| Again | `Server`, `X-Powered-By` | Version disclosure on every page. |

### searchsploit — known exploits for the versions found

![searchsploit apache 2.4.7](img/searchsploit-apache.png)
Full PHP output: `raw/searchsploit-php-5.5.txt` (git-ignored).

**Lesson: searchsploit matches keywords, not versions.** Most results are noise:
`searchsploit php 5.5` returned ~190 hits, almost all are *other PHP applications* that happen to have "5.5" in their version (WordPress plugins, Joomla components, CMSs...).

Results that actually relate to our stack:

| Result | Applies? | Notes |
|--------|----------|-------|
| PHP 5.5.9 — `zend_executor_globals` CGIMode FPM (38127) | ⚠️ Exact version | Needs FPM/CGI mode — check how PHP runs here (likely `mod_php`). |
| PHP < 5.6.2 — Shellshock `disable_functions` bypass (35146) | ⚠️ Version matches | Needs a Bash vulnerable to Shellshock + code execution already. Post-exploitation, not entry. |
| PHP 5.4/5.5/5.6 — `unserialize()` use-after-free (38120/38122/38125) | ⚠️ Version range | DoS PoCs; dangerous only if the app unserializes user input. |
| PHP 5.5.12 Locale, 5.5.33 memory write / SNMP | ⚠️ Probably | Older than those fixes, but mostly DoS / need specific functions. |
| PHP < 8.3.8 — RCE (52047) | ❌ Unlikely | Targets PHP-CGI on **Windows** (CVE-2024-4577 style); our server is Linux/Apache. |
| Apache 2.4.7 + PHP 7.0.2 `openssl_seal()` (40142) | ❌ No | Needs PHP 7.0.2; we have 5.5.9. |
| Apache 2.4.7 `mod_status` scoreboard race (34133) | ⚠️ If enabled | DoS; check whether `/server-status` is reachable. |
| Apache < 2.4.27 — OPTIONS memory leak "Optionsbleed" (42745) | ⚠️ Version matches | Needs a specific `.htaccess` misconfiguration. Info leak. |
| Tomcat, mod_ssl, OpenMeetings, Xerces, CXF… | ❌ No | Different products. |

**Caveat:** `PHP/5.5.9-1ubuntu4.14` is an Ubuntu package — Ubuntu **backports security fixes** without changing the upstream version number. A version match is a lead, **not proof** of vulnerability. It must be verified.

### Security takeaways

- Three plain requests revealed the **web server, PHP version and OS** — all outdated and end-of-life.
- Version banners should be hidden; outdated software should be updated.
- Never rely on `robots.txt` to hide sensitive paths — protect them with authentication or remove them.
- **Password reuse:** `thor` (→ `wp-config.bak`) and `wolverine` (→ `web.config.bak`) use their app passwords for database accounts too.
- Session cookie lacks `HttpOnly`/`SameSite`, and no security headers are set — XSS and clickjacking would hit harder.
- `searchsploit` gives leads, not answers: filter the noise and verify each match against the real configuration.
- **robots.txt led directly to:** directory listing, backup config files and an unauthenticated admin page with credentials. Low-noise recon, high-impact findings.

---

## 4. Open questions / next steps

- [x] Visit `/admin/`, `/documents/`, `/passwords/` — directory listing enabled on `/passwords/` and `/documents/`; `/admin/` open without auth
- [x] Visit `/images/` — directory listing enabled; `favicon_drupal.ico` hint
- [x] Review the rest of the `/images/` listing — nothing sensitive
- [x] Read `heroes.xml` — 6 users with plaintext passwords
- [x] Expand heroes 4 and 5 — `wolverine` password = `web.config.bak` DB password
- [x] Read `web.config.bak`, `wp-config.bak` — two sets of DB credentials, password reuse with `heroes.xml`
- [x] Check `login.php` headers — no `HttpOnly`/`Secure`/`SameSite`, no security headers
- [ ] Does the session ID change after login? (session fixation)
- [ ] Is `/server-status` reachable? (mod_status)
- [x] `searchsploit apache 2.4.7` and `searchsploit php 5.5` — mostly noise; a few leads to verify
- [ ] `nmap -sV` (B03)
