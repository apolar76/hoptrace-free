# Changelog
All notable changes are listed here. Format based on Keep a Changelog; versions follow SemVer.

## [4.4.2] - 2026-12-24
### Fixed
- **ISP Report Export Feedback & Direct Disk Save (`index.html`, `src/styles.css`, `src/main.ts`, `src-tauri/src/export.rs`, `src-tauri/src/commands.rs`, `src-tauri/src/lib.rs`):** Fixed missing export notifications in Basic Mode's **Recent Events & ISP Report** drawer (and upgraded Advanced Mode export feedback) to show live generating status, exact saved file format/size/folder path in the OS Downloads directory (with safe same-second collision suffixes and Blob fallback), PDF print guidance for HTML reports, and direct **Open in Browser** / **Open File** and **Open Folder** actions validated strictly within the reports directory.

## [4.4.0] - 2026-12-20
### Added
- **Zen Pulse Command Center for Basic Mode (`index.html`, `src/styles.css`, `src/main.ts`):** Redesigned Basic Mode into a calm, single-screen Zen Pulse Command Center with a 1-click `Advanced View` button hiding all technical workbench controls, an integrated header target selector, an Ambient Pulse status centerpiece with plain-language verdicts, a 3-metric summary strip (`Speed`, `Reliability`, `Security`), a frameless Connection Path strip, and a bottom dock with slide-up drawers (`Live Graph`, `Security & DNS`, `History & ISP Report`, and `Wi-Fi & Link Details`) plus Settings back-navigation.

## [4.3.4] - 2026-12-18
### Added
- **Interactive Browser Auth vs Unauth Comparison Panel (`index.html`, `src/styles.css`, `src/main.ts`, `src-tauri/src/db/app_intelligence.rs`):** Added a full side-by-side comparison view with session metadata strip, 7-metric delta table (`Avg/P95 TTFB`, `FCP`, `DOM Content Loaded`, `Page Load Event`, `Slowest Request Total`, `Requests Recorded`), matched request URLs table, per-session top slowest requests view, comparability rationale, and hover phase-breakdown tooltips on `Total` duration columns.

### Fixed
- **App Intelligence P95 Server Wait (TTFB) Calculation (`src-tauri/src/db/app_intelligence.rs`):** Fixed `calculate_percentile_ms` calls passing `0.95` instead of `95.0` (which previously computed P0.95 instead of P95) and refreshed P95 on read for existing single-batch interactive browser runs.

## [4.3.2] - 2026-12-18
### Added
- **Live Recovery Detection & Route Snapshot Refresh Banner (`index.html`, `src/main.ts`):** Added `#trace-recovery-banner` with healthy-streak detection after spikes and a 1-click `Refresh Route Now` action (plus auto-refresh guard) when live probes recover from a degraded snapshot.

### Changed
- **Spike-Threshold-Aware Hop Bottleneck Analysis (`traceroute.rs`, `commands.rs`, `hoptrace-cli.rs`, `cli_tui.rs`, `src/main.ts`):** Propagated `spike_threshold_ms` into `analyze_hop_health` / `execute_hybrid_traceroute` so bottleneck detection scales dynamically with the user's configured spike threshold.
- **Responsive Visual Route SVG Sizing (`src/visual_trace.ts`, `src/main.ts`):** Measured inner canvas width excluding padding, applied `maxWidth` clamping, and wired `ResizeObserver` / tab-switch layout sync so the Visual Route topology fits cleanly on tab switch and window resize.

## [4.3.0] - 2026-12-13
### Added
- **Basic Mode UI/UX Polish (`index.html`, `src/main.ts`, `src/live_chart.ts`, `src/styles.css`):** Added quick Settings & License header button, verdict status icon, Basic Mode VPN/Link status chips, quick stats strip (`Speed (Ping)`, `Stability`, `Security`), relative time axis labels in `LiveLatencyChart` Basic Mode, inline `DNS Speed Check` card, and plain-language Basic vs Advanced Mode copy/controls.
- **1-Device Pre-Activated Pro Windows NSIS Build Mode (`Cargo.toml`, `build.rs`, `licensing/mod.rs`, `main.rs`, `updater.rs`, `tauri.bundled-pro.conf.json`, `nsis/bundled-license-hooks.nsh`, `.github/workflows/build.yml`):** Added isolated `bundled-license` Cargo feature with compile-time obfuscated key embedding, Polar Sandbox support scoped to `bundled-license`, `--installer-activate` / `--installer-deactivate` NSIS hooks that claim and release the 1-device slot on install/uninstall (with rollback on activation failure and Option B Free-tier fallback if unsealed/revoked), and a dedicated `build-windows-bundled-pro` GitHub Actions job.

## [4.2.0] - 2026-12-12
### Fixed
- **Clean Removed Targets & Reset History Rollup Cleanup (`src-tauri/src/db/mod.rs`):** Updated `purge_removed_targets_history()` and `reset_observation_history()` to also delete rows from the 1m and 5m latency/route rollup tables (`tcp_ping_rollups_1m`, `tcp_ping_rollups`, `route_hop_rollups_1m`, `route_hop_rollups_5m`) so removed targets no longer linger in the `Recorded Target` dropdown or historical charts.

## [4.1.0] - 2026-12-10
### Added
- **Captive Portal Detection & Diagnostic Guard (`captive_portal.rs`, `spike_analysis.rs`, `commands.rs`):** Active plain-HTTP connectivity probe (`generate_204` + Mozilla `success.txt` fallback, `redirect::Policy::none()`) working identically across Linux, Windows, and macOS (Wi-Fi and wired LAN/Ethernet), classifying `login_required` vs `authenticated` vs direct internet, skipping blocked Active ISP lookups when behind a portal wall, and preventing false-positive ISP/upstream outage classifications in `classify_spike` and the Verdict Banner.
- **Collision-Safe Persistent Captive Portal History (`schema.sql`, `db/mod.rs`):** Added `captive_portal_history` SQLite table keyed on hardware-backed network fingerprints (`gateway_mac` via unprivileged ARP lookup + `gateway_ip` + `ssid`/`bssid`, never bare `gateway_ip`), with 30-day TTL, 5-distinct-day auto-decay, and manual `Forget` reset.
- **Toolbar Captive Portal Status Bar & 1-Click Login (`index.html`, `src/styles.css`, `src/main.ts`):** Added a Swiss Technical Workbench status bar left of `Refresh Local & VPN Health` that stays hidden on direct internet / mobile tethering, surfaces `Captive Portal · Login Required` with an HSTS-safe `Open Login` browser launcher (plus debounced window-focus auto-recheck for Linux/macOS/Windows) and `Captive Portal · Authenticated` with optional `Forget` action.

