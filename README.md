# ⚡ LedgerCore — High-Concurrency Distributed Payment & Ledger Engine

> **Zero-drift double-entry financial ledger** built with **Python 3.12, FastAPI, PostgreSQL, Redis, RabbitMQ, and a Next.js Operations Console** — engineered to eliminate race conditions, double-spending, and cascading downstream failures under high concurrency.

[![LedgerCore CI](https://github.com/saimonemon46/LedgerCore-High-Concurrency-Distributed-Payment-Ledger-Engine/actions/workflows/ci.yml/badge.svg)](https://github.com/saimonemon46/LedgerCore-High-Concurrency-Distributed-Payment-Ledger-Engine/actions/workflows/ci.yml)
[![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110%2B-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![PyTest](https://img.shields.io/badge/PyTest-165%20Passed%20(88%25%2B%20Gate)-22c55e?logo=pytest&logoColor=white)](tests/)

🎥 **[90-Second Video Walkthrough](https://youtu.be/xHQjLPQtHS4)**

---

## 🎯 The Problem & Why I Built LedgerCore

In payment systems (like Stripe, bKash, or digital wallets), naive `UPDATE balance = balance - amount` code breaks catastrophically under load:
1. **Race Conditions & Double-Spending:** Two concurrent withdrawals on the same account can read the same balance and overdraw it.
2. **Deadlocks:** Simultaneous opposing transfers (`A → B` and `B → A`) lock rows in opposite orders and freeze transactions.
3. **Duplicate Retries:** Slow mobile networks cause clients to retry the same payment request 2–3 times, risking duplicate debits.
4. **Cascading Outages:** If a downstream service stalls, worker pools hang until the entire API crashes.

**LedgerCore** solves all four with strict ACID double-entry bookkeeping (`∑ Debits == ∑ Credits`), deterministic canonical lock ordering, idempotency keys, transactional outbox messaging, and a live browser-based **Concurrency & Chaos Console**.

---

## 🏗️ System Architecture

```mermaid
flowchart TB
    classDef client fill:#1e3a8a,stroke:#60a5fa,stroke-width:2px,color:#ffffff
    classDef edge fill:#0369a1,stroke:#38bdf8,stroke-width:2px,color:#ffffff
    classDef api fill:#0f766e,stroke:#2dd4bf,stroke-width:2px,color:#ffffff
    classDef db fill:#5b21b6,stroke:#a78bfa,stroke-width:2px,color:#ffffff
    classDef queue fill:#b45309,stroke:#fbbf24,stroke-width:2px,color:#ffffff
    classDef obs fill:#9d174d,stroke:#f472b6,stroke-width:2px,color:#ffffff

    subgraph L1["1. Client & Edge Gateway"]
        UI["Next.js Operations Console (/console)"]:::client
        Load["API Clients & Locust Load Tests"]:::client
        Nginx["Nginx Reverse Proxy & Rate Limiter (HTTP 429)"]:::edge
        UI -->|"HTTP + X-API-Key"| Nginx
        Load -->|"HTTP + X-API-Key"| Nginx
    end

    subgraph L2["2. FastAPI Core Engine (Ports & Adapters)"]
        API["FastAPI Service (Idempotency • Circuit Breaker • X-Correlation-ID)"]:::api
        Nginx --> API
    end

    subgraph L3["3. ACID Storage & Async Event Pipeline"]
        Redis[("Redis (Idempotency & Balance Cache)")]:::db
        PG[("PostgreSQL 16 (SELECT FOR UPDATE + Outbox Table)")]:::db
        Relay["Outbox Relay Worker (SKIP LOCKED)"]:::queue
        MQ["RabbitMQ / Redis Streams"]:::queue

        API -->|"Fast Cache / Rate Limit Check"| Redis
        API -->|"ACID Double-Entry Tx + Outbox"| PG
        PG -->|"Poll Uncommitted Events"| Relay
        Relay -->|"Reliable Publish"| MQ
    end

    subgraph L4["4. Live Observability & Monitoring"]
        Prom["Prometheus (Scrapes /metrics every 5s)"]:::obs
        Graf["Grafana Dashboards (RPS • P95 Latency • 429/503)"]:::obs

        API -.->|"/metrics"| Prom
        Prom --> Graf
    end
```

---

## 🖥️ Interactive Operations Console & Demo Guide

Instead of hiding backend behavior behind terminal logs, LedgerCore includes a dark-mode **Fintech Operations Console (`/console`)** with a toggleable **Demo Guide** so anyone can stress-test the engine directly from the browser:

1. **Financial Invariant Guard:** Live verification badge (`∑ Debits == ∑ Credits | Drift: ৳0.00`) with a 1-click **Verify Zero Drift** reconciliation audit.
2. **Concurrency & Chaos Simulator + Live Execution Terminal:**
   * **Simulate 100 Concurrent Transfers:** Dispatches 100 parallel bidirectional `POST /api/v1/transfers` requests, streaming per-request HTTP statuses (`200 SETTLED`, `422 Insufficient Funds`, `429 Rate Limited`), latency (`ms`), and final `৳0.00` balance drift.
   * **Test Idempotency Replay (3x):** Sends 3 identical requests with the same `Idempotency-Key` to prove only 1 debit occurs.
   * **Trigger Circuit Breaker:** Simulates a downstream outage, tripping the 3-state breaker `OPEN` to fail fast (`HTTP 503`) in milliseconds.
3. **Real-Time Throughput & Outcome Telemetry:** Dual-axis live chart plotting RPS (left axis) and Avg Latency in `ms` (right axis) over `HH:MM:SS` ticks, with color-coded stacked outcome bars (`200 Settled`, `422 Insufficient Funds`, `429 Rate Limited`, `503 Circuit Open`), live summary pills, and interactive hover tooltips.
4. **Accounts Panel & Double-Entry Journal Explorer:** Inspect live account balances alongside immutable `Debit`, `Credit`, and `Fee` journal rows with `X-Correlation-ID` traces.

---

## 📊 Verified Benchmarks & Engineering Standards

| Metric / Check | Result | Evidence |
| :--- | :--- | :--- |
| **Load Throughput (Locust)** | **1,023+ RPS** | [`locustfile.py`](locustfile.py) / [`screenshots/`](screenshots/) |
| **Financial Accuracy** | **৳0.00 Balance Drift** | [`app/domain/models.py`](app/domain/models.py) |
| **Automated Test Suite** | **165 Tests (88%+ CI Coverage Gate)** | [`tests/`](tests/) |
| **CI Pipeline** | **Ruff + Mypy (Strict) + PyTest + Docker Smoke Test** | [`.github/workflows/ci.yml`](.github/workflows/ci.yml) |
| **AI Verification Tooling** | **MCP Server (`verify_balance_math`)** | [`scripts/mcp/ledger_mcp_server.py`](scripts/mcp/ledger_mcp_server.py) |

---

## 🛠️ Tech Stack

* **Backend:** Python 3.12, FastAPI, SQLAlchemy 2.0 (Async), Alembic, Pydantic v2
* **Frontend Console:** Next.js (App Router), TypeScript, Tailwind CSS
* **Data & Messaging:** PostgreSQL 16, Redis, RabbitMQ
* **Observability & Infra:** Docker, Docker Compose, Nginx, Prometheus, Grafana, Locust
* **Quality & CI:** PyTest, Ruff, Mypy (`--strict`), GitHub Actions

---

## 🚀 Quick Start (Local Docker Ecosystem)

```bash
# 1. Clone the repository
git clone https://github.com/saimonemon46/LedgerCore-High-Concurrency-Distributed-Payment-Ledger-Engine.git
cd LedgerCore-High-Concurrency-Distributed-Payment-Ledger-Engine

# 2. Configure environment
cp .env.example .env

# 3. Start API, PostgreSQL, Redis, RabbitMQ, Nginx, Prometheus & Grafana
docker compose up -d --build

# 4. Run database migrations & seed demo accounts
docker compose exec ledger-api alembic upgrade head
docker compose exec ledger-api python scripts/seed_demo_data.py

# 5. Start the Next.js Operations Console
cd frontend && npm install && npm run dev
```

* **API Swagger Docs (via Nginx):** `http://localhost/docs` *(or `http://localhost:${NGINX_PORT}/docs`)*
* **Operations Console:** `http://localhost:3000/console`
* **Prometheus:** `http://localhost:9090`
* **Grafana:** `http://localhost:3001`

---

## 📂 Project Structure

```text
├── app/
│   ├── domain/           # Double-entry entities, GoF state machine, fee strategies
│   ├── application/      # Use cases, idempotency & circuit breaker decorators
│   ├── ports/            # Hexagonal interfaces (Repository, Outbox, Broker, Cache)
│   ├── infrastructure/   # Postgres UoW (SELECT FOR UPDATE), Outbox Relay, Metrics
│   └── api/              # FastAPI routes, Auth & Correlation ID middleware
├── frontend/             # Next.js Operations & Chaos Simulator Console
├── infra/                # Nginx, Prometheus, and Grafana configurations
├── migrations/           # Alembic database migrations
├── scripts/mcp/          # Model Context Protocol (MCP) verification server
└── tests/                # Unit, concurrency, and invariant test suites
```
