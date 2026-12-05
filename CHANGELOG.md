# Changelog

All notable public changes to HopTrace are listed here. Format based on Keep a Changelog; versions follow SemVer.

## [2.0.0] - 2026-12-05
### Added
- **Layer-7 App & Backend Diagnostics (Pro & Corporate):**
  - Added HTTP/HTTPS phase timing engine (DNS, TCP Connect, TLS Handshake, Server Processing / TTFB, Content Transfer, same-host redirects up to 5 hops) and deterministic **ISP vs Backend** correlation.
  - Added **Interactive Browser Assessment** (isolated incognito WebviewWindow with Reload Page, Access Mode tag, same-origin iframe scanning, static-only capture warning, and sanitized `PerformanceResourceTiming` / `NavigationTiming` metadata with query strings stripped).
  - Added **Zero-Leak Host-Locked Credential Store** and **Ephemeral Mini Login Window** (zero IPC permissions) for SSO/MFA web apps.
  - Added **OS CPU/RAM Resource Guard** (85% safety threshold) and sequential Layer-7 background probe scheduler.
  - Added **App & Backend Diagnostics** pop-up modal with `uPlot` charts, SQLite rollups/comparison queries, and dual-audience evidence report export (`DD-MM-YYYY HH:MM:SS` local timestamps).

## [1.5.6] - 2026-12-05
### Changed
- **Free Tier Capability Alignment:**
  - Increased Free tier **Endpoint slots** and **Active continuous monitoring** from `1` to `3` (`All Active` scope included).
  - Set Free tier **Monitoring interval** minimum to **60 seconds** across Desktop GUI, CLI, and TUI.
  - Aligned Free tier with **7-day** Per-Hop Historical Intelligence, limited Period Comparison (`1h`, `24h`, `3d`), Parallel DNS comparison (1 custom DNS resolver), basic VPN/DNS audit, and basic Printable HTML / Save as PDF reports.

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
- **Route Snapshot Drill-Down for Free Tier** enabled within Free tier history window.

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
