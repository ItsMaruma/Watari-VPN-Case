[English](./README.md) | **Русский**

# Watari-VPN — SaaS-платформа и Telegram-бот управления VPN

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![aiogram](https://img.shields.io/badge/aiogram-3.x-2CA5E0?logo=telegram&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-WAL%20Mode-003B57?logo=sqlite&logoColor=white)
![Xray](https://img.shields.io/badge/Protocol-VLESS%20%2B%20Reality-111827)
![Tests](https://img.shields.io/badge/pytest-18%20passed-22C55E)
![VPS](https://img.shields.io/badge/Deploy-Debian%20%2B%20systemd-A81D33?logo=debian&logoColor=white)

> **Закрытая продакшн-кодовая база:** Этот публичный репозиторий — архитектурный кейс и витрина проекта **Watari-VPN** (боевой исходный код хранится в приватном репозитории в целях безопасности). На техническом интервью готов провести подробный code walkthrough и показать реализацию модулей.

**Watari-VPN** — полностью рабочий self-hosted VPN-сервис на базе **VLESS + Reality**, управляемый через Telegram. Автоматизирует онбординг пользователей, принятие пользовательского соглашения, приём оплаты (**Telegram Stars** + **CryptoBot**), выдачу и продление ключей в **3x-ui / Xray**, генерацию QR-кодов и 1-клик диплинков, отзыв истёкших ключей и ежедневные бэкапы БД.

- **Живой бот:** [`@watari_vpn_bot`](https://t.me/watari_vpn_bot) *(публичный триал отключён для защиты от абуза; тестовый ключ для проверки выдаётся по запросу)*
- **Бот поддержки:** [`@watari_vpn_supports_bot`](https://t.me/watari_vpn_supports_bot)

---

## Архитектура

```mermaid
flowchart LR
    U["Пользователь Telegram"] -->|"Bot API / Stars"| B["Бот Watari-VPN (aiogram 3)"]
    C["VPN-клиент (Hiddify / Happ / v2rayTun)"] -->|"VLESS + Reality (TCP 443)"| X["Ядро Xray (3x-ui)"]
    B -->|"Асинхронная запись (WAL)"| DB[("SQLite DB")]
    B -->|"Bearer Token / CSRF REST (127.0.0.1)"| XUI["API панели 3x-ui"]
    XUI -->|"gRPC / Конфиг"| X
    B -->|"Создание и проверка счетов"| CB["Crypto Pay API"]
    BK["WAL-бэкап"] -->|"Архив .db.gz раз в сутки"| A["Telegram админа"]
```

### Ключевые архитектурные решения
- **Абстракция бэкенда (`Protocol VPNBackend`):** бизнес-логика бота отделена от панели управления VPN (`XuiVPNBackend` для продакшн-VPS и `MockVPNBackend` для локальной разработки и автотестов без сервера).
- **Изолированная панель управления:** веб-панель `3x-ui` слушает только `127.0.0.1` (снаружи закрыта UFW), а бот общается с ней по локальной петле через скоупленный Bearer-токен (с резервной авторизацией по cookie + CSRF).
- **Аккуратный однооконный UX:** меню редактирует сообщения на месте без спама в чате; карточка ключа содержит PNG QR-код, кнопку быстрого копирования (`CopyTextButton`) и опциональный HTTPS `#fragment`-редирект (`v2rayTun` / `Happ`).

---

## Функциональность

- **Пользовательский поток и комплаенс:**
  - Обязательное принятие Пользовательского соглашения (`tos_accepted_at`) с выгрузкой полного текста и логированием согласия в аудит.
  - Настраиваемый триал (`TRIAL_DAYS`, включая `0` для полного отключения публичной раздачи) с атомарным захватом в БД (`UPDATE ... WHERE trial_used = 0`).
  - Карточка доступа со счётчиком трафика, QR-кодом (`segno`), копированием в 1 тап и инструкцией для iOS, Android, Windows, macOS и Linux.
- **Две платёжные системы:**
  - **Telegram Stars (`XTR`):** `PreCheckoutQuery` + `SuccessfulPayment`, идемпотентность по `charge_id`, автоматическое продление активного ключа и алерт админам при сбое бэкенда.
  - **CryptoBot (`@CryptoBot`):** счета в USD (`createInvoice` / `getInvoices`), серверная проверка владельца инвойса (`plan:<days>:<tg_id>`) и ручная/кнопочная верификация статуса `paid`.
- **Администрирование и эксплуатация:**
  - `/admin` — статистика пользователей, активных ключей и оплат (Stars + CryptoBot).
  - `/grant <tg_id> <days> [gb]` — ручная выдача и продление; `/ban` / `/unban` — мгновенный отзыв ключа в Xray.
  - `/whois <tg_id|email|uuid>` — полная карточка пользователя, привязка к логам Xray и история действий.
  - `/backup` — ручной и суточный автоматический снимок БД (`sqlite3.Connection.backup()` + `gzip`), отправляемый админу в Telegram с ротацией последних 14 архивов.
  - Ежечасная фоновая очистка (`cleanup_expired_keys_once`) просроченных ключей одновременно в Xray и SQLite.

---

## Схема базы данных

```mermaid
erDiagram
    users ||--o{ vpn_keys : "владеет"
    users ||--o{ payments : "оплачивает"
    users ||--o{ audit_logs : "генерирует"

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

*Реализованы идемпотентные миграции (`PRAGMA table_info` + `ALTER TABLE`), позволяющие обновлять боевую SQLite-базу без простоя и потери данных.*

---

## Безопасность и серверная инфраструктура

- **Изоляция процесса:** бот работает под непривилегированным пользователем `watari` через `systemd` (`NoNewPrivileges=true`, `PrivateTmp=true`, `ProtectSystem=strict`, запись разрешена только в `data/`).
- **Сеть и фаервол:** входящий трафик по UFW открыт только на `22/tcp` (SSH исключительно по ключам) и `443/tcp` (VLESS Reality); исходящие SMTP-порты (`25`, `465`, `587/tcp`) закрыты на IPv4 и IPv6.
- **Анти-абуз и производительность:** маршрутизация Xray блокирует `bittorrent` и `geoip:private`; включён **TCP BBR**; настроена ежедневная ротация и сжатие логов Xray через `logrotate`.

---

## Решённые инженерные задачи

1. **Совместимость с `3x-ui v3.12`:** перевёл интеграцию на актуальные эндпоинты `/panel/api/clients/{add,update,del,traffic}`, добавил Bearer-авторизацию и автоматический fallback с парсингом CSRF-токена из HTML и перелогином при протухании сессии (`401/403`).
2. **Строгий парсинг клиентов и лимит Telegram в 256 символов:** устранил проблему подключения в `Happ` (явный `encryption=none` в `vless://`), а затем исправил `BUTTON_COPY_TEXT_INVALID` (жёсткий лимит `CopyTextButton` в 256 символов), укоротив URI и добавив защитную проверку длины.
3. **Безопасные WAL-бэкапы без блокировки бота:** использовал онлайн-бэкап `sqlite3.Connection.backup()` в `.db.gz`, безопасный при одновременной работе `aiosqlite` в режиме WAL.
4. **Автоматическое тестирование:** **18 unit- и интеграционных тестов** (`pytest-asyncio`) — проверка валидации конфига, миграций старой БД, `MockVPNBackend`, релогина `XuiVPNBackend` и `CryptoBotClient` через `httpx.MockTransport`, бэкапов и диплинков.

---

## Демонстрация

![Демонстрация работы Watari-VPN](./assets/demo.gif)

- [Скачать / открыть в Full HD MP4 (`1280×720`, 0.87 МБ)](./assets/demo.mp4)  
  *Маршрут: `/start` → карточка ключа и QR-код → копирование в 1 тап → тарифы → инструкция и поддержка → Пользовательское соглашение → живое подключение в Hiddify (`VLESS · TCP · REALITY`, Финляндия и тест скорости). Живые ключи, QR-код и личный список чатов скрыты.*

---

## Технологический стек

| Слой | Технологии |
| :--- | :--- |
| **Язык и сборка** | Python 3.11+, Poetry |
| **Telegram-фреймворк** | `aiogram 3.x` (роутеры, Stars-инвойсы, QR-карточки) |
| **База данных** | `aiosqlite` (SQLite WAL + идемпотентные миграции) |
| **HTTP-клиент** | `httpx` (асинхронные запросы, `MockTransport` в тестах) |
| **VPN-ядро** | `3x-ui v3.x` + `Xray-core` (`VLESS + XTLS-Vision + Reality`) |
| **Оплаты** | Telegram Stars (`XTR`) + Crypto Pay API (`@CryptoBot`) |
| **Тестирование** | `pytest`, `pytest-asyncio` (18/18 проходят) |
| **Инфраструктура** | Debian Linux VPS, `systemd`, `UFW`, `logrotate`, TCP `BBR` |
