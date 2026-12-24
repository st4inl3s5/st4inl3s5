# Yiğit Aydemir (`st4inl3s5`)

I work in cybersecurity across **red and blue teams** — vulnerability research, RF and electronic warfare, and embedded systems. I am a Computer Engineering student at Trakya University; I run authorised security assessments with the university IT department and lead communications for Pehlivan UAV, where I also work on electronic warfare.

<p>
  <a href="https://yigitaydemir.com"><img src="https://img.shields.io/badge/Website-yigitaydemir.com-0B0E17?style=flat-square&logo=googlechrome&logoColor=5FDFF0" alt="Website"></a>
  <a href="https://yigitaydemir.com/tr"><img src="https://img.shields.io/badge/T%C3%BCrk%C3%A7e-TR-E30A17?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHJlY3Qgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiByeD0iMyIgZmlsbD0iI0UzMEExNyIvPjxjaXJjbGUgY3g9IjEwIiBjeT0iMTIiIHI9IjUuMiIgZmlsbD0iI2ZmZmZmZiIvPjxjaXJjbGUgY3g9IjExLjMiIGN5PSIxMiIgcj0iNC4yIiBmaWxsPSIjRTMwQTE3Ii8%2BPHBhdGggZmlsbD0iI2ZmZmZmZiIgZD0iTTE2LjUgMTJsMi43LTEuMi0xLjM1IDIuOSAxLjM1IDIuOS0yLjctMS4yeiIvPjwvc3ZnPg%3D%3D" alt="Türkçe"></a>
  <a href="https://www.linkedin.com/in/yi%C4%9Fit-aydemir-7b8367164/"><img src="https://img.shields.io/badge/LinkedIn-Yi%C4%9Fit%20Aydemir-0A66C2?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyBmaWxsPSIjZmZmZmZmIiByb2xlPSJpbWciIHZpZXdCb3g9IjAgMCAyNCAyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48cGF0aCBmaWxsPSIjZmZmZmZmIiBkPSJNMjAuNDQ3IDIwLjQ1MmgtMy41NTR2LTUuNTY5YzAtMS4zMjgtLjAyNy0zLjAzNy0xLjg1Mi0zLjAzNy0xLjg1MyAwLTIuMTM2IDEuNDQ1LTIuMTM2IDIuOTM5djUuNjY3SDkuMzUxVjloMy40MTR2MS41NjFoLjA0NmMuNDc3LS45IDEuNjM3LTEuODUgMy4zNy0xLjg1IDMuNjAxIDAgNC4yNjcgMi4zNyA0LjI2NyA1LjQ1NXY2LjI4NnpNNS4zMzcgNy40MzNjLTEuMTQ0IDAtMi4wNjMtLjkyNi0yLjA2My0yLjA2NSAwLTEuMTM4LjkyLTIuMDYzIDIuMDYzLTIuMDYzIDEuMTQgMCAyLjA2NC45MjUgMi4wNjQgMi4wNjMgMCAxLjEzOS0uOTI1IDIuMDY1LTIuMDY0IDIuMDY1em0xLjc4MiAxMy4wMTlIMy41NTVWOWgzLjU2NHYxMS40NTJ6TTIyLjIyNSAwSDEuNzcxQy43OTIgMCAwIC43NzQgMCAxLjcyOXYyMC41NDJDMCAyMy4yMjcuNzkyIDI0IDEuNzcxIDI0aDIwLjQ1MUMyMy4yIDI0IDI0IDIzLjIyNyAyNCAyMi4yNzFWMS43MjlDMjQgLjc3NCAyMy4yIDAgMjIuMjIyIDBoLjAwM3oiLz48L3N2Zz4%3D" alt="LinkedIn"></a>
  <a href="https://medium.com/@st4inl3s5"><img src="https://img.shields.io/badge/Medium-@st4inl3s5-000000?style=flat-square&logo=medium&logoColor=white" alt="Medium"></a>
  <a href="https://tryhackme.com/p/stainless"><img src="https://img.shields.io/badge/TryHackMe-top%201%25-212C42?style=flat-square&logo=tryhackme&logoColor=88CC14" alt="TryHackMe top 1%"></a>
  <a href="https://yigitaydemir.com/rss.xml"><img src="https://img.shields.io/badge/RSS-/rss.xml-FFA500?style=flat-square&logo=rss&logoColor=white" alt="RSS feed"></a>
