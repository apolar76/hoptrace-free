# HopTrace (Free Tier)

> **See where your connection actually slows down — Wi-Fi, router, VPN, DNS, or ISP — without admin rights, bloat, or cloud telemetry.**

**HopTrace** is a lightweight, local-first network diagnostic utility for **Windows 10/11 (x64)**, **Windows Server**, and **Linux (x64)** — available both as a **Desktop App** (Tauri v2 + Rust) and a **Headless Server CLI / Terminal UI (`hoptrace-cli`)** with zero GUI dependencies.

---

## Real-World Problems HopTrace Solves

### 1. "Internet di Rumah Terasa Lemot Saat Video Call / Gaming — Salah Wi-Fi, Router, atau ISP?"
- **Gejala:** Ping ke server tiba-tiba melonjak saat ada anggota keluarga yang download atau streaming, atau koneksi terasa putus-nyambung di kamar tertentu.
- **Solusi HopTrace:**
  - Memantau **Wi-Fi RSSI (dBm) & channel** serta **NIC RX/TX packet drops** secara real-time.
  - Mengukur **Default Gateway RTT & jitter** vs **Target TCP RTT** secara bersamaan.
  - Mendeteksi **Bufferbloat** (lonjakan latensi saat bandwidth penuh) dan membedakan secara akurat apakah masalah berasal dari **Wi-Fi/Router lokal**, **VPN**, atau **jalur ISP**.

### 2. "Koneksi Kantor / WFH Pakai VPN Tiba-Tiba Lemot atau Tidak Bisa Akses Portal Internal"
- **Gejala:** Saat VPN kantor aktif, akses ke ERP/portal internal terasa lambat, DNS tidak resolve, atau traffic malah bocor ke DNS publik.
- **Solusi HopTrace:**
  - Mendeteksi VPN secara otomatis dalam mode **read-only user-space** (`Full-Tunnel` vs `Split-Tunnel via VPN` vs `Split-Tunnel Bypass`) untuk WireGuard, OpenVPN, FortiClient, Cisco AnyConnect, Tailscale, Cloudflare WARP, dan IKEv2.
  - Mengukur kualitas **VPN Tunnel Gateway** (RTT, jitter, packet loss) secara terpisah dari router fisik lokal — tanpa mengurangi kuota target Free-tier.
  - Memisahkan baseline **Route Signature** saat VPN On dan VPN Off agar tidak memicu alarm palsu.

### 3. "Ping ICMP Diblokir Firewall, Tapi Aplikasi Web / ERP Tetap Lambat"
- **Gejala:** Perintah `ping` biasa selalu *Request Timed Out* karena server/load balancer memblokir ICMP.
- **Solusi HopTrace:**
  - Menggunakan **TCP 3-Way Handshake Probing** (port `443`, `80`, atau port custom) yang menembus firewall standar layaknya koneksi browser/aplikasi sungguhan.
  - Menampilkan grafik real-time (`uPlot`) lengkap dengan **Min / Avg / Max**, **Jitter (MAD)**, **Packet Loss %**, dan deteksi **Outage**.

### 4. "Server Linux Headless / Kantor Cabang Bermasalah Saat Diakses via SSH"
- **Gejala:** Tidak ada tampilan desktop (X11/Wayland) di server, tapi butuh memantau kestabilan koneksi dan jalur hop ke upstream.
- **Solusi HopTrace:**
  - `hoptrace-cli` berjalan sebagai binary statis tanpa dependensi GUI, lengkap dengan **6-tab Interactive Terminal UI (TUI)** langsung di sesi SSH maupun mode CLI (`env`, `ping`, `trace`, `monitor`, dll.).

---

## Complete Feature Summary

### Core Diagnostics (Tersedia di Free Tier)
- **Local Environment & Hardware Health:**
  - Deteksi **Default Gateway** (Private NAT vs Direct Public IP) dan **Multi-WAN** (Single Uplink, Failover Ready, Equal-Cost Load Balancing).
  - Pembacaan **NIC RX/TX packet drops**, error counters, dan link speed tanpa hak Administrator/`root`.
  - Monitoring **Wi-Fi Signal Strength (RSSI dBm)** dan channel/frekuensi dengan fallback aman pada koneksi Ethernet.
  - Deteksi **Active Upstream ISP & ASN** secara real-time, termasuk notifikasi saat terjadi perpindahan ISP (misalnya pindah ke tethering/hotspot).
- **Read-Only VPN Detection & Tunnel Quality:**
  - Deteksi interface VPN aktif (`tun*`, `tap*`, `wg*`, `tailscale*`, Wintun, OpenVPN, FortiClient, AnyConnect, Cloudflare WARP, IKEv2).
  - Pengukuran **VPN Tunnel Gateway RTT** paralel bersama Local Gateway (tidak memakan slot target Free-tier).
- **TCP 3-Way Handshake Ping & Live Chart:**
  - Input fleksibel: URL (`https://...`), FQDN, atau IPv4/IPv6 dengan port dan interval yang dapat dikonfigurasi (min 1 detik).
  - Grafik real-time (`uPlot`) dengan statistik **Min / Avg / Max**, **Jitter (MAD)**, **P50 / P95**, **Loss %**, dan pencatatan **Outage**.
  - Mendukung mode **Basic** (ringkasan bahasa sederhana) dan **Advanced** (detail metrik per-hop).
