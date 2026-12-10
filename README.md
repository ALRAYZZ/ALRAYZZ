# Alejandro Montaner Roig

### SOC Analyst · Blue Team · Security Tooling

Welcome to my GitHub! I am a security guy who likes software, operating systems, and network protocols.

My path into cybersecurity is self-taught—transitioning from 7+ years of hands-on retail IT support and a Business Management and Economics background into defensive security and low-level tooling. I learn best by breaking down unfamiliar problems, building tools from scratch, and documenting what I find. This profile acts as my working portfolio for defensive labs, security tools, and investigation write-ups.

---

## Certifications & Technical Skills

### Certifications

- **Certified Defensive Security Analyst (CDSA)** — Hack The Box *(Oct 2026 · ID: `HTBCERT-1F68C82300`)*
- **Certified Junior Cybersecurity Associate (CJCA)** — Hack The Box *(May 2026 · ID: `HTBCERT-E4F0A489DC`)*
- **Hack The Box:** [Master Rank (Level 70)](https://profile.hackthebox.com/profile/019c76fc-7032-732b-a23c-1dd7aceb5cc7) · 55+ Academy modules · 4 completed paths (incl. SOC Analyst) · 10+ Sherlocks · 20+ machines

**Cybersecurity & Monitoring:**
- **SIEM & Logging:** Elastic Stack (ELK), Elastic Security, Elastic Agent, Kibana, Splunk (working familiarity), Windows Event Logs, Sysmon, Linux Syslog, Log Normalization (ECS)
- **Detection & Forensics:** Alert Triage, Event Correlation, Threat Hunting, MITRE ATT&CK, YARA, SIGMA, Memory Forensics, Static & Dynamic Malware Analysis (IDA Pro, x64dbg)
- **Traffic & Testing:** Wireshark, tcpdump, Nmap, TCP/IP protocol diagnostics, authorized web/API security testing (YesWeHack)

**Software & Systems Engineering:**
- **Languages:** **Rust** (Security Tooling), **Python**, C#, C++, Bash / PowerShell, SQL
- **Frameworks & Ecosystems:** FastAPI, SQLite, PostgreSQL, .NET / ASP.NET Web API, React / TypeScript, wgpu / DirectX
- **DevOps & Tools:** Linux/Unix toolchains, Docker, Git/GitHub, Visual Studio, Vim

<p align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="40" alt="Rust"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="40" alt="Python"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/csharp/csharp-original.svg" width="40" alt="C#"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="40" alt="C++"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/dotnetcore/dotnetcore-original.svg" width="40" alt=".NET"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linux/linux-original.svg" width="40" alt="Linux"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/sqlite/sqlite-original.svg" width="40" alt="SQLite"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" width="40" alt="PostgreSQL"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" width="40" alt="Docker"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" width="40" alt="Git"/>
</p>

---

## Featured Projects & Labs

### Phalanx — Defensive Windows Compromise Assessment Platform *(Rust · Active Private Project)*
*A standalone defensive Windows triage CLI (`phalanx.exe`, 7-crate workspace) built to inspect an endpoint and determine whether it is clean or compromised. Technical walkthrough & demo available on request.*
- Runs **17 native Windows collectors** covering persistence (Registry Run keys, Winlogon, Services, Scheduled Tasks, WMI subscriptions, COM hijacking, IFEO), active ports mapped to owning processes, named pipes, read-only memory triage, kernel driver/BYOVD cross-views, local hardening, and Active Directory auditing.
- Evaluates host telemetry against **27 MITRE ATT&CK-mapped YAML detection rules**, backed by SQLite WAL storage, Merkle-hashed baselines, a STRIDE threat model, and a 5-tab interactive HTML report dashboard.

### [SentinelLite SIEM](https://github.com/ALRAYZZ/sentinellite-siem) — Lightweight Windows SIEM MVP *(Rust, Axum, SQLite, React/TS)*
*A local Windows SIEM built from scratch to study event collection, XML normalization, and detection pipelines end-to-end.*
- Polls `Security`, `System`, `Application`, and `Sysmon/Operational` event channels directly through `wevtapi.dll`, normalizing raw Windows XML telemetry into SQLite WAL storage.
- Exposes a local Axum API and React/TypeScript dashboard with starter detections for failed logons, new local accounts, service installations, and encoded PowerShell execution.

### Aperture — Scope-Enforced AI Recon & Pentest Workstation *(Python FastAPI, Rust, React/TS · Active Private Project)*
*A Kali Linux security workstation designed around OS-enforced scope boundaries, deterministic tool parsing, and auditable workflows. Technical walkthrough & demo available on request.*
- Separates a Python FastAPI control plane from a Rust local hub/sandbox using `nftables` default-drop network namespaces, pinned DNS, and isolated PTYs so scope is enforced at the OS level.
- Integrates 18 allowlisted Kali tool manifests (`MANIFEST.sha256`), 8 deterministic parsers (Nmap XML, Nuclei, ffuf, httpx, Subfinder, OpenAPI, HAR), and SHA-256 hash-chained audit logs.

### Centralized SIEM Lab & Blue Team Write-Ups
*Self-hosted defensive lab infrastructure paired with documented investigations: [Sherlocks Write-Ups](https://github.com/ALRAYZZ/sherlocks-write-ups) · [CTF Write-Ups](https://github.com/ALRAYZZ/ctf-write-ups).*
- Deployed a Linux-hosted **Elastic Stack (ELK)** SIEM + Kibana with **Elastic Agents** on Windows and Linux endpoints ingesting Windows Event Logs, Sysmon telemetry, and Syslog.
- Practiced alert triage, event correlation, threat hunting, and YARA/SIGMA detection rules alongside 10+ HTB Sherlock defensive investigations (malware analysis, memory forensics, SIEM timelines) and 20+ lab machines.

### Low-Level Network Telemetry & Systems Utilities
*Native networking and security utilities built to study protocol structure and OS behavior close to the wire: [security-network-projects](https://github.com/ALRAYZZ/security-network-projects) · [PacketInspector](https://github.com/ALRAYZZ/PacketInspector) · [YourPassOffline](https://github.com/ALRAYZZ/YourPassOffline).*
- Built custom packet sniffers, host-discovery utilities, raw-socket Layer 3/4 (IPv4/TCP/UDP) header inspectors in Rust and C++, an offline encrypted password vault in C#, and C#/.NET backend applications.

---

## Current Focus & Objectives

- **Blue Team Operations & Detection:** Writing practical detection rules, refining alert triage workflows, and improving Windows/Linux threat hunting.
- **Forensics & Malware Analysis:** Deepening hands-on skill with OS artifacts, process trees, memory analysis, and persistence mechanisms.
- **Security Tooling & Research:** Building memory-safe defensive tools in Rust and Python while practicing authorized web/API testing on YesWeHack.

---

## Connect with Me

I am looking for opportunities as a **SOC Analyst, Blue Team Analyst, or Security Analyst** where I can bring steady troubleshooting, hands-on defensive practice, and the habit of learning fast and delivering on whatever problem is in front of me.

Open to roles in **Spain (Lleida / Relocation)** and **Remote worldwide** · Languages: Spanish (Native), Catalan (Native), English (Professional).

- **Email:** alroigcode@gmail.com
- **LinkedIn:** [linkedin.com/in/almontaner](https://www.linkedin.com/in/almontaner/)
- **Hack The Box:** [HTB Profile](https://profile.hackthebox.com/profile/019c76fc-7032-732b-a23c-1dd7aceb5cc7)
