# HopTrace (Free Tier)

> **See where your connection actually slows down — Wi-Fi, router, VPN, DNS, ISP, or backend app server — without admin rights, bloat, or cloud telemetry.**

**HopTrace** (`v2.0.0`) is a lightweight, local-first network and application diagnostic utility for **Windows 10/11 (x64)**, **Windows Server**, and **Linux (x64)** — available both as a **Desktop App** (Tauri v2 + Rust) and a **Headless Server CLI / Terminal UI (`hoptrace-cli`)** with zero GUI dependencies.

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
  - Measures **VPN Tunnel Gateway quality** (RTT, jitter, packet loss) independently from your physical local router — without consuming your Free-tier endpoint slots.
  - Separates historical **Route Signatures** by VPN state (`VPN On` vs `VPN Off`) so toggling a VPN never triggers false route-change alerts.

### 3. "ICMP Ping Is Blocked by Firewalls, Yet Web Apps & ERP Portals Are Slow"
- **Symptom:** Standard `ping` commands return *Request Timed Out* because enterprise servers or load balancers drop ICMP packets.
- **How HopTrace Helps:**
  - Uses **unprivileged TCP 3-Way Handshake Probing** (port `443`, `80`, or any custom port) to measure real application-layer reachability through standard firewalls.
  - Plots live latency charts (`uPlot`) with **Min / Avg / Max**, **Jitter (MAD)**, **P50 / P95**, **Packet Loss %**, and automatic **Outage** tracking.

### 4. "Is Our Web App / ERP Slow Because of the User's ISP, or Because of the Backend Server?" *(Pro & Corporate)*
- **Symptom:** Users complain an internal web portal or SaaS app feels slow, even though basic ping looks fine.
- **How HopTrace Helps:**
  - **Layer-7 App & Backend Diagnostics** breaks down every HTTP/HTTPS request into **DNS, TCP Connect, TLS Handshake, Server Processing (TTFB), and Content Transfer** and correlates it against Layer-4 network health.
  - **Interactive Browser Assessment** lets you log in to SSO/MFA web apps inside an isolated incognito window and capture real browser timing metadata (query strings stripped; zero passwords, cookies, or page bodies read).

### 5. "Headless Linux Server or Branch Office Link Drops While Working Over SSH"
- **Symptom:** No desktop environment (X11/Wayland) is installed on the server, yet you need live visibility into uplink stability and hop-by-hop routing.
- **How HopTrace Helps:**
  - `hoptrace-cli` ships as a standalone static binary with zero GUI dependencies, featuring an interactive **6-tab Terminal UI (TUI)** over SSH as well as scriptable CLI commands (`env`, `ping`, `dns`, `trace`, `audit`, `monitor`, etc.).

---

## Complete Feature Summary (Implemented in v2.0.0)

### Included in Free Tier
- **Multi-Destination Watchlist (Up to 3 Destinations):**
  - Add, edit, pause/resume, remove, and continuously monitor up to **3 active destinations** simultaneously (`All Active` scope supported, minimum interval **60 seconds**, up to **2 custom categories**).
- **Local Environment & Hardware Health:**
  - Detects **Default Gateway** scope (Private NAT vs Direct Public IP) and **Multi-WAN** topologies (Single Uplink, Failover Ready, Equal-Cost Load Balancing) with Basic uplink health cards.
  - Reads **NIC RX/TX packet drops**, error counters, and link speed without Administrator/`root` privileges.
  - Tracks **Wi-Fi Signal Strength (RSSI dBm)** and channel/frequency, with safe fallback on Ethernet or headless servers.
  - Detects your **Active Upstream ISP & ASN** in real time, including automatic ISP-switch alerts.
- **Read-Only VPN Detection & Tunnel Quality:**
  - Detects active VPN interfaces (`tun*`, `tap*`, `wg*`, `tailscale*`, Wintun, OpenVPN, FortiClient, AnyConnect, Cloudflare WARP, IKEv2).
  - Measures **VPN Tunnel Gateway RTT** in parallel alongside the physical local gateway (does not use a target slot).
- **TCP 3-Way Handshake Ping & Real-Time Charts:**
  - Flexible target input: full URL (`https://...`), FQDN, or IPv4/IPv6 with configurable port.
  - Live `uPlot` latency graph with **Min / Avg / Max**, **Jitter (MAD)**, **P50 / P95**, **Loss %**, and **Outage** logging.
