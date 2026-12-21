# Security Tools

A curated, searchable catalog of cybersecurity tools and resources organized across **Offensive**, **Defensive**, **Intel & Recon**, and **Learning** disciplines — featuring only verified, official links.

**Live Demo:** [https://peter-stewart.com/projects/SecurityTools.html](https://peter-stewart.com/projects/SecurityTools.html)

## What It Does

Security Tools brings together 188 vetted security tools, platforms, and references across 24 categories and 94 subcategories in a fast, single-page browsing experience. Instead of wading through dead links or unverified mirrors, every entry points directly to its official website, documentation, or source repository.

## Features

- **Organized by Discipline & Category:** Browse across Offensive, Defensive, Intel & Recon, and Learning groups, then drill down into category subcategories.
- **Instant Search:** Filter tools, categories, descriptions, and tags in real time right from the landing page or inside any category.
- **Multiple Views:** Switch between spotlight card grids and a compact, scannable table view inside categories.
- **Verified Official Links:** Every entry links directly to authoritative project sites and official open-source repositories.
- **Keyboard Shortcuts:** Press `/` to jump straight to search, and `Esc` to clear or unfocus.
- **Client-Side Only:** Runs smoothly in the browser with no trackers, accounts, or backend dependencies.

## Catalog

### Offensive (10 categories · 79 tools)

#### AI Security (`AI` · 8 tools)

Break and harden the machines that think. LLM red teaming, adversarial ML, and guardrails.

- **[Garak](https://garak.ai/)** (*LLM Red Teaming & Scanners*) — Open-source LLM vulnerability scanner that probes models for prompt injection, leakage, and jailbreaks. · [Repo](https://github.com/NVIDIA/garak)
- **[PyRIT](https://azure.github.io/PyRIT/)** (*LLM Red Teaming & Scanners*) — Microsoft's Python Risk Identification Tool for automated generative AI red teaming assessments. · [Repo](https://github.com/Azure/PyRIT)
- **[Promptfoo](https://www.promptfoo.dev/)** (*LLM Red Teaming & Scanners*) — CLI and library for evaluating prompts and running automated red-team tests against LLM applications. · [Repo](https://github.com/promptfoo/promptfoo)
- **[Adversarial Robustness Toolbox](https://adversarial-robustness-toolbox.org/)** (*Adversarial ML*) — Python library for ML evasion, poisoning, extraction, and inference attacks and defenses. · [Repo](https://github.com/Trusted-AI/adversarial-robustness-toolbox)
- **[Giskard](https://www.giskard.ai/)** (*Adversarial ML*) — Open-source testing framework for scanning AI and LLM models for hallucinations, bias, and security issues. · [Repo](https://github.com/Giskard-AI/giskard)
- **[NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails)** (*Guardrails & Defenses*) — NVIDIA toolkit for adding programmable topical, safety, and security guardrails to LLM apps.
- **[OWASP GenAI Security Project](https://genai.owasp.org/)** (*AI Security Frameworks*) — Community-driven guidance including the OWASP Top 10 for LLM and generative AI applications. · [Repo](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications)
- **[MITRE ATLAS](https://atlas.mitre.org/)** (*AI Security Frameworks*) — Knowledge base of adversary tactics, techniques, and case studies targeting AI-enabled systems. · [Repo](https://github.com/mitre-atlas/atlas-data)

#### Web Application (`WEB` · 11 tools)

Intercept, fuzz, scan, and exploit modern web applications.

- **[Burp Suite](https://portswigger.net/burp)** (*Proxies & Interception*) — Industry-standard intercepting proxy and testing platform for web application security assessments.
- **[OWASP ZAP](https://www.zaproxy.org/)** (*Proxies & Interception*) — Free, open-source web application security scanner and intercepting proxy maintained by Checkmarx/OWASP. · [Repo](https://github.com/zaproxy/zaproxy)
- **[Caido](https://caido.io/)** (*Proxies & Interception*) — Lightweight, modern web security auditing proxy built in Rust with a fast browser-based UI.
- **[mitmproxy](https://mitmproxy.org/)** (*Proxies & Interception*) — Interactive TLS-capable intercepting HTTP/HTTPS proxy with scriptable Python add-ons. · [Repo](https://github.com/mitmproxy/mitmproxy)
- **[ffuf](https://github.com/ffuf/ffuf)** (*Fuzzing & Discovery*) — Fast web fuzzer written in Go for directory, parameter, vhost, and endpoint brute-forcing.
- **[Feroxbuster](https://epi052.github.io/feroxbuster/)** (*Fuzzing & Discovery*) — Fast, recursive content discovery tool written in Rust for uncovering hidden web paths. · [Repo](https://github.com/epi052/feroxbuster)
- **[Gobuster](https://github.com/OJ/gobuster)** (*Fuzzing & Discovery*) — Versatile Go brute-forcer for URIs, DNS subdomains, virtual hosts, and cloud storage buckets.
- **[sqlmap](https://sqlmap.org/)** (*Injection & Exploitation*) — Automated tool for detecting and exploiting SQL injection flaws and taking over database servers. · [Repo](https://github.com/sqlmapproject/sqlmap)
- **[Dalfox](https://github.com/hahwul/dalfox)** (*Injection & Exploitation*) — Parameter analysis and XSS scanning utility written in Go with DOM and blind XSS verification.
- **[Nikto](https://cirt.net/Nikto2)** (*Web Scanners*) — Classic open-source web server scanner checking for dangerous files, outdated software, and misconfigs. · [Repo](https://github.com/sullo/nikto)
- **[Nuclei](https://docs.projectdiscovery.io/tools/nuclei/overview)** (*Web Scanners*) — Fast, customizable vulnerability scanner driven by community-curated YAML detection templates. · [Repo](https://github.com/projectdiscovery/nuclei)

#### API Security (`API` · 7 tools)

Probe REST, GraphQL, gRPC, and JWT endpoints for logic and auth flaws.

- **[Bruno](https://www.usebruno.com/)** (*Testing & Clients*) — Fast, offline-first, Git-friendly open-source API client storing collections as plain text files. · [Repo](https://github.com/usebruno/bruno)
- **[Hoppscotch](https://hoppscotch.io/)** (*Testing & Clients*) — Open-source web-based API development ecosystem supporting REST, GraphQL, and WebSockets. · [Repo](https://github.com/hoppscotch/hoppscotch)
- **[Arjun](https://github.com/s0md3v/Arjun)** (*Endpoint & Parameter Discovery*) — HTTP parameter discovery suite that finds hidden GET, POST, and JSON parameters in APIs.
- **[Kiterunner](https://github.com/assetnote/kiterunner)** (*Endpoint & Parameter Discovery*) — Context-aware API endpoint discovery tool designed to brute-force REST routes and verbs.
- **[jwt_tool](https://github.com/ticarpi/jwt_tool)** (*Auth & GraphQL Testing*) — Toolkit for validating, forging, scanning, and exploiting JSON Web Token implementations.
- **[GraphQL Voyager](https://apis.guru/graphql-voyager/)** (*Auth & GraphQL Testing*) — Interactive graph visualization tool for mapping and inspecting any GraphQL API schema. · [Repo](https://github.com/graphql-kit/graphql-voyager)
- **[OWASP API Security Top 10](https://owasp.org/www-project-api-security/)** (*Standards & Guides*) — Authoritative reference detailing the ten most critical web API security risks and mitigations. · [Repo](https://github.com/OWASP/API-Security)

#### Network (`NET` · 9 tools)

Map networks, capture traffic, pivot across subnets, and audit protocols.

- **[Nmap](https://nmap.org/)** (*Port & Service Scanning*) — Standard open-source network scanner for host discovery, port scanning, OS detection, and NSE scripts. · [Repo](https://github.com/nmap/nmap)
- **[Masscan](https://github.com/robertdavidgraham/masscan)** (*Port & Service Scanning*) — Asynchronous TCP port scanner capable of scanning large IP ranges at very high packet rates.
- **[RustScan](https://github.com/bee-san/RustScan)** (*Port & Service Scanning*) — Fast modern port scanner that quickly discovers open ports and hands them directly to Nmap.
- **[Wireshark](https://www.wireshark.org/)** (*Packet Capture & Analysis*) — Widely used graphical network protocol analyzer for deep packet inspection and troubleshooting.
- **[tcpdump](https://www.tcpdump.org/)** (*Packet Capture & Analysis*) — Lightweight command-line packet analyzer for capturing and filtering network traffic on Unix systems. · [Repo](https://github.com/the-tcpdump-group/tcpdump)
- **[Chisel](https://github.com/jpillora/chisel)** (*Tunneling & Pivoting*) — Fast TCP/UDP tunnel transported over HTTP and secured via SSH for pivoting through restricted networks.
- **[Ligolo-ng](https://github.com/nicocha30/ligolo-ng)** (*Tunneling & Pivoting*) — Advanced tunneling tool using a TUN interface for transparent, high-speed network pivoting.
- **[Bettercap](https://www.bettercap.org/)** (*Protocol & MITM Utilities*) — Modular Swiss army knife for network reconnaissance, MITM attacks, Wi-Fi, and BLE auditing. · [Repo](https://github.com/bettercap/bettercap)
- **[Responder](https://github.com/lgandx/Responder)** (*Protocol & MITM Utilities*) — LLMNR, NBT-NS, and mDNS poisoner with rogue authentication servers for internal network testing.

#### Cloud & Containers (`CLD` · 8 tools)

Audit AWS, Azure, GCP, Kubernetes clusters, containers, and IaC manifests.

- **[Prowler](https://prowler.com/)** (*Cloud Posture & Auditing*) — Open-source security tool for cloud posture assessments, compliance, and incident readiness. · [Repo](https://github.com/prowler-cloud/prowler)
- **[ScoutSuite](https://github.com/nccgroup/ScoutSuite)** (*Cloud Posture & Auditing*) — Multi-cloud security auditing tool that collects configuration data for offline HTML review.
- **[Pacu](https://github.com/RhinoSecurityLabs/pacu)** (*Cloud Offensive & Runtime*) — Open-source AWS exploitation framework by Rhino Security Labs for authorized cloud red teaming.
- **[Trivy](https://trivy.dev/)** (*Container & IaC Scanning*) — All-in-one scanner for container images, filesystems, Git repos, SBOMs, and IaC vulnerabilities. · [Repo](https://github.com/aquasecurity/trivy)
- **[Checkov](https://www.checkov.io/)** (*Container & IaC Scanning*) — Static analysis tool for Terraform, CloudFormation, Kubernetes, Dockerfile, and Helm misconfigurations. · [Repo](https://github.com/bridgecrewio/checkov)
- **[Kubescape](https://kubescape.io/)** (*Kubernetes Security*) — Open-source Kubernetes security platform for risk analysis, compliance checks, and RBAC visualization. · [Repo](https://github.com/kubescape/kubescape)
- **[kube-bench](https://github.com/aquasecurity/kube-bench)** (*Kubernetes Security*) — Checks whether Kubernetes is deployed securely against the CIS Kubernetes Benchmark.
- **[Falco](https://falco.org/)** (*Cloud Offensive & Runtime*) — CNCF cloud-native runtime security engine detecting anomalous container and syscall activity. · [Repo](https://github.com/falcosecurity/falco)

#### Windows & Active Directory (`WIN` · 8 tools)

Map Active Directory attack paths, abuse Kerberos/ADCS, and assess Windows hosts.

- **[BloodHound](https://bloodhound.specterops.io/)** (*AD Enumeration & Attack Paths*) — Graph-based tool revealing hidden privilege escalation and attack paths in Active Directory and Entra ID. · [Repo](https://github.com/SpecterOps/BloodHound)
- **[SharpHound](https://github.com/SpecterOps/SharpHound)** (*AD Enumeration & Attack Paths*) — Official C# data collector for gathering Active Directory relationships into BloodHound.
- **[Impacket](https://github.com/fortra/impacket)** (*Protocol & Kerberos Toolkits*) — Collection of Python classes and example scripts for working with SMB, Kerberos, LDAP, and MSRPC.
- **[NetExec](https://www.netexec.wiki/)** (*Protocol & Kerberos Toolkits*) — Actively maintained network service exploitation tool (CrackMapExec successor) for AD assessments. · [Repo](https://github.com/Pennyw0rth/NetExec)
- **[Certipy](https://github.com/ly4k/Certipy)** (*Certificate & Post-Exploitation*) — Tool for enumerating and auditing Active Directory Certificate Services (ADCS) misconfigurations.
- **[Rubeus](https://github.com/GhostPack/Rubeus)** (*Certificate & Post-Exploitation*) — C# toolset for raw Kerberos interaction, ticket inspection, delegation auditing, and abuses.
- **[PEASS-ng](https://github.com/peass-ng/PEASS-ng)** (*Privilege Escalation*) — Suite including WinPEAS and LinPEAS to identify local privilege escalation paths quickly.
- **[PowerSploit](https://github.com/PowerShellMafia/PowerSploit)** (*Privilege Escalation*) — Classic archived PowerShell post-exploitation framework maintained for research and blue-team study.

#### Linux & Privilege Escalation (`LNX` · 6 tools)

Enumerate Linux hosts, monitor processes without root, and reference native binaries.

- **[LinPEAS](https://github.com/peass-ng/PEASS-ng/tree/master/linPEAS)** (*Enumeration & Auditing*) — Automated shell script searching Linux, Unix, and macOS hosts for privilege escalation vectors. · [Repo](https://github.com/peass-ng/PEASS-ng)
- **[linux-exploit-suggester](https://github.com/The-Z-Labs/linux-exploit-suggester)** (*Enumeration & Auditing*) — Kernel auditing script mapping installed Linux kernels and packages against known public CVEs.
- **[pspy](https://github.com/DominicBreuker/pspy)** (*Process Monitoring*) — Monitor Linux processes, cron jobs, and command arguments in real time without root permissions.
- **[GTFOBins](https://gtfobins.org/)** (*Living-off-the-Land References*) — Curated list of Unix binaries that can bypass local security restrictions in misconfigured systems. · [Repo](https://github.com/GTFOBins/GTFOBins.github.io)
- **[LOLBAS](https://lolbas-project.github.io/)** (*Living-off-the-Land References*) — Living Off The Land Binaries, Scripts and Libraries documented for Windows offense and defense. · [Repo](https://github.com/LOLBAS-Project/LOLBAS)
- **[Lynis](https://cisofy.com/lynis/)** (*System Hardening*) — Open-source security auditing tool for Linux, macOS, and Unix compliance and hardening scans. · [Repo](https://github.com/CISOfy/lynis)

#### Exploitation & C2 (`C2` · 7 tools)

Exploit frameworks, command-and-control platforms, adversary emulation, and exploit archives.

- **[Metasploit Framework](https://www.metasploit.com/)** (*Exploitation Frameworks*) — Widely used penetration testing framework with thousands of exploit, auxiliary, and post modules. · [Repo](https://github.com/rapid7/metasploit-framework)
- **[Sliver](https://sliver.sh/)** (*Command & Control*) — Cross-platform adversary emulation and C2 framework by Bishop Fox supporting mTLS, DNS, and WireGuard. · [Repo](https://github.com/BishopFox/sliver)
- **[Mythic](https://docs.mythic-c2.net/)** (*Command & Control*) — Collaborative, cross-platform post-exploitation and red-team C2 framework with pluggable agents. · [Repo](https://github.com/its-a-feature/Mythic)
- **[Havoc](https://github.com/HavocFramework/Havoc)** (*Command & Control*) — Modern, malleable post-exploitation command and control framework with a graphical team client.
- **[MITRE Caldera](https://caldera.mitre.org/)** (*Adversary Emulation*) — Automated adversary emulation platform built on ATT&CK for continuous red and purple team testing. · [Repo](https://github.com/mitre/caldera)
- **[Atomic Red Team](https://www.atomicredteam.io/)** (*Adversary Emulation*) — Library of small, portable detection tests mapped directly to MITRE ATT&CK techniques. · [Repo](https://github.com/redcanaryco/atomic-red-team)
- **[Exploit-DB](https://www.exploit-db.com/)** (*Exploit Databases*) — OffSec's public archive of verified exploits, shellcode, papers, and Google Hacking Database dorks. · [Repo](https://gitlab.com/exploit-database/exploitdb)

#### Cracking & Cryptography (`#!` · 7 tools)

Audit password strength, crack hashes, test TLS stacks, and transform encoded payloads.

- **[Hashcat](https://hashcat.net/hashcat/)** (*Hash Cracking*) — Fastest CPU/GPU password recovery utility supporting hundreds of hashing and encryption modes. · [Repo](https://github.com/hashcat/hashcat)
- **[John the Ripper](https://www.openwall.com/john/)** (*Hash Cracking*) — Open-source password security auditing and recovery tool supporting custom rules and formats. · [Repo](https://github.com/openwall/john)
- **[THC-Hydra](https://github.com/vanhauser-thc/thc-hydra)** (*Online Credential Testing*) — Parallelized network logon auditor supporting SSH, FTP, HTTP, RDP, SMB, and dozens of protocols.
- **[SecLists](https://github.com/danielmiessler/SecLists)** (*Wordlists & Rules*) — Essential collection of wordlists for usernames, passwords, URLs, fuzzing payloads, and web shells.
- **[CyberChef](https://gchq.github.io/CyberChef/)** (*Crypto & TLS Analysis*) — Browser-based cyber Swiss army knife for encoding, decoding, hashing, regex, and data carving. · [Repo](https://github.com/gchq/CyberChef)
- **[testssl.sh](https://testssl.sh/)** (*Crypto & TLS Analysis*) — Command-line tool checking TLS/SSL services for weak ciphers, protocols, and known crypto flaws. · [Repo](https://github.com/testssl/testssl.sh)
- **[badkeys](https://badkeys.info/)** (*Crypto & TLS Analysis*) — Scanner that detects known-compromised, weak, or factorable RSA, ECDSA, and SSH public keys. · [Repo](https://github.com/badkeys/badkeys)

#### Mobile & Wireless (`RF` · 8 tools)

Audit Android/iOS apps, instrument runtimes, and inspect Wi-Fi, Bluetooth, and RF signals.

- **[MobSF](https://mobsf.github.io/docs/)** (*Mobile App Analysis*) — Automated mobile security framework for static and dynamic analysis of Android, iOS, and Windows apps. · [Repo](https://github.com/MobSF/Mobile-Security-Framework-MobSF)
- **[jadx](https://github.com/skylot/jadx)** (*Mobile App Analysis*) — Dex-to-Java decompiler with GUI and CLI for inspecting Android APK source code and manifests.
- **[Apktool](https://apktool.org/)** (*Mobile App Analysis*) — Reverse engineering utility for decoding, inspecting, and rebuilding Android APK resources and smali. · [Repo](https://github.com/iBotPeaches/Apktool)
- **[Frida](https://frida.re/)** (*Dynamic Instrumentation*) — Dynamic instrumentation toolkit for hooking and tracing apps on Android, iOS, Windows, macOS, and Linux. · [Repo](https://github.com/frida/frida)
- **[Aircrack-ng](https://github.com/aircrack-ng/aircrack-ng)** (*Wi-Fi & Bluetooth Auditing*) — Complete suite for Wi-Fi network monitoring, packet capture, replay testing, and key auditing.
- **[Kismet](https://www.kismetwireless.net/)** (*Wi-Fi & Bluetooth Auditing*) — Passive wireless detector, sniffer, and IDS supporting Wi-Fi, Bluetooth, Zigbee, and SDR sources. · [Repo](https://github.com/kismetwireless/kismet)
- **[GNU Radio](https://www.gnuradio.org/)** (*SDR & Hardware*) — Free software development toolkit providing signal processing blocks for software-defined radios. · [Repo](https://github.com/gnuradio/gnuradio)
- **[Flipper Zero](https://flipper.net/)** (*SDR & Hardware*) — Portable multi-tool hardware platform for authorized Sub-GHz, RFID, NFC, IR, and GPIO research. · [Repo](https://github.com/flipperdevices/flipperzero-firmware)

### Defensive (7 categories · 55 tools)

#### Digital Forensics (`DF` · 8 tools)

Acquire and analyze memory dumps, disk images, Windows artifacts, and forensic timelines.

- **[Volatility 3](https://volatilityfoundation.org/)** (*Memory Forensics*) — Industry-standard open-source framework for extracting digital artifacts from volatile RAM captures. · [Repo](https://github.com/volatilityfoundation/volatility3)
- **[Autopsy](https://www.autopsy.com/)** (*Disk & Filesystem Analysis*) — Graphical digital forensics platform built on The Sleuth Kit for investigating disk images and phones. · [Repo](https://github.com/sleuthkit/autopsy)
- **[The Sleuth Kit](https://www.sleuthkit.org/)** (*Disk & Filesystem Analysis*) — Command-line forensic library and utilities for analyzing NTFS, FAT, ext, and APFS disk images. · [Repo](https://github.com/sleuthkit/sleuthkit)
- **[Eric Zimmerman's Tools](https://ericzimmerman.github.io/)** (*Windows Artifact Analysis*) — Essential suite of fast Windows DFIR parsers including AmcacheParser, EvtxECmd, and Registry Explorer. · [Repo](https://github.com/EricZimmerman)
- **[Chainsaw](https://github.com/WithSecureLabs/chainsaw)** (*Windows Artifact Analysis*) — Rapid Rust triage tool for searching Windows EVTX logs and MFT files with Sigma rules.
- **[Hayabusa](https://github.com/Yamato-Security/hayabusa)** (*Windows Artifact Analysis*) — Sigma-based threat hunting and fast forensics timeline generator for Windows event logs.
- **[Velociraptor](https://docs.velociraptor.app/)** (*Live Triage & Timelines*) — Endpoint visibility, DFIR collection, and threat hunting platform powered by VQL queries. · [Repo](https://github.com/Velocidex/velociraptor)
- **[Plaso](https://plaso.readthedocs.io/)** (*Live Triage & Timelines*) — Super-timeline engine (log2timeline) extracting timestamped forensic events across dozens of formats. · [Repo](https://github.com/log2timeline/plaso)

#### Incident Response & SIEM (`IR` · 8 tools)

Detect intrusions, manage cases, write portable rules, and gather endpoint telemetry.

- **[Wazuh](https://wazuh.com/)** (*SIEM & XDR Platforms*) — Unified open-source XDR and SIEM platform covering log analysis, FIM, vulnerability checks, and EDR. · [Repo](https://github.com/wazuh/wazuh)
- **[Security Onion](https://securityonionsolutions.com/)** (*SIEM & XDR Platforms*) — Free Linux distribution integrating Suricata, Zeek, Elasticsearch, and Kibana for SOC operations. · [Repo](https://github.com/Security-Onion-Solutions/securityonion)
- **[Graylog](https://graylog.org/)** (*SIEM & XDR Platforms*) — Centralized log management and search platform for security monitoring and incident correlation. · [Repo](https://github.com/Graylog2/graylog2-server)
- **[DFIR-IRIS](https://www.dfir-iris.org/)** (*Case Management*) — Collaborative incident response platform for tracking IOCs, timelines, assets, and investigation notes. · [Repo](https://github.com/dfir-iris/iris-web)
- **[TheHive](https://strangebee.com/thehive/)** (*Case Management*) — Scalable security incident response and alert management platform built for SOC teams. · [Repo](https://github.com/TheHive-Project/TheHive)
- **[Sigma Rules](https://sigmahq.io/)** (*Detection Engineering*) — Generic, vendor-agnostic YAML signature format for describing log-based threat detections. · [Repo](https://github.com/SigmaHQ/sigma)
- **[osquery](https://osquery.io/)** (*Endpoint Telemetry*) — SQL-powered operating system instrumentation framework for querying endpoint state across fleets. · [Repo](https://github.com/osquery/osquery)
- **[Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)** (*Endpoint Telemetry*) — Microsoft Sysinternals service logging detailed process, network, and registry events on Windows.

#### Malware Analysis (`MAL` · 8 tools)

Classify binaries, extract obfuscated strings, detonate safely in sandboxes, and inspect IOCs.

- **[YARA](https://virustotal.github.io/yara/)** (*Static & Pattern Matching*) — Rule-based pattern matching tool used by malware researchers to identify and classify samples. · [Repo](https://github.com/VirusTotal/yara)
- **[capa](https://github.com/mandiant/capa)** (*Static & Pattern Matching*) — FLARE tool that automatically identifies attacker capabilities inside PE, ELF, and .NET binaries.
- **[FLOSS](https://github.com/mandiant/flare-floss)** (*Binary Extraction*) — FLARE Obfuscated String Solver that extracts stack, tight, and decoded strings from malware.
- **[CAPE Sandbox](https://capev2.readthedocs.io/)** (*Sandboxes & Dynamic Analysis*) — Open-source automated malware sandbox for detonation, payload unpacking, and config extraction. · [Repo](https://github.com/kevoreilly/CAPEv2)
- **[ANY.RUN](https://any.run/)** (*Sandboxes & Dynamic Analysis*) — Interactive online malware analysis sandbox letting analysts interact with detonating samples.
- **[Hybrid Analysis](https://www.hybrid-analysis.com/)** (*Sandboxes & Dynamic Analysis*) — Free automated malware analysis service powered by Falcon Sandbox returning detailed behavior reports.
- **[MalwareBazaar](https://bazaar.abuse.ch/)** (*Threat & Sample Repositories*) — abuse.ch community repository for sharing, tagging, and downloading malware samples for research.
- **[VirusTotal](https://www.virustotal.com/)** (*Threat & Sample Repositories*) — Multi-engine file, URL, domain, and IP scanning service aggregating verdicts and behavioral telemetry.

#### Reverse Engineering (`RE` · 9 tools)

Disassemble, decompile, debug, and dissect native binaries and firmware.

- **[Ghidra](https://github.com/NationalSecurityAgency/ghidra)** (*Disassemblers & Decompilers*) — NSA's free, open-source software reverse engineering suite featuring a capable multi-arch decompiler.
- **[Radare2](https://rada.re/)** (*Disassemblers & Decompilers*) — Portable, scriptable command-line reverse engineering framework for disassembling and binary patching. · [Repo](https://github.com/radareorg/radare2)
- **[Cutter](https://cutter.re/)** (*Disassemblers & Decompilers*) — Free, open-source GUI reverse engineering platform powered by Rizin with integrated decompiler support. · [Repo](https://github.com/rizinorg/cutter)
- **[Binary Ninja](https://binary.ninja/)** (*Disassemblers & Decompilers*) — Interactive disassembler and decompiler with clean IL views, scripting API, and a free edition.
- **[IDA Free](https://hex-rays.com/ida-free)** (*Disassemblers & Decompilers*) — Freeware edition of Hex-Rays' interactive disassembler and cloud-assisted x86/x64 decompiler.
- **[x64dbg](https://x64dbg.com/)** (*Debuggers*) — Open-source x64/x32 user-mode debugger for Windows designed for malware analysis and reversing. · [Repo](https://github.com/x64dbg/x64dbg)
- **[GDB](https://www.sourceware.org/gdb/)** (*Debuggers*) — GNU Project debugger for inspecting C, C++, Rust, and compiled Linux/Unix binaries at runtime.
- **[ImHex](https://imhex.werwolv.net/)** (*Hex & Binary Editors*) — Modern hex editor for reverse engineers with a custom pattern language, disassembler, and data inspector. · [Repo](https://github.com/WerWolv/ImHex)
- **[Detect It Easy](https://github.com/horsicq/Detect-It-Easy)** (*Packer & File Analysis*) — Cross-platform utility for identifying file types, compilers, packers, and protectors in binaries.

#### IDS/IPS & Network Defense (`IDS` · 7 tools)

Inspect packets, block malicious peers collaboratively, and deploy open-source firewalls.

- **[Suricata](https://docs.suricata.io/)** (*Intrusion Detection & Prevention*) — High-performance multi-threaded IDS, IPS, and network security monitoring engine. · [Repo](https://github.com/OISF/suricata)
- **[Snort](https://www.snort.org/)** (*Intrusion Detection & Prevention*) — Widely deployed open-source intrusion detection and prevention system maintained by Cisco Talos. · [Repo](https://github.com/snort3/snort3)
- **[Zeek](https://zeek.org/)** (*Network Security Monitoring*) — Powerful network analysis framework producing structured protocol logs for threat hunting. · [Repo](https://github.com/zeek/zeek)
- **[CrowdSec](https://www.crowdsec.net/)** (*Firewalls & Collaborative Blocking*) — Modern open-source behavioral IDS/IPS that shares verified attacker IPs across its community. · [Repo](https://github.com/crowdsecurity/crowdsec)
- **[OPNsense](https://opnsense.org/)** (*Firewalls & Collaborative Blocking*) — Open-source FreeBSD-based firewall and routing platform with IDS/IPS, VPN, and web UI. · [Repo](https://github.com/opnsense/core)
- **[pfSense](https://www.pfsense.org/)** (*Firewalls & Collaborative Blocking*) — Mature open-source network firewall and router distribution built on FreeBSD PF. · [Repo](https://github.com/pfsense/pfsense)
- **[Arkime](https://arkime.com/)** (*Packet Capture Platforms*) — Large-scale, open-source indexed full packet capture and session search system. · [Repo](https://github.com/arkime/arkime)

#### Honeypots & Deception (`HP` · 6 tools)

Deploy decoys, tripwires, and canary tokens to catch attackers early.

- **[Cowrie](https://github.com/cowrie/cowrie)** (*SSH & Telnet Honeypots*) — Medium-to-high interaction SSH and Telnet honeypot logging brute-force attempts and shell sessions.
- **[Endlessh](https://github.com/skeeto/endlessh)** (*SSH & Telnet Honeypots*) — Tiny SSH tarpit that traps scanners indefinitely by slowly sending random SSH banners.
- **[T-Pot](https://github.com/telekom-security/tpotce)** (*Multi-Protocol Platforms*) — All-in-one Dockerized honeypot platform by Deutsche Telekom bundling 20+ decoys and dashboards.
- **[Dionaea](https://github.com/DinoTools/dionaea)** (*Multi-Protocol Platforms*) — Low-interaction honeypot designed to capture malware payloads exploiting SMB, HTTP, and FTP.
- **[Canarytokens](https://canarytokens.org/)** (*Canary Tokens & Tripwires*) — Thinkst's free tripwire generator creating alert tokens for URLs, DNS, documents, and AWS keys. · [Repo](https://github.com/thinkst/canarytokens)
- **[OpenCanary](https://github.com/thinkst/opencanary)** (*Canary Tokens & Tripwires*) — Modular Python daemon running multi-protocol decoy services that alert on internal lateral movement.

#### OPSEC & Privacy (`OPS` · 9 tools)

Protect anonymity, communications, credentials, disks, and browsing fingerprints.

- **[Tor Project](https://www.torproject.org/)** (*Anonymous Networking & VPN*) — Onion routing network and hardened Tor Browser defending against tracking and surveillance.
- **[Mullvad VPN](https://mullvad.net/)** (*Anonymous Networking & VPN*) — Privacy-first VPN requiring no email or personal details, built on WireGuard and audited apps. · [Repo](https://github.com/mullvad/mullvadvpn-app)
- **[Signal](https://signal.org/)** (*Encrypted Messaging*) — Open-source end-to-end encrypted messaging, voice, and video app with minimal metadata retention. · [Repo](https://github.com/signalapp)
- **[KeePassXC](https://keepassxc.org/)** (*Password & Disk Encryption*) — Cross-platform offline password manager storing credentials locally inside AES-256 encrypted databases. · [Repo](https://github.com/keepassxreboot/keepassxc)
- **[Bitwarden](https://bitwarden.com/)** (*Password & Disk Encryption*) — Audited, open-source, self-hostable password manager with zero-knowledge end-to-end encryption. · [Repo](https://github.com/bitwarden/clients)
- **[VeraCrypt](https://veracrypt.io/)** (*Password & Disk Encryption*) — Free open-source disk encryption software supporting encrypted containers and full-system partitions. · [Repo](https://github.com/veracrypt/VeraCrypt)
- **[Mullvad Browser](https://mullvad.net/en/browser)** (*Hardened Browsers & OS*) — Anti-fingerprinting desktop browser built by the Tor Project and Mullvad for use without Tor.
- **[Tails](https://tails.net/)** (*Hardened Browsers & OS*) — Amnesic live operating system booted from USB that routes all traffic through the Tor network.
- **[Qubes OS](https://www.qubes-os.org/)** (*Hardened Browsers & OS*) — Security-focused desktop OS isolating tasks inside compartmentalized Xen virtual machines. · [Repo](https://github.com/QubesOS)

### Intel & Recon (3 categories · 25 tools)

#### Reconnaissance & ASM (`RCN` · 8 tools)

Discover subdomains, probe live HTTP services, crawl endpoints, and snapshot attack surfaces.

- **[Amass](https://github.com/owasp-amass/amass)** (*Subdomain Enumeration*) — OWASP in-depth attack surface mapping and external asset discovery engine.
- **[Subfinder](https://docs.projectdiscovery.io/tools/subfinder/overview)** (*Subdomain Enumeration*) — Fast passive subdomain enumeration tool querying dozens of public certificate and DNS sources. · [Repo](https://github.com/projectdiscovery/subfinder)
- **[Assetfinder](https://github.com/tomnomnom/assetfinder)** (*Subdomain Enumeration*) — Minimal CLI tool for quickly finding domains and subdomains related to a target organization.
- **[httpx](https://docs.projectdiscovery.io/tools/httpx/overview)** (*HTTP Probing & Crawling*) — Fast multi-purpose HTTP toolkit probing live hosts, titles, tech stacks, headers, and status codes. · [Repo](https://github.com/projectdiscovery/httpx)
- **[Katana](https://docs.projectdiscovery.io/tools/katana/overview)** (*HTTP Probing & Crawling*) — Next-generation standard and headless web crawler for extracting endpoints and JavaScript routes. · [Repo](https://github.com/projectdiscovery/katana)
- **[dnsx](https://docs.projectdiscovery.io/tools/dnsx/overview)** (*DNS & Certificate Discovery*) — High-speed DNS toolkit for bulk resolution, wildcard filtering, and DNS record probing. · [Repo](https://github.com/projectdiscovery/dnsx)
- **[crt.sh](https://crt.sh/)** (*DNS & Certificate Discovery*) — Free Certificate Transparency log search engine by Sectigo for discovering issued subdomains.
- **[GoWitness](https://github.com/sensepost/gowitness)** (*Visual Recon*) — Web screenshot utility using headless Chrome to visually catalog large lists of discovered hosts.

#### OSINT (`OSI` · 9 tools)

Gather open-source intelligence across exposed devices, accounts, domains, and files.

- **[Shodan](https://www.shodan.io/)** (*Internet Search Engines*) — Search engine for internet-connected devices, banners, certificates, and exposed services.
- **[Censys](https://censys.com/)** (*Internet Search Engines*) — Internet asset discovery and host/certificate search platform for external exposure analysis.
- **[Maltego](https://www.maltego.com/)** (*Graph & Automated Recon*) — Link-analysis and graph visualization platform connecting domains, people, IPs, and entities.
- **[SpiderFoot](https://github.com/smicallef/spiderfoot)** (*Graph & Automated Recon*) — Automated OSINT framework integrating 200+ modules for querying IPs, domains, emails, and names.
- **[theHarvester](https://github.com/laramies/theHarvester)** (*Email & Metadata Intelligence*) — Early-stage recon tool harvesting emails, subdomains, hosts, and employee names from public sources.
- **[Sherlock](https://github.com/sherlock-project/sherlock)** (*Username & Account Discovery*) — Hunt down social media accounts by username across hundreds of public websites from the CLI.
- **[Maigret](https://github.com/soxoj/maigret)** (*Username & Account Discovery*) — Collects dossiers on a person by username across thousands of sites with HTML/PDF reporting.
- **[OSINT Framework](https://osintframework.com/)** (*Graph & Automated Recon*) — Interactive tree directory categorizing hundreds of free OSINT tools and public data sources. · [Repo](https://github.com/lockfale/OSINT-Framework)
- **[ExifTool](https://exiftool.org/)** (*Email & Metadata Intelligence*) — Authoritative CLI utility for reading, writing, and stripping metadata across images, PDFs, and media. · [Repo](https://github.com/exiftool/exiftool)

#### Threat Intelligence (`TI` · 8 tools)

Track adversary TTPs, share structured IOCs, monitor malware feeds, and prioritize CVEs.

- **[MISP](https://www.misp-project.org/)** (*TIP & Sharing Platforms*) — Open-source threat intelligence platform for gathering, sharing, and correlating structured IOCs. · [Repo](https://github.com/MISP/MISP)
- **[OpenCTI](https://filigran.io/)** (*TIP & Sharing Platforms*) — Open-source cyber threat intelligence platform modeling relationships with the STIX 2.1 standard. · [Repo](https://github.com/OpenCTI-Platform/opencti)
- **[MITRE ATT&CK](https://attack.mitre.org/)** (*Adversary Knowledge Bases*) — Globally accessible matrix of adversary tactics, techniques, and procedures based on real intrusions. · [Repo](https://github.com/mitre-attack/attack-stix-data)
- **[AlienVault OTX](https://otx.alienvault.com/)** (*IOC & Malware Feeds*) — Open Threat Exchange community sharing threat pulses, indicators, and emerging campaign intelligence.
- **[URLhaus](https://urlhaus.abuse.ch/)** (*IOC & Malware Feeds*) — abuse.ch project tracking and sharing malicious URLs actively used for malware distribution.
- **[ThreatFox](https://threatfox.abuse.ch/)** (*IOC & Malware Feeds*) — abuse.ch free platform sharing C2 servers, domains, hashes, and IOCs linked to malware families.
- **[CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)** (*Vulnerability Catalogs*) — Authoritative catalog of Known Exploited Vulnerabilities actively leveraged by threat actors.
- **[NVD](https://nvd.nist.gov/)** (*Vulnerability Catalogs*) — NIST National Vulnerability Database providing CVE scores, CWE mappings, and advisory references.

### Learning (4 categories · 29 tools)

#### Labs & CTF Platforms (`CTF` · 8 tools)

Hands-on offensive, defensive, web, crypto, and binary exploitation practice arenas.

- **[TryHackMe](https://tryhackme.com/)** (*Interactive Labs*) — Guided browser-based rooms and learning paths spanning beginner fundamentals to SOC and pentesting.
- **[Hack The Box](https://www.hackthebox.com/)** (*Interactive Labs*) — Popular cybersecurity upskilling platform offering live machines, Sherlock DFIR labs, and academies.
- **[PortSwigger Web Security Academy](https://portswigger.net/web-security)** (*Web & AppSec Training*) — Free, exhaustive web security training hub with interactive labs covering SQLi, XSS, SSRF, and more.
- **[picoCTF](https://cylabacademy.org/)** (*CTF Event & Practice Hubs*) — Carnegie Mellon's free beginner-friendly CTF platform (now part of CyLab Security Academy) with challenge archives.
- **[CTFtime](https://ctftime.org/)** (*CTF Event & Practice Hubs*) — Global calendar, team rankings, and community writeup archive for Capture The Flag competitions.
- **[OverTheWire](https://overthewire.org/wargames/)** (*CTF Event & Practice Hubs*) — Classic SSH-based wargames including Bandit, Natas, and Leviathan for learning core security concepts.
- **[CryptoHack](https://cryptohack.org/)** (*Crypto & Pwn Training*) — Free interactive platform teaching modern cryptography through hands-on coding challenges.
- **[pwn.college](https://pwn.college/)** (*Crypto & Pwn Training*) — ASU's free education platform with deep dojos for binary exploitation, Linux, and reverse engineering. · [Repo](https://github.com/pwncollege)

#### Cheat Sheets & Frameworks (`CS` · 7 tools)

Field-ready methodologies, payload libraries, hardening benchmarks, and security standards.

- **[HackTricks](https://hacktricks.wiki/en/index.html)** (*Offensive Knowledge Bases*) — Comprehensive wiki of pentesting methodologies, service enumeration guides, and cloud/AD techniques.
- **[PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings)** (*Payload Collections*) — Community-curated repository of useful payloads and bypasses for web application security testing.
- **[RevShells](https://www.revshells.com/)** (*Payload Collections*) — Fast client-side reverse shell command generator covering Bash, PowerShell, Python, and listeners. · [Repo](https://github.com/0dayCTF/reverse-shell-generator)
- **[OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)** (*Defensive & Hardening Guides*) — Concise, high-value developer cheat sheets on auth, session handling, XSS prevention, and APIs. · [Repo](https://github.com/OWASP/CheatSheetSeries)
- **[MITRE D3FEND](https://d3fend.mitre.org/)** (*Defensive & Hardening Guides*) — Knowledge graph of cybersecurity countermeasures mapped directly against ATT&CK techniques.
- **[CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)** (*Security Standards*) — Consensus-based secure configuration guides for operating systems, cloud platforms, and containers.
- **[NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)** (*Security Standards*) — NIST CSF 2.0 guidance for governing, identifying, protecting, detecting, and recovering from threats.

#### Bug Bounty & Scanning (`$$` · 7 tools)

Vulnerability disclosure platforms, automated scanners, template libraries, and reporting tools.

- **[HackerOne](https://www.hackerone.com/)** (*Bug Bounty Platforms*) — Leading global bug bounty and vulnerability disclosure platform connecting researchers with enterprises.
- **[Bugcrowd](https://www.bugcrowd.com/)** (*Bug Bounty Platforms*) — Crowdsourced security platform hosting public and private bug bounty programs and researcher guides.
- **[Intigriti](https://www.intigriti.com/)** (*Bug Bounty Platforms*) — European ethical hacking and bug bounty platform featuring frequent challenges and CTF articles.
- **[YesWeHack](https://www.yeswehack.com/)** (*Bug Bounty Platforms*) — Global bug bounty platform offering VDPs, private programs, and the Dojo XSS/web practice lab.
- **[Greenbone / OpenVAS](https://www.greenbone.net/en/)** (*Vulnerability Scanners*) — Open-source network vulnerability scanner and management suite backed by community NVT feeds. · [Repo](https://github.com/greenbone/openvas-scanner)
- **[Nuclei Templates](https://github.com/projectdiscovery/nuclei-templates)** (*Detection Templates*) — Official community library of thousands of YAML templates covering CVEs, misconfigs, and exposures.
- **[SysReptor](https://docs.sysreptor.com/)** (*Pentest Reporting*) — Customizable, Markdown-based penetration testing reporting platform with PDF export and templates. · [Repo](https://github.com/Syslifters/sysreptor)

#### Security Operating Systems (`OS` · 7 tools)

Purpose-built penetration testing, DFIR, malware analysis, and specialized security distros.

- **[Kali Linux](https://www.kali.org/)** (*Penetration Testing Distros*) — OffSec's Debian-based rolling distribution preloaded with hundreds of security auditing tools.
- **[Parrot Security](https://www.parrotsec.org/)** (*Penetration Testing Distros*) — Lightweight Debian security distribution tailored for pentesting, privacy, and software development.
- **[BlackArch Linux](https://blackarch.org/)** (*Penetration Testing Distros*) — Arch Linux-based penetration testing distribution packaging over 2,800 security tools. · [Repo](https://github.com/BlackArch/blackarch)
- **[REMnux](https://remnux.org/)** (*DFIR & Malware VMs*) — Free Linux toolkit maintained by Lenny Zeltser for reverse-engineering and analyzing malicious software. · [Repo](https://github.com/REMnux)
- **[FLARE-VM](https://github.com/mandiant/flare-vm)** (*DFIR & Malware VMs*) — Mandiant's Windows-based security distribution installer for reverse engineering and malware analysis.
- **[SIFT Workstation](https://www.sans.org/tools/sift-workstation/)** (*DFIR & Malware VMs*) — SANS Institute's open-source Ubuntu forensic VM preconfigured for incident response investigations. · [Repo](https://github.com/teamdfir/sift)
- **[CSI Linux](https://csilinux.com/)** (*Hardened & Specialized Distros*) — Free multi-purpose investigation distro focused on OSINT, dark web research, and digital forensics.

## Requests & New Entries

Want to suggest a new tool, add a missing category, report a broken link, or request a new feature? Please open an issue or request on GitHub with the details (tool name, official URL, and suggested category).