## [4.0.4] - 2026-12-09
### Fixed
- **Free-Tier Watchlist Slot Enforcement (`src/main.ts`):** Enforced `max_endpoint_slots` and `max_active_targets` consistently via `getEntitledWatchlistTargets()` / `getEntitledActiveWatchlistTargets()` across `Trace All` batch tracing, `All Active` live monitoring, periodic and VPN-change auto-traces, live button counters, category filters, and export scope dropdowns so downgrading from Pro (with 5+ saved targets) to Free tier strictly caps visible and active/traced destinations at 3.

### Changed
- **Mission Control Theme with Calm Pill Tabs (`src/styles.css`) & Unified Live Tab Label (`index.html`, `src/main.ts`):** Applied the Mission Control palette and dense hairline layout while preserving Calm-style rounded pill tab buttons, and unified the live monitoring tab label to `Live Stability` across all modes and license tiers.

## [4.0.2] - 2026-12-08
### Fixed
- **VPN Gateway Liveness Probe & Dual-Audience Audit Clarity (`local_env.rs`, `vpn_dns_audit.rs`, `src/main.ts`):** Added unprivileged ICMP Echo probing (`IcmpSendEcho` on Windows, `ping` on Linux/macOS) before falling back to TCP ports `80/443/53` in `probe_gateway_with_method` / `probe_gateway_rtt` so VPN gateways that answer ICMP ping but silently drop direct TCP probes no longer trigger false-positive timeout warnings. Exposed `vpn_gateway_probe_method` / `physical_gateway_probe_method`, clarified Basic vs Advanced `unresponsive_vpn_gateway` messages across ICMP/TCP/UDP-53, and updated DNS probe error labels (`UDP/53 timed out` / `UDP/53 failed` with error details) in the UI.

## [4.0.1] - 2026-12-08
### Fixed
- **Wi-Fi Legacy PHY Detection False Positive (`wifi_inspection.rs`):** Replaced raw substring matching (`802.11a`/`802.11b`) in `build_wifi_insights` with exact standard token matching (`is_legacy_phy_standard`) so Wi-Fi 5 (`802.11ac`), Wi-Fi 6 (`802.11ax`), Wi-Fi 7 (`802.11be`), and WiGig (`802.11ad`) links are no longer falsely flagged with `Link speed constrained`.

## [4.0.0] - 2026-12-08
### Changed
- **UI/UX Redesign ("Calm & Clear" Design System):** Refactored the desktop presentation layer with Tailwind CSS v4 `@theme` tokens and calibrated WCAG AA Light & Dark themes, elevated Status Hero with prominent latency readout, distinct Basic Mode (plain-language labels like Home Router / Internet Provider and progressive disclosure) vs full-density Advanced Mode, technical term tooltips (`ASN`, `NIC drops`, `spike`, `pass-thru`), and responsive layout down to `720x540`.
- **Topology & uPlot Chart Synchronization:** Enlarged and vertically centered the Visual Route SVG canvas (`src/visual_trace.ts`), aligned `#vpn-change-banner` card styling, and refactored all 4 uPlot charts (`live_chart.ts`, `history_chart.ts`, `hop_history_chart.ts`, `app_history_chart.ts`) via `src/chart_theme.ts` to read computed CSS variables and redraw cleanly on theme/tab changes.

### Added
- **Command Palette (`Ctrl+K`):** Added keyboard-accessible quick action palette triggering existing controls and tab navigation without altering application flows.

### Fixed
- **Selected Hop Ring Clearance & Live Latency KPI Wrapping:** Adjusted SVG node selection ring offsets (`renderBasicSegmentFlow` and `renderVisualTraceroute`) so status tags, node labels, and animated flow lines never collide with the focus ring, and prevented `Best / Worst` unit wrapping in `Live Latency Graph`.

## [3.4.0] - 2026-12-08
### Changed
- **Complete HopTrace Rebrand Cleanup:** Replaced remaining `NetInsight` references in Tauri capabilities (`src-tauri/capabilities/default.json`, `src-tauri/gen/schemas/capabilities.json`) and removed legacy `netinsight` database migration path (`src-tauri/src/lib.rs`) and `NETINSIGHT_POLAR_*` environment variable fallbacks (`src-tauri/build.rs`, `src-tauri/src/licensing/mod.rs`).

## [3.2.0] - 2026-12-08
### Added
- **Wi-Fi Inspection Details (`oui_lookup.rs`, `wifi_inspection.rs`):** Unprivileged read-only Wi-Fi diagnostics for Windows (`wlanapi.dll` + cached `Win32_PnPSignedDriver` metadata) and Linux (`iw`, `nmcli`, `/sys/class/net`, `/proc/net/wireless`), including full 2.4 GHz / 5 GHz (UNII-1..4 + DFS detection for ch 52–144) / 6 GHz classification, RSSI benchmark tiers with proximity hints, negotiated Tx/Rx PHY rates & estimated TCP goodput, offline AP Vendor OUI lookup (with virtual/locally-administered BSSID detection), and an actionable Insight Engine (2.4 vs 5 GHz, DFS, low PHY rate, and legacy driver advisories).
- **Interactive Wi-Fi Inspection UI (`index.html`, `src/main.ts`, `src/styles.css`):** Clickable `WI-FI / LINK` readout trigger with bordered `Inspect ▾` chip plus a `Wi-Fi Details` rail button opening a full-width collapsible 3-card diagnostic panel with a 5-bar signal meter and `Recent Wi-Fi Transitions (24h)`.
- **Wi-Fi Transition Timeline & Vendor-Agnostic Evidence Correlation (`schema.sql`, `db/mod.rs`, `export.rs`, `live_chart.ts`, `history_chart.ts`):**
  - Added `wifi_events` SQLite table and `network_snapshots.wifi_details_json` migration to persist `CHANNEL_SHIFT`, `BAND_CHANGE`, `AP_ROAM`, `SIGNAL_DROP`, `WIFI_DISCONNECT`, `WIFI_RECONNECT`, and `UPLINK_SWITCH` transitions from both environment checks and Live Monitor ticks.
  - Added vendor-agnostic outage correlation (`±30s`), Wi-Fi environment snapshot, and a chronological `Unified Incident Timeline` across Printable HTML/PDF, JSON, CSV, and Corporate Bundle exports.
  - Added vertical dashed Wi-Fi transition markers with compact pill labels to both `LiveLatencyChart` and `HistoricalLatencyChart`, plus a `Wi-Fi Transitions (Live Session)` strip under the Live Monitor chart.

