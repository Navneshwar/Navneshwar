<!-- Hey there, curious human. You found the source code for this human. -->

<div align="center">

# Hey, I'm Navneshwar 👾

### `third-year student` · `cybersecurity tinkerer` · `professional bug negotiator`

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=1100&color=70A5FD&center=true&vCenter=true&width=650&lines=I+break+things.+Mostly+on+purpose.;Building+security+tools+with+actual+receipts.;Sometimes+the+bug+is+between+the+chair+and+keyboard.;sudo+make+me+a+better+developer" alt="Typing SVG" /></a>

[![GitHub](https://img.shields.io/badge/GitHub-Navneshwar-181717?style=for-the-badge&logo=github)](https://github.com/Navneshwar)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Let's%20connect-0A66C2?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/navneshwar-balakrishnan)
[![Email](https://img.shields.io/badge/Email-Say%20hello-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:navnesh463@gmail.com)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-Top%2020%25-212C42?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/navnesh463)

</div>

---

## `$ whoami`

I'm a **third-year student** who likes poking at systems until they reveal how they work. I build things around **cybersecurity, AI/LLM security, digital forensics, Linux, networks, and machine learning**—ideally tools that are useful, measurable, and a little less mysterious than the problem they solve.

My development cycle is basically:

```text
idea → research → build → test → break it → fix it → test again
                    ↑                         |
                    └──── "one last change" ──┘
```

I enjoy low-level details, suspicious logs, reproducible results, and the timeless debugging technique of staring at the screen until it gets nervous.

## 🧪 Things I've been cooking

<details open>
<summary><b>🐧 ZeroTrace — Linux Security XAI</b> · Python / C / Linux / eBPF / scikit-learn</summary>
<br>
An AI-assisted Linux security assistant that watches process, syscall, file, network and UID/capability events with eBPF and explains unusual behavior in plain language. First Runner-Up at the National SSM Hackathon 2026.

- **Least-privilege design:** only the eBPF collector runs as root; the anomaly pipeline and agent run as an ordinary user behind a group-restricted (0660) Unix socket.
- **Deterministic rules** for agent tampering, security-path changes, cross-process memory writes and corroborated privilege escalation, with an append-only JSONL audit log.
- Processes **30 behavioral features**; **0.156 ms mean** / **0.333 ms P99** inference latency per case with **6.16 MiB** of bounded state.

*The goal: catch weird behavior and have a decent explanation ready when someone asks, “Okay, but why?”*

[🔗 Explore the repository](https://github.com/Navneshwar/explainable-linux-security)
</details>

<details open>
<summary><b>🗣️ Munshi — Voice AI with Guarded LLM-to-SQL</b> · Python / FastAPI / PostgreSQL / React / LLM</summary>
<br>
A voice-first stock assistant for small hardware shops: the owner speaks Tamil, English or Tanglish, and Munshi records stock moves and customer requests. Built for India Runs on Voice (Scaler × Wispr Flow).

- The optional LLM can only choose items from the shop's own catalogue, and every write is read back for confirmation first.
- The “ask anything” SQL tool is fenced in: SELECT-only, system tables and functions refused, per-shop row isolation, READ ONLY transactions, a 3 s timeout and a 200-row cap, with tests proving one shop can't see another's data.

*LLMs are great at writing SQL. That's exactly why it needs guard rails.*

[🔗 Explore the repository](https://github.com/Navneshwar/Munshi)
</details>

<details open>
<summary><b>🛡️ JOASE — Offline Coding-Interview Trainer (Windows + Android)</b> · Python / FastAPI / React / Tauri / WebAssembly / llama.cpp</summary>
<br>
A coding-interview app that needs no internet: 598 known interview questions in Python and SQL plus 45 from CSES, step-by-step replay of your own code, and a small 3D knight who remembers your mistakes.

- **One backend, two worlds:** the FastAPI backend that runs on Windows also runs inside the Android app, on Python compiled to WebAssembly.
- **Local LLM only:** llama.cpp on the phone, Ollama on the PC. The model file is checked against a pinned SHA-256, and the phone's local port answers only with a per-start key.
- **LLM-written code is treated as hostile:** an AST check refuses it first, then a Python audit hook without an off switch blocks files, processes and sockets. 40+ escape attempts live in the test suite.

*The first version of that sandbox had an off switch. It did not survive review.*

[🔗 Explore the repository](https://github.com/Navneshwar/joase) · [⬇️ Download for Android or Windows](https://github.com/Navneshwar/joase/releases/latest)
</details>

<details open>
<summary><b>📱 MobiXtract — Offline Mobile Forensics Toolkit</b> · Python / FastAPI / TypeScript / Docker / SQLite</summary>
<br>
An offline Android/iOS forensic toolkit for Indian law enforcement: acquisition, deleted-record recovery, tamper-evident chain of custody, and reports ready for Section 63 BSA certification.

- Per-examiner accounts and audit log, software write blocker, SHA-256 hashing with re-verification, evidence processing in a network-isolated container.
- Deleted SQLite records recovered from free space and WAL with **1.000 precision** and **0.93–0.99 recall** on seeded ground truth.

*No evidence ever leaves the laptop. That's the whole point.* (Repository kept private.)
</details>

<details open>
<summary><b>🧠 FedReason — Federated Neuro-Symbolic Cyber Threat Intelligence</b> · Federated Learning / Neuro-Symbolic AI / CTI</summary>
<br>
A **co-authored research manuscript** exploring how multiple organizations can collaborate on intrusion detection without pooling raw flow records—and how to make alerts explain their reasoning instead of just yelling “THREAT DETECTED!” in red.

- Pairs a **FedProx neural detector** with **Federated Semantic Rule Aggregation (FSRA)**, which combines explicit behavioral rules and their provenance.
- Evaluated three public datasets as simulated silos: CICIDS2017, CIC-UNSW-NB15, and CICIoT2023, using a frozen test population of **1,158,055 flows**.
- Connects selected rules to **MITRE ATT&CK** context, contributing-silo provenance, satisfied conditions, and mitigation guidance.

**Controlled ablation results (mean across 3 seeds):**

| Configuration | Attack F1 | ROC-AUC | PR-AUC |
|:--|--:|--:|--:|
| FedProx, global threshold | 50.72% | 0.719 | 0.480 |
| FedReason, global threshold + FSRA | **59.12%** | **0.777** | **0.531** |
| FedProx, domain-calibrated | **77.70%** | 0.719 | 0.480 |
| FedReason, domain-calibrated + FSRA | 76.84% | **0.777** | **0.531** |

The interesting result is the trade-off: with a global threshold, FSRA improves attack F1 by **8.39 percentage points** and lifts ROC-AUC. With domain-specific calibration already in place, it improves ranking metrics but does **not** beat calibrated FedProx on attack F1. We report the nuance, not just the shiny numbers.

*Federated learning helps keep raw rows local; it is not a magic privacy force field. The manuscript also audits membership inference and gradient inversion rather than assuming updates are harmless.*

*Co-authored with Dr. Anitha G and Abimanyu R.*
</details>

<details open>
<summary><b>🧩 EXT4 Deleted File Recovery Workbench</b> · Python / EXT4 / pytsk3 / FastAPI</summary>
<br>
A forensic workbench for examining EXT4 disk images, recovering deleted-file artifacts, and producing integrity-aware reports.

- EXT4 inode and extent analysis, plus JBD2 journal inspection.
- Artifact and timeline extraction with MBR/GPT partition analysis.
- SHA-256 integrity verification for forensic traceability.

*Deleted doesn't always mean gone. Sometimes it means “please investigate carefully.”*
</details>

<details open>
<summary><b>🛡️ HEIMDALL — Unsupervised IoT Botnet Detection</b> · PyTorch / Autoencoders / GMM / NetFlow</summary>
<br>
An unsupervised anomaly-detection pipeline for spotting IoT botnet activity and behavior changes over time.

| Benchmark | Result |
|:--|--:|
| IoT-23 ROC-AUC | **0.9611** |
| Torii PR-AUC | **0.9899** |
| Improvement over single-autoencoder baseline | **3×** |

Under the hood: multi-branched autoencoder experts, Gaussian Mixture Models, NetFlow/IPFIX, and Kolmogorov–Smirnov drift detection.

*Because “looks kinda sus” deserves a measurable baseline.*
</details>

<details>
<summary><b>☁️ OpenStack Private Cloud</b> · OpenStack / Ubuntu / KVM-QEMU</summary>
<br>
Built and automated a multi-node private-cloud environment for VM provisioning, networking, and compute orchestration using OpenStack services.

*Cloud: someone else's computer. Private cloud: several computers that you now have to explain to.*
</details>

<details>
<summary><b>🌐 Network Scanner</b> · C++ / TCP-IP / SQLite / Multithreading</summary>
<br>
A modular scanner for authorized networks that discovers active IPv4 hosts and enumerates open TCP ports.

- SQLite persistence with duplicate-safe results.
- Cancellation-aware background execution.
- Automated unit and dependency-injection tests.

[🔗 Explore the repository](https://github.com/Navneshwar/Network_scanner_beta)
</details>

<details>
<summary><b>🧅 Tor_Unveil 2.0</b> · Python / Network Analysis / OSINT</summary>
<br>
A hackathon project focused on Tor-related traffic analysis, routing analysis, exit-node profiling, and traffic correlation to identify probable original IPs.

[🔗 Explore the repository](https://github.com/Navneshwar/Tor_unveil2.0)
</details>

<details>
<summary><b>📱 ASGUARD &nbsp;|&nbsp; 🔬 PMGP V4</b></summary>
<br>
- **[ASGUARD](https://github.com/Navneshwar/ASGUARD)** — Android security app with real-time sensor monitoring and behavior-based threat detection.
- **[PMGP V4](https://github.com/Navneshwar/pmgpV4)** — passive digital-forensics triage for OS profiling, toolkit detection, and risk scoring.
</details>

## 🏆 Plot twists (the good kind)

- 🥈 **First Runner-Up — National Level SSM Hackathon 2026**, Track 1; Team Lead & Lead Developer (MeitY / C-DAC).
- 🕵️ **Top 6 of 369 teams — Tamil Nadu Police Hackathon 2025**; Top 1.6% among 2,400+ participants, as Team Lead & Lead Developer.
- 🎯 **Top 20% on TryHackMe** — 26 rooms incl. Advent of Cyber 2026 (SQLi, IDOR, race conditions, LLM prompt injection, Wireshark, Autopsy). [Profile](https://tryhackme.com/p/navnesh463)
- 🔓 **Open source:** merged a unit-reconciliation fix in [greencalculus-benchmark](https://github.com/greencalculus/greencalculus-benchmark/pull/29) (an LLM accuracy benchmark); proposed a fix for cross-thread statistics drift in [microsoft/mimalloc](https://github.com/microsoft/mimalloc/pull/1411), which the maintainers solved with an alternative approach.
- 🔐 **Ethical Hacking (Elite)** — NPTEL; **Ethical Hacker** course — Cisco Networking Academy.
- 📜 **Oracle Data Platform 2025 Foundation Associate**.

Not bad for a process that occasionally forgets why it opened a terminal.

## 🧰 Inventory: tools in my toolbox

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenStack-ED1944?style=flat-square&logo=openstack&logoColor=white" />
  <img src="https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white" />
</p>

| Area | Current toolkit |
|:--|:--|
| 🔐 Security & forensics | Web app security testing (OWASP Top 10), LLM security, digital forensics, malware/PE analysis, eBPF, threat detection |
| 🧪 Security tools | Burp Suite, Nmap, Wireshark, Metasploit, Kali Linux, Gobuster, Autopsy |
| 🧠 ML & data | PyTorch, scikit-learn, autoencoders, Gaussian Mixture Models, NetFlow/IPFIX |
| 🖥️ Systems | Linux, Windows, TCP/IP, filesystem internals, multithreading, KVM/QEMU |
| 🛠️ Build & test | Git, Docker, CMake, CTest, FastAPI, React, PostgreSQL, SQLite, MariaDB, Android Studio |

## 📊 The GitHub dashboard of questionable decisions

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=Navneshwar&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github" alt="GitHub stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Navneshwar&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages" />

</div>

<sub>If the stats cards are taking a nap, that's a third-party service thing—not a dramatic plot point.</sub>

## 🤝 What I'd love to build

Security tools, systems software, digital-forensics utilities, applied ML projects, cloud infrastructure, or anything that starts with “Wouldn't it be interesting if…” and ends with a working prototype.

Have an idea, found a bug, or want to nerd out about logs? My inbox is open.

<div align="center">

[![Email me](https://img.shields.io/badge/Send_me_a_signal-navnesh463%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:navnesh463@gmail.com)

### `exit status: still learning; process: happily running` 💻

```bash
while true; do
  learn_something
  build_something
  break_something   # probably unintentionally
  fix_something
  git commit -m "it works now (please don't ask why)"
done
```

</div>
