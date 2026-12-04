<div align="center">

# UnitMesh

### Global Virtual Banking & Open Payment Infrastructure

[![Interactive Portal](https://img.shields.io/badge/Portal-unitmesh.github.io-0284c7?style=for-the-badge)](https://unitmesh.github.io)
[![Unified API Hub](https://img.shields.io/badge/OpenAPI_3.0.1-87_Paths-6366f1?style=for-the-badge)](https://unitmesh.github.io/api/)
[![Base Unit: HTS](https://img.shields.io/badge/Virtual_Unit-HTS_(H%E1%BB%97_Tr%E1%BB%A3_S%E1%BB%91)-10b981?style=for-the-badge)](https://unitmesh.github.io/payment/)
[![Java 21](https://img.shields.io/badge/Java-21_LTS-0ea5e9?style=for-the-badge)](https://unitmesh.github.io/identity/)
[![License: MIT](https://img.shields.io/badge/License-MIT-334155?style=for-the-badge)](https://opensource.org/licenses/MIT)

**[Website & Interactive Documentation Portal](https://unitmesh.github.io)** &bull; **[Unified Swagger API Hub](https://unitmesh.github.io/api/)** &bull; **[Official SDKs](https://unitmesh.github.io/sdks/)** &bull; **[Docker Compose](https://unitmesh.github.io/compose/)**

</div>

---

## Mission

**UnitMesh** is an open-source, centralized virtual banking infrastructure designed for individuals, developers, websites, games, SaaS economies, communities, and AI agents.

UnitMesh operates exclusively on **non-redeemable virtual units** anchored by **`HTS`** (*UnitMesh HTS — Hỗ Trợ Số*), alongside seeded virtual system units (`UMC`, `UMX`, `UMP`, `UMT`) and user-defined custom currencies. Every user receives a global UnitMesh identity and can create multi-currency personal or application-scoped virtual accounts, mint virtual units under configurable policies, transfer balances atomically, convert via 4-leg `FX_POSITION` postings, and integrate external applications through OAuth2 PKCE, scoped API keys, official OpenAPI-generated SDKs, and HMAC-SHA256 webhooks.

---

## Architecture & Repositories

UnitMesh separates Identity, Payment, Platform, and Web into independently buildable repositories with **strict per-service MySQL 8 database ownership** and zero cross-service foreign keys. All balance-changing domains remain inside `unitmesh-payment-service` so every posting commits inside one local MySQL ACID transaction.

```mermaid
flowchart LR
    CLIENT[Browser / SDK / API Client] --> PROXY[Nginx Reverse Proxy]
    PROXY --> WEB[unitmesh-web :3000]
    PROXY --> ID[unitmesh-identity-service :8081]
    PROXY --> PAY[unitmesh-payment-service :8082]
    PROXY --> PLAT[unitmesh-platform-service :8083]
    PAY -. User JWT via JWKS .-> ID
    PLAT -. User JWT via JWKS .-> ID
    PAY -. Project JWT via JWKS .-> PLAT
    ID --> IDDB[(unitmesh_identity · 14 tables)]
    PAY --> PAYDB[(unitmesh_payment · 14 tables)]
    PLAT --> PLATDB[(unitmesh_platform · 9 tables)]
    PAY -->|Transactional Outbox| PLAT
    PLAT -->|HMAC-SHA256 Webhooks| WH[External Endpoints]
```

| Repository | Portal Docs | Default Port | Database | Stack |
| :--- | :--- | :---: | :--- | :--- |
| [`unitmesh-identity-service`](https://github.com/unitmesh/unitmesh-identity-service) | [`/identity/`](https://unitmesh.github.io/identity/) | `8081` | `unitmesh_identity` (14 tables) | Java 21, Spring Boot 3, OAuth2 SAS, MySQL 8, Redis |
| [`unitmesh-payment-service`](https://github.com/unitmesh/unitmesh-payment-service) | [`/payment/`](https://unitmesh.github.io/payment/) | `8082` | `unitmesh_payment` (14 tables) | Java 21, Spring Boot 3, HTS Ledger, MySQL 8, Redis |
| [`unitmesh-platform-service`](https://github.com/unitmesh/unitmesh-platform-service) | [`/platform/`](https://unitmesh.github.io/platform/) | `8083` | `unitmesh_platform` (9 tables) | Java 21, Spring Boot 3, Project JWKS, Webhooks, MySQL 8 |
| [`unitmesh-web`](https://github.com/unitmesh/unitmesh-web) | [`/web/`](https://unitmesh.github.io/web/) | `3000` | Stateless (Zero DB) | Next.js, TypeScript, Tailwind CSS (20 routes/views) |
| [`unitmesh-compose`](https://github.com/unitmesh/unitmesh-compose) | [`/compose/`](https://unitmesh.github.io/compose/) | `80` | Multi-schema MySQL 8 | Docker Compose, Sandbox, Nginx, Redis, Mailpit |
| [`unitmesh-sdk-ts`](https://github.com/unitmesh/unitmesh-sdk-ts) | [`/sdks/`](https://unitmesh.github.io/sdks/) | — | — | TypeScript, `openapi-typescript`, Fetch, HMAC Verifier |
| [`unitmesh-sdk-java`](https://github.com/unitmesh/unitmesh-sdk-java) | [`/sdks/`](https://unitmesh.github.io/sdks/) | — | — | Java 21, `openapi-generator`, `BigDecimal`, `WebhookVerifier` |
| [`unitmesh.github.io`](https://github.com/unitmesh/unitmesh.github.io) | [`/`](https://unitmesh.github.io/) & [`/api/`](https://unitmesh.github.io/api/) | — | — | Unified Portal, Live HTS Ledger Simulator & Swagger Hub (87 paths) |

---

## System Virtual Units (100% Virtual · Zero Fiat)

| Code | Virtual Unit Name | Decimal Places | Reference Rate vs `HTS` |
| :---: | :--- | :---: | :--- |
| **`HTS`** | **UnitMesh HTS (*Hỗ Trợ Số*) — Base Unit** | `2` | `1.00 HTS` (Base) |
| **`UMC`** | UnitMesh Coin | `6` | `1 UMC = 10.00 HTS` |
| **`UMX`** | UnitMesh Credit | `2` | `1 UMX = 1.00 HTS` |
| **`UMP`** | UnitMesh Point | `0` | `1 UMP = 0.01 HTS` |
| **`UMT`** | UnitMesh Token | `4` | `1 UMT = 2.50 HTS` |

---

## Quickstart with Docker Compose

Launch the complete UnitMesh stack locally in under two minutes:

```bash
git clone https://github.com/unitmesh/unitmesh-compose.git
cd unitmesh-compose
cp .env.example .env
docker compose up -d
```

- **Web Dashboard & Nginx Gateway:** `http://localhost` (Web direct: `http://localhost:3000`)
- **Sandbox Mode (faucet limits & demo seed):** `docker compose -f docker-compose.yml -f docker-compose.sandbox.yml up -d`
- **Identity JWKS:** `http://localhost/.well-known/jwks.json`
- **Platform Project JWKS:** `http://localhost/platform/.well-known/jwks.json`
- **Mailpit Dev Inbox:** `http://localhost:8025`

> **Deployment Philosophy:** UnitMesh publishes source code, independently versioned OCI images (`ghcr.io/unitmesh/<service>:1.0.0`), and Docker Compose. Operators deploying to Kubernetes or ArgoCD build their own orchestrator manifests from each service's documented runtime contract (`SPRING_LIQUIBASE_ENABLED=false` supported for pre-deployment migrations).

---

## Engineering Guarantees

- **Immutable Double-Entry Ledger:** Every balance mutation flows through one `LedgerPostingService`. Every `POSTED` transaction satisfies **`Σ DEBIT == Σ CREDIT` per currency**; posted entries are immutable, and corrections occur exclusively through `REVERSAL` or `ADJUSTMENT` transactions.
- **Exact Fixed-Point Arithmetic (`DECIMAL(38,18)`):** Zero `FLOAT` or `DOUBLE` types anywhere in SQL, Java (`BigDecimal`), or JSON (monetary amounts and rates are always serialized as plain decimal strings such as `"2500.00"`).
- **Deterministic Pessimistic Locking (`SELECT ... FOR UPDATE`):** All affected `account_balances` projection rows are locked in **ascending account ID order** before checking funds, eliminating deadlocks and concurrent overspend, backed by database `CHECK (available_balance >= 0)` on user accounts.
- **Single-Transaction Idempotency:** Balance-changing endpoints require `Idempotency-Key`, stored atomically in the same MySQL transaction as ledger postings (`409 IDEMPOTENCY_KEY_REUSED` on payload hash mismatch).
- **4-Leg `FX_POSITION` Conversions:** Conversions debit the user's source account into `FX_POSITION(source)` and credit the user's target account from `FX_POSITION(target)` using versioned rates and `HALF_UP` rounding so every virtual unit balances independently.
- **Transactional Outbox & HMAC-SHA256 Webhooks:** Post-commit outbox relays deliver events at-least-once to Platform, which deduplicates by `eventId` and fans out webhooks signed with `HMAC-SHA256` over `timestamp.eventId.rawBody` (`1m, 5m, 30m, 2h, 12h` backoff, 10 attempts max).
- **Strict Database Isolation & Zero-Shared-Secret JWT Trust:** Each backend service owns an independent MySQL 8 database and Liquibase changelog. Payment validates User JWTs via Identity JWKS and Project JWTs via Platform JWKS — raw API keys never leave Platform Service.

---

## Important Virtual Units Disclaimer

UnitMesh does **not** issue, custody, or settle real-world fiat currencies. All balances, accounts, system virtual units (**`HTS`** — *Hỗ Trợ Số*, `UMC`, `UMX`, `UMP`, `UMT`), custom user-defined currencies, minting operations, conversions, and transfers represent **non-redeemable virtual units only**. They have **no real-world monetary value**, cannot be redeemed for real money, and do not represent claims against real assets. Exchange rates are internal accounting references only.

---

## License

All UnitMesh repositories are open source under the [MIT License](https://opensource.org/licenses/MIT).
