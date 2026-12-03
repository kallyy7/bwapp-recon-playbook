# bWAPP Recon Playbook

Hands-on notes, labs and scripts from my study of **reconnaissance** — the first phase of any penetration test or red team engagement, and a key skill for defenders who want to see their organization the way an attacker does.

This repository is part of my learning path alongside my Master's in Cybersecurity and Digital Forensics.

## ⚠️ Disclaimer

This repository is for **educational purposes only**.
All techniques were applied exclusively to:

- targets intentionally built for practice (e.g. `zonetransfer.me`),
- my own home lab (Kali Linux + bWAPP in Docker),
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
| B01 | [Lab environment (Docker, ports, interfaces)](bwapp-01-environment/) | 🟡 In progress |
| B02 | [Light information gathering (headers, robots.txt, whatweb)](bwapp-02-info-gathering/) | 🟡 In progress |
| B03 | [Port scanning (nmap)](bwapp-03-nmap/) | 🟡 In progress |
| B04 | Enumeration (directories, versions, services) | ⬜ Planned |

## Structure

```
bwapp-recon-playbook/
├── README.md
├── 01-whois-dns/
│   └── notes.md        # theory, commands, findings, takeaways
├── 02-subdomains/
├── ...
└── scripts/            # my own Python tooling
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

## Author

Kalina Milanova