## [3.1.1] - 2026-12-07
### Fixed
- **VPN & DNS Audit Per-Interface Attribution & False-Positive Guard (`vpn_dns_audit.rs`):** Tracked `owner_interface` per DNS entry (via `resolvectl dns` on Linux when `systemd-resolved` stub is active and adapter `FriendlyName` on Windows), prevented non-VPN or reachable upstream private DNS servers (e.g. local/upstream router DNS on `wlan0`) from triggering false-positive `missing_split_tunnel_dns_route` warnings during split-tunnel VPN sessions, and updated finding summaries/evidence to report the actual DNS source instead of assuming the VPN pushed it.

## [3.1.0] - 2026-12-07
### Fixed
- **Dev Watcher Stability (`vite.config.ts`):** Expanded `server.watch.ignored` to ignore `**/graphify-out/**`, `**/.gemini/**`, `**/.agents/**`, `**/docs/**`, and `**/stitch-previews/**` so non-source tooling/doc writes no longer trigger full WebView reloads during `tauri dev`.

### Added
- **UI Mode, Live Scope & Live Monitor Auto-Resume Persistence:** Saved UI mode (`Basic` / `Advanced`), watchlist live scope (`Focused` / `All Active`), and active Live Monitor state in `localStorage` so WebView reloads or app restarts restore the user's selected view and automatically resume Live Monitor if it was running.

## [3.0.0] - 2026-12-07
### Changed
- **Total Refactoring Design (`Direction A: Swiss Technical Workbench`):**
  - Overhauled the HopTrace Desktop visual design system (`DESIGN.md`, crafted in Google Stitch project `REDESIGN TOTAL VISUAL HopTrace`) with WCAG AA verified **Light Mode** (`#f4f6f9` alabaster canvas, `#eaeef4` slate rail, `#ffffff` surfaces, `#1d4ed8` cobalt accent) as default alongside a calibrated **Nocturnal Dark Mode** (`#0d1117` canvas, `#131922` rail, `#18202c` surfaces, `#60a5fa` sky-cobalt accent).
  - Optimized above-the-fold vertical budget at `1024x720` and `1280x800`: compacted the sticky header (`44px`), refined the collapsible watchlist sidebar (`264px`/`280px`), aligned the Advanced Mode Target Command Strip onto a single horizontal row (`>= 1120px`), clamped the 5-column Hardware Readout Strip to a single line (`.readout-strip-clamped`), and collapsed the `Multi-WAN & Uplink` details panel by default so Visual Route & MTR and uPlot charts appear cleanly above the fold.
  - Polished UI controls and chart presentation: eliminated double `<select>` dropdown carets (`appearance: none` + `select.surface::picker-icon { display: none; }`) and `#interval-select` wrapping, removed the inconsistent `(Pro)` label from Free-tier `Export Printable HTML / PDF`, restructured `Settings & License` tier cards with scannable bulleted capability lists, and aligned all uPlot chart palettes (`live_chart.ts`, `history_chart.ts`, `hop_history_chart.ts`, `app_history_chart.ts`).
  - Synchronized Desktop GUI, `package.json`, `tauri.conf.json`, and `Cargo.toml` versions to `v3.0.0`.

### Added
- **Design System & Rollback Documentation:** Added `DESIGN.md`, `REDESIGN_INSTRUCTIONS.md`, and `ROLLBACK_PLAN.md` (with pre-redesign frontend snapshot workflow).

## [2.2.4] - 2026-12-07
### Added
- **Layer-7 App & Backend Diagnostics in Headless CLI & TUI (`hoptrace-cli`):**
  - Added `[7] App` tab to the interactive `hoptrace-cli` TUI (Pro & Corporate) showing HTTP stage breakdowns (`DNS`, `TCP`, `TLS`, `Server Wait / TTFB`, `Download`), network-vs-backend correlation verdicts, URL/method configuration modal (`[E]`), and SQLite App historical summaries (`[w]`).
  - Added the non-interactive `hoptrace-cli app-probe <url>` subcommand with `--method GET|HEAD`, `--timeout-ms`, `--bearer`, `--header`, and `--json` support.

### Changed
- **Version & Documentation Alignment (`v2.2.4`):** Synchronized Desktop and CLI/TUI versions to `v2.2.4`, and clarified across `README.md`, `GUIDE.md`, and landing pages that Layer-7 HTTP/API diagnostics run on both Desktop and headless CLI/TUI while Interactive Browser Assessment requires the Desktop GUI.

## [2.2.0] - 2026-12-06
### Fixed
- **Multi-Target VPN Change Detection in Route & Spike History:** Updated `pollVpnStateChange()` to enqueue `vpn_change` traces across all active watchlist targets when `All Active` scope is enabled (instead of only tracing the focused target), isolated VPN change cooldown from spike cooldown, upgraded queued periodic/auto jobs when a VPN change occurs, and added a single transient retry for VPN tunnel interface bring-up.

## [2.1.0] - 2026-12-06
### Changed
- **Reliable Secret Embedding in CI:** Added `cargo:rerun-if-env-changed` directives in `build.rs` for Polar.sh and license seal environment variables so cached CI builds always recompile when secrets change, plus debug-only runtime env fallback for local testing.