</p>

---

## Focus

- **Red team & agent systems:** distributed C2/agent-management platforms, binary wire protocols, memory-only execution, call-stack spoofing, sleep obfuscation.
- **Blue team & detection engineering:** SOC labs, Wazuh/Suricata/Zeek telemetry, MISP/Cortex enrichment, DFIR-IRIS cases and rule-driven SOAR.
- **Vulnerability research:** authorised assessments and coordinated disclosures across enterprise software and library automation.
- **RF, electronic warfare & embedded systems:** UAV communications links, RF telemetry, ESP32/ESP-IDF, cellular modules and hardware-level power debugging.
- **Windows internals:** PE loading, PEB/EAT walking, syscall stubs, IAT hooking and stack unwinding.

---

## Selected projects

### [AEGIS](https://yigitaydemir.com/#aegis) — SOC lab & custom SOAR

Computer Engineering graduation project. Controlled attacks are detected, classified, enriched with threat intelligence, opened as DFIR-IRIS cases and answered with automated containment. Wazuh SIEM/XDR collects Sysmon, auditd, Suricata and Zeek telemetry; a Python/Bash/PowerShell SOAR layer enriches through MISP and Cortex and enforces nftables blocks. Detection content is mapped to MITRE ATT&CK.

### [telekinetiC2](https://yigitaydemir.com/#telekinetic2) — distributed agent-management platform

Go (Gin) backend, C++ and Kotlin agents, and a React/TypeScript operator console; RSA-4096 + AES-256-GCM sessions; monolithic and staged builds. The V1 agent explored AlertShroud sleep obfuscation, call-stack spoofing and direct `io_uring` I/O. The current repository is a from-scratch V2 rebuild, with the V1 codebase archived on a separate branch.

