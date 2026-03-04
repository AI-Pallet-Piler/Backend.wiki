# Database Models

Complete reference for all database models and schemas in the Backend service.

---

## Overview

The Backend uses **SQLModel** (SQLAlchemy + Pydantic) for type-safe, async database operations with automatic validation.

**Database:** PostgreSQL 13+ with **PostGIS** and **pgRouting** extensions  
**ORM:** SQLAlchemy (async) + SQLModel  
**Validation:** Pydantic  
**All primary keys:** Integer (auto-increment)

---

## Enums

| Enum | Values |
|------|--------|
| `UserRole` | `admin`, `manager`, `picker` |
| `OrderStatus` | `new`, `ready`, `picking`, `packing`, `shipped`, `cancelled` |
| `LocationType` | `picking`, `reserve`, `bulk` |
| `PalletStatus` | `building`, `finished`, `shipped` |
| `Rotation` | `0`, `90` |
| `PickTaskStatus` | `pending`, `picked`, `completed` |
| `IssueType` | `damage`, `missing`, `blocked`, `other` |

---

## Core Models

### User

Represents warehouse users (pickers, managers, admins).

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `user_id` | Integer | PK, auto-increment | |
| `name` | String (150) | required | Full name |
| `email` | String (255) | unique, indexed | Login identifier |
| `badge_number` | String (50) | unique, indexed | Badge scan login |
| `hashed_password` | String (255) | required | Bcrypt hashed |
| `role` | UserRole | required | `admin` / `manager` / `picker` |
| `created_at` | DateTime | default now | |
| `updated_at` | DateTime | default now | |
| `last_login` | DateTime | nullable | |

---

### Product

Product catalog with physical dimensions and handling flags used by the packing algorithm.

| Column | Type | Default | Notes |
|--------|------|---------|-------|
| `product_id` | Integer | PK, auto | |
| `sku` | String (50) | unique, indexed | Stock Keeping Unit |
| `name` | String (150) | required | |
| `description` | String | nullable | |
| `length_cm` | Decimal (8,2) | required | |
| `width_cm` | Decimal (8,2) | required | |
| `height_cm` | Decimal (8,2) | required | |
| `weight_kg` | Decimal (8,3) | required | |
| `is_fragile` | Boolean | `false` | Nothing can be stacked on top |
| `is_liquid` | Boolean | `false` | Liquid product flag |
| `requires_upright` | Boolean | `false` | Box must remain upright (no tipping) |
| `max_stack_layers` | Integer | `10` | Maximum stacking layers |
| `pick_frequency` | Integer | `0`, indexed | How often this product is picked |
| `popularity_score` | Decimal (5,4) | `0`, indexed | Derived popularity metric |
| `created_at` | DateTime | default now | |
| `updated_at` | DateTime | default now | |

---

### Location

A physical bin/slot in the warehouse with spatial coordinates.

| Column | Type | Notes |
|--------|------|-------|
| `location_id` | Integer | PK |
| `location_code` | String (20) | unique, e.g. `A-01-01` |
| `shelf_id` | Integer | FK → `shelves` (nullable) |
| `aisle` | String (10) | nullable |
| `rack` | String (10) | nullable |
| `level` | Integer | nullable |
| `bin` | Integer | nullable |
| `x_coordinate` | Decimal (8,2) | nullable, spatial X |
| `y_coordinate` | Decimal (8,2) | nullable, spatial Y |
| `z_coordinate` | Decimal (8,2) | nullable, spatial Z |
| `max_weight_kg` | Decimal (8,2) | default 1000 |
| `max_height_cm` | Decimal (8,2) | default 200 |
| `location_type` | LocationType | `picking` / `reserve` / `bulk` |
| `is_active` | Boolean | default `true` |

---

### Inventory

Tracks stock quantity per product per location.

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `inventory_id` | Integer | PK | |
| `product_id` | Integer | FK → `products` (CASCADE delete) | |
| `location_id` | Integer | FK → `locations` | |
| `quantity` | Integer | default 0 | Current stock |

**Unique index:** `(product_id, location_id)`

---

### Order

Customer order driving the pick/pack/ship workflow.

| Column | Type | Default | Notes |
|--------|------|---------|-------|
| `order_id` | Integer | PK | |
| `order_number` | String (50) | unique | Human-readable ID e.g. `ORD-TEST-001` |
| `customer_name` | String (100) | nullable | |
| `status` | OrderStatus | `new` | Drives workflow |
| `priority` | Integer | `1` | Higher = more urgent |
| `created_at` | DateTime | default now | |
| `completed_at` | DateTime | nullable | Set when status → `packing` |
| `promised_ship_date` | DateTime | nullable | |

**Status Workflow:**
```
new → ready (packing algorithm done)
ready → picking (warehouse worker starts)
picking → packing (all items collected)
packing → shipped
* → cancelled
```

---

### OrderLine

Individual product lines within an order.

