# Backend Service Documentation

Welcome to the Backend wiki! This service contains the core warehouse management business logic including order management, inventory tracking, and the AI pallet piling optimization algorithm.

> **Note:** For system architecture, deployment, and API gateway details, see [Architecture Documentation](https://github.com/AI-Pallet-Piler/Architecture/wiki)

---

## Quick Links

📋 **Core Documentation**
- [API Endpoints](API-Endpoints.md) - Complete REST API reference
- [Database Models](Database-Models.md) - Schemas and relationships
- [Services](Services.md) - Background workers and architecture
- [Setup & Running](Setup.md) - Development and deployment guide
- [Pallet Piling Algorithm](Piler-Algorithm.md) - AI optimization algorithm

🔗 **System Documentation**
- [Architecture Overview](https://github.com/AI-Pallet-Piler/Architecture/wiki) - Full system design
- [Authentication](https://github.com/AI-Pallet-Piler/Architecture/wiki/Authentication) - Login flows and tokens
- [Data Flow](https://github.com/AI-Pallet-Piler/Architecture/wiki/Data-Flow) - Request lifecycle
- [API Gateway](https://github.com/AI-Pallet-Piler/API-gateway/wiki) - Request routing
- [Security API](https://github.com/AI-Pallet-Piler/Security-API/wiki) - Token management

---

## Overview

The Backend is a **FastAPI-based REST API** that serves as the main business logic layer for the warehouse management system.

### Core Capabilities

- 📦 **Order Management** - Create, retrieve, and track orders
- 🔄 **Inventory Tracking** - Real-time inventory updates
- 🧮 **AI Pallet Optimization** - Google OR-Tools constraint programming
- 👥 **User Management** - Credential validation for all user roles
- 📊 **Reporting** - Order statistics and performance metrics

### Technology Stack

| Component | Technology |
|-----------|-----------|
| **Framework** | FastAPI (Python 3.11+) |
| **Database** | PostgreSQL 13+ |
| **ORM** | SQLModel + SQLAlchemy (Async) |
| **Algorithm** | Google OR-Tools (CP-SAT) |
| **Server** | Uvicorn (ASGI) |

---

## Key Features

### 🧮 AI Pallet Piling Algorithm

Uses **Google OR-Tools Constraint Programming Solver** to optimize pallet arrangements with:
- Multi-dimensional packing (maximizes space efficiency)
- Hardware constraints (pallet weight limits and dimensions)
- Fragility handling (prevents stacking fragile items)
- Product clustering (groups similar items together)
- Warehouse location awareness (picking order optimization)

**See:** [Pallet Piling Algorithm Details](Piler-Algorithm.md)

### 🔄 Automatic Order Processing

- **PalletPiler Service** runs continuously in background
- Automatically processes new orders (status = `new`)
- Generates optimal packing plans using AI algorithm
- Updates order status through workflow (`new` → `ready` → `picking` → `packing` → `shipped`)

**See:** [Services Documentation](Services.md)

### 🔐 Credential Validation

- Validates user login credentials against database
- Supports three user roles: `picker`, `manager`, `admin`
- Integrates with Security API for JWT token generation
- Badge-based login for pickers (quick warehouse access)

**See:** [API Endpoints - Authentication](API-Endpoints.md#authentication-internal)

---

## Architecture Patterns

### Async/Await Throughout

All database and I/O operations use `async/await`:
```python
async def get_orders(session: AsyncSession):
    result = await session.exec(select(Order))
    return result.all()
```

### Type Safety

All models use Pydantic for type validation:
```python
class OrderCreate(SQLModel):
    order_number: str
    customer_name: Optional[str] = None
    priority: int = 1
    order_lines: Optional[List[OrderLineCreate]] = []
```

### Response Format

Endpoints return data directly. Errors follow FastAPI's standard format:
```json
{
  "detail": "Error message"
  "status": "success",
  "code": 200,
  "timestamp": "2026-03-04T10:00:00Z",
  "request_id": "abc-123"
}
```

---

## Quick Start

### Docker (Recommended)

```bash
cd Architecture
docker compose up backend -d
docker compose logs backend -f
```

### Local Development

```bash
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

**Access:**
- API: http://localhost:8000
- Swagger Docs: http://localhost:8000/docs
- Health Check: http://localhost:8000/health

**See:** [Complete Setup Guide](Setup.md)

---

## Documentation Roadmap

1. **New to Backend?** → Start with [Setup Guide](Setup.md)
2. **Need API reference?** → See [API Endpoints](API-Endpoints.md)
3. **Understand data models?** → Read [Database Models](Database-Models.md)
4. **Learn architecture?** → Review [Services](Services.md)
5. **Deep dive algorithm?** → Study [Pallet Piling Algorithm](Piler-Algorithm.md)

---

## Contributing

When modifying the backend:
1. Update database models in `app/models/`
2. Create/update endpoints in `app/api/v1/endpoints/`
3. Add business logic to `app/services/`
4. Update relevant documentation
5. Test against existing seed data
6. Follow async/await patterns