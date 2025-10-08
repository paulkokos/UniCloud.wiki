# Getting Started

This guide will help you set up UniCloud for local development.

## Prerequisites

### Required Software

- **Java 17** or higher
- **Maven 3.9+**
- **Docker & Docker Compose**
- **Git**
- **PostgreSQL 15** (or use Docker)

### Optional Tools

- IntelliJ IDEA (recommended IDE)
- DBeaver or pgAdmin (database GUI)
- Postman (API testing)

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/paulkokos/UniCloud.git
cd UniCloud
```

### 2. Set Up Environment Variables

Copy the environment template:

```bash
cp .env.template .env
```

Edit `.env` and configure:

```bash
# Database
DB_PASSWORD=your_secure_password
REDIS_PASSWORD=your_redis_password

# JWT
JWT_SECRET=your-256-bit-secret-key-here

# OAuth (optional for now)
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
```

### 3. Start Services with Docker

```bash
docker compose up -d postgres redis
```

Wait for PostgreSQL to be ready:

```bash
docker compose logs -f postgres
# Wait for "database system is ready to accept connections"
```

### 4. Build the Project

```bash
mvn clean install
```

### 5. Run Database Migrations

Migrations run automatically on application startup via Flyway.

### 6. Start the Backend

```bash
mvn spring-boot:run -pl unicloud-backend
```

Or use the startup script:

```bash
./scripts/startup/start-backend.sh
```

The backend will be available at: http://localhost:8080/api

### 7. Verify Installation

Check health endpoint:

```bash
curl http://localhost:8080/api/actuator/health
```

Expected response:
```json
{
  "status": "UP"
}
```

## Running Tests

### Unit Tests

```bash
mvn test
```

### Integration Tests

```bash
mvn verify -Dgroups=integration
```

### All Tests

```bash
mvn clean verify
```

## Development Workflow

### Start Full Stack

```bash
./scripts/startup/start-fullstack.sh
```

This starts:
- PostgreSQL (Docker)
- Redis (Docker)
- Backend API
- Desktop Application

### Stop Services

```bash
docker compose down
```

## Next Steps

- Read the [Architecture](Architecture) guide
- Check the [Development Guide](Development-Guide)
- Explore the [API Documentation](API-Documentation)

## Troubleshooting

Having issues? See the [Troubleshooting](Troubleshooting) page.
