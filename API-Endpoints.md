# Backend API Endpoints

Complete reference for all Backend service REST API endpoints.

> **Note:** All endpoints are prefixed with `/api/v1` when routed through the API Gateway.

---

## Orders

Manage customer orders and packing workflows.

### List Orders
```
GET /api/v1/orders
```
**Query Parameters:**
- `status` - Filter by order status (pending, picking, packing, shipped, cancelled)
- `customer_name` - Filter by customer name
- `skip` - Pagination offset (default: 0)
- `limit` - Results per page (default: 100)

**Response:**
```json
{
  "data": [
    {
      "order_id": "550e8400-...",
      "customer_name": "Acme Corp",
      "status": "pending",
      "total_items": 150,
      "pallets": 2,
      "created_at": "2026-03-01T10:00:00Z"
    }
  ],
  "status": "success",
  "code": 200
}
```

### Get Order by ID
```
GET /api/v1/orders/{id}
```

### Create Order
```
POST /api/v1/orders
```
**Request Body:**
```json
{
  "customer_name": "Acme Corp",
  "priority": 3,
  "items": [
    {
      "product_id": "550e8400-...",
      "quantity": 50
    }
  ]
}
```

### Update Order
```
PUT /api/v1/orders/{id}
```

### Delete Order
```
DELETE /api/v1/orders/{id}
```

### Update Order Status
```
PUT /api/v1/orders/{id}/status
```
**Request Body:**
```json
{
  "status": "picking"
}
```

---

## Products

Manage product catalog and dimensions.

### List Products
```
GET /api/v1/products
```

### Get Product by ID
```
GET /api/v1/products/{id}
```

### Create Product
```
POST /api/v1/products
```
**Request Body:**
```json
{
  "name": "Widget A",
  "sku": "WDG-A-001",
  "description": "Standard widget",
  "width": 20,
  "depth": 15,
  "height": 10,
  "weight": 2.5
}
```

### Update Product
```
PUT /api/v1/products/{id}
```

### Delete Product
```
DELETE /api/v1/products/{id}
```

---

## Inventory

Track inventory levels and warehouse locations.

### List Inventory
```
GET /api/v1/inventory
```
**Response includes:**
- Product details
- Warehouse location
- Quantity on hand
- Quantity reserved

### Get Inventory by ID
```
GET /api/v1/inventory/{id}
```

### Update Inventory
```
PUT /api/v1/inventory/{id}
```
**Request Body:**
```json
{
  "quantity_on_hand": 500,
  "quantity_reserved": 50
}
```

---

## Users

Manage user accounts and credentials.

### List Users
```
GET /api/v1/users
```

### Get User by ID
```
GET /api/v1/users/{id}
```

### Get User by Email
```
GET /api/v1/users/by-email?email=user@example.com
```

### Create User
```
POST /api/v1/users
```
**Request Body:**
```json
{
  "name": "John Picker",
  "email": "john@warehouse.com",
  "badge_number": "P1001",
  "password": "secure_password",
  "role": "picker"
}
```

### Update User
```
PUT /api/v1/users/{id}
```

### Delete User
```
DELETE /api/v1/users/{id}
```

---

## Authentication (Internal)

**Security API Only** - These endpoints are called exclusively by the Security API service.

### Validate Credentials
```
POST /api/v1/auth/validate
```
**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```
**OR**
```json
{
  "badge_number": "P1001"
}
```

**Response:**
```json
{
  "data": {
    "user_id": "550e8400-...",
    "email": "user@example.com",
    "role": "picker",
    "name": "John Picker"
  },
  "status": "success",
  "code": 200
}
```

---

## Reports

Generate analytics and statistics.

### Dashboard Statistics
```
GET /api/v1/reports/dashboard
```
**Returns:**
- Total orders (all time)
- Pending orders
- Active orders
- Completed orders (today, this week, this month)
- Inventory levels

### Order Statistics
```
GET /api/v1/reports/orders
```
**Query Parameters:**
- `start_date` - Filter from date
- `end_date` - Filter to date
- `status` - Filter by status

### Inventory Statistics
```
GET /api/v1/reports/inventory
```
**Returns:**
- Low stock alerts
- Out of stock products
- Total inventory value
- Warehouse utilization

---

## Health

Service health and status checks.

### Database Health Check
```
GET /health
```
**Response:**
```json
{
  "status": "healthy",
  "database": "connected",
  "timestamp": "2026-03-04T10:00:00Z"
}
```

### Service Status
```
GET /
```
**Response:**
```json
{
  "service": "Backend API",
  "version": "1.0.0",
  "status": "running"
}
```

---

## Response Format

All successful responses follow this structure:

```json
{
  "data": {...},           // Response payload
  "status": "success",     // success | error
  "code": 200,            // HTTP status code
  "timestamp": "...",     // ISO 8601 timestamp
  "request_id": "..."     // Tracing ID (from gateway)
}
```

## Error Responses

```json
{
  "detail": "Error message",
  "status": "error",
  "code": 400,
  "timestamp": "..."
}
```

**Status Codes:**
- `200` - Success
- `201` - Created
- `400` - Bad Request
- `401` - Unauthorized
- `404` - Not Found
- `409` - Conflict (duplicate)
- `500` - Server Error

---

## Interactive Documentation

Access Swagger UI at: **http://localhost:8000/docs**

---

## Related Documentation

- [Database Models](Database-Models.md) - Data schemas and relationships
- [Services](Services.md) - Background services architecture
- [System API Documentation](https://github.com/AI-Pallet-Piler/Architecture/wiki/API-Documentation) - Gateway-level API reference
