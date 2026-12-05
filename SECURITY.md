# SECURITY.md: Security and Privacy Model

## Principles
Local-first. Standard-user execution (zero root/Administrator). Read-only network diagnostics. No telemetry. Transparent about every byte stored or sent.

## Data stored locally
Stored in a local SQLite database inside the per-user OS application data directory:
- **Diagnostic measurements:** UTC timestamps, user-configured targets, TCP connect RTT, jitter/loss stats, DNS lookup timings, local/VPN gateway RTTs, NIC drop counters, Wi-Fi RSSI/channel, hop/ASN snapshots, and (Pro/Corporate) Layer-7 HTTP phase timing summaries.
- **VPN diagnostic metadata:** Active status (`true`/`false`), virtual interface name/type (e.g. `wg0`, `tun0`, Wintun), and routing classification (`Full-Tunnel`, `Split-Tunnel via VPN`, `Split-Tunnel Bypass`). **HopTrace NEVER reads VPN credentials, private keys, config tokens, certificates, or user traffic payloads.**
- **License activation state (Pro/Corporate):** Polar.sh license tier, activation identifier, and last validation timestamp (for the 7-day offline grace period). Sensitive tokens are never written to logs or exported reports.
- **Optional ISP Profile:** ISP Name and Customer ID (user-entered, local-only, never logged, clearable anytime in Settings).

## Network requests the app makes
| Request | When | Data sent |
|---------|------|-----------|
| TCP 3-Way Handshake probes (port 80/443 or configured port) | Monitoring is running | Standard unprivileged TCP connect attempt to user-configured target |
| Local Gateway & VPN Tunnel Gateway probes | Monitoring is running | Standard unprivileged probe to the active local router and/or VPN tunnel gateway IP |
| Hop-by-hop Traceroute probes | Manual or scheduled path trace | TTL-limited user-space probe packets toward the validated target (traversing active VPN path if routed) |
| Comparative DNS queries | DNS diagnostic runs | Standard DNS `A`/`AAAA` queries for the target domain to System DNS, `8.8.8.8`, `1.1.1.1`, and optional custom resolvers |
| VPN & DNS Routing Audit | Manual audit or environment refresh | Standard unprivileged DNS `A` query (port 53) to configured OS DNS servers and unprivileged TCP liveness probe to active VPN gateway (if detected); OS routing table and DNS config inspection is strictly read-only and local |
| Active Egress ISP & ASN detection | Environment inspection & network switch | Plain HTTPS GET to `1.1.1.1/cdn-cgi/trace` (fallback `1.0.0.1/cdn-cgi/trace`) to read public egress IPv4; no device IDs, hostnames, or measurements sent |
| Built-in App Update check & download | Optional startup check (disableable in Settings) or user-triggered | Plain HTTPS GET to official GitHub Releases API and release asset URLs; verified with SHA-256 when `SHA256SUMS` is published |
| Layer-7 App & Backend HTTP/TLS probes *(Pro/Corporate)* | Manual test or sequential background monitoring | HTTP/HTTPS request strictly to the user-configured target URL (plus same-host redirects up to 5 hops). Optional auth headers/cookies are Host-Locked to the exact configured host, never forwarded on cross-host redirects, never written to SQLite/logs, and never included in exports. |
| Ephemeral Mini Login Window *(Pro/Corporate Desktop)* | User-triggered SSO/MFA login | Opens an isolated Tauri `WebviewWindow` (`app-auth-login`) with zero HopTrace IPC permissions; host-scoped cookies are extracted locally into RAM (or optional OS Keychain) and the window is immediately destroyed. |
| Interactive Browser Assessment *(Pro/Corporate Desktop)* | User-triggered interactive recording | Opens an isolated incognito Tauri `WebviewWindow` (`app-interactive-browser`, single active session, blocked if CPU/RAM >= 85%). User logs in manually; HopTrace reads only sanitized `PerformanceResourceTiming` / `NavigationTiming` metadata (query strings stripped) and NEVER reads passwords, cookies, tokens, headers, or page bodies. |

No other network requests are permitted.

## Security Guarantees
- **Zero Privilege Escalation:** Never prompts for UAC/Administrator on Windows or `sudo`/root on Linux.
- **Strict Input Validation:** Every URL, hostname, IP address, and port is validated and normalized before initiating sockets.
- **Parameterized SQL Only:** Uses parameterized queries everywhere; never interpolates user input into SQL.
- **Safe Exports & UI:** Strict Content Security Policy (CSP), no arbitrary shell execution, and XSS/formula-injection protections.