- **Basic Visual Route, Hybrid Traceroute (MTR) & 7-Day Hop History:**
  - Responsive serpentine multi-row **Visual Route** topology in Desktop GUI and wrapped path strip in `hoptrace-cli` TUI, with hop classification (`Private`, `CGNAT`, `Public`, `Dest`, `probe limited (safe)`) and 3-sample TCP fallback probing on the final destination.
  - **7-day** local SQLite retention (24h raw samples, 7d 1-minute & 5-minute rollups), **Route Snapshot Drill-Down**, and **Per-Hop Historical Intelligence** with period comparison (`1h`, `24h`, `3d`).
- **Parallel DNS Comparison & Basic VPN/DNS Audit:**
  - Compares System/VPN DNS against `1.1.1.1` and `8.8.8.8` (plus up to **1 custom DNS resolver** in Free) and runs basic read-only VPN/DNS health checks.
- **Deterministic Honest-Language Heuristics:**
  - Classifies latency spikes (**Bufferbloat**, **Local Wi-Fi/Router**, **VPN Tunnel Congestion**, or **Upstream ISP/Target**) based strictly on measured evidence.
- **Basic Historical Reports:**
  - Export **Printable HTML / Save as PDF** reports from your local diagnostic history.
- **Headless Server CLI & 6-Tab TUI (`hoptrace-cli`):**
  - Static zero-GUI binary for Linux servers and Windows Server.
- **Built-in Safe Updater:**
  - Checks official GitHub Releases over HTTPS with **SHA-256** checksum verification (disableable for air-gapped machines).

### Additional Capabilities in Pro & Corporate Tiers
- **Layer-7 App & Backend Diagnostics (v2.0.0):**
  - **HTTP/HTTPS Phase Timing Engine:** Measures DNS, TCP Connect, TLS Handshake, Server Processing (TTFB), and Content Transfer (with same-host redirect tracking up to 5 hops).
  - **ISP vs Backend Correlation & Access-Mode Comparison:** Separates network/ISP latency from slow application backends and compares access paths (e.g., Direct vs VPN).
  - **Interactive Browser Assessment (Desktop):** Isolated incognito WebviewWindow with Reload Page, Access Mode tags, same-origin iframe scanning, and static-only capture warnings — capturing only sanitized `PerformanceResourceTiming` / `NavigationTiming` metadata (query strings stripped; zero passwords, cookies, tokens, or page bodies read).
  - **Zero-Leak Host-Locked Auth & Ephemeral Mini Login Window:** Isolated SSO/MFA login window with zero IPC permissions; optional credentials stay strictly host-locked in RAM (or optional OS Keychain) and are never written to SQLite, logs, or exports.
  - **OS CPU/RAM Resource Guard & Sequential Scheduler:** Automatically blocks/pauses heavy interactive or background probes when host CPU/RAM reaches 85%.
  - **Dual-Audience Evidence Reports:** Dedicated App & Backend Diagnostics modal with `uPlot` charts and local-timestamped (`DD-MM-YYYY HH:MM:SS`) evidence exports.
- **Advanced Mode & Faster Polling:** Full per-hop MTR table, UDP vs TCP compare, Multi-WAN side-by-side comparison table, and monitoring intervals down to **1 second**.
- **Expanded Watchlist & Custom Resolvers:** Up to **10 active destinations** & **5 custom categories** (Pro), or **25 active destinations** & **10 custom categories** (Corporate), plus up to **10 custom DNS resolvers**.
- **Full IPtoASN Offline Sync, Route Flapping Alerts & Snapshot Filters:** Sync the full offline IPtoASN database, detect ASN path changes, and filter route history by trigger/status/VPN context.
- **Full VPN & DNS Routing Audit:** Deep inspection for *Missing Split-Tunnel DNS Routes*, *Local Subnet / `docker0` Overlaps*, *Full-Tunnel DNS Leaks*, and *Zombie VPN Gateways*.
- **Long-Term Retention & Period Comparison:** **90 days** retention & `1h`–`30d` period compare (Pro), or **365 days** retention & `1h`–`180d` period compare (Corporate), with non-destructive downgrade gating.
- **System Tray Background Alerts:** Native desktop notifications for latency spikes, outages, and ASN route changes.
- **Full Export Suite & Corporate Tools:** 1-click **CSV** (formula-injection safe), **JSON**, and **Printable HTML/PDF** (Pro/Corporate), plus **Corporate Diagnostic Bundle** and **Watchlist Preset JSON Import/Export** (Corporate).

---

## Editions Comparison: Free vs Pro vs Corporate