| Column | Type | Notes |
|--------|------|-------|
| `order_line_id` | Integer | PK |
| `order_id` | Integer | FK → `orders` |
| `product_id` | Integer | FK → `products` |
| `quantity_ordered` | Integer | Total quantity to pick |
| `quantity_picked` | Integer | default 0, updated by picker app |

---

### Pallet

A physical pallet assigned to an order.

| Column | Type | Default | Notes |
|--------|------|---------|-------|
| `pallet_id` | Integer | PK | |
| `pallet_code` | String (30) | unique | |
| `order_id` | Integer | FK → `orders` (nullable) | |
| `pallet_type` | String (30) | `EURO` | |
| `max_weight_kg` | Decimal (8,2) | 1000 | |
| `max_height_cm` | Decimal (8,2) | 180 | |
| `status` | PalletStatus | `building` | `building` / `finished` / `shipped` |
| `stability_score` | Decimal (5,4) | nullable | |
| `created_at` | DateTime | default now | |

---

### PalletLayer

A horizontal layer within a pallet.

| Column | Type | Notes |
|--------|------|-------|
| `layer_id` | Integer | PK |
| `pallet_id` | Integer | FK → `pallets` |
| `layer_number` | Integer | Layer index (1 = bottom) |
| `total_weight_kg` | Decimal (8,3) | nullable |
| `total_height_cm` | Decimal (8,2) | nullable |

**Unique index:** `(pallet_id, layer_number)`

---

### PalletItem

A single item placed within a pallet layer.

| Column | Type | Notes |
|--------|------|-------|
| `pallet_item_id` | Integer | PK |
| `pallet_id` | Integer | FK → `pallets` |
| `layer_id` | Integer | FK → `pallet_layers` |
| `product_id` | Integer | FK → `products` |
| `quantity` | Integer | |
| `position_x` | Decimal (6,2) | nullable, cm from pallet corner |
| `position_y` | Decimal (6,2) | nullable |
| `rotation` | Rotation | `0` or `90` degrees |

---

### StackingRule

Constraints on which products may be stacked on top of others.

| Column | Type | Notes |
|--------|------|-------|
| `rule_id` | Integer | PK |
| `product_id_top` | Integer | FK → `products` (nullable = any) |
| `product_id_bottom` | Integer | FK → `products` (nullable = any) |
| `allowed` | Boolean | default `true` |
| `max_overhang_cm` | Decimal (5,2) | default 0 |
| `reason` | String (255) | nullable |

---

### PickTask

An individual picking instruction for a warehouse worker.

| Column | Type | Notes |
|--------|------|-------|
| `task_id` | Integer | PK |
| `order_id` | Integer | FK → `orders` |
| `product_id` | Integer | FK → `products` |
| `location_id` | Integer | FK → `locations` |
| `quantity_to_pick` | Integer | |
| `sequence_number` | Integer | Optimized pick sequence |
| `status` | PickTaskStatus | `pending` / `picked` / `completed` |
| `picked_at` | DateTime | nullable |

**Index:** `(order_id, sequence_number)`

---

### Report

Issue reports filed by pickers during warehouse operations.

| Column | Type | Notes |
|--------|------|-------|
| `report_id` | Integer | PK |
| `order_id` | Integer | FK → `orders`, indexed |
| `order_number` | String (50) | nullable, denormalized |
| `task_id` | Integer | FK → `pick_tasks` (nullable) |
| `task_location` | String (50) | nullable |
| `task_sku` | String (50) | nullable |
| `issue_type` | IssueType | `damage` / `missing` / `blocked` / `other` |
| `message` | String (1000) | |
| `created_at` | DateTime | default now |

**Index:** `(order_id, created_at)`

---

## Navigation Models

Used for warehouse map and routing. Requires **PostGIS** and **pgRouting** extensions.

### Corridor

A walkable aisle/pathway in the warehouse.

| Column | Type | Notes |
|--------|------|-------|
| `corridor_id` | Integer | PK |
| `name` | String (255) | |
| `coordinates` | Text | PostGIS geometry in WKT format |
| `created_at` | DateTime | |

---

### Shelf

A physical shelf unit in the warehouse.

| Column | Type | Notes |
|--------|------|-------|
| `shelf_id` | Integer | PK |
| `name` | String (255) | |
| `coordinates` | Text | PostGIS geometry (WKT) |
| `created_at` | DateTime | |

---

### ConnectionPoint

The point where a shelf meets a corridor.

| Column | Type | Notes |
|--------|------|-------|
| `point_id` | Integer | PK |
| `connection_point_id` | Integer | External ID |
| `corridor_id` | Integer | FK → `corridors` (nullable) |
| `connection_point_coordinates` | Text | PostGIS geometry (WKT) |
| `created_at` | DateTime | |

---

### Connection

The edge linking a shelf to a corridor via a connection point.

