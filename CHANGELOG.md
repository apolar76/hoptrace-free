# Changelog

All notable public changes to HopTrace are listed here. Format based on Keep a Changelog; versions follow SemVer.

## [1.5.4] - 2026-12-04
### Changed
- **Destination TCP Fallback Multi-Sample Probing:** Updated final TCP fallback probing to send 3 TCP handshake samples when primary traceroute does not reach the target, enabling end-to-end `Best/Avg/Worst`, `Jitter (MAD)`, `P50`, and sample loss metrics.
- **Single-Sample Jitter Clarity:** Updated Hop Details and Uplink Session Summary to display `- (1 sample)` when only 1 successful RTT sample is available.
- **Snapshot Trigger Labels & Filters:** Added `Periodic Trace` and `Auto Baseline` trigger filter options across Desktop History and `hoptrace-cli` TUI.

## [1.4.2] - 2026-12-03
### Changed
- **Per-Hop Historical Intelligence Modal:** Added dedicated modal dialog in Desktop GUI and full-screen Hop Intelligence view in `hoptrace-cli` TUI.
- **Watchlist Filter & Legacy Hop Stability:** Improved Watchlist UI stability during live updates and fixed legacy hop packet loss calculations.

## [1.4.0] - 2026-12-03
### Added
- **Per-Hop Historical Intelligence & Period Comparison (GUI, TUI & CLI)**
- **3-Tier Retention Lifecycle & Non-Destructive Downgrade Policy**
- **Periodic Background Hop Trace Scheduler**

## [1.2.6] - 2026-12-02
### Changed
- **Route Snapshot Drill-Down for Free Tier (24h Window):** Enabled Route Snapshot Drill-Down for Free tier users within the 24-hour history window.

## [1.2.4] - 2026-12-02
### Changed
- **Visual Route & MTR Single-Window Serpentine View:** Responsive serpentine multi-row SVG topology in Desktop GUI and wrapped path view in `hoptrace-cli` TUI.

## [1.2.2] - 2026-12-01
### Added
- **Real-Time Active ISP & ASN Detection** across Desktop GUI, TUI, and CLI.
- **Interactive 6-Tab Terminal UI (`hoptrace-cli`)** with zero GUI/X11/WebKit dependencies.

## [1.1.5] - 2026-11-30
### Added
- **Multi-WAN Detection & Multi-Sample Gateway Probing** (Single Uplink, Failover Ready, Equal-Cost Load Balancing).

## [1.0.0] - 2026-11-29
### Added
- **Master-Detail Workspace UI/UX**, **Built-in SHA-256 Verified Updater**, **System Tray**, and **Database Storage Maintenance**.
