## Hi there 👋

# DevOps / Platform Engineer · Security-Focused

Platform Engineer with a strong Linux foundation, building and operating
production-like infrastructure with automation, observability and security by
design.

I run a self-hosted Raspberry Pi 5 platform as a real environment: rootless
containers, a hardened network perimeter, a single HTTPS entry point, alerting
and documented incident response. I am expanding into defensive cybersecurity
(blue team), focusing on detection, threat modeling and risk analysis.

📍 Europe · 🌍 Remote-first · 🏢 Hybrid / On-site: Lyon, France

---

## Tech Stack

| Area | Tools |
|------|-------|
| OS & platform | Debian 13 (Trixie), Raspberry Pi OS (ARM64), systemd |
| Containers | Podman (rootless), Quadlets, Podman API socket |
| Networking | Traefik reverse proxy (TLS), WireGuard VPN, UFW / nftables |
| Security | SSH hardening, Fail2Ban, ClamAV, Linux Malware Detect, rkhunter, chkrootkit |
| Observability | Grafana, Prometheus, Loki, Promtail |
| Automation & alerting | Bash, Python, Telegram bots (telegram-send) |
| Data & resilience | SQLite (WAL, integrity checks, recovery), disk imaging, verified backups |
| Practices | Threat modeling (STRIDE), runbooks, post-incident reviews, Git |

---

## Featured Project

### 🛡️ [Raspberry-Pi-Server](https://github.com/Zirdu/Raspberry-Pi-Server)

Security-focused edge infrastructure on a Raspberry Pi 5, operated as a
production-like environment with defense-in-depth principles.

**What it does**
- Hardened host: key-only SSH, deny-by-default firewall, Fail2Ban, malware and
  rootkit scanning
- Rootless Podman services managed by systemd Quadlets, with lingering and
  explicit startup ordering
- A single service published over HTTPS through a rootless Traefik reverse
  proxy; administration stays private behind WireGuard VPN
- Telegram alerting through dedicated bots
- Observability stack with Grafana, Prometheus, Loki and Promtail (in progress)

**How it is documented**
- [Architecture](https://github.com/Zirdu/Raspberry-Pi-Server/blob/main/docs/architecture.md),
  [networking](https://github.com/Zirdu/Raspberry-Pi-Server/blob/main/docs/networking.md)
  and [security](https://github.com/Zirdu/Raspberry-Pi-Server/blob/main/docs/security.md) overviews
- [Threat model](https://github.com/Zirdu/Raspberry-Pi-Server/blob/main/docs/threat-model.md)
  with a STRIDE-based threat register (T1–T5) linked to detection signals
- [Operations runbook](https://github.com/Zirdu/Raspberry-Pi-Server/blob/main/docs/operations.md)
- [Post-incident reviews](https://github.com/Zirdu/Raspberry-Pi-Server/blob/main/docs/lessons-learned.md)

**Incidents handled and documented**
- **Kernel panic after a system upgrade:** recovered an unbootable host
  offline, identified the wrong kernel file being targeted, and uncovered latent
  issues (SSH socket activation, NetworkManager, cloud-init, nftables flushing
  firewall rules). Result: a documented upgrade protocol.
- **SQLite database corruption:** repaired a production database without data
  loss outside a low-value log table, following a verified-copy-first procedure
  with hashes and integrity checks. Root cause investigation points to storage.
- **Container state corruption after power loss:** rebuilt the container,
  verified volumes and moved the database to WAL journaling.

**Next steps:** SSD migration, database health checks with alerts, provisioning
as code for dashboards and alerts, published automation scripts and Quadlets,
and a Jenkins CI/CD pipeline.

---

## Professional Focus

- Platform Engineering (intermediate level)
- Security-oriented infrastructure design
- Blue team fundamentals: monitoring, detection and risk analysis
- Reliability: backups, recovery procedures and blameless post-mortems
- Continuous improvement through hands-on infrastructure projects

---

## Languages

- Spanish: native
- English: professional / fluent
- French: learning (in progress)
