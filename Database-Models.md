# Database Models

Complete reference for all database models and schemas in the Backend service.

---

## Overview

The Backend uses **SQLModel** (SQLAlchemy + Pydantic) for:
- Type-safe database operations
- Async query support
- Automatic validation
- Request/response serialization

**Database:** PostgreSQL 13+  
**ORM:** SQLAlchemy (async)  
**Validation:** Pydantic

---

## Core Models

### User

Represents warehouse users (pickers, managers, admins).

```python
user_id: UUID              # Primary key
name: String               # Full name
email: String              # Unique, indexed
badge_number: String       # Nullable, unique (for pickers)
hashed_password: String    # Bcrypt hashed
role: Enum                 # admin | manager | picker
created_at: DateTime       # Account creation
updated_at: DateTime       # Last modification
last_login: DateTime       # Nullable, last login timestamp
```

**Indexes:**
- `email` (unique)
- `badge_number` (unique)

**Relationships:**
- None (used by Security API for auth)

**Example:**
```json
{
  "user_id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "John Picker",
  "email": "john@warehouse.com",
  "badge_number": "P1001",
  "role": "picker",
  "created_at": "2026-01-15T00:00:00Z",
  "last_login": "2026-03-04T09:30:00Z"
}
```

---

### Product

Product catalog with physical dimensions.

```python
product_id: UUID           # Primary key
name: String               # Product name
sku: String                # Stock Keeping Unit (unique, indexed)
description: String        # Product description
width: Integer             # Width in cm
depth: Integer             # Depth in cm
height: Integer            # Height in cm
weight: Float              # Weight in kg
created_at: DateTime       # Creation timestamp
updated_at: DateTime       # Last modification
```

**Indexes:**
- `sku` (unique)

**Relationships:**
- `order_items` → Many OrderItem records
- `inventory` → Many Inventory records

**Example:**
```json
{
  "product_id": "550e8400-...",
  "name": "Widget A",
  "sku": "WDG-A-001",
  "description": "Standard warehouse widget",
  "width": 20,
  "depth": 15,
  "height": 10,
  "weight": 2.5,
  "created_at": "2026-01-01T00:00:00Z"
}
```

---

### Order

Customer orders with packing plans.

```python
order_id: UUID             # Primary key
customer_name: String      # Customer name
total_items: Integer       # Total item count
total_weight: Float        # Total weight (kg)
total_lines: Integer       # Number of distinct products
status: Enum               # pending | picking | packing | shipped | cancelled
priority: Integer          # 1-5 (1=lowest, 5=highest)
created_at: DateTime       # Order creation
updated_at: DateTime       # Last modification
completed_at: DateTime     # Nullable, completion timestamp
pallets: Integer           # Number of allocated pallets
packing_plan: JSON         # Pallet piling algorithm result
```

**Status Workflow:**
```
pending → picking → packing → shipped
   ↓
cancelled (from any state)
```

**Indexes:**
- `status` (for efficient queries)
- `customer_name`

**Relationships:**
- `items` → Many OrderItem records

**Example:**
```json
{
  "order_id": "550e8400-...",
  "customer_name": "Acme Corp",
  "total_items": 150,
  "total_weight": 375.5,
  "total_lines": 3,
  "status": "pending",
  "priority": 3,
  "pallets": 2,
  "packing_plan": {
    "pallets": [
      {
        "pallet_number": 1,
        "items": [...]
      }
    ]
  },
  "created_at": "2026-03-02T10:00:00Z"
}
```

---

### OrderItem

Line items for orders (links orders to products).

```python
item_id: UUID              # Primary key
order_id: UUID             # Foreign key → Order
product_id: UUID           # Foreign key → Product
quantity: Integer          # Quantity ordered
unit_weight: Float         # Weight per unit (kg)
created_at: DateTime       # Creation timestamp
```

**Relationships:**
- `order` → Belongs to Order
- `product` → References Product

**Example:**
```json
{
  "item_id": "550e8400-...",
  "order_id": "550e8400-...",
  "product_id": "550e8400-...",
  "quantity": 50,
  "unit_weight": 2.5,
  "created_at": "2026-03-02T10:00:00Z"
}
```

---

### Inventory

Warehouse inventory tracking.

```python
inventory_id: UUID         # Primary key
product_id: UUID           # Foreign key → Product
warehouse_location: String # Location code (e.g., "A-01-02")
quantity_on_hand: Integer  # Available stock
quantity_reserved: Integer # Reserved for orders
last_updated: DateTime     # Last inventory update
```

**Indexes:**
- `product_id`
- `warehouse_location`

**Relationships:**
- `product` → References Product

**Example:**
```json
{
  "inventory_id": "550e8400-...",
  "product_id": "550e8400-...",
  "warehouse_location": "A-01-02",
  "quantity_on_hand": 500,
  "quantity_reserved": 50,
  "last_updated": "2026-03-04T08:00:00Z"
}
```

---

## Entity Relationship Diagram

```mermaid
erDiagram
    Order ||--o{ OrderItem : contains
    Product ||--o{ OrderItem : "ordered in"
    Product ||--o{ Inventory : "stocked as"
    
    Order {
        UUID order_id PK
        String customer_name
        Integer total_items
        Enum status
        Integer priority
        JSON packing_plan
        DateTime created_at
    }
    
    OrderItem {
        UUID item_id PK
        UUID order_id FK
        UUID product_id FK
        Integer quantity
        Float unit_weight
    }
    
    Product {
        UUID product_id PK
        String sku UK
        String name
        Integer width
        Integer depth
        Integer height
        Float weight
    }
    
    Inventory {
        UUID inventory_id PK
        UUID product_id FK
        String warehouse_location
        Integer quantity_on_hand
        Integer quantity_reserved
    }
    
    User {
        UUID user_id PK
        String email UK
        String badge_number UK
        Enum role
        String hashed_password
    }
```

---

## Database Initialization

### Auto-Creation

Tables are created automatically on service startup using SQLModel's `create_all()`.

### Seed Data

Test data is seeded via initialization scripts:

**Users** (`add_initial_users.py`):
- Admin: admin@example.com / admin123
- Manager: manager@example.com / manager123
- Picker: picker@example.com / picker123

**Orders** (`add_initial_orders.py`):
- Sample orders with various statuses
- Test products and inventory

---

## Query Optimization

### Indexes

Performance indexes are created for:
- `users.email` (unique)
- `users.badge_number` (unique)
- `products.sku` (unique)
- `orders.status` (filter queries)
- `inventory.product_id` (joins)

### Connection Pool

Async connection pool configured in `app/db.py`:
- Min connections: 5
- Max connections: 20
- Pool timeout: 30s

---

## Related Documentation

- [API Endpoints](API-Endpoints.md) - REST API reference
- [Services](Services.md) - Background services using these models
- [Pallet Piling Algorithm](Piler-Algorithm.md) - How packing_plan is generated
