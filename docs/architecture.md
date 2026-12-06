# System Architecture

## Architecture Overview

LedgerCore is a high-concurrency, distributed double-entry financial ledger engine built on **Clean / Hexagonal Architecture** (Ports and Adapters). Dependencies strictly flow inward toward the core domain.

```mermaid
flowchart TD
    API["API Layer (FastAPI Routes & Schemas)"] --> APP["Application Layer (Use Cases & Decorators)"]
    INFRA["Infrastructure Layer (PostgreSQL, Cache, Workers)"] --> PORTS["Ports & Interfaces"]
    APP --> PORTS
    APP --> DOMAIN["Domain Layer (Entities, Value Objects, State Machine)"]
    PORTS --> DOMAIN
```

## Layer Breakdown

### 1. Domain Layer (`app/domain/`)
- **Purity:** Pure business logic; zero external dependencies or I/O.
- **Entities:** [`Account`](../app/domain/models.py), [`Transaction`](../app/domain/models.py), [`LedgerEntry`](../app/domain/models.py).
- **Value Objects:** [`Money`](../app/domain/value_objects.py) (strict `decimal.Decimal` 2-decimal precision), `AccountId`, `TransactionId`, `Currency`.
- **State Machine:** [`TransactionStateMachine`](../app/domain/state_machine.py) (`PENDING` -> `POSTED` / `FAILED` / `REJECTED`).
- **Strategies:** [`FeeStrategy`](../app/domain/strategies/fee_strategy.py) (flat, percentage, tiered fees).

### 2. Ports Layer (`app/ports/`)
- Abstract base classes defining persistence, caching, idempotency, and messaging contracts:
  - [`repository_ports.py`](../app/ports/repository_ports.py): `IAccountRepository`, `ILedgerRepository`, `ITransactionRepository`, `IUnitOfWork`.
  - [`cache_port.py`](../app/ports/cache_port.py): `ICachePort`.
  - [`idempotency_port.py`](../app/ports/idempotency_port.py): `IIdempotencyStore`.
  - [`event_publisher_port.py`](../app/ports/event_publisher_port.py): `IEventPublisher`.

### 3. Application Layer (`app/application/`)
- **Use Cases:**
  - [`ExecuteTransferUseCase`](../app/application/use_cases/execute_transfer.py) & [`ExecuteTransferAsyncUseCase`](../app/application/use_cases/execute_transfer_async.py).
  - [`QueryBalanceUseCase`](../app/application/use_cases/query_balance.py).
  - [`AuditReconciliationUseCase`](../app/application/use_cases/audit_reconciliation.py) & [`AuditReconciliationAsyncUseCase`](../app/application/use_cases/audit_reconciliation_async.py).
- **Decorators & Resilience:**
  - [`idempotency_decorator.py`](../app/application/decorators/idempotency_decorator.py): At-most-once semantics with payload hash verification.
  - [`circuit_decorator.py`](../app/application/decorators/circuit_decorator.py): Isolates external dependency failures.

### 4. Infrastructure Layer (`app/infrastructure/`)
- **Persistence:** [`app/infrastructure/persistence/postgres/`](../app/infrastructure/persistence/postgres/) with SQLAlchemy 2.0 + asyncpg, atomic `PostgresUnitOfWork`, and fallback memory repositories.
- **Concurrency & Deadlock Prevention:** [`CanonicalLockManager`](../app/infrastructure/concurrency/lock_manager.py) enforces monotonic resource sorting (`ID_A < ID_B`) to eliminate circular wait (Coffman deadlocks).
- **Resilience & DSA:**
  - [`CircuitBreaker`](../app/infrastructure/resilience/circuit_breaker.py) (Closed / Open / Half-Open).
  - [`LRUTTLCache`](../app/infrastructure/dsa/lru_ttl_cache.py) with doubly-linked list + hash map.
  - [`PriorityRetryHeap`](../app/infrastructure/dsa/priority_retry_heap.py) min-heap for exponential backoff retries.
  - [`ThreadSafeWorkerPool`](../app/infrastructure/os_threading/worker_pool.py) thread pool for asynchronous background processing.

### 5. API Layer (`app/api/`)
- FastAPI application entry point: [`app/api/main.py`](../app/api/main.py).
- Dependency injection container: [`app/api/dependencies.py`](../app/api/dependencies.py).
- Routers: [`transfers.py`](../app/api/routes/transfers.py), [`accounts.py`](../app/api/routes/accounts.py), [`audit.py`](../app/api/routes/audit.py), [`health.py`](../app/api/routes/health.py).
