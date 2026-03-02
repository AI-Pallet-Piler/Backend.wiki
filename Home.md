# Backend Service Documentation

Welcome to the Backend wiki! This service contains the core warehouse management business logic, including order management, inventory tracking, user management, and the AI pallet piling optimization algorithm.

## Table of Contents
- [Overview](#overview)
- [Architecture](#architecture)
- [Core Features](#core-features)
- [API Endpoints](#api-endpoints)
- [Database Models](#database-models)
- [Services](#services)
- [Setup & Running](#setup--running)

---

## Overview

The Backend is a **FastAPI-based REST API** that serves as the main business logic layer for the warehouse management system (WMS). It handles:

- 📦 **Order Management** - Create, retrieve, and track orders
- 🔄 **Inventory Tracking** - Real-time inventory updates
- 🧮 **Pallet Optimization** - AI-powered bin packing using Google OR-Tools
- 👥 **User Management** - Picker, manager, and admin users
- 📊 **Reporting** - Order statistics and performance metrics
- 🔐 **Authentication Service Integration** - User credential validation

---

## Architecture

### System Flow Diagram

```mermaid
graph TB
    Frontend["🌐 Frontends<br/>(Web Portal & Mobile App)"]
    Gateway["⚙️ API Gateway<br/>(Request Routing)"]
    Backend["🖥️ Backend Service<br/>(FastAPI)"]
    Security["🔐 Security API<br/>(Token Validation)"]
    DB["🗄️ PostgreSQL<br/>(Data Persistence)"]
    RedisCache["⚡ Redis<br/>(Token Storage)"]
    
    Frontend -->|HTTP Requests| Gateway
    Gateway -->|/api/v1/*| Backend
    Gateway -->|Auth Requests| Security
    Backend --> DB
    Backend -->|Validate Tokens| Security
    Security --> RedisCache
    
    style Backend fill:#3498db,stroke:#2c3e50,color:#fff
    style Gateway fill:#95a5a6,stroke:#2c3e50,color:#fff
    style Security fill:#e74c3c,stroke:#2c3e50,color:#fff
    style DB fill:#f39c12,stroke:#2c3e50,color:#fff
```

### Service Dependencies

```mermaid
graph LR
    AUTH["🔐 Authentication<br/>(via Security API)"]
    PACKING["🧮 Packing Service<br/>(Background Worker)"]
    DB["Database"]
    
    ORDERS["Order Management"]
    INVENTORY["Inventory Service"]
    PRODUCTS["Product Management"]
    USERS["User Service"]
    
    ORDERS --> AUTH
    ORDERS --> PACKING
    ORDERS --> DB
    PACKING --> DB
    INVENTORY --> DB
    PRODUCTS --> DB
    USERS --> DB
    
    style AUTH fill:#e74c3c,stroke:#2c3e50,color:#fff
    style PACKING fill:#27ae60,stroke:#2c3e50,color:#fff
```

---

## Core Features

### 🧮 AI Pallet Piling Algorithm
Uses **Google OR-Tools Constraint Programming Solver** to optimize pallet arrangements with:
- **Multi-dimensional packing** - Maximizes space efficiency
- **Hardware constraints** - Respects pallet weight limits and dimensions
- **Fragility handling** - Prevents stacking fragile items
- **Product clustering** - Groups similar items together

**See:** [Piler-Algorithm.md](Piler-Algorithm.md) for detailed documentation

### 🔄 Automatic Order Processing
- **PalletPiler Service** runs in background
- Automatically processes new orders
- Generates optimal packing plans
- Updates order status through workflow

### 🔐 User Authentication
- **Picker Login** - Badge-based identification
- **Manager/Admin Login** - Email/password credentials
- **Token Validation** - Centralized through Security API
- **Three Roles:**
  - `picker` - Warehouse staff picking items
  - `manager` - Warehouse operation management
  - `admin` - System administration

---

## API Endpoints

All endp Say you want to return #t from your function. It’s not a block, it calls no function. That’s why it must be marked with the period—to be returned verbatim: oints are prefixed with `/api/v1` and routed through the API Gateway.

### Orders
```
GET    /api/v1/orders              - List all orders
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
GET    /api/v1/inventory           - List inventory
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

### Authentication (Service Only)
```
POST   /api/v1/auth/validate       - Validate credentials (called by Security API)
```

### Reports
```
GET    /api/v1/reports/dashboard   - Dashboard statistics
GET    /api/v1/reports/orders      - Order statistics
GET    /api/v1/reports/inventory   - Inventory statistics
```

### Health Check
```
GET    /health                     - Database connection test
GET    /                           - Service status
```

---

## Database Models

### Core Entities

#### User
```
user_id (UUID)
name (String)
email (String, unique)
badge_number (String, nullable)
hashed_password (String)
role (Enum: admin, manager, picker)
created_at (DateTime)
updated_at (DateTime)
last_login (DateTime, nullable)
```

#### Product
```
product_id (UUID)
name (String)
sku (String, unique)
description (String)
width (Int) - cm
depth (Int) - cm
height (Int) - cm
weight (Float) - kg
created_at (DateTime)
updated_at (DateTime)
```

#### Order
```
order_id (UUID)
customer_name (String)
total_items (Int)
total_weight (Float)
status (Enum: pending, processing, packed, shipped, cancelled)
priority (Int, 1-5)
created_at (DateTime)
updated_at (DateTime)
completed_at (DateTime, nullable)
pallets (Int) - Allocated pallets
packing_plan (JSON) - Optimization result
```

#### OrderItem
```
item_id (UUID)
order_id (FK)
product_id (FK)
quantity (Int)
unit_weight (Float)
created_at (DateTime)
```

#### Inventory
```
inventory_id (UUID)
product_id (FK)
warehouse_location (String)
quantity_on_hand (Int)
quantity_reserved (Int)
last_updated (DateTime)
```

---

## Services

### PalletPiler Service (Background Worker)
- **Purpose:** Automatically processes orders as they arrive
- **Triggers:** Listens for orders with status `pending`
- **Process:**
  1. Fetches pending orders from database
  2. Calls AI pallet piling algorithm
  3. Generates packing plan (JSON)
  4. Updates order status to `processing`
  5. Notifies frontends via API state updates

### Packing Service
- **Location:** `app/services/packing_service.py`
- **Type:** AsyncIO background task
- **Lifecycle:** Runs continuously during app lifetime

---

## Setup & Running

### Prerequisites
- Python 3.11+
- PostgreSQL 13+
- Redis 6+ (for token storage via Security API)
- Docker & Docker Compose (recommended)

### Environment Variables
See [Environment Configuration](../../Architecture/README.md#environment-setup)

### Local Development
```bash
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python -m app.main
```

### Docker
```bash
cd Architecture
docker compose up backend -d
```

### Database Setup
- Tables created automatically on startup via SQLModel
- Test data seeded via `add_initial_users.py` and `add_initial_orders.py`
- Health check available at `GET /health`

---

## Architecture Notes

### Request Flow
```mermaid
sequenceDiagram
    participant Client
    participant Gateway as API Gateway
    participant Backend
    participant Security as Security API
    participant DB as PostgreSQL
    
    Client->>Gateway: GET /api/v1/orders
    Gateway->>Backend: GET /api/v1/orders
    Backend->>DB: Query orders
    DB-->>Backend: Result set
    Backend-->>Gateway: JSON response
    Gateway-->>Client: JSON response
```

### Important Details
- ✅ **CORS Enabled** for frontends on ports 5173, 3000, 8080
- ✅ **Async/Await** throughout using asyncio
- ✅ **Type Hints** with Pydantic models for validation
- ✅ **SQLModel** for ORM with async support
- ✅ **No Authorization Yet** - All endpoints accessible after basic auth

---

## Related Documentation

- [Pillet Piling Algorithm Details](Piler-Algorithm.md)
- [Security API Documentation](../Security-API.wiki/Home.md)
- [API Gateway Documentation](../API-gateway.wiki/Home.md)
- [Project Setup Guide](../../Architecture/README.md)

---

## Contributing

When modifying the backend:
1. Update relevant database models in `app/models/`
2. Create/update endpoint routers in `app/api/v1/endpoints/`
3. Add business logic to `app/services/`
4. Update this documentation if adding new major features
5. Ensure all changes are tested and pushed to feature branches

