# Ismael Fernández · Threat Intelligence & OSINT Analyst

**MITRE ATT&CK · IOCs · Python automation · 6 years in DevOps and systems**
Helping teams anticipate threats and reduce their attack surface.

[![Email](https://img.shields.io/badge/Email-zirdu22%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:zirdu22@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ismaelfernandezbarrientos-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ismaelfernandezbarrientos)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-222222?logo=githubpages&logoColor=white)]((https://portfolio.ifernandezba.com/))
[![Homelab](https://img.shields.io/badge/Homelab-HomeLab--SecOps-2EA44F?logo=raspberrypi&logoColor=white)](https://github.com/Zirdu/HomeLab-SecOps)

📍 Spain · 🌍 Remote-first · 🏢 Hybrid / On-site: Lyon, France

---

## About me

For years I have been asking myself the same question: **what happened, and
why?** First it was about production systems going down. Now it is about who
is attacking, and how.

In six years in IT I have automated processes, investigated incidents and kept
production systems running. I resolved incidents during a mass mobile
notification campaign for a major telecom operator, minutes before a high-stakes
football match. I also built automation that cut version-update times across
the deployments of a public-sector client.

During my training I found out that this question, applied to attackers, has a
name: **threat intelligence**. The case that hooked me was the 2023 sabotage of
the Polish railway network, where a radio of around €50 and an unencrypted
system were enough to stop about twenty trains. My analysis weighs several
hypotheses, from hacktivism to opportunism to an insider, and leaves attribution
unconfirmed. The lesson I keep: an essential service can fall with very little.

Since then I have applied these skills to practical CTI and OSINT cases. I have
profiled cybercriminal groups to understand how they operate, carried out
digital-footprint audits with open sources, documented the legal and ethical
limits of each investigation, and built my own collection and analysis tools.

**I am looking to join a CTI team and help stop attackers before they act.**

---

## Cyber Threat Intelligence & OSINT

### What I focus on
- **Threat actor profiling:** understanding how cybercriminal groups operate,
  including their motivation, infrastructure, TTPs and OPSEC failures
- **Digital footprint & attack surface:** what an organization exposes on the
  internet, seen through an attacker's eyes: domains, subdomains, certificates,
  email security, public documents and people
- **Phishing & social engineering:** dissecting campaigns, from email headers
  to the pretexts and cognitive biases they exploit
- **Disinformation verification:** checking images, accounts and narratives
  with SOCMINT and GEOINT

### How I work
- **Requirements first:** every investigation starts from intelligence
  requirements (PIRs) and follows the intelligence cycle
- **Observed vs. inferred:** I keep what I can prove apart from what I deduce,
  and I state my confidence in an actor's profile separately from my confidence
  in their identity
- **Suspicion is not attribution:** I weigh competing hypotheses (ACH) and
  leave attribution open when the evidence is not enough
- **Cross-check everything:** one source on its own says nothing; three
  cross-referenced sources start to tell a story. I grade every source with the
  Admiralty scale
- **Passive, legal and ethical:** open sources only, OPSEC and sock puppets in an
  isolated analyst environment, evidence preserved with chain of custody, and
  outputs classified with TLP
- **Actionable outputs:** findings backed by evidence, with impact and
  prioritized recommendations

### Why my DevOps background helps
Knowing how infrastructure is built helps me see how attackers build theirs,
and where a defender is exposed. Automation lets me turn repetitive collection
and analysis into my own Python and Bash tools.

---

## Featured project: HomeLab-SecOps

### 🛡️ [HomeLab-SecOps](https://github.com/Zirdu/HomeLab-SecOps)

A security-focused homelab on a Raspberry Pi (ARM64) running a Debian-based
Linux distribution. I run it as a production-like environment with a blue team
mindset.

**Defense in depth**
- Key-only SSH: password, empty-password and root logins disabled
- UFW firewall that denies incoming traffic by default, with documented
  allowlist rules and logging enabled
- Fail2Ban jails fed by authentication and firewall logs
- Malware and rootkit scanning: ClamAV with automatic signature updates,
  Linux Malware Detect using ClamAV as its engine, rkhunter and chkrootkit
- STRIDE-based threat model with a threat register (T1–T5), where each threat
  is linked to the signals that detect it

**Platform**
- Rootless Podman services managed by systemd Quadlets with lingering enabled,
  so there is no Docker daemon and nothing runs as root
- Traefik as the single HTTPS entry point; administrative access only through
  a WireGuard VPN
- Self-hosted application services hardened against power loss (SQLite in WAL
  mode, verified backups)

**Detection & alerting**
- Monitoring of SSH access, authentication patterns and firewall events
- Real-time alerts through dedicated Telegram bots
- Observability stack with Grafana, Prometheus, Loki and Promtail (in
  development)

**Operated and documented like a real platform**
- [Architecture](https://github.com/Zirdu/HomeLab-SecOps/blob/main/docs/architecture.md) ·
  [Networking](https://github.com/Zirdu/HomeLab-SecOps/blob/main/docs/networking.md) ·
  [Security](https://github.com/Zirdu/HomeLab-SecOps/blob/main/docs/security.md) ·
  [Threat model](https://github.com/Zirdu/HomeLab-SecOps/blob/main/docs/threat-model.md) ·
  [Detection & monitoring](https://github.com/Zirdu/HomeLab-SecOps/blob/main/docs/detection-monitoring.md)
- [Operations runbook](https://github.com/Zirdu/HomeLab-SecOps/blob/main/docs/operations.md),
  covering Quadlets, the reverse proxy, Fail2Ban and backups
- [Post-incident reviews](https://github.com/Zirdu/HomeLab-SecOps/blob/main/docs/lessons-learned.md):
  - Recovered from a kernel panic after a system upgrade, which led to a
    documented upgrade protocol
  - Repaired a corrupted SQLite database following a "verified copy first"
    procedure
  - Rebuilt container state after a power loss

**Next:** migrate storage to SSD, add database health checks with alerts,
provision dashboards and alerts as code, build a Jenkins CI/CD pipeline, and
bring threat intelligence and OSINT capabilities into the lab.

---

## CTI & OSINT skills

| Area | Skills |
|------|--------|
| Threat intelligence | Intelligence cycle, PIRs, threat actor profiling, MITRE ATT&CK / TTPs, Cyber Kill Chain, Diamond Model, ACH, TLP, Admiralty scale, IOCs, intelligence reporting |
| OSINT & reconnaissance | Digital-footprint audits, passive reconnaissance, external attack surface (DNS, subdomains, certificates), domain and infrastructure analysis, email security (SPF, DKIM, DMARC), dark web monitoring, infostealer and credential leaks |
| SOCMINT & GEOINT | Geolocation (Bellingcat methodology), reverse image search, EXIF, ELA, analysis of profiles, bots and coordinated inauthentic behavior |
| Social engineering | Phishing campaign analysis, Cialdini's principles, cognitive biases, response planning |
| Investigation practice | OPSEC, sock puppets, chain of custody, legal and ethical framework |
| Tooling & automation | theHarvester, crt.sh, WHOIS, dig, Shodan, Have I Been Pwned, Google Dorks, Python, Bash, custom collection and analysis tools |

---

## Languages

Spanish (native) · English (professional working) · French (elementary) ·
Italian (elementary)

---

📫 If your organization needs to know its digital footprint, or whether it could
be targeted by cybercriminal groups, that is exactly my field. **Let's talk:**
[zirdu22@gmail.com](mailto:zirdu22@gmail.com) ·
[LinkedIn](https://www.linkedin.com/in/ismaelfernandezbarrientos)
