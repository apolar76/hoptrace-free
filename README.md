# HopTrace (Free Tier)

> **See where your connection actually slows down — Wi-Fi, router, VPN, DNS, or ISP — without admin rights, bloat, or cloud telemetry.**

**HopTrace** is a lightweight, local-first network diagnostic utility for **Windows 10/11 (x64)**, **Windows Server**, and **Linux (x64)** — available both as a **Desktop App** (Tauri v2 + Rust) and a **Headless Server CLI / Terminal UI (`hoptrace-cli`)** with zero GUI dependencies.

---

## Real-World Problems HopTrace Solves

### 1. "Home Internet Feels Laggy During Video Calls or Gaming — Is It My Wi-Fi, Router, or ISP?"
- **Symptom:** Ping spikes suddenly whenever someone downloads or streams on the same network, or the connection feels unstable in certain rooms.
- **How HopTrace Helps:**
  - Monitors **Wi-Fi RSSI (dBm) & channel** alongside **NIC RX/TX packet drops** in real time.
  - Measures **Default Gateway RTT & jitter** simultaneously with **Target TCP RTT**.
  - Detects **Bufferbloat** (latency spikes under heavy bandwidth load) and clearly distinguishes whether degradation starts at your **local Wi-Fi/router**, **VPN tunnel**, or **upstream ISP path**.

### 2. "Office / WFH VPN Suddenly Slows Down or Internal Portals Become Unreachable"
- **Symptom:** Once the corporate VPN connects, ERP systems or internal portals crawl, DNS fails to resolve internal hosts, or traffic leaks to public DNS.
- **How HopTrace Helps:**
  - Automatically detects active VPNs in **read-only user-space** (`Full-Tunnel` vs `Split-Tunnel via VPN` vs `Split-Tunnel Bypass`) across WireGuard, OpenVPN, FortiClient, Cisco AnyConnect, Tailscale, Cloudflare WARP, and IKEv2.
  - Measures **VPN Tunnel Gateway quality** (RTT, jitter, packet loss) independently from your physical local router — without consuming your Free-tier destination slot.
  - Separates historical **Route Signatures** by VPN state (`VPN On` vs `VPN Off`) so toggling a VPN never triggers false route-change alerts.

### 3. "ICMP Ping Is Blocked by Firewalls, Yet Web Apps & ERP Portals Are Slow"
- **Symptom:** Standard `ping` commands return *Request Timed Out* because enterprise servers or load balancers drop ICMP packets.
- **How HopTrace Helps:**
  - Uses **unprivileged TCP 3-Way Handshake Probing** (port `443`, `80`, or any custom port) to measure real application-layer reachability through standard firewalls.
  - Plots live latency charts (`uPlot`) with **Min / Avg / Max**, **Jitter (MAD)**, **Packet Loss %**, and automatic **Outage** tracking.

### 4. "Headless Linux Server or Branch Office Link Drops While Working Over SSH"
- **Symptom:** No desktop environment (X11/Wayland) is installed on the server, yet you need live visibility into uplink stability and hop-by-hop routing.
- **How HopTrace Helps:**
  - `hoptrace-cli` ships as a standalone static binary with zero GUI dependencies, featuring an interactive **6-tab Terminal UI (TUI)** over SSH as well as scriptable CLI commands (`env`, `ping`, `trace`, `monitor`, etc.).

---

## Complete Feature Summary

### Core Diagnostics (Included in Free Tier)
- **Local Environment & Hardware Health:**
  - Detects **Default Gateway** scope (Private NAT vs Direct Public IP) and **Multi-WAN** topologies (Single Uplink, Failover Ready, Equal-Cost Load Balancing).
  - Reads **NIC RX/TX packet drops**, error counters, and link speed without Administrator/`root` privileges.
  - Tracks **Wi-Fi Signal Strength (RSSI dBm)** and channel/frequency, with graceful fallback on Ethernet or restricted systems.
  - Detects your **Active Upstream ISP & ASN** in real time, including automatic ISP-switch alerts (for example, failing over to mobile tethering or a secondary hotspot).
- **Read-Only VPN Detection & Tunnel Quality:**
  - Detects active VPN interfaces (`tun*`, `tap*`, `wg*`, `tailscale*`, Wintun, OpenVPN, FortiClient, AnyConnect, Cloudflare WARP, IKEv2).
  - Measures **VPN Tunnel Gateway RTT** in parallel alongside the physical local gateway (does not count toward the Free-tier target limit).
- **TCP 3-Way Handshake Ping & Real-Time Charts:**
  - Flexible target input: full URL (`https://...`), FQDN, or IPv4/IPv6 with configurable port and interval (down to 1 second).
  - Live `uPlot` latency graph with **Min / Avg / Max**, **Jitter (MAD)**, **P50 / P95**, **Loss %**, and **Outage** logging.
  - Supports **Basic Mode** (plain-language health summaries) and **Advanced Mode** (detailed per-hop metrics).
- **Visual Route & Hybrid Traceroute (MTR):**
  - Responsive serpentine multi-row **Visual Route** topology in Desktop GUI and wrapped path strip in `hoptrace-cli` TUI, with hop classification (`Private`, `CGNAT`, `Public`, `Dest`, `probe limited (safe)`).
  - Distinguishes ICMP rate-limited routers (*probe deprioritization*) from genuine network bottlenecks.
  - **Route Snapshot Drill-Down** included in Free tier within the **24-hour** history window (**8-hour** live window & **7-day** local SQLite retention).