| Capability | Free | Pro | Corporate |
| :--- | :--- | :--- | :--- |
| **Devices / Seats per license key** | Unlimited personal use | **Up to 2 devices** per key | **5 / 10 / 25+ seats** (1 seat = 1 active device) |
| **Active monitored destinations** | Up to 3 (3 endpoint slots) | Up to 10 (unlimited slots) | Up to 25 (unlimited slots) |
| **Minimum monitoring interval** | 60 seconds | 1 second | 1 second |
| **Gateway & VPN tunnel probes** | Included (no slot used) | Included | Included |
| **Custom target categories** | Up to 2 | Up to 5 | Up to 10 |
| **Custom DNS resolvers** | Up to 1 | Up to 10 | Up to 10 |
| **Interface Mode** | Basic Mode | Basic + Advanced Mode | Basic + Advanced Mode |
| **Local SQLite retention** | 7 days (24h raw) | 90 days (7d raw) | 365 days (30d raw) |
| **Per-hop Period Comparison** | `1h`, `24h`, `3d` | `1h`, `24h`, `3d`, `7d`, `30d` | `1h` up to `180d` |
| **Traceroute & Route Snapshots** | Basic Visual Route & 7d drill-down | Full IPtoASN, Route Flapping alerts & Snapshot filters | Full IPtoASN, Route Flapping alerts & Snapshot filters |
| **Parallel DNS & VPN/DNS Audit** | Parallel DNS + Basic Audit | Full Parallel DNS + Full VPN/DNS Audit | Full Parallel DNS + Full VPN/DNS Audit |
| **Layer-7 App & Backend Diagnostics** | Locked | Included (HTTP/TLS, Correlation & Interactive Browser) | Included (HTTP/TLS, Correlation & Interactive Browser) |
| **System tray background alerts** | Manual minimize | Included | Included |
| **Reports & Team Presets** | Basic Printable HTML / PDF | CSV, JSON, Printable HTML/PDF & App Evidence Report | All Pro exports + Corporate Diagnostic Bundle & Preset JSON |

### How Licensing Works (Pro vs Corporate)
Paid licenses are validated in the Rust backend via Polar.sh with a **7-day offline grace period**:
- **Pro (1–2 devices per license key):** Each Pro license key can be activated on **up to 2 devices at the same time** (for example, your laptop and your desktop). You can deactivate an old machine anytime inside `Settings & License` (or `hoptrace-cli license deactivate`) to transfer the slot to a new device. It does *not* restrict an email account from purchasing additional keys if needed.
- **Corporate (5 / 10 / 25+ seats):** Designed for **IT teams, helpdesks, and organizations** needing multi-machine deployment under centralized billing. **1 Seat = 1 Active Device** (e.g., a 5-seat pack activates up to 5 workstations or servers; 10 seats = 10 devices; 25+ seats = 25 or more devices). In addition to higher seat capacity, Corporate unlocks **25 active destinations**, **365-day retention**, **180-day period comparison**, the **Corporate Diagnostic Bundle**, and **Watchlist Preset JSON** for standardizing configurations across teams and branch offices.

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
4. Add up to 3 destinations in Free tier (e.g., `1.1.1.1`, `portal.company.com`, or `https://example.com`) and click **Start Live** or **Run Visual Trace**.

### Headless CLI & Terminal UI (`hoptrace-cli`)
Ideal for headless Linux servers or remote troubleshooting over SSH:

```bash
# Launch the interactive 6-tab Terminal UI (TUI) dashboard
hoptrace-cli

# Inspect local network health, gateway, Wi-Fi, NIC drops & VPN state
hoptrace-cli env

# Measure TCP 3-way handshake latency & jitter (port 443)
hoptrace-cli ping 1.1.1.1 --port 443 --count 4

# Compare System/VPN DNS against Cloudflare & Google
hoptrace-cli dns example.com

# Run a hop-by-hop hybrid traceroute
hoptrace-cli trace 1.1.1.1 --max-hops 20

# Stream continuous watchlist monitoring as NDJSON
hoptrace-cli monitor --interval 60 --json
```

---

## Security & Privacy Guarantees

- **Zero Privilege Escalation:** Runs strictly as a standard user with no Windows UAC/Administrator prompts and no Linux `root`/`sudo`.
- **Strictly Read-Only Network Diagnostics:** Never modifies OS routing tables, DNS settings, firewall rules, registry keys, or VPN configurations.
- **Local-First Storage:** All diagnostic history is stored locally in SQLite on your machine. No user accounts and no background telemetry.
- **Zero-Leak Credential & Privacy Model:** Never reads VPN credentials, private keys, or traffic payloads. Optional Layer-7 auth credentials (Pro/Corporate) are strictly host-locked in RAM (or optional OS Keychain) and never written to SQLite, logs, or exports.

See [SECURITY.md](./SECURITY.md) for the full security model and complete list of network requests made by the application.
