# bWAPP 01 — Lab Environment Recon

**Type:** Local enumeration (own lab)
**Target:** bWAPP running in Docker on Kali Linux
**Date:** 2026-12-03

---

## 1. What is it?

Before attacking a web app, find out *where* and *how* it runs: which container, which ports, which interfaces it listens on, and which services sit behind it.

---

## 2. How did I do it?

```bash
docker ps          # failed: permission denied
sudo docker ps     # worked
```

![docker ps output](img/docker-ps.png)

---

## 3. What did I find, and why does it matter?

| Finding | Detail | Why it matters |
|---------|--------|----------------|
| Docker access needs `sudo` | User `kali7` is not in the `docker` group | Adding a user to the `docker` group is effectively **root access** (they can start a container that mounts the whole host filesystem). Fine for a lab VM, a known **privilege escalation** path on real servers. |
| Image | `raesene/bwapp` | Known public image; version and contents can be researched. |
| Container name | `bwapp` (ID `7b67fce5d2b7`) | |
| Web app port | `0.0.0.0:8080 -> 80/tcp` and `[::]:8080 -> 80/tcp` | App is reachable at `http://localhost:8080/`. `0.0.0.0` = listens on **all interfaces** (IPv4 and IPv6). If the VM network is *Bridged*, an intentionally vulnerable app is exposed to the whole home network. Use **NAT**, or bind to `127.0.0.1:8080:80`. |
| MySQL | `3306/tcp` exposed inside the container, **not published** to the host | The database exists but is not directly reachable from outside the container. To verify with `nmap` later. |

### Security takeaways

- Exposure on `0.0.0.0` is a classic misconfiguration — always check which interface a service binds to.
- Membership in the `docker` group = root. Audit it on real systems.
- An unpublished port is not the same as no service: MySQL is there, just not reachable from outside (yet).

---

## 4. Open questions / next steps

- [ ] Check VMware network mode (NAT vs Bridged)
- [x] `curl -I http://localhost:8080/` — HTTP headers
- [x] `curl http://localhost:8080/robots.txt`
- [x] `whatweb http://localhost:8080/` → see [B02](../bwapp-02-info-gathering/)
- [ ] `nmap -sV` — does it see 3306?