## [2.0.6] - 2026-12-06
### Changed
- **Release CI Secrets:** Forwarded `HOPTRACE_POLAR_ORG_ID`, `HOPTRACE_POLAR_PRO_BENEFIT_ID`, `HOPTRACE_POLAR_CORP_BENEFIT_ID`, and `HOPTRACE_LICENSE_SEAL_SECRET` from GitHub Actions Secrets into release builds.

## [2.0.4] - 2026-12-06
### Security
- **License Integrity & Key Protection:** Added HMAC-SHA256 license state sealing bound to the local device, sealed stored Polar.sh license keys in SQLite, enforced offline grace window and clock-rollback bounds, and locked Polar.sh sandbox/dev tier simulation out of release builds.
- **Test Fixture Cleanup:** Replaced internal domain examples in unit test fixtures with standard `example.com` hosts.

## [2.0.2] - 2026-12-05
### Changed
- **Release & Documentation Alignment:** Updated in-app updater and CI release publishing to target `apolar76/hoptrace-free`, added `GUIDE.md` and Windows SmartScreen / SHA-256 verification notes to `README.md`, and marked the Corporate tier as `On Request` in `README.md` and `Settings & License`.

## [1.5.6] - 2026-12-05
### Changed
- **Free Tier Capability Alignment:**
  - Increased Free tier **Endpoint slots** and **Active continuous monitoring** from `1` to `3` (`max_endpoint_slots = 3`, `max_active_targets = 3`, `allow_all_active_scope = true`), allowing Free users to add, edit, pause/resume, remove, and monitor up to 3 destinations simultaneously.
  - Set Free tier **Monitoring interval** minimum to **60 seconds** (`min_monitor_interval_ms = 60_000`) across Desktop GUI, backend preferences, CLI, and TUI.
  - Kept Free tier **Local Gateway monitoring** (Included), **Basic Health Dashboard**, **Basic Visual Route / MTR**, **7-day Per-hop historical**, **Limited Compare period** (`1h`, `24h`, `3d`), **Basic ASN Intelligence**, and **Basic Historical reports** (Printable HTML / Save as PDF).

## [1.5.2] - 2026-12-04
### Changed
- **Destination TCP Fallback Multi-Sample Probing:** Updated `probe_final_tcp_handshake_samples` in `traceroute.rs` to send 3 TCP handshake probes (instead of 1) when primary traceroute does not reach the target, enabling end-to-end `Best/Avg/Worst`, `Jitter (MAD)`, `P50`, and sample loss metrics on `Destination (TCP:...)` hops.
- **Single-Sample Jitter Clarity:** Updated Hop Details and Uplink Session Summary in the Desktop UI to show `- (1 sample)` when only 1 successful RTT sample is available, preventing misinterpretation of `-` as `0 ms` or a probe error.

## [1.4.4] - 2026-12-04
### Fixed
- **Snapshot Trigger Label & Filters (`Periodic` / `Auto`):** Fixed `formatTriggerLabel` in the Desktop UI and `format_trigger_summary` in report exports from falling back to `"Manual"` for `periodic` and `auto` route snapshots. Added `Periodic Trace` and `Auto Baseline` options to the Desktop History trigger filter, allowed `auto` in `query_route_history`, and included `periodic` / `auto` in the `hoptrace-cli` TUI `[g]` trigger filter cycle.

## [1.4.2] - 2026-12-03
### Changed
- **Per-Hop Historical Intelligence Pop-Up Modal (GUI):** Moved Per-Hop Historical Intelligence and Period Comparison into a dedicated modal dialog (`Inspect Hop History & Compare` button in Selected Hop Details or double-click on a route hop row, closable with `Close` or `Escape`) to prevent long vertical scrolling. Added structured GUI controls (`Selected Hop` dropdown, `Current Route Only` vs `All Historical Paths` table scope, and `Historical` / `Compare` mode toggle).
- **TUI Hop Intelligence Summary & Modal (`hoptrace-cli`):** Simplified the `[2] Trace` bottom panel into a compact 3-line summary strip and added an interactive full-screen **Hop Intelligence & Period Comparison** modal (`Enter` or `h`) featuring a clear Side-by-Side comparison table (`Metric | Current Period | Previous Period | Delta | Status`), trend bars, and `Current Route Only` hop comparison filtering.

### Fixed
- **Watchlist Filter Bar & Card Reflow Glitch:** Stopped periodic 2-second Live Monitor ticks from rebuilding Watchlist row DOM elements or resizing the filter bar when `Issues first` is toggled off; persisted `Issues first` state in `localStorage` and stabilized filter pill widths and summary height.
- **Legacy Hop Packet Loss Inference:** Fixed pre-v1.4.0 `route_hops` rows (which lack `sent_count` and `recv_count`) from defaulting to `sent_count = 3` (`66.7%` / `53.3%` bogus packet loss) when aggregating hop history or rollups.

## [1.4.0] - 2026-12-03
### Added
- **Per-Hop Historical Intelligence & Period Comparison (GUI, TUI & CLI):**
  - Added interactive **Per-Hop Historical Intelligence** panel in Desktop Visual Route, `hoptrace-cli` TUI `[2] Trace`, and `hoptrace-cli hop-history` / `hop-compare` commands.
  - Added consistent **MAD Jitter** (mean absolute difference of consecutive RTT samples), **P50 / P95 latency percentiles**, **sample transparency counters** (`Samples | Successful | Failed | Window` with low-sample indicator when `< 20`), and a clickable **Hop Comparison** table across all hops on the same target.
  - Added **Period Comparison** mode (`1h`, `24h`, `3d`, `7d`, `30d`, `90d`, `180d`) aligned with tier retention (`2 * period <= retention`) with side-by-side summary cards, aligned comparison chart, and metric delta table (Avg, P95, P50, Jitter, Loss, ASN changes, Samples).
- **3-Tier Retention Lifecycle & Non-Destructive Downgrade Policy:**
  - Implemented tiered SQLite rollups (`tcp_ping_rollups_1m`, `route_hop_rollups_1m`, `route_hop_rollups_5m`) covering raw samples (`24h` Free, `7d` Pro, `30d` Corporate), 1-minute aggregates (`7d` / `30d` / `90d`), and 5-minute aggregates, route snapshots, and spike/ASN events (`7d` Free / `90d` Pro / `365d` Corporate).
  - Enforced visibility gating on license downgrade without immediately purging older SQLite rows, allowing historical access to resume if re-upgraded within retention bounds.
