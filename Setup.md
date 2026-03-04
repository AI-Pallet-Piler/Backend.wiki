# Backend Setup & Running

Setup instructions and development guide for the Backend service.

---


## Prerequisites

### System Requirements
- **OS:** Linux, macOS, or Windows with WSL2
- **RAM:** Minimum 4GB (8GB recommended)
- **Disk:** 2GB free space

### Software Requirements

1. **Python 3.11+**
   ```bash
   python --version  # Should be 3.11 or higher
   ```

2. **PostgreSQL 13+**
   - Running locally or via Docker
   - Database created and accessible

3. **Docker & Docker Compose** (recommended)
   - For containerized deployment
   - Includes all dependencies

---

## Quick Start (Docker)

### 1. Start with Docker Compose

From the `Architecture` directory:

```bash
cd Architecture
docker compose up backend -d
```

This will:
- Start PostgreSQL (if not running)
- Build Backend image
- Run database migrations
- Seed initial data
- Start the service on port 8000

### 2. Verify Service

```bash
# Check health
curl http://localhost:8000/health

# View logs
docker compose logs backend -f

# Stop service
docker compose stop backend
```

### 3. Access API Documentation

Open in browser:
- **Swagger UI:** http://localhost:8000/docs
- **ReDoc:** http://localhost:8000/redoc

---

## Local Development

### 1. Clone Repository

```bash
git clone https://github.com/AI-Pallet-Piler/Backend.git
cd Backend
```

### 2. Create Virtual Environment

```bash
python -m venv venv

# Activate (Linux/macOS)
source venv/bin/activate

# Activate (Windows)
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

**Key Dependencies:**
- `fastapi` - Web framework
- `sqlmodel` - ORM (SQLAlchemy + Pydantic)
- `asyncpg` - Async PostgreSQL driver
- `ortools` - Google OR-Tools for algorithm
- `uvicorn` - ASGI server

### 4. Configure Environment

Create `.env` file:

```bash
# Database
DATABASE_URL=postgresql+asyncpg://admin:password@localhost:5432/ai_pallet_piler

# Service
BACKEND_PORT=8000
LOG_LEVEL=INFO
```

### 5. Initialize Database

```bash
# Start PostgreSQL (if not running)
docker run -d \
  --name postgres \
  -e POSTGRES_USER=admin \
  -e POSTGRES_PASSWORD=password \
  -e POSTGRES_DB=ai_pallet_piler \
  -p 5432:5432 \
  postgres:13

# Tables are created automatically on first run
```

### 6. Seed Test Data

```bash
# Create initial users
python app/add_initial_users.py

# Create sample orders
python app/add_initial_orders.py
```

**Test Users Created:**
| Email | Password | Badge | Role |
|-------|----------|-------|------|
| admin@example.com | admin123 | A1001 | admin |
| manager@example.com | manager123 | M2002 | manager |
| picker@example.com | picker123 | P3003 | picker |

### 7. Run Development Server

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

**Options:**
- `--reload` - Auto-reload on code changes
- `--host 0.0.0.0` - Accept external connections
- `--port 8000` - Listen on port 8000
- `--log-level debug` - Verbose logging

---

## Project Structure

```
backend/
├── app/
│   ├── __init__.py
│   ├── main.py                       # FastAPI app entry point, lifespan, CORS, router registration
│   ├── db.py                         # Async engine, session factory, create_tables()
│   ├── add_initial_users.py          # User seed script (runs on startup)
│   ├── add_initial_orders.py         # Order + navigation seed script (runs on startup)
│   ├── algorithms/
│   │   └── PalletPiler/
│   │       ├── piler.py              # Core OR-Tools constraint solver
│   │       ├── piler_adapter.py      # DB → solver bridge
│   │       └── Pallets_Json/         # Generated pallet instruction JSON files
│   ├── api/
│   │   └── v1/
│   │       └── endpoints/
│   │           ├── auth.py           # POST /auth/validate
│   │           ├── inventory.py      # CRUD for inventory
│   │           ├── navigation.py     # Warehouse map, routing
│   │           ├── orders.py         # Orders + pallet instructions
│   │           ├── products.py       # CRUD for products
│   │           ├── reports.py        # Issue reports
│   │           ├── users.py          # User management
│   │           └── user_service_users.py  # Internal user-service endpoint
│   ├── core/
│   │   ├── config.py                 # Application settings
│   │   └── security.py              # bcrypt password hashing/verification
│   ├── models/
│   │   └── models.py                 # All SQLModel table definitions + enums
│   ├── navigation/
│   │   ├── config.py                 # Warehouse config loader
│   │   ├── warehouse_generator.py    # Procedural map generation
│   │   ├── postgis_exporter.py       # Save map to PostGIS database
│   │   ├── routing.py                # Shortest-path routing service
│   │   └── data/
│   │       └── warehouse_config.yaml # Default warehouse layout config
│   └── services/
│       └── packing_service.py        # Event listener + async queue processor
├── requirements.txt
├── Dockerfile
├── Dockerfile.postgis
└── README.md
```

---

## Testing

### Manual Testing

```bash
# List orders
curl http://localhost:8000/api/v1/orders

