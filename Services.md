# Backend Services

Background services and architectural patterns in the Backend service.

---

## Overview

The Backend service uses **AsyncIO** for background task processing. Services run continuously in the background and are managed via FastAPI's `lifespan` context manager.

---

## PalletPiler Service

**Location:** `app/services/packing_service.py`  
**Type:** Background worker (continuous loop)  
**Purpose:** Automatically process pending orders using the AI pallet piling algorithm

### Architecture

```mermaid
graph LR
    A["PalletPiler Service<br/>(Background Task)"] -->|Query| B["Database<br/>(Orders)"]
    B -->|status='pending'| C["Fetch Order Items<br/>& Product Dimensions"]
    C --> D["AI Pallet Piling<br/>Algorithm"]
    D -->|Generate Plan| E["Update Order<br/>status='processing'<br/>+ packing_plan JSON"]
    E -->|Save| B
    
    style A fill:#3498db,stroke:#2c3e50,color:#fff
    style D fill:#e74c3c,stroke:#2c3e50,color:#fff
```

### Process Flow

1. **Query Pending Orders**
   ```python
   orders = await session.exec(
       select(Order).where(Order.status == "pending")
   )
   ```

2. **Load Order Details**
   - Fetch all OrderItem records for the order
   - Join with Product table to get dimensions (width, depth, height, weight)
   - Join with Inventory table to get warehouse locations

3. **Prepare Algorithm Input**
   - Convert database records to `Item` objects
   - Assign `picking_order` based on warehouse location sorting
   - Include product properties (fragility, allow_tipping, etc.)

4. **Run Algorithm**
   ```python
   from app.algorithms.PalletPiler import solve_multiple_pallets
   
   pallets = solve_multiple_pallets(items, pallet_constraints)
   ```

5. **Generate Packing Plan**
   - Convert algorithm output to JSON structure
   - Include: pallet assignments, item positions (x, y, z), orientations

6. **Update Order**
   ```python
   order.status = "processing"
   order.packing_plan = packing_plan_json
   order.pallets = len(pallets)
   await session.commit()
   ```

7. **Repeat**
   - Sleep for configured interval (default: 30 seconds)
   - Query for new pending orders

### Configuration

**Environment Variables:**
```bash
PACKING_SERVICE_ENABLED=true        # Enable/disable service
PACKING_SERVICE_INTERVAL=30         # Poll interval (seconds)
PACKING_MAX_ITEMS_PER_ORDER=1000    # Safety limit
```

**Pallet Constraints:**
```python
PALLET_WIDTH = 120  # cm
PALLET_DEPTH = 100  # cm
PALLET_HEIGHT = 180 # cm
MAX_PALLET_WEIGHT = 1000  # kg
```

### Error Handling

- **Algorithm Timeout:** If solver exceeds 20 seconds, use best-found solution
- **No Solution:** Mark order as `failed` and log error
- **Database Error:** Retry up to 3 times with exponential backoff

### Monitoring

**Logs:**
```
INFO: PalletPiler service started
INFO: Processing order 550e8400-... (150 items)
INFO: Generated packing plan: 2 pallets
INFO: Order 550e8400-... updated to 'processing'
```

**Metrics:**
- Orders processed per minute
- Average algorithm execution time
- Success/failure rate

---

## Lifecycle Management

### Service Startup

Services start automatically when the FastAPI app initializes:

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup
    db_task = asyncio.create_task(init_database())
    packing_task = asyncio.create_task(pallet_piler_service())
    
    yield
    
    # Shutdown
    packing_task.cancel()
    await db_task
```

### Graceful Shutdown

On application shutdown:
1. Cancel all background tasks
2. Wait for in-progress operations to complete (max 30s)
3. Close database connections
4. Log shutdown completion

---

## Request/Response Architecture

### Async Pattern

All database operations use `async/await`:

```python
async def get_orders(session: AsyncSession):
    result = await session.exec(select(Order))
    return result.all()
```

### Response Wrapper

All API responses use a standardized format:

```python
{
  "data": {...},           # Actual response data
  "status": "success",     # success | error
  "code": 200,            # HTTP status code
  "timestamp": "...",     # ISO 8601 timestamp
  "request_id": "..."     # Tracing ID from gateway
}
```

**Implementation:**
```python
class ResponseModel(BaseModel):
    data: Any
    status: str = "success"
    code: int = 200
    timestamp: datetime = Field(default_factory=datetime.utcnow)
    request_id: Optional[str] = None
```

---

## Database Session Management

### Dependency Injection

Database sessions are injected via FastAPI dependency:

```python
async def get_session() -> AsyncGenerator[AsyncSession, None]:
    async with AsyncSession(engine) as session:
        yield session

@app.get("/orders")
async def list_orders(session: AsyncSession = Depends(get_session)):
    orders = await session.exec(select(Order))
    return orders.all()
```

### Transaction Handling

- Each request gets its own session
- Sessions auto-commit on success
- Automatic rollback on exceptions
- Connection pooling for performance

---

## CORS Configuration

Configured for cross-origin requests from frontends:

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "http://localhost:3000",      # Frontend App
        "http://localhost:5173",      # Frontend Web
        "http://localhost:8080",      # API Gateway
    ],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

---

## Related Documentation

- [API Endpoints](API-Endpoints.md) - REST API reference
- [Database Models](Database-Models.md) - Data schemas
- [Pallet Piling Algorithm](Piler-Algorithm.md) - Algorithm details
- [Data Flow](https://github.com/AI-Pallet-Piler/Architecture/wiki/Data-Flow) - System-level request flow
