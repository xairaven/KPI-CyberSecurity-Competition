# xailyser — Deep Packet Inspection platform in Rust

**KPI CyberSecurity Competition submission**

| | |
|---|---|
| 📦 **Download the application (for the jury)** | **[Latest release](https://github.com/xairaven/xailyser/releases/latest)**: ready-to-run builds for Windows, Linux and macOS |
| 💻 **Source code** | [github.com/xairaven/xailyser](https://github.com/xairaven/xailyser), also included in this repository as the [`project`](./project) submodule |
| 📊 **Presentation** | [Google Drive](https://drive.google.com/file/d/1mei7gbGSbX_FC-sFZihTRAPNLzphQmA7/view?usp=sharing) + [PDF-file in this repo](./presentation/presentation.pdf) |
| 🎬 **Video demonstration** | [Google Drive](https://drive.google.com/file/d/1b-4UsXoIwok79PtHTM79m8OlaWub-Ktu/view?usp=sharing) + [YouTube](https://youtu.be/ikCpE37GNQI) |

![Dashboard](https://raw.githubusercontent.com/xairaven/xailyser/main/readme-resources/dashboard.png)

---

## 📑 Contents

1. [Problem and target users](#-problem-and-target-users)
2. [Proposed solution and main features](#-proposed-solution-and-main-features)
3. [Technologies](#️-technologies)
4. [Novelty of the approach](#-novelty-of-the-approach)
5. [Team contribution](#-team-contribution)
6. [Testing and results](#-testing-and-results)
7. [Current state, known limitations and future plans](#-current-state-known-limitations-and-future-plans)
8. [Third-party components and AI usage declaration](#-third-party-components-and-ai-usage-declaration)
9. [Quick start](#-quick-start)

---

## 🎯 Problem and target users

To secure a network, you first need to see **what is happening inside it**: which devices are present, which protocols they speak and where their traffic goes. A device you don't recognise, unexpected DNS queries or plaintext HTTP are often the first signs of a misconfiguration or a compromise.

Existing tools leave a gap:
- **Wireshark / tcpdump** are powerful, but they are built for deep offline analysis of a capture on the same machine. They require expertise and are heavy for continuous everyday monitoring.
- **Enterprise DPI / NDR systems** are expensive, closed and far too complex for small networks.

**Target users:**
- administrators of **small office and home networks**,
- **students and teachers** of networking and cybersecurity courses, who need to see real protocols "live",
- **security enthusiasts and developers** who want an open, extensible DPI core to build their own protocol analysers on.

## 💡 Proposed solution and main features

**xailyser** is a Deep Packet Inspection platform made of three components:

- **DPI library** (`dpi`): captures packets via `libpcap` and parses them layer by layer into structured data. It is the foundation for adding new or custom protocols.
- **Server:** a headless application that runs on the monitored machine. It captures traffic, analyses it with the DPI library and streams the results over an authenticated WebSocket API as JSON (optionally compressed).
- **Client:** a cross-platform desktop application (Windows, Linux, macOS) that shows the traffic in real time.

**Main features:**
- **Protocol inspector:** 12 protocols parsed down to individual fields: Ethernet II, ARP, IPv4, IPv6, ICMPv4, ICMPv6, TCP, UDP, DNS, DHCPv4, DHCPv6, HTTP.
- **Live statistics and charts:** throughput (total / sent / received), packet and byte counters, per-protocol statistics.
- **Device discovery:** devices are detected on the network and identified by MAC vendor (OUI lookup using the Wireshark manufacturer database). Users can give devices friendly names (aliases).
- **Service identification:** ports are mapped to services using the IANA Service Name and Port Number Registry.
- **PCAP export:** frames the DPI library doesn't recognise can be saved to a `.pcap` file for further analysis in Wireshark.
- **Remote server management** from the client: choose the capture interface, change the access password, toggle compression and sending of unparsed frames, save the configuration, restart the server.
- **Connection profiles** for several servers, password authentication, heartbeat-based connection monitoring.
- **Customisation:** English and Ukrainian localisation, multiple colour themes, configurable logging.

![Inspector](https://raw.githubusercontent.com/xairaven/xailyser/main/readme-resources/inspector.png)

## 🛠️ Technologies

| Area | Technologies |
|---|---|
| Language | **Rust** (2024 edition), Bash and PowerShell scripts |
| Packet capture | `libpcap` / Npcap via the `pcap` crate |
| Protocol parsing | `nom` (parser combinators), bit-level parsing |
| Data enrichment | Wireshark OUI database (radix tree lookup), IANA port registry (CSV) |
| Concurrency | `std::thread`, `crossbeam` channels, custom broadcast channel for frames |
| Communication | WebSocket (`tungstenite`), JSON (`serde`), zlib compression (`flate2`) |
| Authentication | SHA-256 password hash (`sha2`) |
| User interface | `egui` / `eframe`, `egui_plot`, `egui-aesthetix` themes, `rust-i18n` |
| Quality assurance | unit tests, `clippy` (pedantic + nursery lint groups), `rustfmt` |
| CI/CD | GitHub Actions: tests, builds for 3 operating systems, automatic releases |

The project is about **13.6k lines of Rust** across 4 crates (`common`, `dpi`, `server`, `client`).

## ✨ Novelty of the approach

- **Memory-safe DPI.** Packet parsers process untrusted, potentially malicious input, which is a classic source of vulnerabilities in tools written in C/C++. xailyser is written entirely in safe Rust: `unsafe` code is **forbidden** across the workspace, and `unwrap`, `expect`, `panic!` and unchecked indexing are denied by lints outside tests. A malformed packet is rejected; it cannot crash or compromise the analyser.
- **Separation of capture and visualisation.** Capturing happens on the monitored machine (server), while analysis results are viewed in a lightweight desktop client. The two communicate through a JSON-based WebSocket protocol, so other clients or integrations can be built on top of the server.
- **Extensible protocol tree.** Protocols form a tree (Ethernet → IP → TCP/UDP → application layer). The parser first picks the most likely child protocol from header fields and well-known ports, then falls back to trying the remaining candidates. Adding a protocol means implementing one parser and registering it in the tree.
- **Offline enrichment.** Vendor and service lookups use embedded databases, so no traffic metadata ever leaves the machine.

## 👥 Team contribution

**Oleksandr Kovalov** ([@xairaven](https://github.com/xairaven)): sole author of the project. This covers:
- architecture of the system and of the WebSocket protocol,
- the DPI library and all 12 protocol parsers,
- the server: capture, broadcasting and request handling,
- the desktop client: UI, charts, inspector, localisation,
- tests and the CI/CD pipeline,
- documentation.

The project started as a diploma project. It was developed from January to June 2025 (version 1.0.0, June 2025) and maintained in November 2026 (version 1.0.2).

## 🧪 Testing and results

**Automated testing**
- **46 unit tests** (39 in the DPI library, 6 in `common`, 1 in the client). Protocol tests are built from **real captured frames** (hex dumps). Each frame is parsed and compared field-by-field with the expected structure.
- Edge cases covered by these tests:
  - random or encrypted payloads that must not be misparsed or crash the parser,
  - EDNS0 records and the DNSSEC header flags,
  - unknown record types,
  - DNS answers, SOA and AAAA records,
  - vendor lookup for 24-, 28- and 36-bit OUI prefixes.
- **Static analysis:** the whole workspace passes `cargo clippy` with the `pedantic` and `nursery` lint groups and `-D warnings` (warnings treated as errors), with **0 warnings**.
- **CI:** GitHub Actions runs the test suite and builds the client and server for Windows, Linux and macOS on every release.

**Manual testing**
- The application was tested on live traffic in a home network (Linux, Wi-Fi interface): device discovery, protocol inspection, statistics and server management from the client.

**Results**
- All automated tests pass; release builds are produced for all three platforms.
- Testing on live traffic in November 2026 revealed several bugs, which were fixed in version 1.0.2:
  - a parser hang on DHCPv4 padding options,
  - DNS messages with EDNS0 / DNSSEC flags (as sent by `systemd-resolved`) being silently dropped,
  - server responses being delayed when no traffic was captured,
  - a log formatting error.

  Regression tests were added for them.

## 📍 Current state, known limitations and future plans

**Current state:** version **1.0.2** is released and working. All features listed above are implemented.

**Known limitations**
- **Encrypted traffic is not decrypted.** HTTPS, DNS-over-TLS/HTTPS and other encrypted protocols are visible only at the TCP/UDP level.
- **Analysis is per-packet:** there is no TCP stream reassembly yet.
- **Only Ethernet link-layer captures are supported.** Interfaces such as VPN tunnels or the Linux `any` pseudo-device are not parsed.
- **The server only accepts connections from `localhost`.** Remote monitoring requires port forwarding (e.g. an SSH tunnel).
- **The WebSocket connection is not encrypted (no TLS).** The password is sent as an unsalted SHA-256 hash, so the server should be used in trusted environments or through a secure tunnel.
- **Capturing requires privileges:** `CAP_NET_RAW` on Linux, Npcap on Windows.
- Captured data is kept in memory (with a configurable limit) and is not stored between sessions.

**Future plans**
- TLS metadata analysis (SNI, certificates) and more application protocols (HTTPS, mDNS, QUIC, …).
- TLS for the WebSocket connection and stronger authentication, allowing safe remote access.
- Support for more link-layer types.
- TCP stream reassembly.
- Basic anomaly detection: new devices, unusual protocols or ports, plaintext credentials.
- Persistent storage of statistics and history.

## 📜 Third-party components and AI usage declaration

**Open-source libraries.** The project uses open-source Rust crates from [crates.io](https://crates.io). The main ones are:
- `pcap`: packet capture
- `nom`: parsing
- `serde` / `serde_json`: serialisation
- `tungstenite`: WebSocket
- `flate2`: compression
- `sha2`: hashing
- `crossbeam`: channels
- `egui`, `eframe`, `egui_plot`: UI
- [`egui-aesthetix`](https://github.com/thebashpotato/egui-aesthetix): themes
- `rust-i18n`: localisation
- `rfd`: file dialogs
- `chrono`: time
- `fern`, `log`: logging
- `csv`: CSV reading
- `radix-tree`: OUI lookup
- `num_enum`, `strum`: enum helpers
- `thiserror`: error types
- `toml`: configuration
- `ctrlc`: shutdown signal handling
- `directories`: config paths

The full list with exact versions is in [`Cargo.lock`](https://github.com/xairaven/xailyser/blob/main/Cargo.lock).

**System libraries:** `libpcap` (Linux/macOS), [Npcap](https://npcap.com) and the WinPcap Developer's Pack (Windows).

**Data sources:**
- [Wireshark manufacturer (OUI) database](https://www.wireshark.org/tools/oui-lookup.html)
- [IANA Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)

**Ready-made models:** none are used.

**Artificial intelligence:** AI usage was **minimal**. The project was designed and written by the author in 2025 without AI-generated code. In November 2026, during maintenance before the competition, **Claude Code** (an AI coding assistant by Anthropic) was used as a helper for:
- fixing linter (`clippy`) warnings,
- investigating and fixing the bugs listed in [Testing and results](#-testing-and-results),
- updating build paths after the repository restructuring,
- documentation edits.

All changes were reviewed, tested and committed by the author. There are no AI co-authored commits in the repository.

## 🚀 Quick start

1. Download the client and server for your OS from the **[latest release](https://github.com/xairaven/xailyser/releases/latest)**.
2. **Windows:** install [Npcap](https://npcap.com/#download) with the "WinPcap API-compatible Mode" option.
   **Linux:** grant the server the capture capability:
   ```bash
   sudo setcap cap_net_raw+ep /path/to/server
   ```
3. Start the server. On first launch it creates `config.toml` in the current working directory (default port `8080`, empty password). Set a password there and restart the server.
4. Start the client, connect to `127.0.0.1` with the server's port and password, then choose a network interface in **Server Settings**.

Detailed build and run instructions are in the [project README](https://github.com/xairaven/xailyser#readme).

To clone this repository together with the project source code:

```bash
git clone --recurse-submodules https://github.com/xairaven/KPI-CyberSecurity-Competition
```