- **Periodic Background Hop Trace:** Added configurable Periodic Hop Trace scheduler (`2m` / `5m` / `10m` / `15m`) during active Live Monitor in Desktop GUI and `hoptrace-cli` TUI.

### Fixed
- **Spike (ms) Threshold Persistence:** Persisted `spike_threshold_ms`, monitor interval, and periodic trace settings into SQLite `app_settings` (`get_monitor_preferences` / `save_monitor_preferences`) and `localStorage` so user-configured spike thresholds (such as `150 ms`) no longer revert to `100 ms`.
- **Snapshot Filters & Drill-Down Context:** Retained snapshot filtering (`query_route_history`) and environment snapshot correlation in `RouteRunDetail`.

## [1.2.6] - 2026-12-02
### Fixed
- **Parallel DNS Comparison Summary (GUI, TUI & CLI):** Updated `summarize_dns_comparison` so failed or timed-out custom DNS resolvers (and full built-in DNS outages) are explicitly reported in `heuristic_summary` instead of displaying `"Tested DNS resolvers responded within normal range."`. Added a `DNS Summary` panel showing `heuristic_summary` and `Fastest` resolver in `hoptrace-cli` TUI `[3] DNS`.

### Changed
- **Route Snapshot Drill-Down for Free Tier (24h Window):** Enabled `allow_route_drilldown` for Free tier across Desktop GUI and `hoptrace-cli` TUI, strictly scoped to the Free tier's 24-hour (`max_history_hours`) history window in `get_route_history`, `get_route_run_detail`, and TUI `[5] History`, while keeping ASN lookup and route flapping alerts Pro/Corporate-only.

## [1.2.5] - 2026-12-02
### Fixed
- **TUI Watchlist Synchronization (Trace, DNS & History):** Fixed `hoptrace-cli` TUI so switching Watchlist targets immediately syncs `[2] Trace` (Visual Route & hop table, with per-target live cache and SQLite last-snapshot fallback), `[3] DNS`, and `[5] History` (target-scoped Route Snapshots, Anomaly Findings, and `Enter` Route Snapshot Drill-Down). Preserved Watchlist selection across live `MonitorTick` re-sorting and updated the snapshot selector hint to `[ / ] Select`.

## [1.2.4] - 2026-12-02
### Changed
- **Visual Route & MTR Single-Window Serpentine View (GUI, TUI & CLI):** Redesigned the Desktop **Visual Route & MTR** SVG topology into a responsive serpentine multi-row flow (4–6 hops per row with smooth U-turn connectors and scaled `100%` width) so routes with many hops fit inside a single window view without horizontal scrolling. Added a compact wrapped `Visual Route` flow strip above the hop table in `hoptrace-cli` TUI and a wrapped `Path:` summary in `hoptrace-cli trace`.

### Fixed
- **Control Bar & `Run Visual Trace` Button Clipping:** Fixed the Advanced mode target control bar layout so `Run Visual Trace` and `Start Live` use `min-h-[44px]` with `whitespace-nowrap` in a dedicated action row, preventing multi-line text clipping on `Run Visual Trace` and restoring full width for `Focused Destination` and `Port` (`443`).

## [1.2.2] - 2026-12-01
### Added
- **Real-Time Active ISP & ASN Detection (Desktop, TUI & CLI):** Added live detection of the currently active upstream ISP and ASN in `<ISP Name> (AS<number>)` format across the Desktop Local Environment strip, `hoptrace-cli` TUI header & `[1] Overview` tab, and `hoptrace-cli env` / `monitor`. Automatically detects real-time ISP switches (such as switching to mobile tethering or another Wi-Fi hotspot) with instant local routing/socket fingerprint invalidation, a `Changed` indicator showing the previous ISP, and automatic route refresh prompts.
- **Interactive Polar.sh Environment & Organization Config in `hoptrace-cli`:** Upgraded the TUI license modal (`[Shift+L]` / `[Shift+P]`) to a multi-field form matching the Desktop app with `Production (api.polar.sh)` / `Sandbox (sandbox-api.polar.sh)` selector, `Organization ID`, `License Key`, `Device Label`, and optional `Pro` / `Corporate Benefit ID` fields, plus inline `--env` and `--org` flags on `hoptrace-cli license activate`.
- **Full Desktop Feature Parity in Headless TUI & CLI (Phases 1-3):**
  - **Polar.sh Licensing & Tier Gating:** Added `[6] Settings & License` tab in TUI (`Shift+L` activate, `Shift+V` re-validate, `Shift+K` deactivate) and `hoptrace-cli license` commands (`status`, `activate`, `validate`, `deactivate`, `polar-config`) with Free/Pro/Corporate tier enforcement and 7-day offline grace.
  - **Multi-WAN, Spike Analysis & Auto-Trace:** Added Multi-WAN uplink table and explicit `min/avg/max ms` sparkline scale in `[1] Overview`, automatic `classify_spike()` persistence in both TUI and `monitor`, and automatic spike traceroutes with 60s per-target cooldown.
  - **Trace All, TCP Compare & Custom DNS:** Added `Shift+T` (Trace All), `c` (UDP vs TCP compare toggle), `Shift+D` / `hoptrace-cli custom-dns` management, and `Shift+S` / `hoptrace-cli asn sync` for full offline IPtoASN IPv4 dataset sync.
  - **Route & Spike History + Drill-Down:** Added `[5] History` tab with time window cycling (`w`), anomaly findings list, and `Enter` Hop-by-Hop Snapshot Drill-Down (`Previous` vs `Current` IP/ASN & RTT) for Pro/Corporate tiers.
  - **Watchlist Filters, Multi-Format Exports & Storage Maintenance:** Added Issues-first sorting, filter (`f`), search (`/`), pause/resume per target (`p`), interactive Export menu (`e`: HTML, CSV, JSON, Corporate Bundle), Corporate watchlist preset JSON (`hoptrace-cli preset`), ISP profile & plan speed (`Shift+I` / `hoptrace-cli isp`), and SQLite online backup/restore/compact (`Shift+B`/`Shift+C` / `hoptrace-cli backup`).

