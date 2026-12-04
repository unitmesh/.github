<div align="center">

# UnitMesh

### Global Virtual Banking & Open Payment Infrastructure

[![Interactive Portal](https://img.shields.io/badge/Portal-unitmesh.github.io-0284c7?style=for-the-badge)](https://unitmesh.github.io)
[![Unified API Hub](https://img.shields.io/badge/OpenAPI_3.0.1-87_Paths-6366f1?style=for-the-badge)](https://unitmesh.github.io/api/)
[![Base Unit: HTS](https://img.shields.io/badge/Virtual_Unit-UnitMesh_HTS-10b981?style=for-the-badge)](https://unitmesh.github.io/payment/)
[![Java 21](https://img.shields.io/badge/Java-21_LTS-0ea5e9?style=for-the-badge)](https://unitmesh.github.io/identity/)
[![License: MIT](https://img.shields.io/badge/License-MIT-334155?style=for-the-badge)](https://opensource.org/licenses/MIT)

**[Website & Interactive Documentation Portal](https://unitmesh.github.io)** &bull; **[Unified Swagger API Hub](https://unitmesh.github.io/api/)** &bull; **[Official SDKs](https://unitmesh.github.io/sdks/)** &bull; **[Docker Compose](https://unitmesh.github.io/compose/)**

</div>

---

## Mission

**UnitMesh** is an open-source, centralized virtual banking infrastructure designed for individuals, developers, websites, games, SaaS economies, communities, and AI agents.

UnitMesh operates exclusively on **non-redeemable virtual units** anchored by **`HTS`** (*UnitMesh HTS*), alongside seeded virtual system units (`UMC`, `UMX`, `UMP`, `UMT`) and user-defined custom currencies. Every user receives a global UnitMesh identity and can create multi-currency personal or application-scoped virtual accounts, mint virtual units under configurable policies, transfer balances atomically, convert via 4-leg `FX_POSITION` postings, and integrate external applications through OAuth2 PKCE, scoped API keys, official OpenAPI-generated SDKs, and HMAC-SHA256 webhooks.

---

## Architecture & Repositories

UnitMesh separates Identity, Payment, Platform, and Web into independently buildable repositories with **strict per-service MySQL 8 database ownership** and zero cross-service foreign keys. All balance-changing domains remain inside `unitmesh-payment-service` so every posting commits inside one local MySQL ACID transaction.

```mermaid
flowchart LR
    CLIENT[Browser / SDK / API Client] --> EXTN[External Nginx / TLS - Optional]
    EXTN -->|Docker Network: http://unitmesh-edge:80| EDGE[unitmesh-edge :80<br/>Single Edge Gateway]

    subgraph NET["Private Docker Network (unitmesh-net · Zero Exposed Backend Ports)"]
        EDGE --> WEB[unitmesh-web<br/>internal :3000]
        EDGE --> ID[unitmesh-identity-service<br/>internal :8081]
        EDGE --> PAY[unitmesh-payment-service<br/>internal :8082]
        EDGE --> PLAT[unitmesh-platform-service<br/>internal :8083]
        EDGE --> MAIL[mailpit<br/>/mailpit/]
        PAY -. User JWT via JWKS .-> ID
        PLAT -. User JWT via JWKS .-> ID
        PAY -. Project JWT via JWKS .-> PLAT
        ID --> IDDB[(unitmesh_identity · 14 tables)]
        PAY --> PAYDB[(unitmesh_payment · 14 tables)]
        PLAT --> PLATDB[(unitmesh_platform · 9 tables)]
        PAY -->|Transactional Outbox| PLAT
    end

    PLAT -->|HMAC-SHA256 Webhooks| WH[External Endpoints]
```

| Repository | Portal Docs | OCI Image (`ghcr.io/unitmesh/*`) | Network Role | Stack |
| :--- | :--- | :--- | :--- | :--- |
| [`unitmesh-compose`](https://github.com/unitmesh/unitmesh-compose) | [`/compose/`](https://unitmesh.github.io/compose/) | `unitmesh-edge:1.0.0` | **Single Edge Gateway (`:80`)** | Docker Compose, Edge Nginx, Setup Wizard (Blank/Sample), Sandbox |
| [`unitmesh-identity-service`](https://github.com/unitmesh/unitmesh-identity-service) | [`/identity/`](https://unitmesh.github.io/identity/) | `unitmesh-identity-service:1.0.0` | Internal `unitmesh-net` (`unitmesh_identity`, 14 tables) | Java 21, Spring Boot 3, OAuth2 PKCE, JWKS, OpenAPI Codegen |
| [`unitmesh-payment-service`](https://github.com/unitmesh/unitmesh-payment-service) | [`/payment/`](https://unitmesh.github.io/payment/) | `unitmesh-payment-service:1.0.0` | Internal `unitmesh-net` (`unitmesh_payment`, 14 tables) | Java 21, Spring Boot 3, HTS Ledger Engine, OpenAPI Codegen |
| [`unitmesh-platform-service`](https://github.com/unitmesh/unitmesh-platform-service) | [`/platform/`](https://unitmesh.github.io/platform/) | `unitmesh-platform-service:1.0.0` | Internal `unitmesh-net` (`unitmesh_platform`, 9 tables) | Java 21, Spring Boot 3, API Keys/JWKS, Webhooks, OpenAPI Codegen |
| [`unitmesh-web`](https://github.com/unitmesh/unitmesh-web) | [`/web/`](https://unitmesh.github.io/web/) | `unitmesh-web:1.0.0` | Internal `unitmesh-net` (Stateless, Zero DB) | Next.js 15, TypeScript, Tailwind CSS (20 routes, `openapi-typescript`) |
| [`unitmesh-sdk-ts`](https://github.com/unitmesh/unitmesh-sdk-ts) | [`/sdks/`](https://unitmesh.github.io/sdks/) | — | Client SDK | TypeScript, `openapi-typescript`, Fetch, HMAC Verifier |
| [`unitmesh-sdk-java`](https://github.com/unitmesh/unitmesh-sdk-java) | [`/sdks/`](https://unitmesh.github.io/sdks/) | — | Client SDK | Java 21, `openapi-generator`, `BigDecimal`, `WebhookVerifier` |
| [`unitmesh.github.io`](https://github.com/unitmesh/unitmesh.github.io) | [`/`](https://unitmesh.github.io/) & [`/api/`](https://unitmesh.github.io/api/) | — | Docs & API Hub | Unified Portal, Live HTS Ledger Simulator & Swagger Hub (87 paths) |

---

## System Virtual Units (100% Virtual · Zero Fiat)

| Code | Virtual Unit Name | Decimal Places | Reference Rate vs `HTS` |
| :---: | :--- | :---: | :--- |
| **`HTS`** | **UnitMesh HTS — Base Unit** | `2` | `1.00 HTS` (Base) |
| **`UMC`** | UnitMesh Core Unit | `6` | `1 UMC = 10.00 HTS` |
| **`UMX`** | UnitMesh Credit | `2` | `1 UMX = 1.00 HTS` |
| **`UMP`** | UnitMesh Point | `0` | `1 UMP = 0.01 HTS` |
| **`UMT`** | UnitMesh Utility Unit | `4` | `1 UMT = 2.50 HTS` |

---

## Quickstart with Docker Compose & Edge Gateway

All services communicate privately inside `unitmesh-net` behind **one single Edge Gateway (`unitmesh-edge:80`)**. Choose **Blank** (Admin + `HTS` only) or **Sample** (5 demo personas, 5+2 virtual currencies, balanced double-entry transactions, 2 developer projects & webhooks) on first setup:

```bash
git clone https://github.com/unitmesh/unitmesh-compose.git
cd unitmesh-compose
chmod +x scripts/setup.sh
./scripts/setup.sh                  # Interactive: [1] Blank or [2] Sample
# Or deploy behind your existing Nginx over Docker network (ZERO host ports):
./scripts/setup.sh --mode sample --network
```

- **Single Edge Gateway (Web + All APIs):** `http://localhost:8080` (or `http://unitmesh-edge:80` on shared Docker network)
- **External Nginx Config:** Only ONE upstream line needed — `proxy_pass http://unitmesh-edge:80;`
- **Identity & Platform JWKS:** `/.well-known/jwks.json` & `/platform/.well-known/jwks.json`
- **Mailpit Dev Inbox:** `http://localhost:8080/mailpit/`
- **Sandbox Mode:** `docker compose -f docker-compose.yml -f docker-compose.sandbox.yml up -d`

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

## Important Legal & Non-Cryptocurrency Disclaimer

> **NOT A CRYPTOCURRENCY, COIN, BLOCKCHAIN, OR FINANCIAL INSTITUTION.**

UnitMesh is **strictly open-source reference & utility ledger software** provided **"AS IS"** under the MIT License for software engineering, education, gaming economies, SaaS usage credits, loyalty points, simulation, and developer sandboxes.

- **Not a Coin or Crypto Asset:** UnitMesh does **not** use a blockchain, distributed consensus, mining, staking, token sale, ICO/IEO, or cryptocurrency of any kind. All units (`HTS`, `UMC`, `UMX`, `UMP`, `UMT`, and custom units) are ordinary closed-loop database accounting entries stored in MySQL.
- **Zero Monetary Value & Non-Redeemable:** UnitMesh does **not** issue, custody, or settle real-world fiat money or crypto assets. Balances have **zero real-world monetary value**, cannot be bought, sold, traded, exchanged, or redeemed for real money or cryptocurrency, and represent no claim against any real-world asset.
- **No Legal / Financial Liability:** Maintainers provide source code only and do not operate a public banking, money-transmission, or payment-settlement service. Anyone self-hosting this software is solely responsible for ensuring compliance with applicable laws in their jurisdiction. See full bilingual notice in [**DISCLAIMER.md**](../DISCLAIMER.md) (English & Tiếng Việt) and [**LICENSE**](../LICENSE).

---

## License

All UnitMesh repositories are open source under the [MIT License](https://opensource.org/licenses/MIT).
