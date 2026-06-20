# Charcuterie Backend

Backend services for a modern charcuterie board ordering and event management platform.

This project is being built as a production-style portfolio application to demonstrate modern backend, data platform, and cloud engineering practices. The long-term goal is to support customer management, event bookings, order fulfillment, analytics, and AI-assisted business workflows for a local charcuterie business.

## Tech Stack

### API Layer

* FastAPI
* Pydantic v2
* Python 3.13

### Data Layer

* PostgreSQL
* SQLAlchemy 2.x
* Alembic

### Development Environment

* Docker
* Docker Compose
* uv

### Future Infrastructure

* FastAPI Cloud
* Neon PostgreSQL
* GitHub Actions
* OpenTelemetry
* Vercel (frontend)

---

## Architecture

```text
Frontend (Next.js)
        │
        ▼
    FastAPI
        │
        ▼
   SQLAlchemy
        │
        ▼
   PostgreSQL
```

The application follows a layered architecture:

```text
app/
├── api/          # Route definitions
├── core/         # Configuration and settings
├── db/           # Database setup and session management
├── models/       # SQLAlchemy ORM models
├── schemas/      # Pydantic request/response schemas
├── services/     # Business logic
└── main.py       # Application entrypoint
```

---

## Local Development

### Prerequisites

* Python 3.13+
* Docker
* Docker Compose
* uv

### Install Dependencies

```bash
uv sync
```

### Start PostgreSQL

```bash
docker compose up -d
```

### Verify Database

```bash
docker ps
```

Expected container:

```text
charcuterie-postgres
```

### Environment Variables

Create a `.env` file:

```env
DATABASE_URL=postgresql+psycopg://postgres:postgres@localhost:5432/charcuterie
```

### Start API

```bash
uv run python -m uvicorn app.main:app --reload
```

API will be available at:

```text
http://localhost:8000
```

Interactive API documentation:

```text
http://localhost:8000/docs
```

---

## Health Checks

Application health:

```http
GET /health
```

Database connectivity:

```http
GET /health/db
```

---

## Database Migrations

Initialize Alembic:

```bash
alembic init alembic
```

Create a migration:

```bash
alembic revision --autogenerate -m "description"
```

Apply migrations:

```bash
alembic upgrade head
```

---

## Planned Features

### Customer Management

* Customer profiles
* Contact information
* Customer history

### Event Management

* Event scheduling
* Guest counts
* Delivery details

### Order Management

* Board selection
* Pricing
* Order lifecycle tracking

### Analytics

* Revenue metrics
* Customer retention metrics
* Seasonal demand reporting

### AI Features

* Automated quote generation
* Product recommendations
* Customer segmentation
* Sales forecasting

---

## Engineering Goals

This project is intentionally designed to demonstrate skills relevant to:

* Senior Data Engineer
* Data Platform Engineer
* Full Stack Engineer
* Backend Software Engineer

Key focus areas include:

* API design
* Relational data modeling
* Database migrations
* Containerized development
* CI/CD pipelines
* Observability
* Analytics engineering
* AI application integration

---

## Project Status

Current Phase:

* [x] FastAPI application scaffolded
* [x] PostgreSQL containerized with Docker
* [x] SQLAlchemy integration
* [x] Environment configuration
* [x] Database health checks
* [ ] Domain models
* [ ] Alembic migrations
* [ ] CRUD APIs
* [ ] Authentication
* [ ] Frontend integration
* [ ] Analytics platform
* [ ] AI workflows

```
```