### Fixed
- Fixed misleading red `33% loss` labels on healthy hops (such as local gateways with 1-of-3 TTL probe drops) in the **Visual Route & MTR** SVG and table by aligning colors with hop health status, showing fractional `1/3 no reply` counts, adding zero-extra-packet Gateway TCP cross-check and 5-trace drop history in the hop inspector, displaying rolling gateway loss on the Local Gateway card during Live Monitor, and clarifying isolated probe drops in the verdict banner and legend.
- Fixed non-physical Linux Wi-Fi RSSI readings (such as `-256 dBm` when a driver does not report signal strength) by rejecting values outside `-120..-1 dBm`, and cleaned lowercase registry handles (such as `telkomnet-as-ap - `) from Active ISP display names.
- Redesigned the `hoptrace-cli` TUI `[1] Overview` tab to replace the unscaled solid sparkline block with a Y-axis-scaled millisecond latency chart (`0..N ms` scale, healthy/spike/failed legend, and non-fusing sample columns), a side-by-side `Recent Probes (UTC)` table with decimal RTTs, and an `Active ISP & Local Link` summary card.
- Fixed stale destination details in the **Visual Route & MTR** inspector box (`#hop-inspector`) when switching between Basic and Advanced modes or selecting another Watchlist destination, added explicit target host context and keyboard row selection (`Tab`, `Enter`, `Space`) to the MTR hop table, cleared stale verdict/table state when focusing an untraced destination, and prevented in-flight traceroutes from overwriting the screen after focus moves to another target.
- Updated the Desktop UI top header version badge from `v1.0` to `v1.2`.

## [1.2.1] - 2026-12-01
### Added
- **Interactive Terminal UI (TUI) for `hoptrace-cli`:** Running `hoptrace-cli` directly in a terminal (or `hoptrace-cli tui`) now launches an interactive dashboard built with `ratatui` and `crossterm`, with zero GUI/X11/WebKit dependencies.
- **TUI Dashboard Views & Controls:** Displays live local environment health (Gateway RTT, VPN mode, NIC RX/TX drops, Download/Upload Mbps), a navigable Watchlist sidebar (`↑`/`↓`), real-time latency sparklines (`Overview`), on-demand `Trace & ASN` (`t`), `DNS Compare` (`d`), `VPN & DNS Audit` (`u`), watchlist add/remove modals (`a`/`x`), pause/resume (`Space`), JSON report export (`e`), and clean terminal restoration on exit (`q`/`Esc`/`Ctrl+C`).

## [1.2.0] - 2026-12-01
### Added
- **Headless Server CLI (`hoptrace-cli`):** Added a standalone command-line binary built with `--no-default-features` and zero desktop/GUI library dependencies (no WebKitGTK, GTK, AppIndicator, X11, or Wayland). Runs cleanly on headless Ubuntu 22/24, Debian, RHEL, containers, and Windows Server.
- **Full CLI Diagnostic Suite:** Supports `env` (local gateway, NIC drops, Multi-WAN, VPN), `ping` (TCP 3-way handshake), `dns` (parallel resolver comparison), `trace` (hybrid traceroute with local SQLite ASN lookup), `audit` (read-only VPN & Split-DNS audit), `monitor` (continuous watchlist polling with graceful `Ctrl+C`/`SIGTERM` shutdown and NDJSON streaming), `watchlist` management, and `export` (CSV, JSON, HTML).
- **Zero-GUI Server Packages in CI:** GitHub Actions now builds and publishes `hoptrace-cli_<version>_amd64.deb` (`Depends: libc6` only), `hoptrace-cli_<version>_linux_amd64.tar.gz`, and `hoptrace-cli_<version>_windows_x64.zip` alongside the desktop installers, with an automated `ldd` check verifying zero GUI linkage.

## [1.1.6] - 2026-12-01
### Fixed
- Load `wlanapi.dll` dynamically at runtime via `LoadLibraryExW` on Windows so `hoptrace.exe` launches cleanly on Windows Server without the Wireless LAN Service feature installed.

## [1.1.5] - 2026-11-30
### Added
- **Multi-WAN Detection & Multi-Sample Gateway Probing:** Added zero-admin detection of all active physical default routes on Linux and Windows. Probes all detected uplinks in parallel with multi-sample gateway latency, jitter, and loss measurements.
- **Load Balancing & Failover Awareness:** Added deterministic classification of OS routing topology, distinguishing Single Uplink, Failover Ready (primary and standby uplinks), and Equal-Cost Load Balancing (multiple physical default routes sharing lowest metric). Includes automatic detection of primary uplink failover or switchover events with clear observation notes.
- **Uplink Comparison Interface (Basic vs Advanced Mode):** Added a dedicated Multi-WAN & Uplink Comparison panel in Local Health. Basic Mode (Free tier) displays clean cards summarizing interface health, role, and gateway responsiveness. Advanced Mode (Pro and Corporate tiers) unlocks a comprehensive side-by-side comparison table featuring gateway Avg/Min-Max RTT, gateway jitter, probe loss %, adapter health, and live target session metrics recorded during active primary routing.

