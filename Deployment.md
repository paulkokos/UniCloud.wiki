# Deployment

Guide for deploying UniCloud to different environments.

## Docker Deployment

### Development Environment

For local development with hot reload:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d
```

**Services:**
- PostgreSQL: `localhost:5432`
- Redis: `localhost:6379`
- Backend: `localhost:8080` (with debug port 5005)

---

### Production Environment

1. **Build JARs**
   ```bash
   mvn clean package -DskipTests
   ```

2. **Build Docker Images**
   ```bash
   docker compose build
   ```

3. **Start Services**
   ```bash
   docker compose up -d
   ```

4. **Verify Health**
   ```bash
   curl http://localhost:8080/api/actuator/health
   ```

---

## Environment Variables

### Required Variables

Create `.env` file:

```bash
# Database
DB_PASSWORD=your_secure_password
POSTGRES_USERNAME=unicloud_user

# Redis
REDIS_PASSWORD=your_redis_password

# JWT
JWT_SECRET=your-256-bit-secret-key-minimum-32-characters

# Application
SPRING_PROFILE=production
```

### Optional Variables

```bash
# OAuth Credentials
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
MICROSOFT_CLIENT_ID=your_microsoft_client_id
MICROSOFT_CLIENT_SECRET=your_microsoft_client_secret

# Email (for notifications)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USERNAME=your_email@gmail.com
SMTP_PASSWORD=your_app_password
```

---

## Database Setup

### Initial Setup

Database is automatically initialized via Flyway migrations on first startup.

### Manual Migration

Run migrations manually:

```bash
mvn flyway:migrate -Pproduction
```

### Backup

Create database backup:

```bash
docker compose exec postgres pg_dump -U unicloud_user unicloud > backup.sql
```

Restore from backup:

```bash
docker compose exec -T postgres psql -U unicloud_user unicloud < backup.sql
```

---

## Kubernetes Deployment

### Prerequisites

- Kubernetes cluster
- kubectl configured
- Helm (optional)

### Deploy with kubectl

1. **Create Namespace**
   ```bash
   kubectl create namespace unicloud
   ```

2. **Create Secrets**
   ```bash
   kubectl create secret generic unicloud-secrets \
     --from-literal=db-password=your_password \
     --from-literal=jwt-secret=your_secret \
     -n unicloud
   ```

3. **Deploy PostgreSQL**
   ```bash
   kubectl apply -f k8s/postgres-deployment.yaml -n unicloud
   ```

4. **Deploy Backend**
   ```bash
   kubectl apply -f k8s/backend-deployment.yaml -n unicloud
   ```

5. **Verify Deployment**
   ```bash
   kubectl get pods -n unicloud
   kubectl logs -f deployment/unicloud-backend -n unicloud
   ```

---

## Cloud Platforms

### AWS (ECS)

1. **Build and Push Image**
   ```bash
   docker build -t unicloud-backend .
   docker tag unicloud-backend:latest <aws-account>.dkr.ecr.region.amazonaws.com/unicloud-backend:latest
   docker push <aws-account>.dkr.ecr.region.amazonaws.com/unicloud-backend:latest
   ```

2. **Create Task Definition**
   - Use `ecs-task-definition.json`
   - Configure environment variables

3. **Create Service**
   - Launch in ECS cluster
   - Configure load balancer
   - Set auto-scaling

### Google Cloud (Cloud Run)

```bash
gcloud builds submit --tag gcr.io/PROJECT_ID/unicloud-backend
gcloud run deploy unicloud-backend \
  --image gcr.io/PROJECT_ID/unicloud-backend \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated
```

### Azure (Container Instances)

```bash
az container create \
  --resource-group unicloud-rg \
  --name unicloud-backend \
  --image unicloud-backend:latest \
  --dns-name-label unicloud \
  --ports 8080
```

---

## CI/CD Pipeline

### GitHub Actions

Pipeline automatically:
- Runs on push to `master` branch
- Executes tests
- Builds Docker image
- Deploys to staging/production

**Workflow:** `.github/workflows/ci.yml`

### Manual Deployment

Trigger manual deployment:

```bash
gh workflow run deploy.yml
```

---

## Monitoring

### Application Logs

View logs:

```bash
# Docker
docker compose logs -f backend

# Kubernetes
kubectl logs -f deployment/unicloud-backend -n unicloud
```

### Metrics

Access Prometheus metrics:

```
http://localhost:8080/api/actuator/prometheus
```

### Health Checks

```
http://localhost:8080/api/actuator/health
```

---

## Performance Tuning

### JVM Options

Optimize for production:

```bash
JAVA_OPTS="-Xms512m -Xmx1024m -XX:+UseG1GC -XX:MaxGCPauseMillis=200"
```

### Database Connection Pool

Configure in `application.yml`:

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      connection-timeout: 20000
```

### Redis Configuration

```yaml
spring:
  redis:
    lettuce:
      pool:
        max-active: 20
        max-idle: 10
        min-idle: 5
```

---

## Security Checklist

Before deploying to production:

- [ ] Change all default passwords
- [ ] Use strong JWT secret (256-bit minimum)
- [ ] Enable HTTPS/TLS
- [ ] Configure CORS properly
- [ ] Set up firewall rules
- [ ] Enable rate limiting
- [ ] Configure security headers
- [ ] Set up database backups
- [ ] Enable audit logging
- [ ] Review OAuth scopes

---

## Rollback Procedure

### Docker

```bash
# Stop current version
docker compose down

# Deploy previous version
docker compose up -d --force-recreate
```

### Kubernetes

```bash
kubectl rollout undo deployment/unicloud-backend -n unicloud
```

---

## Troubleshooting Deployment

See [Troubleshooting](Troubleshooting) page for common deployment issues.
