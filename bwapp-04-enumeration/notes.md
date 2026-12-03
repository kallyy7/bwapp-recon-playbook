# bWAPP 04 — Directory & File Enumeration (gobuster)

**Type:** Active reconnaissance (brute-force discovery)
**Target:** `http://localhost:8080/` (bWAPP in Docker)
**Date:** 2026-12-03

---

## 1. What is it?

<!-- In your own words: what directory enumeration / content discovery is,
     how gobuster works (wordlist + HTTP requests), why it's "active" and noisy -->

---

## 2. Hypothesis (before running)

From B02 we already know these paths exist: `/admin/`, `/documents/`, `/images/`, `/passwords/`, `portal.php`, `login.php`.

**My prediction:** gobuster will find ...
<!-- fill in: which known paths + what new ones you expect -->

---

## 3. How did I do it?

```bash
# Check the tool and pick a wordlist
which gobuster
ls /usr/share/wordlists/

# Directory + file discovery (bWAPP is a PHP app, so look for .php too)
gobuster dir -u http://localhost:8080/ \
  -w /usr/share/wordlists/dirb/common.txt \
  -x php,txt,bak \
  -o raw/gobuster-root.txt
```

Useful flags:
- `-w` wordlist (the list of names to try)
- `-x php,txt,bak` also try these extensions on each word
- `-o` save output to a file
- `-b` blacklist status codes (e.g. `-b 404`); `-s` whitelist
- `-t` threads (speed)

---

## 4. What did I find, and why does it matter?

### Reading HTTP status codes

| Code | Meaning for enumeration |
|------|-------------------------|
| 200  | Page exists and is served |
| 301/302 | Redirect — often to `login.php` (protected) or adds a trailing `/` |
| 403  | Exists but forbidden — the name is still confirmed |
| 401  | Exists, needs HTTP auth |
| 404  | Not found (ignore) |

### Results

Raw output: `raw/gobuster-root.txt` (git-ignored). 18,452 requests, many hits.

**High-impact discoveries (not linked anywhere on the site):**

| Path | Code | Why it matters |
|------|------|----------------|
| `phpinfo.php` | 200 (78 KB) | **Critical info disclosure.** Full PHP config: absolute paths, loaded modules, environment variables, maybe secrets. A goldmine for an attacker. |
| `info.php` | 200 | Likely another phpinfo-style page. |
| `install.php` | 200 | **Installer still present.** Can often re-install / reset the DB / take over the app. |
| `web.config` | 200 (7.5 KB) | The ASP.NET config (seen in `/passwords/` as `.bak`) is also served at the web root as plain text — DB connection string again. |
| `portal.bak` | 200 (6.5 KB) | **Source-code disclosure.** Backup of `portal.php`; `.bak` is not executed, so the raw PHP source is readable. |
| `backdoor.php` | 200 | A file literally named "backdoor" — worth investigating (bWAPP ships one intentionally). |
| `secret.php` | 302 → login | Hidden page behind auth — name alone is a hint. |
| `server-status` | 403 | **Answers a B03 open question:** Apache `mod_status` is enabled but access-restricted. Exists, just forbidden. |

**New directories (none linked from the site):** `/apps/`, `/db/`, `/fonts/`, `/js/`, `/soap/`, `/stylesheets/` — `/db/` and `/soap/` are the interesting ones (database files? SOAP/web-service endpoint?).

**Known paths, re-confirmed:** `/admin/`, `/documents/`, `/images/`, `/passwords/`, `login.php`, `portal.php` (302 → login).

**Protected correctly (good):** `.htaccess`, `.htpasswd`, `.hta*` all return 403 — not readable.

### Security takeaways

- `phpinfo.php` and `install.php` should **never** be left on a live server — both are classic, high-severity leftovers.
- Backup files (`portal.bak`, `web.config`) in the web root leak **source code and credentials** — same lesson as B02, now also at the root.
- Correct 403s on `.htaccess`/`.htpasswd` show what *good* config looks like — contrast with the exposed files.
- Enumeration found far more than the site links to: **content discovery reveals the real attack surface.**

---

## 5. Open questions / next steps

- [x] Found paths not linked anywhere: phpinfo.php, install.php, portal.bak, backdoor.php, /db/, /soap/
- [x] Open `phpinfo.php` — leaked OS/kernel, DOCUMENT_ROOT `/var/www/html`, container IP 172.17.0.2, `security_level=0` cookie
- [x] Open `portal.bak` — source reveals structure, security levels, redirect sink, author
- [x] Look inside `/db/` (bwapp.sqlite exposed!) and `/soap/` (NuSOAP service)
- [ ] Run a larger wordlist (dirbuster medium) for a second pass

### phpinfo.php — what it leaked

Opened `http://localhost:8080/phpinfo.php` and read the **System** line and **Apache Environment** table.