## [1.0.0] - 2026-11-29
### Added
- **Master-Detail Workspace UI/UX Refactor:** Reorganized HopTrace into a clean two-pane workspace with a collapsible **Compact Watchlist Sidebar** on the left (built to scale smoothly to 25+ destinations with live search, `All` / `Issues` status filter, `Issues first` auto-sorting, and a real-time health summary strip) and a focused diagnostic canvas on the right so Verdict, Local Environment, and Diagnostic Tabs stay visible without vertical scrolling.
- **Smart Automated Visual Tracing for Multi-Target Watchlists:** Added a gentle background trace queue (`concurrency = 2`) with a 1-click **Trace All** button, live progress bar with cancel (`Stop`), automatic baseline tracing of uncached active destinations when starting Live Monitor in `All Active` mode, and per-target spike/outage auto-tracing across the entire Watchlist (with a 60-second per-target cooldown). Each watchlist row displays live trace readiness (`Route ready` / `Tracing...`) and timestamps on the Visual Route view.
- **High-Contrast Sapphire Focus & Button Palette (Light & Dark Mode):** Introduced a calm, high-contrast Sapphire Cobalt focus palette (`--focus-accent`, `--focus-surface`, `--focus-border`, `--focus-text`) for the selected Watchlist destination, active tabs, and primary action buttons, paired with sharper secondary button borders and `tabular-nums` alignment across Light and Dark modes.
- **Built-in Application Updater (1-Click Update & SHA-256 Verification):** Added an in-app updater (`src-tauri/src/updater.rs`) that checks official GitHub Releases over HTTPS, displays a header update button when a newer version is published, provides an **Application Updates** card in `Settings & License` with release notes, live download progress bar, pure-Rust FIPS 180-4 SHA-256 verification, platform-smart installation (Windows NSIS/MSI, Linux AppImage in-place replace, Linux `.deb`/`.rpm` installer handoff), and a toggle to disable startup checks on air-gapped corporate machines.
- **Database Storage Maintenance, 5-Minute Rollups & Safe Local/NAS Backup/Restore (Fase A):** Added 5-minute ping downsampling (`tcp_ping_rollups`), fixed `outages` expiration purging, added configurable Raw Retention (1-30d), Summary Retention (7-365d), and Storage Cap (100-5000 MB) with WAL checkpointing and `VACUUM` optimization in `Settings & License`. Added WAL-safe SQLite Online Backup & Restore with user-configurable **Backup Folder Path** (local or mounted NAS/SMB staged locally first for lock safety), **Open Folder** button, **Keep Last N Backups** auto-pruning, per-backup **Delete** confirmation, optional **Skip IPtoASN cache** slim backups, automatic `pre-restore` rollback snapshots, device license preservation, lightweight **Full Config JSON Export/Import**, and refreshed **Free / Pro / Corporate** tier summary cards matching exact entitlements.

