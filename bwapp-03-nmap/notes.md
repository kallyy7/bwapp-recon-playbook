# bWAPP 03 — Port Scanning (nmap)

**Type:** Active reconnaissance
**Target:** bWAPP in Docker (`localhost` and the container's own IP)
**Date:** 2026-12-03

---

## 1. What is it?

<!-- In your own words: what a port scan is, what -sV does, why it's "active" -->

---

## 2. Hypothesis (before scanning)

From [B01](../bwapp-01-environment/), `docker ps` showed:

- `0.0.0.0:8080->80/tcp` — web app **published** to the host
- `3306/tcp` — MySQL **exposed** inside the container, **not published** (no `->` mapping)

**First prediction:** nmap *will* see MySQL on 3306.

**Revised prediction** (after noticing that 3306 has no `->` mapping):

| Scan | Expected |
|------|----------|
| `localhost` | **8080** open (Docker's published port). **No 80, no 3306.** |
| container IP | **80** (the app's real port inside the container). **3306 only if MySQL listens on all interfaces** — if it is bound to `127.0.0.1` inside the container, it stays invisible even here. |

---

## 3. How did I do it?

```bash
# Scan 1: from the host's point of view
nmap -sV -p- localhost

# Scan 2: directly against the container
sudo docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' bwapp
nmap -sV -p- <container-IP>
```

---

## 4. What did I find, and why does it matter?

| Scan | Port 8080 / 80 | Port 3306 | Other ports |
|------|----------------|-----------|-------------|
| `localhost` | **8080** open — `Apache httpd 2.4.7 (Ubuntu)`; 80 not seen | **not seen** | **5432** PostgreSQL, **46511** Golang net/http |
| container `172.17.0.2` | **80** open — `Apache httpd 2.4.7 (Ubuntu)` | **open** — `MySQL 5.5.47-0ubuntu0.14.04.1` | none |

Raw output: `raw/nmap-localhost.txt` (git-ignored). Scan took ~26 s; 65,532 ports closed, 3 open.

**Was my prediction right?** The revised one — yes, for `localhost`: only Docker's published port 8080 is visible, MySQL 3306 and the internal port 80 are not.

### Scan 1 (`localhost`) in detail

| Port | Service | Notes |
|------|---------|-------|
| 8080 | Apache httpd 2.4.7 (Ubuntu) | bWAPP, through Docker's port mapping. Same version as found in B02 headers — confirmed a third way. |
| 5432 | PostgreSQL | **Not part of bWAPP** — a service on Kali itself (most likely the database used by Metasploit). The fingerprint says the server supports protocol 3.0–3.2; protocol 3.2 points to a recent PostgreSQL (18+). |
| 46511 | Golang net/http server | **Unknown** service on Kali, high random port. Returns 404 / 400 "missing required Host header". To identify. |

Other observations:
- `localhost resolves to 2 IPs. Using 127.0.0.1` — the IPv6 loopback `::1` was **not scanned** (in B02 `whatweb` used `::1`). Use `nmap -6 ::1` to cover it.
- Scanning `localhost` scans **the whole Kali machine**, not just bWAPP — the target must be defined precisely (scope!).
- `-sV` couldn't fully identify two services, so nmap printed raw fingerprints — reading them gave extra clues (PostgreSQL protocol version, Go HTTP behaviour).

### Scan 2 (container `172.17.0.2`) in detail

Raw output: `raw/nmap-container.txt`. Scan took ~7 s; 65,533 ports closed, 2 open.

| Finding | Why it matters (defender's view) |
|---------|----------------------------------|
| Port **80** — the app's real port | Behind Docker's `8080->80` mapping. |
| Port **3306** — `MySQL 5.5.47-0ubuntu0.14.04.1` | MySQL listens on all interfaces inside the container, not only `127.0.0.1`. Best practice: bind the DB to localhost and never publish it. |
| MySQL package `0ubuntu0.14.04.1` | Confirms the OS is **Ubuntu 14.04** (earlier only inferred from the PHP suffix). MySQL 5.5 is end-of-life. |
| MAC `5A:...` marked Unknown | The "locally administered" bit is set — a generated virtual MAC, typical of containers/VMs. |

**Both predictions were right, from different viewpoints:**
- from `localhost` (outside Docker) 3306 is not visible (not published);
- from inside the Docker network 3306 is visible.

Takeaway: "not published" is not the same as "not reachable" — it depends on where you are standing. Defence in depth means not relying on network position alone.

### Security takeaways

- Segment and bind services deliberately: a database should listen only where it must.
- Version banners (Apache, PHP, MySQL) kept leaking the exact end-of-life stack — patch and hide versions.
- Combine findings: recon value comes from connecting pieces, not single commands.


---

## 5. Open questions / next steps

- [x] Which process owns 5432 and 46511? → postgres (Metasploit DB) and containerd, both bound to 127.0.0.1 only
- [x] Scan 2: container IP — 80 + MySQL 3306 (bound to all interfaces inside the container)
- [ ] `nmap -6 -sV -p- ::1` — anything different over IPv6?

## 6. Identifying the extra ports (5432, 46511)

Raw output: `raw/ss-ports.txt`.

```
127.0.0.1:5432   postgres     (pid 23100)
127.0.0.1:46511  containerd   (pid 5270)
[::1]:5432       postgres     (IPv6)
```

| Port | Process | Verdict |
|------|---------|---------|
| 5432 | `postgres` | PostgreSQL, bound to `127.0.0.1` (and `::1`) only — reachable **only from Kali itself**. On Kali this is the Metasploit database. Not exposed to the network. |
| 46511 | `containerd` | Docker's own internal component, bound to `127.0.0.1` only. A random high port used internally to manage containers — not a real "service". |

**Why nmap saw them anyway:** we scanned `localhost` / `127.0.0.1`, which is exactly the interface these two bind to. A scan from another machine on the network would **not** see them. This confirms the earlier lesson: scanning `localhost` scans the whole host, and the binding address decides who can reach a port.