- **Visual Route & Hybrid Traceroute (MTR):**
  - Tampilan topologi **Visual Route** (serpentine multi-row di Desktop, flow strip di TUI) dengan klasifikasi hop (`Private`, `CGNAT`, `Public`, `Dest`, `probe limited (safe)`).
  - Membedakan router yang hanya membatasi balasan ICMP (*probe deprioritization*) dari bottleneck jaringan yang sebenarnya.
  - **Route Snapshot Drill-Down** (Free tier mencakup riwayat hingga **24 jam** / **8 jam** live window & retensi **7 hari** SQLite lokal).
- **Deterministic Honest-Language Heuristics:**
  - Klasifikasi penyebab lonjakan latensi (**Bufferbloat**, **Local Wi-Fi/Router**, **VPN Tunnel Congestion**, atau **Upstream ISP/Target**) berbasis bukti terukur — tanpa klaim spekulatif.
- **Headless Server CLI & TUI (`hoptrace-cli`):**
  - Dashboard TUI interaktif 6-tab di terminal dan subcommand CLI non-interaktif untuk skrip/monitoring server.
- **Built-in Safe Updater:**
  - Pengecekan rilis resmi GitHub via HTTPS dengan verifikasi **SHA-256** (dapat dinonaktifkan untuk jaringan air-gapped).

### Fitur Tambahan di Pro & Corporate Tier
- **Watchlist Multi-Target & Kategori Custom:** Pantau hingga **10 target** (Pro) atau **25 target** (Corporate) secara paralel (Free: 1 target aktif, 2 kategori custom).
- **Parallel DNS Comparison & VPN/DNS Routing Audit:** Benchmark DNS Sistem/VPN vs `1.1.1.1` dan `8.8.8.8`, serta audit *Split-Tunnel DNS*, *Subnet Overlap* (`docker0`/LAN), *DNS Leak*, dan *Zombie VPN Gateway*.
- **Full IPtoASN Lookup & Route Flapping Alerts:** Sinkronisasi database IPtoASN offline di SQLite dan deteksi perubahan rute ASN otomatis.
- **Per-Hop Historical Intelligence & Period Comparison:** Analisis tren historis per-hop dan perbandingan antar periode (hingga **90 hari** Pro / **365 hari** Corporate).
- **System Tray Background Alerts:** Notifikasi desktop otomatis saat terjadi latency spike, outage, atau perubahan rute ASN.
- **1-Click Evidence Reports & Corporate Bundle:** Ekspor **CSV** (anti formula-injection), **JSON**, **Printable HTML/PDF** (XSS-escaped), serta **Corporate Diagnostic Bundle** & **Watchlist Preset JSON**.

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
1. Unduh installer sesuai sistem operasi Anda:
   - **Windows 10/11 (x64):** `HopTrace_<version>_x64-setup.exe` atau `.msi`
   - **Ubuntu / Debian (x64):** `HopTrace_<version>_amd64.deb`
   - **Universal Linux (x64):** `HopTrace_<version>_amd64.AppImage`
   - **Fedora / RHEL / openSUSE (x64):** `HopTrace-<version>-1.x86_64.rpm`
2. Verifikasi checksum installer menggunakan `SHA256SUMS-windows.txt` atau `SHA256SUMS-linux.txt` sebelum menjalankan.
3. Jalankan sebagai **Standard User** (tidak memerlukan hak Administrator / UAC / `sudo`).
4. Masukkan tujuan monitoring (misal: `1.1.1.1`, `portal.kantor.co.id`, atau `https://example.com`) dan klik **Start Live** atau **Run Visual Trace**.

### Headless CLI & Terminal UI (`hoptrace-cli`)
Cocok untuk server Linux tanpa GUI atau troubleshooting jarak jauh via SSH:

```bash
# Jalankan dashboard Terminal UI (TUI) interaktif
hoptrace-cli

# Cek kondisi jaringan lokal, gateway, Wi-Fi, NIC drops & VPN
hoptrace-cli env

# Uji latensi & jitter TCP 3-way handshake ke target (port 443)
hoptrace-cli ping 1.1.1.1 --port 443 --count 4

# Lakukan hybrid traceroute per-hop
hoptrace-cli trace 1.1.1.1 --max-hops 20

# Monitoring berkelanjutan dengan output JSON (NDJSON)
hoptrace-cli monitor --interval 10 --json
```

---

## Security & Privacy Guarantees

- **Zero Privilege Escalation:** Berjalan penuh sebagai user standar tanpa UAC/Administrator di Windows dan tanpa `root`/`sudo` di Linux.
- **Strictly Read-Only:** Tidak pernah mengubah tabel routing, pengaturan DNS, aturan firewall, registry, atau konfigurasi VPN Anda.
- **Local-First Storage:** Seluruh riwayat pengukuran tersimpan lokal di SQLite perangkat Anda. Tidak ada akun wajib dan tidak ada telemetri latar belakang.
- **No Credential / Payload Inspection:** Tidak pernah membaca password, private key, sertifikat, token, atau isi paket lalu lintas VPN Anda.

Lihat [SECURITY.md](./SECURITY.md) untuk rincian lengkap arsitektur keamanan dan permintaan jaringan yang dilakukan aplikasi.