| Column | Type | Notes |
|--------|------|-------|
| `connection_id` | Integer | PK |
| `shelf_id` | Integer | FK → `shelves` (nullable) |
| `corridor_id` | Integer | FK → `corridors` (nullable) |
| `connection_point_id` | Integer | nullable |
| `connection_coordinates` | Text | PostGIS geometry (WKT) |
| `created_at` | DateTime | |

---

### ShelfPath

Pre-calculated shortest path between any two shelves.

| Column | Type | Notes |
|--------|------|-------|
| `path_id` | Integer | PK |
| `from_shelf_id` | Integer | FK → `shelves` |
| `to_shelf_id` | Integer | FK → `shelves` |
| `total_distance` | Float | Path length in warehouse units |
| `path_coordinates` | Text | WKT LineString of the path |
| `num_segments` | Integer | Number of path segments |
| `created_at` | DateTime | |

**Unique index:** `(from_shelf_id, to_shelf_id)`

---

## Entity Relationship Diagram

```mermaid
erDiagram
    User {
        int user_id PK
        string email UK
        string badge_number UK
        enum role
        string hashed_password
    }

    Product {
        int product_id PK
        string sku UK
        string name
        decimal length_cm
        decimal width_cm
        decimal height_cm
        decimal weight_kg
        bool is_fragile
        bool requires_upright
    }

    Location {
        int location_id PK
        string location_code UK
        int shelf_id FK
        decimal x_coordinate
        decimal y_coordinate
        enum location_type
    }

    Inventory {
        int inventory_id PK
        int product_id FK
        int location_id FK
        int quantity
    }

    Order {
        int order_id PK
        string order_number UK
        string customer_name
        enum status
        int priority
        datetime created_at
        datetime completed_at
    }

    OrderLine {
        int order_line_id PK
        int order_id FK
        int product_id FK
        int quantity_ordered
        int quantity_picked
    }

    Pallet {
        int pallet_id PK
        string pallet_code UK
        int order_id FK
        enum status
    }

    PalletLayer {
        int layer_id PK
        int pallet_id FK
        int layer_number
    }

    PalletItem {
        int pallet_item_id PK
        int pallet_id FK
        int layer_id FK
        int product_id FK
        int quantity
    }

    PickTask {
        int task_id PK
        int order_id FK
        int product_id FK
        int location_id FK
        int quantity_to_pick
        int sequence_number
        enum status
    }

    Report {
        int report_id PK
        int order_id FK
        int task_id FK
        enum issue_type
        string message
    }

    Shelf {
        int shelf_id PK
        string name
        text coordinates
    }

    Corridor {
        int corridor_id PK
        string name
        text coordinates
    }

    ShelfPath {
        int path_id PK
        int from_shelf_id FK
        int to_shelf_id FK
        float total_distance
    }

    Product ||--o{ Inventory : "stocked at"
    Location ||--o{ Inventory : "holds"
    Location }o--|| Shelf : "belongs to"
    Order ||--o{ OrderLine : "contains"
    Product ||--o{ OrderLine : "ordered as"
    Order ||--o{ Pallet : "packed on"
    Pallet ||--o{ PalletLayer : "has layers"
    PalletLayer ||--o{ PalletItem : "has items"
    Product ||--o{ PalletItem : "placed as"
    Order ||--o{ PickTask : "generates"
    Product ||--o{ PickTask : "picked as"
    Location ||--o{ PickTask : "picked from"
    Order ||--o{ Report : "reported on"
    Shelf ||--o{ ShelfPath : "path from"
    Shelf ||--o{ ShelfPath : "path to"
```

---

## Database Initialization

### Auto-Creation

On service startup, `create_tables()` in `app/db.py`:
1. Enables `postgis` and `pgrouting` extensions
2. Runs `SQLModel.metadata.create_all()` to create all tables
3. Runs a safe migration to add any new columns (`completed_at`)
4. Adds any new `OrderStatus` enum values (e.g. `ready`)

### Seed Data

Test data is populated automatically on first startup via `add_initial_users.py` and `add_initial_orders.py`.

**Default Users:**
| Email | Password | Badge | Role |
|-------|----------|-------|------|
| `admin@example.com` | `admin123` | `A1001` | admin |
| `manager@example.com` | `manager123` | `M2002` | manager |
| `picker@example.com` | `picker123` | `P3003` | picker |

**Sample Orders:** Test orders (`ORD-TEST-001` through `ORD-TEST-004`) with products and inventory are also seeded.

---

## Connection Pool

Async connection pool is configured in `app/db.py` using `async_sessionmaker`. The pool is managed by SQLAlchemy's engine using `asyncpg` as the driver. Each request dependency (`get_db`) opens a session and closes it when done.

---

## Related Documentation

- [API Endpoints](API-Endpoints.md) - REST API reference
- [Services](Services.md) - Background services using these models
- [Pallet Piling Algorithm](Piler-Algorithm.md) - How pallet instructions are generated
