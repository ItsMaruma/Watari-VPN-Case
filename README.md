**English** | [Русский](./README.ru.md)

# Watari-VPN — SaaS Control Plane & Telegram Bot

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![aiogram](https://img.shields.io/badge/aiogram-3.x-2CA5E0?logo=telegram&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-WAL%20Mode-003B57?logo=sqlite&logoColor=white)
![Xray](https://img.shields.io/badge/Protocol-VLESS%20%2B%20Reality-111827)
![Tests](https://img.shields.io/badge/pytest-18%20passed-22C55E)
![VPS](https://img.shields.io/badge/Deploy-Debian%20%2B%20systemd-A81D33?logo=debian&logoColor=white)

> **Private Production Codebase:** This public repository is an architecture & engineering case study for **Watari-VPN** (the live source code stays in a private repository for operational security). I am happy to do a live code walkthrough and share implementation details during a technical interview.

**Watari-VPN** is a production-grade, self-hosted VPN SaaS platform controlled end-to-end via Telegram. It automates user onboarding, Terms of Service consent, subscription payments (**Telegram Stars** + **CryptoBot**), key lifecycle management against **3x-ui / Xray** (`VLESS + Reality`), encrypted QR/deeplink delivery, background expiry revocation, and automated off-site database backups.

- **Live Bot:** [`@watari_vpn_bot`](https://t.me/watari_vpn_bot) *(public self-serve trial is disabled to prevent abuse; demo keys for evaluation are issued on request)*
- **Support Bot:** [`@watari_vpn_supports_bot`](https://t.me/watari_vpn_supports_bot)

---

## Architecture Overview

```mermaid
flowchart LR
    U["Telegram User"] -->|"Bot API / Stars"| B["Watari-VPN Bot (aiogram 3)"]
    C["VPN Client (Hiddify / Happ / v2rayTun)"] -->|"VLESS + Reality (TCP 443)"| X["Xray Core (3x-ui)"]
    B -->|"Async Persistence (WAL)"| DB[("SQLite DB")]
    B -->|"Bearer Token / CSRF REST (127.0.0.1)"| XUI["3x-ui Panel API"]
    XUI -->|"gRPC / Config"| X
    B -->|"Create / Verify Invoice"| CB["Crypto Pay API"]
    BK["WAL-Safe Backup Job"] -->|"Daily .db.gz Snapshot"| A["Admin Telegram"]
```

### Design Principles
- **Backend Abstraction (`VPNBackend` Protocol):** Clean separation between bot logic and VPN control plane (`XuiVPNBackend` for production VPS, `MockVPNBackend` for zero-infrastructure local development and CI tests).
- **Zero-Exposure Control Plane:** The `3x-ui` admin panel listens on `127.0.0.1` only (blocked on external interfaces by UFW) and communicates with the bot over loopback using scoped Bearer API tokens (with automatic CSRF + session-cookie re-auth fallback).
- **Single-Window Telegram UX:** Inline menu transitions edit messages in-place to keep chats uncluttered, issuing rich QR cards + one-tap `CopyTextButton` keys and optional privacy-preserving HTTPS `#fragment` deeplinks (`v2rayTun` / `Happ`).

---

## Key Features

- **User Onboarding & Compliance:**
  - Mandatory Terms of Service gate (`tos_accepted_at`) with downloadable legal notice and persistent acceptance logging.
  - Configurable trial mode (`TRIAL_DAYS`, including `0` to lock down public trials) with atomic DB claim (`UPDATE ... WHERE trial_used = 0`) preventing double-claims.
  - Self-serve key card with live traffic counters, PNG QR code (`segno`), native copy button, and setup guide for iOS, Android, Windows, macOS, and Linux.
- **Dual Payment Integrations:**
  - **Telegram Stars (`XTR`):** Native `PreCheckoutQuery` + `SuccessfulPayment` handling, idempotent recording via `charge_id`, automatic key extension/provisioning, and admin alerts on backend errors.
  - **CryptoBot (`@CryptoBot`):** Fiat-indexed USD invoices (`createInvoice` / `getInvoices`), strict server-side payload ownership check (`plan:<days>:<tg_id>`), and status verification before key activation.
- **Operations & Admin Tooling:**
  - `/admin` live metrics (users, active keys, Stars & CryptoBot revenue counts).
  - `/grant <tg_id> <days> [gb]` manual provisioning & extension, `/ban` & `/unban` with instant key revocation on Xray.
  - `/whois <tg_id|email|uuid>` full user profile, Xray tag lookup, and recent audit trail.
  - `/backup` on-demand snapshot + scheduled 24h `sqlite3.Connection.backup()` gzipped archives sent directly to admins in Telegram (with local retention pruning).
  - Hourly background cleanup job (`cleanup_expired_keys_once`) revoking expired clients both in Xray and SQLite.

---

## Database Schema

```mermaid
erDiagram
    users ||--o{ vpn_keys : "owns"
    users ||--o{ payments : "makes"
    users ||--o{ audit_logs : "generates"

    users {
        int tg_id PK
        text username
        int trial_used
        int is_banned
        text tos_accepted_at
        text created_at
    }

    vpn_keys {
        int id PK
        int tg_id FK
        text client_uuid UK
        text email_tag UK
        text vless_uri
        int traffic_limit_gb
        text expires_at
        int is_active
        text created_at
    }

    payments {
        int id PK
        int tg_id FK
        text charge_id UK
        int stars_amount
        text provider
        text amount_usd
        int days_added
        text created_at
    }

    audit_logs {
        int id PK
        int tg_id
        text action
        text details
        text created_at
    }
```

*Includes idempotent schema migrations (`PRAGMA table_info` + `ALTER TABLE`) so production SQLite databases upgrade cleanly across releases without downtime or data loss.*

---

## Security & Infrastructure Hardening

- **OS & Process Isolation:** Runs under an unprivileged `watari` system user via `systemd` (`NoNewPrivileges=true`, `PrivateTmp=true`, `ProtectSystem=strict`, `ReadWritePaths` restricted solely to `data/`).
- **Network & Firewall:** UFW allows inbound `22/tcp` (key-only SSH) and `443/tcp` (VLESS Reality) exclusively; outbound SMTP (`25`, `465`, `587/tcp`) is blocked on IPv4 & IPv6 to prevent mail spam abuse.
- **Anti-Abuse Routing & Tuning:** Xray routing rules drop `bittorrent` and `geoip:private` traffic; TCP **BBR** congestion control is enabled; `logrotate` rotates and compresses Xray access logs daily with `copytruncate`.

---

## Real Engineering Challenges Solved

1. **`3x-ui v3.12` API Compatibility & Auth Fallback:** Migrated legacy panel routes to `/panel/api/clients/{add,update,del,traffic}`, added Bearer token support (`XUI_API_TOKEN`), and implemented automatic HTML `<meta name="csrf-token">` scraping + cookie re-login on `401/403` expiry.
2. **Client Parser Strictness vs. Telegram `CopyTextButton` Limits:** Fixed connection failures in strict Xray mobile clients (Happ) by explicitly including `encryption=none`, then resolved `BUTTON_COPY_TEXT_INVALID` (Telegram's hard 256-character `CopyTextButton` cap) by trimming redundant URI parameters and guarding the keyboard builder.
3. **Zero-Downtime WAL Backups & Editable Packaging:** Replaced naive file copies with `sqlite3.Connection.backup` into compressed `.db.gz` archives safe under concurrent `aiosqlite` WAL writes, and added automated verification tests using `httpx.MockTransport`.
4. **Automated Verification:** **18 unit & integration tests** (`pytest-asyncio`) covering config validation, SQLite legacy migrations, `MockVPNBackend`, `XuiVPNBackend` re-auth flows, `CryptoBotClient`, WAL backups & pruning, keyboards, and deeplink fragments.

---

## Demo

![Watari-VPN Live Walkthrough](./assets/demo.gif)

- [Download / Watch Full HD MP4 (`1280×720`, 0.87 MB)](./assets/demo.mp4)  
  *Walkthrough: `/start` onboarding → key & QR generation → 1-tap copy → subscription plans → setup guide & support → Terms of Service → live Hiddify connection (`VLESS · TCP · REALITY`, Finland exit & speed test). Sensitive keys, QR codes, and personal chats are redacted.*

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Language & Runtime** | Python 3.11+ (Poetry) |
| **Telegram Framework** | `aiogram 3.x` (async routers, invoices, QR media) |
| **Database** | `aiosqlite` (SQLite WAL mode + idempotent migrations) |
| **HTTP Client** | `httpx` (async pooled requests, `MockTransport` in tests) |
| **VPN Control Plane** | `3x-ui v3.x` + `Xray-core` (`VLESS + XTLS-Vision + Reality`) |
| **Payments** | Telegram Stars (`XTR`) + Crypto Pay API (`@CryptoBot`) |
| **Testing** | `pytest`, `pytest-asyncio` (18/18 passing) |
| **Deployment** | Debian Linux VPS, `systemd`, `UFW`, `logrotate`, TCP `BBR` |