# Create order
curl -X POST http://localhost:8000/api/v1/orders \
  -H "Content-Type: application/json" \
  -d '{
    "order_number": "ORD-MANUAL-001",
    "customer_name": "Test Corp",
    "priority": 1,
    "order_lines": [
      {"product_id": 1, "quantity_ordered": 10}
    ]
  }'


# Check health
curl http://localhost:8000/health
```

### Integration Tests

```bash
# Run tests (if implemented)
pytest tests/

# With coverage
pytest --cov=app tests/
```

---

## Troubleshooting

### Database Connection Issues

**Error:** `Connection refused`

**Solutions:**
```bash
# Check PostgreSQL is running
docker ps | grep postgres

# Test connection
psql -U admin -d ai_pallet_piler -h localhost

# Check DATABASE_URL in .env
echo $DATABASE_URL
```

### Port Already in Use

**Error:** `Address already in use`

**Solutions:**
```bash
# Find process using port 8000
lsof -i :8000         # Linux/macOS
netstat -ano | findstr :8000  # Windows

# Kill process or use different port
uvicorn app.main:app --port 8001
```

### Import Errors

**Error:** `ModuleNotFoundError`

**Solutions:**
```bash
# Ensure virtual environment is activated
source venv/bin/activate

# Reinstall dependencies
pip install -r requirements.txt

# Check Python path
python -c "import sys; print(sys.path)"
```

### Database Migration Issues

**Error:** Tables not created

**Solutions:**
```bash
# Drop and recreate database
dropdb ai_pallet_piler
createdb ai_pallet_piler

# Restart service (tables auto-create)
uvicorn app.main:app --reload
```

---

## Production Deployment

### Environment Variables

Use production-ready values:

```bash
DATABASE_URL=postgresql+asyncpg://user:secure_pass@prod-db:5432/db
LOG_LEVEL=WARNING
```

### Docker Build

```bash
docker build -t ai-pallet-piler-backend:latest .
docker run -d \
  -p 8000:8000 \
  --env-file .env \
  ai-pallet-piler-backend:latest
```

### Security Checklist

- [ ] Use strong database credentials
- [ ] Enable HTTPS/TLS
- [ ] Configure firewall rules (only allow gateway access)
- [ ] Set up database connection pooling
- [ ] Enable query logging for audit
- [ ] Regular security updates
- [ ] Rotate credentials periodically

---

## Related Documentation

- [API Endpoints](API-Endpoints.md) - REST API reference
- [Database Models](Database-Models.md) - Data schemas
- [Services](Services.md) - Background services
- [System Setup](https://github.com/AI-Pallet-Piler/Architecture/wiki/Setup-and-Installation) - Full system deployment