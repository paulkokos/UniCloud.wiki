# Development Guide

Guidelines for contributing to UniCloud.

## Code Style

### Java Code Style

We follow Google Java Style Guide with some modifications.

**Key Rules:**

- **Indentation:** 4 spaces (not tabs)
- **Line length:** 120 characters max
- **Braces:** Required for all control structures
- **Naming:**
  - Classes: PascalCase
  - Methods/variables: camelCase
  - Constants: UPPER_SNAKE_CASE
  - Packages: lowercase

**Example:**

```java
public class UserService {
    private static final int MAX_LOGIN_ATTEMPTS = 5;
    private final UserRepository userRepository;

    public UserDto getUserById(UUID userId) {
        if (userId == null) {
            throw new IllegalArgumentException("User ID cannot be null");
        }

        return userRepository.findById(userId)
            .map(this::convertToDto)
            .orElseThrow(() -> new NotFoundException("User not found"));
    }
}
```

### Maven Plugins

Run code quality checks:

```bash
# Checkstyle
mvn checkstyle:check

# SpotBugs
mvn spotbugs:check

# All quality checks
mvn verify
```

## Git Workflow

### Branching Strategy

We use Git Flow:

- **master** - Production-ready code
- **develop** - Integration branch
- **feature/** - New features
- **bugfix/** - Bug fixes
- **hotfix/** - Urgent production fixes

### Branch Naming

```bash
feature/user-authentication
feature/google-drive-integration
bugfix/password-reset-email
hotfix/security-vulnerability
```

### Commit Messages

Follow Conventional Commits:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Formatting
- `refactor`: Code restructuring
- `test`: Tests
- `chore`: Maintenance

**Examples:**

```bash
feat(auth): add JWT token refresh endpoint

fix(files): prevent null pointer in file upload

docs: update API documentation

test(user): add integration tests for user service
```

### Pull Request Process

1. **Create feature branch**
   ```bash
   git checkout -b feature/my-feature
   ```

2. **Make changes and commit**
   ```bash
   git add .
   git commit -m "feat: implement my feature"
   ```

3. **Push to GitHub**
   ```bash
   git push -u origin feature/my-feature
   ```

4. **Create Pull Request**
   - Go to GitHub
   - Click "New Pull Request"
   - Fill in description
   - Link related issues

5. **Code Review**
   - Address review comments
   - Push additional commits
   - Request re-review

6. **Merge**
   - Squash and merge
   - Delete branch

## Testing

### Unit Tests

**Location:** `src/test/java`

**Naming:** `ClassNameTest.java`

**Example:**

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock
    private UserRepository userRepository;

    @InjectMocks
    private UserService userService;

    @Test
    void getUserById_ShouldReturnUser_WhenUserExists() {
        // Given
        UUID userId = UUID.randomUUID();
        User user = new User();
        user.setId(userId);
        when(userRepository.findById(userId)).thenReturn(Optional.of(user));

        // When
        UserDto result = userService.getUserById(userId);

        // Then
        assertNotNull(result);
        assertEquals(userId, result.getId());
    }
}
```

### Integration Tests

**Annotation:** `@Tag("integration")`

**Example:**

```java
@SpringBootTest
@Tag("integration")
class UserRepositoryTest {

    @Autowired
    private UserRepository userRepository;

    @Test
    void save_ShouldPersistUser() {
        User user = new User();
        user.setEmail("test@example.com");

        User saved = userRepository.save(user);

        assertNotNull(saved.getId());
    }
}
```

### Test Coverage

Minimum coverage requirements:
- Overall: 40%
- New code: 60%

Run coverage report:

```bash
mvn clean verify jacoco:report
```

View report: `target/site/jacoco/index.html`

## Database Migrations

### Flyway Migrations

**Location:** `src/main/resources/db/migration/`

**Naming:** `V{version}__{description}.sql`

**Example:** `V2__Add_user_profile_fields.sql`

```sql
-- V2__Add_user_profile_fields.sql

ALTER TABLE users
    ADD COLUMN phone_number VARCHAR(20),
    ADD COLUMN avatar_url TEXT;
```

### Migration Rules

1. Never modify existing migrations
2. Always create new migration for changes
3. Test migrations locally before committing
4. Include rollback plan in comments

### Running Migrations

Migrations run automatically on application startup.

Manual execution:

```bash
mvn flyway:migrate
```

## API Development

### Creating New Endpoint

1. **Define DTO**
   ```java
   public class CreateUserRequest {
       @NotBlank
       private String email;

       @NotBlank
       @Size(min = 8)
       private String password;
   }
   ```

2. **Create Service Method**
   ```java
   public UserDto createUser(CreateUserRequest request) {
       // Business logic
   }
   ```

3. **Add Controller Endpoint**
   ```java
   @PostMapping("/users")
   public ResponseEntity<UserDto> createUser(@Valid @RequestBody CreateUserRequest request) {
       UserDto user = userService.createUser(request);
       return ResponseEntity.status(HttpStatus.CREATED).body(user);
   }
   ```

4. **Write Tests**
   - Unit tests for service
   - Integration tests for endpoint

### API Documentation

Document endpoints with JavaDoc:

```java
/**
 * Create a new user account.
 *
 * @param request User registration details
 * @return Created user DTO
 * @throws ValidationException if input is invalid
 */
@PostMapping("/users")
public ResponseEntity<UserDto> createUser(@Valid @RequestBody CreateUserRequest request) {
    // Implementation
}
```

## Debugging

### Local Debugging

Run with remote debugging:

```bash
mvn spring-boot:run -Dspring-boot.run.jvmArguments="-Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=n,address=5005"
```

Attach debugger to port 5005.

### Docker Debugging

Use the development Dockerfile:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml up
```

Debug port exposed: 5005

### Logging

Set log levels in `application.yml`:

```yaml
logging:
  level:
    com.unicloud: DEBUG
    org.springframework.web: DEBUG
```

## Common Tasks

### Add New Dependency

1. Add to `pom.xml`
2. Run `mvn clean install`
3. Update documentation

### Add New Entity

1. Create entity class in `model/`
2. Create repository interface
3. Create migration script
4. Add service layer
5. Write tests

### Add New Cloud Provider

1. Create OAuth configuration
2. Implement provider service
3. Add API integration
4. Update database schema
5. Add tests
6. Update documentation

## Resources

- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [Maven Documentation](https://maven.apache.org/guides/)
- [Git Flow Guide](https://nvie.com/posts/a-successful-git-branching-model/)
- [Conventional Commits](https://www.conventionalcommits.org/)