| Item | Value | Why it matters |
|------|-------|----------------|
| `System` | `Linux 7b67fce5d2b7 7.2.15+kali-arm64 ... (2026-11-03)` | The hostname `7b67fce5d2b7` is **the container ID from B01's `docker ps`**. The kernel is a *recent Kali ARM64* one — a container shares the **host's** kernel, while its userland (PHP 5.5 / Ubuntu 14.04) is ancient. Confirms this is a Docker container on the Kali host. |
| `DOCUMENT_ROOT` / `SCRIPT_FILENAME` | `/var/www/html` | **Absolute path on disk.** Essential for later attacks: file upload to a webshell, LFI/RFI, log poisoning — they all need to know where files live. |
| `SERVER_ADDR` | `172.17.0.2` | **Matches the nmap container IP from B03.** Confirms the Docker network layout. |
| `REMOTE_ADDR` | `172.17.0.1` | The Docker gateway = the Kali host's `docker0` interface. Shows the request came from the host, not an external client. |
| `HTTP_COOKIE` | `PHPSESSID=...; security_level=0` | **bWAPP stores its security level in a client-side cookie** (`0` = low). Client-side = the user can change it → a trust-boundary flaw to exploit later. |
| `SERVER_SIGNATURE` / `SERVER_SOFTWARE` | `Apache/2.4.7 (Ubuntu)` | Version leak again, now from inside the app's own environment. |
| `SERVER_ADMIN` | `webmaster@localhost` | Admin contact email (default). |

**Why phpinfo is dangerous:** in one unauthenticated page it handed over the OS, the kernel, the exact PHP build, the filesystem layout, the internal network addresses, and the session/security cookies. It ties together everything found separately in B01–B03. On a real server this file alone is a reportable vulnerability.

**PHP process environment** (same page, further down):

| Variable | Value | Why it matters |
|----------|-------|----------------|
| `APACHE_RUN_USER` / `_GROUP` | `www-data` | Apache (and therefore any PHP code) runs as **`www-data`** — the privilege level a webshell or RCE would start with. The goal after a foothold is to escalate from here. |
| `APACHE_LOG_DIR` | `/var/log/apache2` | Log path. Relevant to **log-poisoning** (inject PHP into a log via headers, then include it with an LFI). |
| `PHP_UPLOAD_MAX_FILESIZE` / `PHP_POST_MAX_SIZE` | `10M` | **File uploads are allowed** (up to 10 MB) — upload functionality is an attack surface (e.g. webshell). |
| `SUPERVISOR_*` | supervisord running `apache2` | The container uses **supervisord** to keep Apache alive — a normal container pattern, confirms the setup. |
| `PWD` | `/` | Process working directory. |

Together with the Apache environment, phpinfo revealed: the run-as user, the log and upload config, and the filesystem layout — exactly the groundwork an attacker needs **before** trying uploads, LFI or RCE.

### Following the high-impact leads

#### `/db/bwapp.sqlite` — the whole database, downloadable

![/db/](img/dir-db.png)

| Finding | Why it matters |
|---------|----------------|
| Directory listing on `/db/` exposes **`bwapp.sqlite` (12 KB)** | The application's **entire SQLite database** is downloadable with one click — all users and password hashes in a single file. This is the most severe exposure found: not just a few credentials in a config file, but the whole data store. On a real site this is a critical data breach. |

> Not committed to the repo — it is live application data. Finding recorded; file left on the lab machine only.

#### `portal.bak` — source code of `portal.php`

Raw copy: `raw/portal.bak` (git-ignored).

| Finding | Why it matters |
|---------|----------------|
| Internal includes: `security.php`, `security_level_check.php`, `selections.php` | Reveals the app's structure and dependencies — more files to target. |
| Security levels in code: `0=low, 1=medium, 2=high` | Confirms the meaning of the `security_level` cookie seen in phpinfo. |
| Page names: `password_change.php`, `user_extra.php`, `reset.php`, `security_level_set.php` | New endpoints, none needing enumeration now. |
| User input flows into a redirect: `$_POST["bug"]` → `header("Location: " . $bug[1])` | Reading the source shows **where user input reaches a sensitive sink** — the real value of source disclosure. |
| Author: Malik Mesellem, MME BVBA (2014) | Matches the `nl-BE` locale and author clue from `web.config` in B02 — consistent OSINT. |

Reading source is not an attack by itself, but it turns black-box guessing into white-box certainty: you see exactly how input is handled before you test it.

#### `/soap/` — a SOAP web service (NuSOAP)

![/soap/](img/dir-soap.png)

| Finding | Why it matters |
|---------|----------------|
| Directory listing exposes the full **NuSOAP** library (`nusoap.php`, `class.wsdl.php`, `class.soap_server.php`, ...) | Confirms bWAPP exposes a **SOAP web service** — a separate attack surface (likely the app's SOAP/WSDL injection exercise). |
| NuSOAP is an old library | Old third-party components carry their own known vulnerabilities. |

#### `backdoor.php`

`curl -I` → `200 OK` — the file exists and is served (only headers fetched, body left alone for caution). A file literally named "backdoor" on any real server is an immediate red flag; bWAPP ships one on purpose.

### Attack surface map (what recon alone produced)

Without exploiting anything, passive + light active recon mapped a full attack surface:

- **Credentials:** `heroes.xml`, `wp-config.bak`, `web.config` (B02) + the whole DB in `/db/bwapp.sqlite`
- **Code/config disclosure:** `portal.bak`, `phpinfo.php`, backup configs
- **Attack surfaces:** `/admin/` (no auth), `install.php`, `backdoor.php`, `/soap/` service, file upload (10 MB)
- **Environment:** run-as `www-data`, docroot `/var/www/html`, EOL stack, Docker network 172.17.0.0/16

