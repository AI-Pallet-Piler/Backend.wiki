# Backend Services

Background services and architectural patterns in the Backend service.

---

## Overview

The Backend service uses **AsyncIO** for background task processing. Services are started during the FastAPI `lifespan` context manager and run for the lifetime of the application.

---

## PalletPiler Service

**Location:** `app/services/packing_service.py`  
**Type:** Event-driven background worker with an async queue  
**Purpose:** Automatically process `new` orders using the AI pallet piling algorithm as soon as they are created.

### Architecture

The service has two components:

1. **SQLAlchemy Event Listener** — Detects new `Order` inserts and pushes the `order_id` into an async queue.
2. **Background Queue Processor** — A persistent `asyncio.Task` that drains the queue, calling the packing algorithm for each order.

```mermaid
graph LR
    A["New Order<br/>Inserted (status=new)"] -->|after_insert event| B["order_queue<br/>(asyncio.Queue)"]
    B -->|dequeued| C["process_order_queue()<br/>(background task)"]
    C --> D["process_single_order()<br/>(piler_adapter.py)"]
    D --> E["AI Packing<br/>Algorithm"]
    E -->|Save JSON| F["Pallets_Json/"]
    E -->|status = READY| G["Database"]

    style A fill:#27ae60,stroke:#1e8449,color:#fff
    style E fill:#e74c3c,stroke:#2c3e50,color:#fff
```

### Startup

Called from the `lifespan` handler in `app/main.py`:

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    await create_tables()
    await start_packing_service()   # Register listener + start queue processor
    await add_initial_users()
    await setup_navigation()
    await create_test_data()
    yield
    print("Application is shutting down...")
```

`start_packing_service()` does two things:
1. Registers `setup_order_event_listener()` on the `Order` model
2. Launches `process_order_queue()` as a persistent `asyncio.create_task()`

### Event Listener

```python
@event.listens_for(Order, 'after_insert')
def order_created(mapper, connection, target):
    if target.status == OrderStatus.NEW:
        asyncio.create_task(order_queue.put(target.order_id))
```

Any newly inserted `Order` with status `new` is automatically added to the queue.

### Queue Processor

```python
async def process_order_queue():
    while True:
        order_id = await order_queue.get()
        async for db in get_db():
            result = await process_single_order(order_id, db)
        order_queue.task_done()
```

Processes one order at a time. If an error occurs, waits 5 seconds before continuing.

### Manual Trigger

An order can also be queued manually via the REST API:

```
POST /api/v1/orders/{order_id}/trigger-packing
```

Or programmatically:

```python
from app.services.packing_service import queue_order_for_packing
await queue_order_for_packing(order_id)
```

### Process Flow (per order)

1. Fetch `Order` and validate status is `new`
2. Fetch all `OrderLine` records
3. For each line: fetch `Product` dimensions + `Inventory` → `Location` for warehouse position
4. Create `piler.Item` objects for every unit of each product
5. Assign `picking_order` ranks from sorted warehouse location codes
6. Run `solve_multiple_pallets(items, W=80, D=120, H=150)`
7. Save pallet instructions to `Pallets_Json/pallet_instructions_{order_number}_{timestamp}.json`
8. Update `order.status = READY`

### Error Handling

| Scenario | Behaviour |
|----------|-----------|
| Order not found | Log error, return `None` |
| Order not in `new` status | Log warning, skip |
| Product or location missing | Log error, skip that product |
| No items to pack | Log error, return `None` |
| Exception during packing | Rollback DB, log error, return `None` |
| Queue processor crashes | Sleep 5s, continue |

### Logging Output

```
INFO  Packing service started successfully
INFO  New order detected: ORD-TEST-005 (ID: 5)
INFO  Order 5 added to processing queue
INFO  Processing queued order ID: 5
INFO  Processing Order #ORD-TEST-005 (ID: 5)
INFO    Items in order: 3
INFO    - Added 5x Winter Jacket
INFO    - Added 10x Summer Hat
INFO  Total items to pack: 15
INFO  Starting packing algorithm with 15 items...
INFO  Successfully saved pallet instructions: pallet_instructions_ORD-TEST-005_20260304_143022.json
INFO  Order ORD-TEST-005 status updated to READY (ready for picking)
```

---

## Lifecycle Management

### Startup Sequence

```
lifespan() starts
  ├── create_tables()         → creates DB tables + migrations
  ├── start_packing_service() → registers event listener + queue processor
  ├── add_initial_users()     → seeds default user accounts
  ├── setup_navigation()      → generates warehouse map (if empty)
  └── create_test_data()      → seeds sample orders (if empty)
```

### Graceful Shutdown

On `SIGTERM` / `SIGINT`, FastAPI exits the `lifespan` context:
- The background `asyncio.Task` for the queue processor is cancelled
- All open database connections are closed by the engine

---

## Async/Await Pattern

All database operations use `async/await` throughout:

```python
async def get_orders(db: AsyncSession):
    result = await db.execute(select(Order))
    return result.scalars().all()
```

Database sessions are injected via FastAPI's dependency injection using `get_db()`:

```python
async def get_db():
    async with AsyncSessionLocal() as session:
        try:
            yield session
        finally:
            await session.close()
```

Each request gets its own session. Sessions close automatically after the request, and exceptions trigger an implicit rollback.

---

## CORS Configuration

Configured in `app/main.py` for cross-origin requests from the frontends:

```python
origins = [
    "http://localhost:5173",       # Front-end Web (Vite dev server)
    "http://localhost:3000",       # Front-end App (Next.js)
    "http://localhost:8080",       # API Gateway
    "http://127.0.0.1:5173",
    "http://127.0.0.1:3000",
    "http://192.168.0.204:5173",   # LAN IP for mobile testing
    "http://192.168.0.204:3000",
]
```

All methods and headers are allowed. Credentials are enabled.

---

## Related Documentation

- [API Endpoints](API-Endpoints.md) - REST API reference
- [Database Models](Database-Models.md) - Data schemas
- [Pallet Piling Algorithm](Piler-Algorithm.md) - Algorithm details
- [Data Flow](https://github.com/AI-Pallet-Piler/Architecture/wiki/Data-Flow) - System-level request flow