- **Deterministic Honest-Language Heuristics:**
  - Classifies latency spike causes (**Bufferbloat**, **Local Wi-Fi/Router**, **VPN Tunnel Congestion**, or **Upstream ISP/Target**) using measured evidence — never speculative blame.
- **Headless Server CLI & TUI (`hoptrace-cli`):**
  - Interactive 6-tab terminal dashboard and non-interactive CLI subcommands for servers and automation.
- **Built-in Safe Updater:**
  - Checks official GitHub Releases over HTTPS with **SHA-256** checksum verification (can be disabled for air-gapped environments).

### Additional Capabilities in Pro & Corporate Tiers
- **Multi-Target Watchlist & Custom Categories:** Monitor up to **10 active destinations** (Pro) or **25 destinations** (Corporate) in parallel (Free: 1 active destination, up to 2 custom categories).
- **Parallel DNS Comparison & VPN/DNS Routing Audit:** Benchmark System/VPN DNS against `1.1.1.1` and `8.8.8.8`, and audit *Split-Tunnel DNS*, *Local Subnet / `docker0` Overlaps*, *Full-Tunnel DNS Leaks*, and *Zombie VPN Gateways*.
- **Full IPtoASN Offline Lookup & Route Flapping Alerts:** Sync the full offline IPtoASN SQLite database and get alerted when upstream ASN paths change.
- **Per-Hop Historical Intelligence & Period Comparison:** Inspect historical hop trends and compare periods side-by-side (up to **90 days** in Pro / **365 days** in Corporate).
- **System Tray Background Alerts:** Automatic desktop notifications for latency spikes, outages, and ASN route changes.
- **1-Click Evidence Reports & Corporate Tools:** Export **CSV** (formula-injection safe), **JSON**, **Printable HTML/PDF** (XSS-escaped), plus **Corporate Diagnostic Bundles** and **Watchlist Preset JSON** sync.

---

## Free Tier vs Pro vs Corporate

| Capability | Free | Pro (up to 2 devices) | Corporate (5+ devices) |
| :--- | :--- | :--- | :--- |
| **Active monitored destinations** | 1 destination | Up to 10 destinations | Up to 25 destinations |
| **Gateway & VPN tunnel probes** | Included (no slot used) | Included | Included |
| **Custom target categories** | Up to 2 | Up to 5 | Up to 10 |
| **Local gateway, NIC & Wi-Fi health** | Included | Included | Included |
| **TCP ping graph & history window** | Up to 8 hours | Up to 90 days | Up to 365 days |
| **Local SQLite data retention** | 7 days | 90 days | 365 days |
| **Traceroute & route snapshots** | Hop IP, RTT & 24h drill-down | Full ASN lookup, drill-down & route-change alerts | Full ASN lookup, drill-down & route-change alerts |
| **Parallel DNS comparison & VPN/DNS audit** | Locked | Included | Included |
| **System tray background alerts** | Manual minimize | Included | Included |
| **Diagnostic exports & team presets** | Locked | CSV, JSON & Printable HTML report | Pro exports, Corporate bundle & JSON preset sync |

---

## Quick Start & Usage

### Desktop Application (Windows & Linux)
1. Download the installer for your operating system:
   - **Windows 10/11 (x64):** `HopTrace_<version>_x64-setup.exe` or `.msi`
   - **Ubuntu / Debian (x64):** `HopTrace_<version>_amd64.deb`
   - **Universal Linux (x64):** `HopTrace_<version>_amd64.AppImage`
   - **Fedora / RHEL / openSUSE (x64):** `HopTrace-<version>-1.x86_64.rpm`
2. Verify the installer checksum against `SHA256SUMS-windows.txt` or `SHA256SUMS-linux.txt` before running it.
3. Launch as a **Standard User** (no Administrator / UAC prompt or `sudo` required).
4. Enter a destination to monitor (e.g., `1.1.1.1`, `portal.company.com`, or `https://example.com`) and click **Start Live** or **Run Visual Trace**.

### Headless CLI & Terminal UI (`hoptrace-cli`)
Ideal for headless Linux servers or remote troubleshooting over SSH:

```bash
# Launch the interactive 6-tab Terminal UI (TUI) dashboard
hoptrace-cli

# Inspect local network health, gateway, Wi-Fi, NIC drops & VPN state
hoptrace-cli env

# Measure TCP 3-way handshake latency & jitter (port 443)
hoptrace-cli ping 1.1.1.1 --port 443 --count 4

# Run a hop-by-hop hybrid traceroute
hoptrace-cli trace 1.1.1.1 --max-hops 20

# Stream continuous watchlist monitoring as NDJSON
hoptrace-cli monitor --interval 10 --json
```

---

## Security & Privacy Guarantees

- **Zero Privilege Escalation:** Runs strictly as a standard user with no Windows UAC/Administrator prompts and no Linux `root`/`sudo`.
- **Strictly Read-Only:** Never modifies OS routing tables, DNS settings, firewall rules, registry keys, or VPN configurations.
- **Local-First Storage:** All diagnostic history is stored locally in SQLite on your machine. No user accounts and no background telemetry.
- **No Credential or Payload Inspection:** Never reads VPN passwords, private keys, certificates, config tokens, or traffic payloads.

See [SECURITY.md](./SECURITY.md) for the full security model and complete list of network requests made by the application.
