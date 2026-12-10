<h1 align="center">Hi, I'm Peniel Ben</h1>
<h3 align="center">Systems, Backend, Fintech &amp; Blockchain Engineer</h3>

## About Me

I build resilient, high-availability systems that solve high-stakes operational and technical challenges: fiat-first fintech &amp; payment rails, low-level system runtimes, developer build pipelines, enterprise datacenter virtualization, high-throughput trading platforms, and distributed Web3 systems. Simply put, I engineer infrastructure and software that performs reliably under pressure.

- **Fintech & Payment Infrastructure:** Winner of the **Cleva × Tether Hackathon (UNIUYO, Nov 2026)** with **[Veil](https://yourveil.xyz)** — WhatsApp invoicing, private payroll, and Veil Sites settled in fiat (NGN) or stablecoins on Solana so users never need to know it's on-chain. Built cross-chain settlement (**Universal Name `.uni`**) and dual-rail marketplace escrow (**Reach**).
- **Systems Development, Compilers & Performance:** High-performance systems and services in Rust and Python. Core contributor to CCXT (44k+ stars, merged PR #30723, selected for XERJ Corpus Hub), decoupling core engine runtimes, accelerating developer build velocity, and eliminating CI runner OOM crashes. Building distributed systems like **Bridge** (WireGuard + SWIM multi-VM ingress mesh) and **Sherd** (GPUI desktop + edge mesh).
- **Application Infrastructure & Virtualization:** Administered the Akwa Ibom State (AKS) application infrastructure segment at Equinix Colocation Datacenter under the Joint Revenue Board (JRB) Programme on hardware and networks provisioned by the datacenter team: maintaining 99.9% uptime for the state tax portal, migrating core application servers to hardened Linux in an isolated DMZ, configuring multi-homed dual-IP routing against DDoS attacks, and running automated Coolify deployments and Veeam backup verification.
- **Security First & Distributed Ledgers:** Zero-trust architecture, capability-based sandboxing (NEAR AI IronClaw WASM plugins), and zero-copy smart contracts across Solana (Pinocchio `no_std` & Anchor), NEAR Protocol, Stellar Soroban, and TON.

## Tech Stack

### Systems, Languages & Frameworks

![Rust](https://img.shields.io/badge/Rust-Axum_|_Actix_Web_|_Tokio-000000?style=flat-square&logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/Python-FastAPI_|_Django_|_Celery-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-Compilers_|_Node.js-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Solana](https://img.shields.io/badge/Solana-Anchor_|_Web3-14F195?style=flat-square&logo=solana&logoColor=black)

### Virtualization, Infrastructure & Networking

![VMware](https://img.shields.io/badge/VMware-ESXi_|_vCenter_|_vSphere-607078?style=flat-square&logo=vmware&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows_Server-2025_|_Active_Directory_|_GPO-0078D4?style=flat-square&logo=windows&logoColor=white)
![Microsoft Azure](https://img.shields.io/badge/Microsoft_Azure-Linux_VPS-0089D6?style=flat-square&logo=microsoftazure&logoColor=white)
![Traefik](https://img.shields.io/badge/Traefik-Edge_Reverse_Proxy-24A1C1?style=flat-square&logo=traefik&logoColor=white)
![Coolify](https://img.shields.io/badge/Coolify-Self--Hosted_PaaS-6B46C1?style=flat-square)
![Cisco](https://img.shields.io/badge/Cisco-Catalyst_|_VLANs-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![Sophos](https://img.shields.io/badge/Sophos-XGS_Firewall_|_NAT_|_IPS-003B71?style=flat-square&logo=sophos&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-DevOps-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Ubuntu_|_Debian-FCC624?style=flat-square&logo=linux&logoColor=black)
![Synology](https://img.shields.io/badge/Synology-DSM_RAID_5-0072C6?style=flat-square&logo=synology&logoColor=white)
![Veeam](https://img.shields.io/badge/Veeam-Backup_&_Replication-00B336?style=flat-square)

### Databases & Observability

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Relational_DB-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-2025_|_SSMS-CC292B?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Caching-DC382D?style=flat-square&logo=redis&logoColor=white)
![GlitchTip](https://img.shields.io/badge/GlitchTip-Error_Tracking-E6522C?style=flat-square)
![Sentry](https://img.shields.io/badge/Sentry-APM_&_Telemetry-362D59?style=flat-square&logo=sentry&logoColor=white)

## Featured Work & Open Source

### CCXT - Rust Engine Decoupling & Transpiler Concurrency Architecture *(Merged)*
Architectural overhaul of CCXT's Rust engine and TypeScript transpile pipeline across ~200 crypto exchanges (44k+ stars). Decoupled the hand-written engine runtime into `rust/ccxt-core` with zero breaking changes, capped transpile worker fan-out to prevent runner OOM terminations, and added automated `mold`/`lld` high-performance linker detection.

Selected for the **[XERJ Corpus Hub](https://hub.xerj.org/contributors/Penivera)** (`ccxt--ccxt` reference corpus), where this implementation serves as the verified reference memory and worked example for AI coding agents worldwide.

[![XERJ Corpus Hub contributor](https://hub.xerj.org/contributors/Penivera/badge.svg)](https://hub.xerj.org/contributors/Penivera)

→ **GitHub PR (Merged):** [#30723](https://github.com/ccxt/ccxt/pull/30723) · **XERJ Corpus Hub:** [hub.xerj.org/contributors/Penivera](https://hub.xerj.org/contributors/Penivera)

---

### Veil *(Cleva × Tether Hackathon Winner — Nov 2026)*
Fiat-first payments, private payroll, and **Veil Sites** — settled in Nigerian Naira (FossaPay/Paj Cash) or stablecoins on Solana. Features WhatsApp conversational invoicing with Gemini structured-output intent parsing, wallet-free WhatsApp/email sign-in, Umbra ZK shielded payroll vaults, scheduled payouts, and a visual Site Studio powering live organization collections (including UNIUYO CSC production provisioning) with teller review, receipts, RBAC, and Excel reports. *You don't need to know it's on-chain. That's the point.*
→ **Live App:** [yourveil.xyz](https://yourveil.xyz) · **Announcement:** [LinkedIn](https://lnkd.in/p/ejTG4AvC) · **GitHub:** [Treasure-cd/veil-app](https://github.com/Treasure-cd/veil-app)

---

### AKIRS & JRB Production Application Segment & Linux Cluster Migration
Engineered and administered the Akwa Ibom State (AKS) application infrastructure segment deployed at Equinix Colocation Datacenter under the Joint Revenue Board (JRB) Programme, configuring virtual machines and networks on the ESXi cluster provisioned by the datacenter engineering team. Maintained 99.9% operational uptime for the public tax portal (akirs.ak.gov.ng), orchestrated the zero-downtime migration of 4 application servers to hardened Linux within the allocated DMZ, configured dual-IP multi-homing to neutralize DDoS risks, routed edge traffic to Traefik, and managed automated deployments via self-hosted Coolify.
→ **Live Portal:** [akirs.ak.gov.ng](https://akirs.ak.gov.ng/)

---

### CAFX
High-frequency trading platform. Core order-processing pipeline in Rust, strategy and analytics in Python, concurrent multi-exchange market data ingestion.
→ **Live:** [cafx.io](https://cafx.io)

---

### Bridge - Self-Aware Multi-VM Ingress & WireGuard Gossip Mesh
Lightweight Rust daemon (built during my SIWES industrial training at the State Revenue Service) that unites a fleet of VMs into one coordinated ingress mesh. Establishes an encrypted WireGuard L3 overlay (`wg0`), detects failures via sub-second SWIM epidemic gossip, runs Bully leader election, routes TLS SNI traffic with zero-copy kernel `splice(2)` and SHA-256 consistent hashing, and auto-discovers Coolify Docker services.
→ **Docs & Site:** [bridgemesh.space](https://bridgemesh.space) · **GitHub:** [Penivera/Bridge](https://github.com/Penivera/Bridge)

---

### Sherd - Decentralized Edge Compute & Local Device Mesh
Pure-Rust edge compute and device-to-device networking stack featuring a GPU-accelerated native desktop client (Zed GPUI), pure-Rust Argon2/Ed25519 Solana auth & OS keychain, Wi-Fi hotspot discovery daemon/CLI over Unix IPC (`sherd-ipc.sock`), binary wire protocol, UDP gossip mesh, and distributed task mempool.
→ **GitHub:** [Penivera/sherd](https://github.com/Penivera/sherd)

---

### Universal Name (`.uni`) - Chain-Agnostic Domain & Multichain Settlement Layer
One name, any chain, any currency, optional bank payout. Built on NEAR Protocol (`near-sdk v5` Rust registry contract) with a FastAPI cross-chain intent router (NEAR Intents 1Click API & Chain Signatures), Vue 3 universal pay portal, TypeScript/Python/Rust SDKs, a MetaMask Snap, and native `.uni` resolution in a MyNearWallet fork across 20+ blockchains.
→ **Live Demo:** [unamereg.xyz](https://unamereg.xyz/) · **GitHub:** [Penivera/Uname](https://github.com/Penivera/Uname)

---

### Reach - Zero-Copy Solana Escrow & Local Services Marketplace
Local task and services marketplace settled by a zero-copy `no_std` Solana escrow program ported to **Pinocchio** (under 20KB, verified on devnet), backed by a FastAPI + PostGIS geospatial API, Next.js web app, and dual wallet + Naira (FossaPay/Obiex) funding rails.
→ **GitHub:** [Penivera/Reach](https://github.com/Penivera/Reach)

---

### Additional Projects & Experiments
- **Dual-HQ API:** Production-hardened Rust Axum 0.8 + SeaORM 2.0 + PostgreSQL hiring API — [Penivera/dual-hq](https://github.com/Penivera/dual-hq)
- **Other Experiments:** [StockForge](https://github.com/Penivera/stocklanda) (tokenized equity options/ETFs on Solana devnet), [FossaPay Demos](https://github.com/Penivera/fossapay-demo) (NGN payment integration examples), [ChainCall](https://github.com/Penivera/ChainCall) (Anchor IDL simulator), [FluxaX V2](https://github.com/wiselyunchain/fluxa) (NGN ↔ crypto bridge), [PrivatePay](https://github.com/AHKAYY007/privacy-payroll-on-stellar) (Stellar Soroban confidential payroll)

---

### AKIRS Revenue Data Integrity Platform
Secure data preparation platform for the Akwa Ibom Internal Revenue Service: heuristic column mapping, identity field validation, and guided duplicate resolution.
→ **GitHub:** [Penivera/akirs-data-cleaner](https://github.com/Penivera/akirs-data-cleaner)

---

### AKIRS Revenue Intelligence Platform
Business discovery and tax intelligence across all 31 Akwa Ibom LGAs with a local RAG assistant.
→ **GitHub:** [Penivera/akirs-auto](https://github.com/Penivera/akirs-auto)

---

### IronClaw (NEAR AI)
Added GitHub and Discord WASM components with capability-based security to NEAR AI's agentic OS. 1,756 lines across 8 files, merged after 53 review comments.
→ **GitHub PR:** [#34](https://github.com/nearai/ironclaw/pull/34)

---

### SeaORM Pro (SeaQL)
Native Actix-web integration for the SeaORM admin panel: 3,277 additions, JWT auth, and a GraphQL playground.
→ **GitHub PR:** [#3](https://github.com/SeaQL/sea-orm-pro/pull/3)

---

### telegram-rs
Async-first Rust library for the Telegram Bot API published on crates.io, with TON Connect v2 and WASM bridge.
→ **crates.io:** [telegram-rs-2](https://crates.io/crates/telegram-rs-2) · **GitHub:** [Penivera/Telegram-rs](https://github.com/Penivera/Telegram-rs)

## Leadership & Achievements

- **Cleva × Tether Hackathon Winner (UNIUYO, Nov 2026):** Won 1st place with **[Veil](https://yourveil.xyz)** — WhatsApp invoicing, private payroll, and Veil Sites settled in fiat or crypto on Solana ([LinkedIn announcement](https://lnkd.in/p/ejTG4AvC))
- **XERJ Corpus Hub Contributor:** Work on CCXT engine decoupling and compiler optimization indexed as verified reference memory for AI coding agents ([hub.xerj.org/contributors/Penivera](https://hub.xerj.org/contributors/Penivera))
- **Systems, Backend & Automation Engineer:** Faschcom (Azure Linux VPS, GlitchTip & Sentry telemetry, automation pipelines)
- **Dev Lead:** CAFX (high-frequency trading platform)
- **Campus Lead:** SuperteamNG, University of Uyo
- **Blockchain Lead:** GDG on Campus, University of Uyo
- **NEAR Protocol Bounty Winner (3x):** including the Qbit bounty
- **Socrates Interfaculty Debate Champion:** UNIUYO Faculty of Computing; overall Best Speaker, undefeated
- Brought the **Solana Students Africa Campus Tour** to UNIUYO (Nov 2025)
- Published **"The Code vs The Crowd: NEAR vs TON"** on Coinsbench; technical articles on [Medium](https://medium.com/@penielben40)

## Let's Connect

- **Portfolio & Resume:** [peni.dev](https://peni.dev) & [peni.dev/resume.html](https://peni.dev/resume.html)
- **Email:** [hello@peni.dev](mailto:hello@peni.dev) / [penielben40@gmail.com](mailto:penielben40@gmail.com)
- **GitHub:** [@Penivera](https://github.com/Penivera)
- **LinkedIn:** [peniel-ben](https://linkedin.com/in/peniel-ben-065792266)
- **X (Twitter):** [@Penivera001](https://x.com/Penivera001)
- **Telegram:** [@Penivera](https://t.me/Penivera)