## [0.1.1] - 2026-11-28
### Added
- **Feature 4C Enhancements - Probed Destinations, ASN Route Diff & Correlated Analysis:** Added explicit probed destination summaries across **HTML**, **JSON**, and **CSV** reports (with watchlist labels and per-destination metrics), removed duplicate per-finding caveats in favor of a single root/footer caveat, added color-highlighted **ASN Route Change Hop Diff** (`Previous` vs `Current` IP/ASN & `RTT Diff`) sections to HTML and JSON exports, synchronized export time windows across ping/route/DNS/findings with explicit Target & Window selectors inside the Export card, linked **Spike & Outage Findings** directly to **Route Snapshot History** (`findings.route_run_id` + nearest-snapshot fallback), and connected the **Historical Latency Graph** (`uPlot`) with vertical Snapshot Markers, interactive Legend, `Snapshot Markers` toggle, `30d`/`90d` range options, and pinned snapshot callouts.
- **Tier-Scoped Watchlist & Custom Categories:** Refined active destination limits (**Free = 1**, **Pro = 10**, **Corporate = 25**), expanded Free tier historical window to **8h**, added **Preset + Custom Category** support in the Watchlist (`Free = 2`, `Pro = 5`, `Corporate = 10` custom categories enforced in Rust), unified `Run Visual Trace` button copy across the UI, fixed `uPlot` Light/Dark mode pin alignment and dark-mode drag-to-zoom visibility, and generated desktop bundle icons (`icon.ico`, `icon.icns`, PNG sizes) for Windows and Linux builds.
- **Feature 4C - 1-Click Evidence Reports & Corporate Tools:** Added Pro/Corporate 1-click exports in the `Route & Spike History` tab for **CSV** (with spreadsheet formula-injection escaping), **JSON**, and **Printable HTML / PDF** (XSS-escaped, including optional local ISP Name & Customer ID and honest-language caveats) behind an explicit pre-export privacy notice. Added Corporate-only **Corporate Diagnostic Bundle** export (host/OS, NIC + VPN adapter specs, gateway profile, watchlist, logs, and anomaly findings) and **Watchlist Target Preset JSON Import/Export**.
- **Feature 4B - System Tray & Desktop Anomaly Alerts:** Added a native Tauri v2 System Tray icon with `Show / Hide HopTrace`, `Quit HopTrace`, left-click window restore, live tooltip status updates, and optional minimize-to-tray on window close so Live Monitor continues running silently in the background. Added Pro/Corporate desktop anomaly alerts for latency spikes, connection failures/outages, and ASN route changes with configurable cooldown deduplication and a `Send Test Alert` button in `Settings & License`.
- **Feature 4A - Polar.sh Licensing, Tier Gating & Settings UI:** Added the Rust Polar.sh Customer Portal License Gate (`activate`, `validate`, `deactivate`) with a 7-day offline grace period, SQLite `license_state` persistence, and strict backend + UI tier enforcement across Free, Pro, and Corporate plans (1 active target & 1h history on Free; VPN & DNS Audit, Parallel DNS Comparison, IPtoASN lookup, Route Snapshot Drill-Down, and parallel multi-target watchlist unlocked in Pro/Corporate). Added a new `Settings & License` tab with license activation, Polar.sh Product Config (Production & Sandbox), local-only ISP Name / Customer ID profile management, and a debug-build-only Developer Tier Tester.
- **Feature 3 - Multi-Destination Watchlist:** Added a SQLite-backed **Destination Watchlist** strip persisted in the `targets` table so users can add, pause/resume, and remove multiple destinations (ERP portal, internal VPN hosts, domestic and international references) with automatic starter targets on first launch. Added parallel `tokio` multi-target live probing (`run_watchlist_monitor_tick`) that shares a single NIC throughput and gateway RTT reading per cycle while resolving per-target split-tunnel VPN routing modes independently. Each watchlist card displays live RTT, Loss %, VPN routing mode, and status (`Healthy`, `Spike`, `Timeout`, `Error`, `Paused`, `Ready`), and clicking any destination immediately focuses its `uPlot` live latency chart, spike callout, and cached Visual Traceroute.
- **Feature 2 - Bufferbloat Detection, Spike Root-Cause & SQLite Historical Graph:** Added passive real-time NIC throughput calculation (`Download / Upload Mbps` from `/proc/net/dev` on Linux and `GetIfEntry2` on Windows with zero extra network load) and parallel local/VPN gateway RTT probing on each live monitor tick. Added deterministic, honest-language spike root-cause classification (`Bufferbloat / High Bandwidth Load`, `Local Wi-Fi / Router Issue`, `VPN Tunnel Congestion`, and `Upstream ISP / Target Congestion or Route Change`) persisted to SQLite `findings`. Added a SQLite-backed Historical Latency Graph (`uPlot`) with target selector and `1h` / `24h` / `7d` time windows, enriched the `Route & Spike History` table with Trigger (`Spike` peak RTT vs `Manual` vs `VPN Changed`), Traffic Load (`Mbps`), ASN Route Status, and Detected Cause, made every row clickable for hop-by-hop `Previous -> Current` snapshot drill-down, and separated public ASN route-change detection from transient non-ASN transit hop visibility (`*` vs raw IP) to eliminate false-positive route-flapping alerts.
- **Feature 1 - Generic VPN & DNS Routing Misconfiguration Audit:** Added a read-only, vendor-agnostic VPN and DNS routing audit (`run_vpn_dns_audit`) covering FortiGate, OpenVPN, WireGuard, Cisco AnyConnect, GlobalProtect, Tailscale, Cloudflare WARP, and IPsec/PPP. It inspects configured OS DNS servers against the active IPv4 routing table to detect Missing Split-Tunnel DNS Routes, Local Subnet Overlap / Virtual Bridge Collisions (such as `docker0` or overlapping LANs), Full-Tunnel DNS Leaks, and Unresponsive / Zombie VPN Gateways, persists findings in SQLite, surfaces an automatic alert banner on the dashboard when issues are observed, provides tailored Basic (plain-language next steps) and Advanced (exact prefix evidence, DNS route table, and admin remediation steps) views in the `VPN & DNS Audit` tab, and includes lightweight zero-packet automatic VPN state-change detection with a `Re-run Trace Now` banner above Visual Route.
- **Dark Mode Form Control Readability:** Fixed native `<select>` and `<input type="number">` rendering in Dark Mode on Linux WebKitGTK by setting `color-scheme` per theme and styling dropdowns with theme-matched backgrounds, text colors, and chevron icons.
- **Basic vs Advanced Interface Mode & Rate-Limited Hop Clarity:** Added a `[Basic | Advanced]` mode switcher (all features unlocked during development). Basic mode condenses routes into 4-5 plain-language segments (Device, Local Router, VPN Tunnel when active, ISP Network, Destination) without alarming on stealth/rate-limited intermediate routers; Advanced mode retains full per-hop MTR, TCP compare, DNS comparison, and route history while replacing false red loss labels on rate-limited hops with calm amber `probe limited (safe)` indicators.
- **Visual Traceroute Topology, Multi-Sample MTR & Live `uPlot` Dashboard:** Upgraded Module 4 to multi-sample per-hop probing (Best/Avg/Worst/Loss %/Jitter) with automated Bottleneck vs Probe-Deprioritization classification, built an interactive dynamic SVG Visual Traceroute (with packet-flow speed scaled to RTT, stealth `*` pass-through visualization, and Pause Flow control), added a live `uPlot` latency chart with Auto-Trace on Latency Spike, Route History tab, and Light/Dark theme toggle.
- **Full IPtoASN Database Sync & Clearer Hop Labels:** Added 1-click local SQLite sync for the full public-domain IPtoASN IPv4 dataset (`ip2asn-v4.tsv.gz`, O(log N) B-tree lookup with strict size caps and atomic rollback), distinguished `Local / Private IP (No ASN)` from uncached public IPs, and labeled TCP-verified final hops as `Dest`.
- **Module 4 - Hybrid Traceroute, VPN Path Route, Local ASN Lookup & Route Flapping:** Implemented zero-admin wave-parallel Hybrid Traceroute (Linux UDP/TCP `IP_RECVERR` + Windows `IcmpSendEcho` + TCP final-hop verification), local SQLite IP-to-ASN cache (`asn_cache` with IPtoASN TSV parser and offline starter seed), VPN-context-separated Route Signatures with Route Flapping alerts, and an interactive traceroute table in the diagnostic shell.
- **Module 3 - DNS Comparative Diagnostics:** Implemented pure user-space RFC 1035 UDP/TCP parallel DNS benchmarking comparing System/Local/VPN DNS against Cloudflare (`1.1.1.1`) and Google (`8.8.8.8`), SQLite persistence in `dns_check_logs`, observation-based heuristics, and interactive UI testing card.
- **Stage 1 Foundation (Tauri v2 + Rust + SQLite + Tailwind CSS):** Created the cross-platform Tauri v2 project skeleton, complete local SQLite schema (TCP ping logs, VPN tunnel snapshots, traceroute hops, local ASN cache, route signatures, and Polar.sh license state), Module 1 (Default Gateway scope, NIC RX/TX drops, Wi-Fi RSSI, read-only user-space VPN detection & VPN gateway probe), Module 2 (unprivileged TCP 3-way handshake ping with jitter/loss stats), and an interactive Stage 1 diagnostic shell.
- **VPN Diagnostics Specification (Free, Pro & Corporate):** Added automatic user-space VPN detection (`Full-Tunnel` vs `Split-Tunnel`), VPN tunnel gateway quality monitoring (latency, jitter, packet loss), and VPN path route tracing starting from the Free tier, plus VPN On/Off historical comparison and corporate VPN adapter audit reporting in paid tiers.
- Initial project documentation: `CLAUDE.md`, `SPEC.md`, `SECURITY.md`, `README.md`, and `DECISIONS.md`.

### Changed
- **Architecture & Tech Stack Unified:** Adopted **Tauri v2 + Rust + SQLite + Tailwind CSS + uPlot** across all project specifications (`SPEC.md`, `DECISIONS.md`, `CLAUDE.md`, `SECURITY.md`, `README.md`) with Polar.sh 3-tier licensing (Free, Pro, Corporate) and zero-admin user-space execution.
