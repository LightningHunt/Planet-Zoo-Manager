# Planet‑Zoo‑Manager

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0891b2?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-0d9488?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a> <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-65a30d?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-0f766e?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-9333ea?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a>
</div>

**Planet‑Zoo‑Manager** is an open‑source, cross‑platform application designed to simplify the administration and monitoring of virtual zoo environments. Whether you’re running a small local simulation or a large distributed zoo network, this tool provides a unified interface for animal data management, habitat configuration, resource allocation, and performance analytics. The project is built on modern, maintainable technologies, and it follows best practices for code quality, documentation, and community engagement.

> **Why Planet‑Zoo‑Manager?**
> • Centralized control of all zoo assets
> • Real‑time health monitoring for each animal and habitat
> • Automated reporting and alerts for staff
> • Extensible plugin architecture for future features
> • Lightweight, Docker‑ready deployment for scalability

---

## Overview

Planet‑Zoo‑Manager replaces a fragmented set of scripts and spreadsheets with a cohesive, user‑friendly experience. The core concept is to treat each animal as a first‑class citizen in the system, with its own lifecycle, dietary requirements, and environmental needs. Habitats are modeled as independent entities that can be assigned animals, track resource consumption, and report on environmental metrics such as temperature, humidity, and enrichment levels.

The application exposes two main interfaces:

1. **Web Dashboard** – a responsive, role‑based UI for zookeepers, managers, and auditors.
2. **REST API** – a well‑documented, versioned endpoint set that can be consumed by third‑party services, mobile apps, or automation pipelines.

All data is persisted in a PostgreSQL database, while Docker Compose scripts are provided for quick local setups. The codebase follows the Model‑View‑Controller pattern and is written in **Python 3.12** with **FastAPI** for the API layer and **React** (via Vite) for the front‑end. Unit tests are written with **pytest**, and integration tests use **Testcontainers** to spin up temporary database instances.

---

## Key Features

- **Animal Lifecycle Management**
 - Create, read, update, and delete (CRUD) animal records.
 - Track age, species, health status, and enrichment schedules.
 - Automatic alerts when an animal’s health metrics fall outside thresholds.

- **Habitat Configuration & Management**
 - Define habitat types (e.g., Savannah, Rainforest, Aquatic).
 - Assign animals to habitats with capacity constraints.
 - Monitor environmental parameters via simulated sensors.

- **Resource Allocation & Tracking**
 - Inventory of food supplies, enrichment items, and veterinary equipment.
 - Forecast consumption rates and trigger reorder notifications.
 - Export detailed resource usage reports in CSV and PDF.

- **Analytics & Reporting**
 - Real‑time dashboards for key performance indicators (KPIs).
 - Historical data visualizations for trends and forecasting.
 - Custom report generation with filterable date ranges and animal groups.

- **Role‑Based Access Control (RBAC)**
 - Fine‑grained permissions for zookeepers, veterinarians, managers, and auditors.
 - Audit logs capturing all data changes with timestamps and user identifiers.

- **Extensible Plugin System**
 - Plug‑in interface for adding new sensor integrations, third‑party APIs, or custom analytics modules.
 - Plugin configuration is stored in a dedicated table and can be toggled via the admin UI.

- **Docker‑Ready Deployment**
 - `docker-compose.yml` includes services for the API, front‑end, PostgreSQL, and Redis (for caching).
 - Production‑ready Dockerfiles with multi‑stage builds to keep image sizes small.

- **CI/CD Pipeline**
 - GitHub Actions automatically run tests, linting, and build Docker images on every push to `main`.
 - Security scanning with Dependabot and Trivy.

- **Internationalization (i18n)**
 - UI supports English, Spanish, French, and German out of the box.
 - Language files are stored in `public/locales` and can be extended.

---

## Configuration

Planet‑Zoo‑Manager relies on environment variables for runtime configuration. A sample `.env.example` file is provided in the repository root. Copy it to `.env` and modify accordingly.

