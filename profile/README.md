<div align="center">

# UnitMesh

### Global Virtual Banking & Open Payment Infrastructure

[![Interactive Docs](https://img.shields.io/badge/Docs-unitmesh.github.io-0284c7?style=for-the-badge)](https://unitmesh.github.io)
[![Java 21](https://img.shields.io/badge/Java-21_LTS-6366f1?style=for-the-badge)](https://unitmesh.github.io/#architecture)
[![Spring Boot 3](https://img.shields.io/badge/Spring_Boot-3.x-10b981?style=for-the-badge)](https://unitmesh.github.io/#architecture)
[![MySQL 8](https://img.shields.io/badge/MySQL-8_InnoDB-0ea5e9?style=for-the-badge)](https://unitmesh.github.io/#ledger-simulator)
[![License: MIT](https://img.shields.io/badge/License-MIT-334155?style=for-the-badge)](https://opensource.org/licenses/MIT)

**[Website & Interactive Documentation Portal &rarr; https://unitmesh.github.io](https://unitmesh.github.io)**

</div>

---

## Mission

**UnitMesh** is an open-source, centralized virtual banking infrastructure designed for individuals, developers, websites, games, SaaS economies, communities, and AI agents.

Every user receives a global UnitMesh identity and can create multi-currency personal or application-scoped virtual accounts, mint virtual units under configurable policies, transfer balances atomically, create custom currencies with versioned exchange rates, and integrate external applications through OAuth2 PKCE, scoped API keys, official SDKs, and HMAC-signed webhooks.

> **Interactive Tools:** Try the live **Double-Entry Ledger Simulator**, clickable **Architecture Blueprint**, and searchable **API Reference Explorer** at **[https://unitmesh.github.io](https://unitmesh.github.io)**.

---

## Architecture & Repositories

UnitMesh uses independently buildable and deployable services with **strict per-service database ownership** and zero cross-service foreign keys. All balance-changing domains stay inside `unitmesh-payment-service` so every posting commits inside a single local MySQL ACID transaction.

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
    ID --> IDDB[(unitmesh_identity)]
    PAY --> PAYDB[(unitmesh_payment)]
    PLAT --> PLATDB[(unitmesh_platform)]
    PAY -->|Transactional Outbox| PLAT
    PLAT -->|HMAC-SHA256 Webhooks| WH[External Endpoints]
```

| Repository | Role | Default Port | Database | Stack |
| :--- | :--- | :---: | :--- | :--- |
| [`unitmesh-identity-service`](https://github.com/unitmesh/unitmesh-identity-service) | Global identities, Argon2id/BCrypt auth, rotating refresh tokens, RBAC, OAuth2 + PKCE, RS256 User JWKS | `8081` | `unitmesh_identity` | Java 21, Spring Boot 3, SAS, MySQL 8, Redis, Liquibase |
| [`unitmesh-payment-service`](https://github.com/unitmesh/unitmesh-payment-service) | Atomic financial core: accounts, system & custom currencies, versioned FX rates, double-entry ledger, mint/burn, transfers, 4-leg conversions, reversals | `8082` | `unitmesh_payment` | Java 21, Spring Boot 3, MySQL 8, Redis, Liquibase |
| [`unitmesh-platform-service`](https://github.com/unitmesh/unitmesh-platform-service) | Developer projects, scoped API keys &rarr; 5-min Project JWTs (JWKS), HMAC-SHA256 webhooks with retries, request logs | `8083` | `unitmesh_platform` | Java 21, Spring Boot 3, MySQL 8, Liquibase |
| [`unitmesh-web`](https://github.com/unitmesh/unitmesh-web) | Responsive User Banking, Developer Portal, and Admin Console (stateless UI, zero DB access) | `3000` | N/A | Next.js, TypeScript, Tailwind CSS |
| [`unitmesh-compose`](https://github.com/unitmesh/unitmesh-compose) | Turnkey local runtime & self-hosting composition with Nginx proxy, MySQL 8, Redis, Mailpit, and image compatibility matrix | `80` | Multi-schema MySQL 8 | Docker Compose, Nginx, OCI Images |
| [`unitmesh-sdk-ts`](https://github.com/unitmesh/unitmesh-sdk-ts) | Official TypeScript / JS SDK (`@unitmesh/sdk`) with Project JWT caching & webhook signature verifier | — | — | TypeScript, ESM/CJS, Fetch |
| [`unitmesh-sdk-java`](https://github.com/unitmesh/unitmesh-sdk-java) | Official Java 21 SDK (`io.unitmesh:unitmesh-sdk`) with `BigDecimal` exact serialization & `WebhookVerifier` | — | — | Java 21, HttpClient, Jackson |
| [`unitmesh.github.io`](https://github.com/unitmesh/unitmesh.github.io) | Official website, interactive ledger simulator, and API reference portal ([live site](https://unitmesh.github.io)) | — | — | Static HTML5, CSS3, Vanilla JS |

---

## Quickstart with Docker Compose

Launch the complete UnitMesh stack locally in under two minutes:

```bash
git clone https://github.com/unitmesh/unitmesh-compose.git
cd unitmesh-compose
cp .env.example .env
docker compose up -d
```

- **Web Dashboard & Reverse Proxy:** `http://localhost` (Web direct: `http://localhost:3000`)
- **Identity JWKS:** `http://localhost/.well-known/jwks.json`
- **Platform Project JWKS:** `http://localhost/platform/.well-known/jwks.json`
- **Local Email Verification (Mailpit):** `http://localhost:8025`

> **Deployment Philosophy:** UnitMesh publishes source code, independently versioned OCI images (`ghcr.io/unitmesh/<service>:1.0.0`), and Docker Compose. Operators deploying to Kubernetes or ArgoCD build their own orchestrator manifests directly from each service's documented runtime contract (environment variables, Actuator liveness/readiness probes, and optional `SPRING_LIQUIBASE_ENABLED=false` pre-deployment migration mode).

---

## Engineering Guarantees

- **Immutable Double-Entry Ledger:** Every balance mutation flows through a single `LedgerPostingService`. Every `POSTED` transaction satisfies **`Σ DEBIT == Σ CREDIT` per currency**; posted entries are immutable, and corrections occur exclusively through `REVERSAL` or `ADJUSTMENT` transactions.
- **Exact Fixed-Point Arithmetic (`DECIMAL(38,18)`):** Zero `FLOAT` or `DOUBLE` types anywhere in SQL, Java (`BigDecimal`), or JSON (monetary amounts and rates are always serialized as plain decimal strings such as `"2500.00"`).
- **Deterministic Pessimistic Locking (`SELECT ... FOR UPDATE`):** All affected `account_balances` projection rows are locked in **ascending account ID order** before checking funds, eliminating deadlocks and concurrent overspend, backed by database `CHECK (available_balance >= 0)` on user accounts.
- **Single-Transaction Idempotency:** Balance-changing endpoints (`mint`, `burn`, `transfers`, `conversions`, `reverse`, `adjustments`) require `Idempotency-Key`, stored atomically in the same MySQL transaction as the ledger entries (`409 IDEMPOTENCY_KEY_REUSED` on payload hash mismatch).
- **4-Leg `FX_POSITION` Currency Conversions:** Conversions debit the user's source account into `FX_POSITION(source)` and credit the user's target account from `FX_POSITION(target)` using versioned exchange rates and explicit `HALF_UP` rounding, keeping every currency balanced independently.
- **Transactional Outbox & HMAC-SHA256 Webhooks:** Payment and Identity persist outbox rows inside the originating transaction; post-commit relays deliver events at-least-once to Platform, which deduplicates by `eventId` and fans out webhooks signed with `HMAC-SHA256` over `timestamp.eventId.rawBody` (`1m, 5m, 30m, 2h, 12h` exponential backoff, 10 attempts max).
- **Strict Database Isolation & Zero-Shared-Secret JWT Trust:** Each backend service owns its own MySQL 8 database and Liquibase changelog. Payment validates User JWTs via Identity JWKS and Project JWTs via Platform JWKS — raw API keys never leave Platform Service.

---

## Important Virtual Units Disclaimer

All balances, accounts, currencies (including seeded system currencies such as `USD`, `EUR`, `GBP`, `JPY`, `VND`, `UMC`, and user-defined custom currencies), minting operations, conversions, and transfers in UnitMesh represent **non-redeemable virtual units only**. They have **no real-world monetary value**, cannot be redeemed for real money, and do not represent claims against real assets. Exchange rates are internal accounting references only.

---

## License

All UnitMesh repositories are open source under the [MIT License](https://opensource.org/licenses/MIT).
