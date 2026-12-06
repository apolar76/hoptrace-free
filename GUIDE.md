# HopTrace User Guide

This guide covers all features in the HopTrace Desktop application (Windows & Linux) and the headless `hoptrace-cli` / TUI tool.

---

## 1. Installation & First Launch

1. Download the installer for your OS from the [Releases page](https://github.com/apolar76/hoptrace-free/releases/latest).
2. *(Recommended)* Verify the SHA-256 checksum against `SHA256SUMS-windows.txt` or `SHA256SUMS-linux.txt`.
3. **Windows SmartScreen Note:** Because current installers are not yet EV code-signed, Windows may show *"Windows protected your PC (Unknown publisher)"*. After verifying the SHA-256 checksum, click **More info** -> **Run anyway**.
4. **No Admin / No Root Needed:** HopTrace runs entirely in user space without Windows UAC prompts or Linux `sudo`.

---

## 2. Workspace Layout & Modes

### Basic vs Advanced Mode
- **Basic Mode (Free & Paid):** Summarizes routes into plain-language stages (Device, Local Router, VPN Tunnel if active, ISP Network, Destination) and hides noisy intermediate router details.
- **Advanced Mode (Pro & Corporate):** Unlocks full per-hop MTR metrics (`Best`, `Avg`, `Worst`, `Jitter`, `Loss %`), TCP vs UDP route comparison, detailed DNS & VPN routing tables, and snapshot filters.

### Destination Watchlist (Left Sidebar)
- Monitor multiple targets concurrently from one window (**Free:** up to 3 active targets / 3 slots, min 60s interval; **Pro:** up to 10 active targets, min 1s; **Corporate:** up to 25 active targets, min 1s).
- Click any destination to focus its live latency chart, local health context, and cached Visual Route.
- Use **Pause / Resume**, **Search**, **Issues** filter, **Issues first** sorting, and custom category tags to organize endpoints (e.g., ERP portals, internal VPN hosts, reference DNS).

### Local Environment & Multi-WAN Strip
- Displays active **Default Gateway** latency and scope (Private RFC 1918 vs CGNAT vs Public), **NIC RX/TX packet drops**, **Wi-Fi RSSI (dBm) & channel**, **Active ISP & ASN**, and **Multi-WAN** topology (`Single Uplink`, `Failover Ready`, or `Equal-Cost Load Balancing`).
- Automatically detects active VPNs (`Full-Tunnel` vs `Split-Tunnel`) and measures physical gateway RTT separately from VPN tunnel gateway RTT.

---

## 3. Desktop Tabs Walkthrough

### 1) Visual Route & MTR
- Click **Run Visual Trace** to trace hop-by-hop paths toward the focused target using user-space probing.
- **Serpentine Topology:** Multi-row visual path showing latency and health per hop. Rate-limited intermediate routers (`*` or ICMP-deprioritized) are marked calmly as `probe limited (safe)` when the final destination is healthy.
- **Local IPtoASN Lookup (Pro/Corporate):** Resolves public hop IPs to ASN and organization name locally via SQLite (`Settings & License` -> sync IPtoASN v4 database).
- **Per-Hop Historical Intelligence:** Double-click a hop row (or click **Inspect Hop History & Compare**) to open historical `P50` / `P95` latency, `MAD Jitter`, sample counts, and **Period Comparison** (`1h`, `24h`, `3d` on Free; up to `30d` on Pro; up to `180d` on Corporate).

### 2) Live Latency Graph
- Click **Start Live** to continuously probe targets using unprivileged TCP 3-way handshakes (works even when ICMP ping is blocked by firewalls).
- **Bufferbloat & Spike Root-Cause:** On each tick, HopTrace reads passive NIC byte counters (`Download / Upload Mbps`) and correlates them with gateway, VPN, and target RTT to classify spikes into:
  - `Bufferbloat / High Bandwidth Load`
  - `Local Wi-Fi / Router Issue`
  - `VPN Tunnel Congestion`
  - `Upstream ISP / Target Congestion or Route Change`
- **Auto-Trace & Periodic Trace:** Automatically captures a traceroute snapshot when a latency spike exceeds your threshold (with a 60s cooldown) or on a configured periodic schedule (`2m` / `5m` / `10m` / `15m`).

### 3) VPN & DNS Audit
- Read-only inspection of OS DNS servers against the IPv4 routing table.
- Detects **Missing Split-Tunnel DNS Routes**, **Local Subnet Overlaps / Virtual Bridge Collisions** (such as `docker0`, VMware/WSL bridges), **Full-Tunnel DNS Leaks**, and **Unresponsive / Zombie VPN Gateways**.
- Automatically refreshes when a VPN connects or disconnects.

### 4) DNS Comparison
- Benchmarks your active System/VPN DNS and custom resolvers in parallel against **Cloudflare (`1.1.1.1`)** and **Google (`8.8.8.8`)**, showing resolution latency (ms) and returned IP answers.

### 5) Route & Spike History
- View historical `uPlot` latency charts with vertical **Snapshot Markers** and filterable **Route & Spike History** rows.
- Click any snapshot row to inspect a side-by-side `Previous -> Current` hop-by-hop diff.
- **Export Reports:**
  - **Free:** Basic Printable HTML / Save as PDF.
  - **Pro:** 1-Click CSV (formula-injection safe), JSON, and full Printable HTML/PDF evidence reports with optional local ISP Name & Customer ID.
  - **Corporate:** All Pro exports + **Corporate Diagnostic Bundle** (host/OS, NIC + VPN adapter specs, gateway profile, watchlist, logs, and anomaly findings) + **Watchlist Preset JSON Import/Export**.

### 6) Settings & License
- **Polar.sh License Activation:** Enter your License Key to unlock Pro or Corporate features. Includes a **7-day offline grace period** so licensed machines stay active for up to 7 days without internet access.
- **System Tray & Alerts (Pro/Corporate):** Minimize to tray for silent background monitoring with desktop alerts on spikes, outages, or ASN route changes.
- **Storage & Backup:** Configure raw/rollup retention, run WAL-safe SQLite online backups (local or NAS), restore with automatic pre-restore rollback, or check for app updates (SHA-256 verified).

---

## 4. App & Backend Diagnostics (Layer-7, Pro & Corporate)

Open the **App & Backend Diagnostics** modal from the dashboard to separate network latency from slow web/ERP application servers:

- **Live & Breakdown:** Measures HTTP phase timings (`DNS`, `TCP`, `TLS`, `TTFB / Server Wait`, `Download`) and correlates them with your local gateway, VPN, and TCP ping baseline to tell you whether the bottleneck is the network or the backend server.
- **Interactive Browser:** Opens an isolated browser window to record real XHR/fetch/navigation timings behind authenticated web/ERP sessions (with URL query sanitization and an `Access Mode` tag to compare Direct vs VPN access).
- **History & Compare:** View historical Layer-7 probe trends and compare periods.
- **Auth & Privacy:** Manage ephemeral/host-locked authentication material safely (never logged in plain text).
- **Report Evidence:** Export dual-audience evidence reports tailored for ISP/network teams and backend/app teams.

---

## 5. Headless Server CLI & TUI (`hoptrace-cli`)

`hoptrace-cli` is a static binary with zero GUI dependencies, built for SSH sessions, Linux servers, Docker hosts, and Windows Server.

> **Note:** `hoptrace-cli` follows the same Free, Pro, and Corporate license tiers, including Layer-7 HTTP/API App & Backend probes (`[7] App` tab and `hoptrace-cli app-probe` on Pro/Corporate). **Interactive Browser Assessment** requires the Desktop GUI.

### Interactive TUI Dashboard
Run `hoptrace-cli` with no arguments to open the 7-tab Terminal UI:
- **Tabs (`1`–`7` or `Tab`):** `[1] Overview`, `[2] Trace`, `[3] DNS`, `[4] Audit`, `[5] History`, `[6] Settings`, `[7] App`
- **Common Keys:** `↑`/`↓` select watchlist target, `a`/`x` add/remove target, `Space` pause/resume, `t` run trace, `d` DNS check, `u` VPN/DNS audit, `o` App & Backend probe (`E` edit URL/method, `w` history window on `[7] App`), `e` export report, `Shift+L` license modal, `q` quit cleanly.

### Non-Interactive Commands
```bash
hoptrace-cli env                                              # Local gateway, NIC, Multi-WAN, VPN, active ISP
hoptrace-cli ping 1.1.1.1 --port 443 --count 4                # TCP 3-way handshake ping
hoptrace-cli dns example.com                                  # Parallel DNS comparison
hoptrace-cli trace 1.1.1.1 --max-hops 20                      # Hybrid traceroute + local ASN
hoptrace-cli hop-history example.com --hours 24               # Per-hop historical stats
hoptrace-cli hop-compare example.com --period 24h             # Period-over-period hop comparison
hoptrace-cli audit                                            # Read-only VPN & Split-DNS audit
hoptrace-cli app-probe https://api.example.com --json         # Layer-7 HTTP/API probe (Pro/Corporate)
hoptrace-cli monitor --interval 10 --json                     # Continuous watchlist monitor (NDJSON)
hoptrace-cli watchlist list                                   # Manage watchlist targets
hoptrace-cli export --format json --hours 24 --output out.json
hoptrace-cli license status                                   # View or activate Polar.sh license
hoptrace-cli asn sync                                         # Sync offline IPtoASN v4 database
hoptrace-cli backup create                                    # Create WAL-safe SQLite backup
```

Add `--json` to commands for machine-readable output.