| Variable | Description | Default |
|----------|-------------|---------|
| `POSTGRES_DB` | Database name | `planet_zoo` |
| `POSTGRES_USER` | DB user | `zoo_user` |
| `POSTGRES_PASSWORD` | DB password | `secure_password` |
| `POSTGRES_HOST` | DB host | `db` |
| `POSTGRES_PORT` | DB port | `5432` |
| `REDIS_HOST` | Cache host | `redis` |
| `REDIS_PORT` | Cache port | `6379` |
| `API_HOST` | API host (for CORS) | `http://localhost:8000` |
| `FRONTEND_URL` | Front‑end origin | `http://localhost:3000` |
| `JWT_SECRET` | Secret key for JWT tokens | `change_this_secret` |
| `JWT_ALGORITHM` | JWT signing algorithm | `HS256` |
| `JWT_EXPIRATION_MINUTES` | Token expiration | `60` |
| `ADMIN_EMAIL` | Email of the initial superuser | `admin@example.com` |
| `ADMIN_PASSWORD` | Password for the initial superuser | `Admin123!` |

**Database Migration**

After setting up the environment variables, run the following command to apply migrations:

```bash
docker compose run api alembic upgrade head
```

**Creating the Initial Superuser**

```bash
docker compose run api python manage.py create_superuser
```

You will be prompted to provide the email and password (the defaults are listed above).

---

## Usage Steps

### 1. Clone the Repository

```bash
git clone https://github.com/your-org/Planet-Zoo-Manager.git
cd Planet-Zoo-Manager
```

### 2. Set Up Environment

```bash
cp .env.example .env
# Edit .env as needed
```

### 3. Build and Start Services

```bash
docker compose up -d
```

The services will be available at:

- **API**: `http://localhost:8000/api/docs` (Swagger UI)
- **Front‑end**: `http://localhost:3000`

### 4. Log In

Navigate to the front‑end URL and log in with the superuser credentials you created earlier. From there, you can create additional users, assign roles, and begin managing animals and habitats.

### 5. API Consumption

You can interact with the API directly using tools like `curl`, Postman, or by writing scripts. Example:

```bash
curl -X POST "http://localhost:8000/api/auth/token" \
     -H "Content-Type: application/json" \
     -d '{"username":"admin@example.com","password":"Admin123!"}'
```

The response will contain an `access_token` you can use in subsequent requests:

```bash
curl -H "Authorization: Bearer <access_token>" \
     http://localhost:8000/api/animals/
```

### 6. Running Tests

```bash
docker compose run api pytest
```

All tests are located in the `tests/` directory. They cover unit tests for the business logic and integration tests for the API endpoints.

### 7. Building the Front‑end

If you wish to rebuild the front‑end locally:

```bash
docker compose run frontend npm run build
```

The build artifacts are stored in `frontend/dist/`.

---

## Troubleshooting

| Symptom | Possible Cause | Fix |
|---------|----------------|-----|
| Docker containers fail to start | Incorrect environment variable values or missing `.env` | Verify `.env` values and ensure they match the Docker Compose network |
| API returns 500 Internal Server Error on startup | Database migration not applied | Run `docker compose run api alembic upgrade head` |
| Front‑end cannot connect to API | CORS policy mismatch | Ensure `API_HOST` and `FRONTEND_URL` match the actual URLs |
| Authentication fails | Wrong JWT secret or algorithm | Check `JWT_SECRET` and `JWT_ALGORITHM` in `.env` |
| Resource inventory shows negative values | Manual data edit utility validation | Re‑import inventory data or use the API to correct entries |
| Alerts not firing | Scheduler not running | Verify that the `scheduler` service is active and that `REDIS_HOST` is reachable |
| Logs show “Connection refused” | PostgreSQL not ready | Increase `depends_on` wait time or add a health check in Docker Compose |

If the issue persists, consult the logs:

```bash
docker compose logs api
docker compose logs frontend
docker compose logs db
```

---
