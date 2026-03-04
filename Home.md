# Backend Service Documentation

Welcome to the Backend wiki! This service contains the core warehouse management business logic including order management, inventory tracking, and the AI pallet piling optimization algorithm.

> **Note:** For system architecture, deployment, and API gateway details, see [Architecture Documentation](https://github.com/AI-Pallet-Piler/Architecture/wiki)

## Table of Contents
1. [Overview](#overview)
2. [Core Features](#core-features)
3. [API Endpoints](#api-endpoints)
4. [Database Models](#database-models)
5. [Services](#services)
6. [Setup & Running](#setup--running)

---

## Overview

The Backend is a **FastAPI-based REST API** that serves as the main business logic layer for the warehouse management system. It handles:

- 📦 **Order Management** - Create, retrieve, and track orders
- 🔄 **Inventory Tracking** - Real-time inventory updates
- 🧮 **Pallet Optimization** - AI-powered bin packing using Google OR-Tools
- 👥 **User Management** - User credential validation (Pickers, managers, admins)
- 📊 **Reporting** - Order statistics and performance metrics

**Technology Stack:**
- FastAPI (Python 3.11+)
- SQLModel + SQLAlchemy (Async ORM)
- PostgreSQL (Data persistence)
- Google OR-Tools (Constraint Programming Solver)

---

## Core Features

### 🧮 AI Pallet Piling Algorithm
Uses **Google OR-Tools Constraint Programming Solver** to optimize pallet arrangements with:
- **Multi-dimensional packing** - Maximizes space efficiency
- **Hardware constraints** - Respects pallet weight limits and dimensions
- **Fragility handling** - Prevents stacking fragile items
- **Product clustering** - Groups similar items together

**See:** [Pallet Piling Algorithm Details](Piler-Algorithm)

### 🔄 Automatic Order Processing
- **PalletPiler Service** runs in background
- Automatically processes new orders (status = `pending`)
- Generates optimal packing plans
- Updates order status through workflow

### 🔐 Credential Validation
- Validates user login credentials against database
- Supports three user roles: `picker`, `manager`, `admin`
- Integrates with Security API for token generation

---

## API Endpoints

All endpoints are prefixed with `/api/v1` when routed through the API Gateway.

### Orders
```
GET    /api/v1/orders              - List all orders (with filtering)
GET    /api/v1/orders/{id}         - Get order by ID
POST   /api/v1/orders              - Create new order
PUT    /api/v1/orders/{id}         - Update order
DELETE /api/v1/orders/{id}         - Delete order
PUT    /api/v1/orders/{id}/status  - Update order status
```

### Products
```
GET    /api/v1/products            - List all products
GET    /api/v1/products/{id}       - Get product by ID
POST   /api/v1/products            - Create product
PUT    /api/v1/products/{id}       - Update product
DELETE /api/v1/products/{id}       - Delete product
```

### Inventory
```
GET    /api/v1/inventory           - List inventory with locations
GET    /api/v1/inventory/{id}      - Get inventory by ID
PUT    /api/v1/inventory/{id}      - Update inventory quantities
```

### Users (User Service)
```
GET    /api/v1/users               - List all users
GET    /api/v1/users/{id}          - Get user by ID
GET    /api/v1/users/by-email      - Get user by email
POST   /api/v1/users               - Create user
PUT    /api/v1/users/{id}          - Update user
DELETE /api/v1/users/{id}          - Delete user
```

### Authentication (Internal Service)
```
POST   /api/v1/auth/validate       - Validate credentials (called by Security API only)
```

### Reports
```
GET    /api/v1/reports/dashboard   - Dashboard statistics
GET    /api/v1/reports/orders      - Order statistics  
GET    /api/v1/reports/inventory   - Inventory statistics
```

### Health
```
GET    /health                     - Database connectivity test
GET    /                           - Service status
```

---

## Database Models

### User
```
user_id (UUID, primary key)
name (String)
email (String, unique, indexed)
badge_number (String, nullable, unique)
hashed_password (String)
role (Enum: admin | manager | picker)
created_at (DateTime)
updated_at (DateTime)
last_login (DateTime, nullable)
```

### Product
```
product_id (UUID, primary key)
name (String)
sku (String, unique, indexed)
description (String)
width (Int) - cm
depth (Int) - cm
height (Int) - cm
weight (Float) - kg
created_at (DateTime)
updated_at (DateTime)
```

### Order
```
order_id (UUID, primary key)
customer_name (String)
total_items (Int)
total_weight (Float)
total_lines (Int)
status (Enum: pending | picking | packing | shipped | cancelled)
priority (Int, 1-5)
created_at (DateTime)
updated_at (DateTime)
completed_at (DateTime, nullable)
pallets (Int) - Allocated pallets for order
packing_plan (JSON) - Optimization result from pallet piler
```

### OrderItem
```
item_id (UUID, primary key)
order_id (UUID, FK → Order)
product_id (UUID, FK → Product)
quantity (Int)
unit_weight (Float)
created_at (DateTime)
```

### Inventory
```
inventory_id (UUID, primary key)
product_id (UUID, FK → Product)
warehouse_location (String) - e.g., "A-01-02"
quantity_on_hand (Int)
quantity_reserved (Int)
last_updated (DateTime)
```

---

## Services

### PalletPiler Service (Background Worker)
**Location:** `app/services/packing_service.py`  
**Type:** AsyncIO background task (runs continuously)

**Purpose:** Automatically process orders using the pallet piling algorithm

**Process:**
1. Queries for orders with status = `pending`
2. Fetches order items and product dimensions
3. Calls AI pallet piling algorithm
4. Generates packing plan (JSON)
5. Updates order status → `processing`
6. Stores packing plan in database for picker reference

**Trigger:** Runs automatically when app starts in `lifespan` hook

---

## Setup & Running

### Prerequisites
- Python 3.11+
- PostgreSQL 13+
- Docker & Docker Compose (recommended)

### Local Development
```bash
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### Docker
```bash
cd Architecture
docker compose up backend -d
docker compose logs backend -f
```

### Database Setup
- SQLModel creates tables automatically on startup
- Test users seeded via `add_initial_users.py`:
  - Admin: admin@example.com / admin123
  - Manager: manager@example.com / manager123
  - Picker: picker@example.com / picker123
- Test orders created via `add_initial_orders.py`

### Verify Setup
```bash
# Check health
curl http://localhost:8000/health

# View API docs (Swagger)
curl http://localhost:8000/docs
```

---

## Architecture Notes

### Important Implementation Details
- ✅ **Async/Await Throughout** - Uses asyncio for database and I/O operations
- ✅ **Type Hints** - All models use Pydantic for request/response validation
- ✅ **SQLModel** - Combines SQLAlchemy ORM with Pydantic models
- ✅ **CORS Enabled** - Configured for frontends on ports 5173, 3000, 8080

### Request Path
```
Client → API Gateway (/api/v1/*) → Backend → PostgreSQL
```

### Response Models
All responses include:
```python
{
  "data": {...},           # Primary response data
  "status": "success",     # success | error
  "code": 200,            # HTTP status code
  "timestamp": "...",     # ISO 8601 timestamp
  "request_id": "..."     # Tracing ID from gateway
}
```

---

## Related Documentation

- **[Pallet Piling Algorithm](Piler-Algorithm)** - Detailed algorithm documentation with examples
- **[System Architecture](https://github.com/AI-Pallet-Piler/Architecture/wiki)** - Full system design and data flow
- **[API Gateway](https://github.com/AI-Pallet-Piler/API-gateway/wiki)** - Request routing and middleware
- **[Security API](https://github.com/AI-Pallet-Piler/Security-API/wiki)** - Authentication and token management
- **[Setup Guide](https://github.com/AI-Pallet-Piler/Architecture/blob/main/README.md)** - Docker Compose setup
---

## Contributing

When modifying the backend:
1. Update relevant database models in `app/models/`
2. Create/update endpoint routers in `app/api/v1/endpoints/`
3. Add business logic to `app/services/`
4. Add background tasks to `app/services/`
5. Test against existing test data
6. Update this documentation for new features


