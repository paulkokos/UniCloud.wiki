# Troubleshooting

Common issues and solutions.

## Build Issues

### Maven Build Fails

**Problem:** `mvn clean install` fails

**Solutions:**

1. **Check Java Version**
   ```bash
   java -version  # Should be 17+
   ```

2. **Clear Maven Cache**
   ```bash
   rm -rf ~/.m2/repository
   mvn clean install
   ```

3. **Skip Tests**
   ```bash
   mvn clean install -DskipTests
   ```

---

### Checkstyle Errors

**Problem:** Build fails with checkstyle violations

**Solution:**

```bash
# See violations
mvn checkstyle:check

# Auto-fix some issues
mvn spotless:apply
```

---

## Database Issues

### Cannot Connect to Database

**Problem:** `Connection refused` or `Authentication failed`

**Check:**

1. **Database is Running**
   ```bash
   docker compose ps
   # Should show postgres as "Up"
   ```

2. **Credentials Match**
   - Check `.env` file
   - Verify `application.yml` settings
   - Ensure `DB_PASSWORD` is correct

3. **Port is Available**
   ```bash
   lsof -i :5432
   # Should show postgres or empty
   ```

**Fix:**

```bash
# Restart database
docker compose restart postgres

# Check logs
docker compose logs postgres
```

---

### Migration Fails

**Problem:** Flyway migration error

**Common Causes:**

1. **Duplicate Migrations**
   - Check for duplicate version numbers
   - Each migration must have unique version

2. **Database State Inconsistent**
   ```bash
   # Check migration history
   docker compose exec postgres psql -U unicloud_user -d unicloud -c "SELECT * FROM flyway_schema_history;"
   ```

**Fix:**

```bash
# Repair schema
mvn flyway:repair

# Or reset database (CAUTION: Deletes all data!)
docker compose down -v
docker compose up -d postgres
```

---

### Database Connection Pool Exhausted

**Problem:** `Connection pool exhausted`

**Solution:**

Increase pool size in `application.yml`:

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 30  # Increase from 20
```

---

## Application Issues

### Application Won't Start

**Problem:** Spring Boot fails to start

**Check:**

1. **Port 8080 Available**
   ```bash
   lsof -i :8080
   # Kill process if needed
   kill -9 <PID>
   ```

2. **View Logs**
   ```bash
   tail -f logs/unicloud.log
   ```

3. **Check Configuration**
   - Verify `application.yml`
   - Check all environment variables

---

### 401 Unauthorized on All Requests

**Problem:** All API calls return 401

**Causes:**

1. **Missing Token**
   - Include `Authorization: Bearer <token>` header

2. **Expired Token**
   - Token expired (24 hours)
   - Use refresh token endpoint

3. **Invalid JWT Secret**
   - JWT_SECRET mismatch between environments

**Test:**

```bash
# Get token
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@unicloud.com","password":"admin123"}'

# Use token
curl -X GET http://localhost:8080/api/users/me \
  -H "Authorization: Bearer <token>"
```

---

### Files Upload Fails

**Problem:** File upload returns 500 error

**Common Causes:**

1. **File Too Large**
   - Default max: 100MB
   - Check `spring.servlet.multipart.max-file-size`

2. **Disk Space Full**
   ```bash
   df -h
   ```

3. **OAuth Token Expired**
   - Cloud provider token needs refresh

**Fix:**

Increase file size limit:

```yaml
spring:
  servlet:
    multipart:
      max-file-size: 500MB
      max-request-size: 500MB
```

---

## Docker Issues

### Docker Compose Fails

**Problem:** `docker compose up` fails

**Solutions:**

1. **Use V2 Syntax**
   ```bash
   # CORRECT
   docker compose up

   # WRONG (V1, deprecated)
   docker-compose up
   ```

2. **Port Already in Use**
   ```bash
   # Find what's using port
   lsof -i :5432
   lsof -i :8080

   # Kill or change port in docker-compose.yml
   ```

3. **Image Build Fails**
   ```bash
   # Clean docker cache
   docker system prune -a

   # Rebuild
   docker compose build --no-cache
   ```

---

### Container Keeps Restarting

**Problem:** Backend container restarts repeatedly

**Check Logs:**

```bash
docker compose logs -f backend
```

**Common Causes:**

1. **Database Not Ready**
   - Add healthcheck wait time
   - Increase `sleep` in startup script

2. **Configuration Error**
   - Check environment variables
   - Verify application.yml

3. **Out of Memory**
   ```bash
   docker stats
   # Increase memory limit in docker-compose.yml
   ```

---

## Testing Issues

### Tests Fail Locally

**Problem:** Tests pass in CI but fail locally

**Solutions:**

1. **Clean Test Database**
   ```bash
   mvn clean test
   ```

2. **Check Test Profile**
   - Ensure using `application-test.yml`
   - Verify test database configuration

3. **Port Conflicts**
   - TestContainers uses random ports
   - Stop other local services

---

### Integration Tests Timeout

**Problem:** Tests timeout waiting for containers

**Solutions:**

1. **Increase Timeout**
   ```java
   @Testcontainers
   @Timeout(value = 5, unit = TimeUnit.MINUTES)
   class MyIntegrationTest { }
   ```

2. **Check Docker Resources**
   - Ensure Docker has enough memory (4GB+)
   - Increase Docker CPU allocation

---

## Performance Issues

### Slow API Response

**Problem:** API calls take too long

**Debug:**

1. **Check Database Queries**
   ```yaml
   logging:
     level:
       org.hibernate.SQL: DEBUG
   ```

2. **Profile Application**
   - Use Spring Boot Actuator metrics
   - Check `/actuator/metrics/http.server.requests`

3. **Enable Query Cache**
   ```yaml
   spring:
     jpa:
       properties:
         hibernate:
           cache.use_query_cache: true
   ```

---

### High Memory Usage

**Problem:** Application uses too much memory

**Solutions:**

1. **Adjust JVM Heap**
   ```bash
   JAVA_OPTS="-Xms256m -Xmx512m"
   ```

2. **Profile Memory**
   ```bash
   jmap -heap <PID>
   ```

3. **Check for Memory Leaks**
   - Use VisualVM or JProfiler
   - Monitor with `/actuator/metrics/jvm.memory.used`

---

## Common Error Messages

### "Failed to configure a DataSource"

**Cause:** Database connection not configured

**Fix:** Set environment variables:
```bash
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/unicloud
SPRING_DATASOURCE_USERNAME=unicloud_user
SPRING_DATASOURCE_PASSWORD=your_password
```

---

### "Whitelabel Error Page"

**Cause:** No error handler configured

**Fix:** Check controller mapping and error handling

---

### "Access Denied"

**Cause:** Spring Security blocking request

**Check:**
- User has correct role
- Endpoint security configuration
- JWT token validity

---

## Getting Help

If you can't find a solution here:

1. **Check Logs**
   - Application logs: `logs/unicloud.log`
   - Docker logs: `docker compose logs`

2. **Search Issues**
   - [GitHub Issues](https://github.com/paulkokos/UniCloud/issues)

3. **Create New Issue**
   - Include error message
   - Provide steps to reproduce
   - Attach relevant logs

4. **Check Documentation**
   - [Getting Started](Getting-Started)
   - [Architecture](Architecture)
   - [Deployment](Deployment)
