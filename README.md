# bWAPP Recon Playbook

Hands-on notes, labs and scripts from my study of **reconnaissance** — the first phase of any penetration test or red team engagement, and a key skill for defenders who want to see their organization the way an attacker does.

This repository is part of my learning path alongside my Master's in Cybersecurity and Digital Forensics.

## ⚠️ Disclaimer

This repository is for **educational purposes only**.
All techniques were applied exclusively to:

- my own home lab (Kali Linux + bWAPP in Docker) — the focus of this project,
- public targets built specifically for practice (e.g. `zonetransfer.me`, used only in the passive-recon module),
- or systems I have explicit permission to test.

No real organization's data or personal information is published here. Do not use these techniques against systems you are not authorized to assess.

## Contents

### Passive Reconnaissance

| # | Topic | Status |
|---|-------|--------|
| 01 | [WHOIS & DNS](01-whois-dns/) | 🟡 In progress |
| 02 | Subdomain enumeration (Certificate Transparency, subfinder, amass) | ⬜ Planned |
| 03 | Google Dorking | ⬜ Planned |
| 04 | Web archives (Wayback Machine, waybackurls) | ⬜ Planned |
| 05 | People & email OSINT (theHarvester) | ⬜ Planned |
| 06 | Internet-wide scan data (Shodan, Censys) | ⬜ Planned |
| 07 | Mini project: full passive profile + report | ⬜ Planned |

### bWAPP Reconnaissance

| # | Topic | Status |
|---|-------|--------|
| B01 | [Lab environment (Docker, ports, interfaces)](bwapp-01-environment/) | ✅ Done |
| B02 | [Light information gathering (headers, robots.txt, whatweb)](bwapp-02-info-gathering/) | ✅ Done |
| B03 | [Port scanning (nmap)](bwapp-03-nmap/) | ✅ Done |
| B04 | Enumeration (directories, versions, services) | ⬜ Planned |

## Key findings so far (bWAPP)

A summary of what passive/light recon revealed before any exploitation:

| Finding | Where | Impact |
|---------|-------|--------|
| End-of-life stack: Apache 2.4.7, PHP 5.5.9, MySQL 5.5, Ubuntu 14.04 | headers, whatweb, nmap | Version disclosure → known-CVE lookup |
| Directory listing enabled on `/passwords/`, `/documents/`, `/images/` | robots.txt → browser | Exposes files never meant to be browsed |
| Unauthenticated admin page with static credentials | `/admin/` | Broken access control |
| Backup config files readable as plain text | `/passwords/*.bak` | Leaked DB credentials |
| Credential reuse between app users and databases | heroes.xml ↔ `.bak` files | One leak compromises multiple systems |
| MySQL reachable on the Docker network (not just localhost) | nmap (container IP) | "Not published" ≠ "not reachable" |

> All findings are from bWAPP, an intentionally vulnerable app. Credentials are redacted in the notes; raw tool output is kept out of version control (see `.gitignore`).

## Structure

```
bwapp-recon-playbook/
├── README.md
├── .gitignore               # keeps secrets & raw output out of git
├── 01-whois-dns/            # passive recon (template, in progress)
│   └── notes.md
├── bwapp-01-environment/    # Docker, ports, interfaces
│   ├── notes.md
│   └── img/
├── bwapp-02-info-gathering/ # headers, robots.txt, whatweb, dir listing
│   ├── notes.md
│   └── img/
├── bwapp-03-nmap/           # port scanning
│   ├── notes.md
│   └── img/
└── raw/                     # raw tool output — git-ignored, never pushed
```

Each topic folder answers three questions:

1. **What is it?** — the technique, in my own words
2. **How did I do it?** — commands and tools used
3. **What did I find, and why does it matter?** — findings and their security impact

## Environment

- Kali Linux (VMware) — for running tools
- macOS host — for notes and Git
- bWAPP (Docker) for web labs
- Python 3 for custom scripts

**Tools used so far:** `docker`, `curl`, `whatweb`, `nmap`, `searchsploit`, `ss`

## Author

Kalina Milanova
