# HopTrace

Local-first network and application latency diagnostics for Windows 10/11, Windows Server, and Linux (x64).

HopTrace helps remote workers, support engineers, sysadmins, and IT teams pinpoint where slowdowns happen: Wi-Fi or LAN links, NIC packet drops, Multi-WAN uplinks, active VPN tunnels, DNS resolvers, ISP routing hops, or slow web/ERP backends. Runs as a standard user with no Administrator/UAC prompts and no `root`/`sudo`.

![HopTrace Pro Walkthrough](assets/hero-demo.gif)

> **[Live Landing Page](https://apolar76.github.io/hoptrace-free/)** · **[Interactive 7-Slide Presentation Deck](https://apolar76.github.io/hoptrace-free/deck.html)**

## Download

Get the latest desktop installers and headless server binaries from the [Releases page](https://github.com/apolar76/hoptrace-free/releases/latest):

- **Windows 10 / 11 Desktop (x64):** `HopTrace_<version>_x64-setup.exe` (recommended) or `HopTrace_<version>_x64_en-US.msi`
- **Ubuntu / Debian / Linux Mint Desktop (x64):** `HopTrace_<version>_amd64.deb`
- **Universal Linux Desktop (x64):** `HopTrace_<version>_amd64.AppImage`
- **Fedora / RHEL / openSUSE Desktop (x64):** `HopTrace-<version>-1.x86_64.rpm`
- **Headless Linux Server CLI & TUI (x64, static musl, zero GUI dependencies):** `hoptrace-cli_<version>_amd64.deb`, `hoptrace-cli_<version>-1.x86_64.rpm`, or `hoptrace-cli_<version>_linux_amd64.tar.gz`
- **Headless Windows Server CLI & TUI (x64):** `hoptrace-cli_<version>_windows_x64.zip`

Every release includes `SHA256SUMS-windows.txt` and `SHA256SUMS-linux.txt` for checksum verification. The desktop app also includes a built-in updater with SHA-256 verification.

See the [User Guide](GUIDE.md) for a complete walkthrough of all tabs, diagnostics, and CLI/TUI commands.

### Security & Code Signing Notice

- **Windows SmartScreen:** Current Windows installers (`.exe` / `.msi`) are not yet signed with a paid EV Code Signing Certificate, so Windows SmartScreen may display an *"Unknown publisher"* warning on first launch. Click **More info** -> **Run anyway** only after verifying the file hash below.
- **Verify SHA-256 Checksum:**
  - **Windows (PowerShell):** `Get-FileHash .\HopTrace_<version>_x64-setup.exe -Algorithm SHA256` and compare with `SHA256SUMS-windows.txt`.
  - **Linux:** `sha256sum -c SHA256SUMS-linux.txt --ignore-missing`

## What HopTrace Diagnoses

- **Local Link, Multi-WAN & Active ISP:** Tracks Default Gateway latency, NIC RX/TX packet drops, Wi-Fi signal (RSSI in dBm and channel), Multi-WAN failover/load-balancing uplinks, and active upstream ISP/ASN changes in real time.
- **VPN & Split-DNS Audit:** Detects active VPN interfaces in read-only user space (`Full-Tunnel` vs `Split-Tunnel`), compares physical router RTT against VPN tunnel gateway RTT, and audits missing split-tunnel DNS routes, local subnet overlaps (such as `docker0`/VM bridges), and full-tunnel DNS leaks.
- **TCP Ping, Bufferbloat & Spike Root-Cause:** Measures TCP 3-way handshake latency, jitter, and loss on ports 80/443 (works even when ICMP is blocked). Correlates passive NIC throughput (Download/Upload Mbps) with gateway, VPN, and target RTT to distinguish bufferbloat, local Wi-Fi/router issues, VPN congestion, and upstream ISP spikes.
- **Visual Traceroute, Local ASN & Per-Hop History:** Runs multi-sample hybrid MTR traceroutes with offline SQLite IPtoASN lookup, serpentine visual topology, P50/P95 latency, MAD jitter, period-over-period comparison, and route-change alerts without false positives from rate-limited hops.
- **Parallel DNS Comparison:** Benchmarks your System/VPN DNS and custom resolvers in parallel against Cloudflare (`1.1.1.1`) and Google (`8.8.8.8`).
- **App & Backend Diagnostics (Layer-7, Pro & Corporate):** Breaks down HTTP timing (`DNS`, `TCP`, `TLS`, `TTFB / Server Wait`, `Download`) to separate network latency from slow application servers in both Desktop GUI and `hoptrace-cli` / TUI. Includes an Interactive Browser Assessment window (Desktop GUI only) to record real XHR/fetch/page timings behind login sessions without storing credentials in plain logs.
- **Headless Server CLI & TUI (`hoptrace-cli`):** Full interactive 7-tab Terminal UI over SSH plus scriptable non-interactive commands (`env`, `ping`, `dns`, `trace`, `audit`, `app-probe`, `monitor`, `export`) compiled as a static binary with zero desktop dependencies. Follows the same Free, Pro, and Corporate tiers (Layer-7 HTTP/API probes run in CLI/TUI; Interactive Browser Assessment requires the Desktop GUI).

## Editions (Free, Pro & Corporate)

- **Free:** Download directly from GitHub Releases and use immediately with no account required.
- **Pro (up to 2 devices):** Available for direct purchase via Polar.sh. Activated inside the app (`Settings & License` or `hoptrace-cli license activate`) with a 7-day offline grace period.
- **Corporate (5+ seats, on request):** Available on request for IT teams and branch offices needing multi-seat licenses, 365-day retention, preset JSON deployment, and Corporate Diagnostic Bundles. Support is provided via email on business days.

| Capability | Free | Pro (up to 2 devices) | Corporate (5+ seats, on request) |
| :--- | :--- | :--- | :--- |
| Active monitored destinations | Up to 3 (3 slots) | Up to 10 (unlimited slots) | Up to 25 (unlimited slots) |
| Minimum monitoring interval | 60 seconds | 1 second | 1 second |
| Custom target categories | Up to 2 | Up to 5 | Up to 10 |
| Local link, Multi-WAN & VPN detection | Included | Included | Included |
| Parallel DNS comparison | Included (1 custom DNS) | Included (10 custom DNS) | Included (10 custom DNS) |
| VPN & Split-DNS routing audit | Basic audit | Full audit & remediation | Full audit & remediation |
| History retention (Raw / 1m / 5m rollup) | 24h / 7d / 7d | 7d / 30d / 90d | 30d / 90d / 365d |
| Per-hop period comparison | 1h, 24h, 3d | Up to 30d | Up to 180d |
| Visual Route, ASN lookup & flapping alerts | Basic route & 7d drill-down | Full ASN, filters & route-change alerts | Full ASN, filters & route-change alerts |
| App & Backend Diagnostics (Layer-7 in Desktop & CLI/TUI; Browser Assessment Desktop GUI only) | Locked | Included | Included |
| System tray silent mode & desktop alerts | Manual minimize | Included | Included |
| Reports & team deployment | Basic Printable HTML/PDF | CSV, JSON & full HTML/PDF evidence reports | All Pro exports + Corporate Bundle & JSON presets |

## Headless CLI Quick Start (`hoptrace-cli`)

```bash
# Install on Debian / Ubuntu headless servers (zero GUI dependencies)
sudo dpkg -i hoptrace-cli_<version>_amd64.deb

# Launch the interactive 7-tab TUI dashboard over SSH
hoptrace-cli

# Or run non-interactive commands
hoptrace-cli env
hoptrace-cli ping 1.1.1.1 --port 443 --count 4
hoptrace-cli dns example.com
hoptrace-cli trace 1.1.1.1 --max-hops 20
hoptrace-cli audit
hoptrace-cli app-probe https://api.example.com --json
hoptrace-cli monitor --interval 10 --json
hoptrace-cli export --format json --hours 24 --output report.json
```

## Permissions & Privacy

- **Zero Admin / Zero Root:** Runs entirely in user space without Windows UAC/Administrator or Linux `root`/`sudo`.
- **Strict Read-Only Diagnostics:** Never modifies routing tables, DNS settings, firewall rules, registry keys, or VPN configurations, and never inspects packet payloads or VPN credentials.
- **Local-First Storage:** All diagnostic history stays in a local SQLite database with WAL-safe backup/restore. No user accounts and no background telemetry. Outbound traffic occurs only for targets you monitor, optional IPtoASN database sync, GitHub release update checks, and Polar.sh license verification when a paid key is used.