Architecture deep dive (Medium · TR): [Sıfırdan C2 Framework’ü İnşa Etmek: Mimariye Derinlemesine Bakış](https://medium.com/@st4inl3s5/s%C4%B1f%C4%B1rdan-c2-framework%C3%BC-i%CC%87n%C5%9Fa-etmek-mimariye-derinlemesine-bak%C4%B1%C5%9F-107d1be27ad3).

### [Intelekinetic](https://yigitaydemir.com/#intelekinetic) — cellular telemetry module

LilyGO T-SIM7600G-H (ESP32-WROVER-E + SIM7600G-H) with ESP-IDF firmware, a Go/PostgreSQL control plane and a same-origin React/Vite console. Hardware work traced the deep-sleep current penalty to the FB2 ferrite bead on the modem's `USB_VBUS` sense line and lowered standby current.

### [KARARGAH](https://github.com/st4inl3s5/KARARGAH) — GSM voice channel into DeepSeek Harness

Single-operator voice channel from a plain cellular call into DSH. SIM7600G-H over USB, 16 kHz PCM, AT+CLCC caller allowlist, Silero VAD, ReDimNet2 speaker verification, STT/TTS with barge-in, and an optional Android companion for approvals and callbacks. [Project notes](https://yigitaydemir.com/#karargah).

### [KIZAGAN](https://github.com/st4inl3s5/kizagan) — Python remote-access tool & executable builder

Multi-threaded Python control server and PyInstaller-based Windows executable builder with custom icon and decoy merge; interactive CLI with file operations, shell, screen/camera capture and keylogging. **No longer under active development**; the published code is kept as-is. [Project notes](https://yigitaydemir.com/#kizagan).

### [OS-Internals](https://github.com/st4inl3s5/OS-Internals) — Windows x64 internals notes

Windows x64 internals notes and C/C++ labs: dependency-free manual PE loader, PEB/EAT walking with DJB2 hashing, IAT hooking, syscalls and stack unwinding.

---

## Advisories

Six published CVE records. Full details and links: [Advisories](https://yigitaydemir.com/#advisories).

| CVE | Product | Issue | Severity |
| :--- | :--- | :--- | :--- |
| [CVE-2026-133008](https://www.cve.org/CVERecord?id=CVE-2026-133008) | Yordam Medas | Unauthenticated file upload → RCE | Critical (9.8) |
| [CVE-2026-133614](https://www.cve.org/CVERecord?id=CVE-2026-133614) | Yordam Medas | Unauthenticated FileMaker CWP bridge (database read/write) | High (8.2) |
| [CVE-2026-132852](https://www.cve.org/CVERecord?id=CVE-2026-132852) | Yordam Medas | Unauthenticated path traversal (source/config disclosure) | High (7.5) |
| [CVE-2026-137819](https://www.cve.org/CVERecord?id=CVE-2026-137819) | Yordam OPAC | Unauthenticated REST returns system configuration record | High (7.5) |
| [CVE-2026-137824](https://www.cve.org/CVERecord?id=CVE-2026-137824) | Yordam OPAC | Unauthenticated SSRF | Medium (5.3) |
| [CVE-2026-1617](https://www.cve.org/CVERecord?id=CVE-2026-1617) | Turkmesh Turkhotspot 5651 Loglama | SQL injection in hotspot logging gateway | Critical (9.8) |

Published through TR-CERT advisories TR-26-1807 and TR-26-1800 (Yordam) and TR-26-0584 (Turkmesh).

---

## Experience & recognition

- **UAV Communications Lead, Pehlivan UAV** — May 2025 – Present. Long-range RF links and telemetry, RC link, Jetson Orin NX / Pixhawk Orange Cube data path, and electronic warfare tasks.
- **Security Researcher (Volunteer), Trakya University IT Department** — Mar 2025 – Present. Authorised assessments of web and mobile applications; 10+ critical and 20+ high-severity vulnerabilities reported to the owning teams and remediated.
- **Independent Security Researcher** — Jan 2025 – Present. Coordinated disclosures and Windows internals work.
- **BSc in Computer Engineering, Trakya University** — Sep 2023 – Jun 2027.
- **TryHackMe top 1%** — [profile](https://tryhackme.com/p/stainless).
- **2026 Siber Vatan finalist**.

---

## Toolkit

| Area | Tools & technologies |
| :--- | :--- |
| **Languages** | C/C++, x64 Assembly, Go, Kotlin, Python, TypeScript, Bash, SQL |
| **Windows internals & RE** | Win32/NTAPI, PEB/EAT/IAT, manual mapping, x64dbg, WinDbg, PE-bear, System Informer, Ghidra, Radare2 |
| **Detection & defence** | Wazuh, Suricata, Zeek, Sysmon, auditd, MISP, Cortex, DFIR-IRIS |
| **Embedded & hardware** | ESP32 (ESP-IDF), Nvidia Jetson Orin NX, Pixhawk Orange Cube, LilyGO T-SIM7600G-H, Ubiquiti |
| **Infrastructure** | GNU/Linux (Arch, Debian), Docker, QEMU/KVM, PostgreSQL, Redis, Git, CMake |

---

## Writing

- [Five Unauthenticated Bugs in Yordam Library Automation: A Coordinated Disclosure](https://yigitaydemir.com/blog/yordam-five-unauthenticated-cves)
- [Sealing a C2's Config (and Admitting It's Not a Security Boundary)](https://yigitaydemir.com/blog/sealing-a-c2-config)
- [Teach the Stack to Lie: .pdata Unwinding and Call Stack Spoofing on x64](https://yigitaydemir.com/blog/call-stack-spoofing-pdata-unwinding)
- [Be the EDR, Then Bypass It: Halo's Gate and Indirect Syscalls](https://yigitaydemir.com/blog/edr-hooks-halos-gate-indirect-syscalls)
- [From Syscall to Reflective Loader: Windows Module Loading, Rebuilt from First Principles](https://yigitaydemir.com/blog/from-syscall-to-reflective-loader)

More on [yigitaydemir.com](https://yigitaydemir.com/#writing) and [Medium](https://medium.com/@st4inl3s5).
