# Architecture

UniCloud follows a multi-module Maven architecture with separation between backend, desktop, and common components.

## System Overview

```
┌─────────────────┐
│  Desktop Client │ (JavaFX)
└────────┬────────┘
         │ REST API
         ▼
┌─────────────────┐
│  Backend API    │ (Spring Boot)
└────────┬────────┘
         │
    ┌────┴────┬──────────┬─────────┐
    ▼         ▼          ▼         ▼
┌──────┐  ┌──────┐  ┌──────────┐ ┌──────┐
│ Post │  │Redis │  │  Cloud   │ │Cache │
│ greSQL│  │      │  │Providers │ │      │
└──────┘  └──────┘  └──────────┘ └──────┘
```

## Module Structure

### unicloud-backend

**Purpose:** REST API server

**Technology:**
- Spring Boot 3.4
- Spring Security (JWT)
- Spring Data JPA
- Flyway (migrations)

**Responsibilities:**
- User authentication & authorization
- Cloud provider integration
- File management
- API endpoints

**Package Structure:**
```
com.unicloud.backend
├── controller/      # REST controllers
├── service/         # Business logic
├── repository/      # Data access
├── model/           # JPA entities
├── config/          # Configuration
└── security/        # Security setup
```

### unicloud-desktop

**Purpose:** Desktop application UI

**Technology:**
- JavaFX 17
- FXML for UI layouts

**Responsibilities:**
- User interface
- Local file system access
- API client

**Package Structure:**
```
com.unicloud.desktop
├── controller/      # JavaFX controllers
├── view/            # FXML files
├── service/         # API clients
└── util/            # Utilities
```

### unicloud-common

**Purpose:** Shared code between modules

**Content:**
- DTOs (Data Transfer Objects)
- Common entities
- Enums
- Utilities

**Package Structure:**
```
com.unicloud.common
├── dto/             # Data transfer objects
├── model/           # Shared entities
└── util/            # Common utilities
```

## Database Schema

### Core Tables

**users**
- User accounts
- Authentication data
- Profile information

**cloud_accounts**
- User's cloud provider connections
- OAuth tokens
- Provider-specific settings

**files**
- File metadata
- Synchronization status
- Cloud file references

**oauth_tokens**
- Access tokens
- Refresh tokens
- Token expiry

**user_sessions**
- JWT session management
- Active sessions tracking

### Enums

**cloud_provider**
- GOOGLE_DRIVE
- ONEDRIVE
- ICLOUD

**file_status**
- UPLOADING
- UPLOADED
- FAILED
- DELETED

**oauth_token_status**
- ACTIVE
- EXPIRED
- REVOKED

## API Design

### Authentication

**POST /api/auth/register**
- Register new user
- Returns JWT token

**POST /api/auth/login**
- User login
- Returns access & refresh tokens

**POST /api/auth/refresh**
- Refresh access token

### User Management

**GET /api/users/me**
- Get current user profile

**PUT /api/users/me**
- Update user profile

**POST /api/users/password-reset**
- Request password reset

### Cloud Accounts

**POST /api/cloud-accounts**
- Connect cloud provider

**GET /api/cloud-accounts**
- List connected accounts

**DELETE /api/cloud-accounts/{id}**
- Disconnect account

## Security

### Authentication Flow

1. User submits credentials
2. Backend validates credentials
3. Generate JWT token
4. Return token to client
5. Client includes token in Authorization header

### JWT Structure

```json
{
  "sub": "user_id",
  "email": "user@example.com",
  "roles": ["USER"],
  "iat": 1234567890,
  "exp": 1234654290
}
```

### Password Security

- Passwords hashed with BCrypt
- Minimum 8 characters
- Password reset tokens expire in 24 hours

## Cloud Provider Integration

### OAuth 2.0 Flow

1. User initiates connection
2. Redirect to provider authorization
3. Provider redirects back with code
4. Exchange code for access token
5. Store token in database
6. Access provider API

### Supported Providers

**Google Drive**
- Status: In development
- Scopes: drive.file

**OneDrive**
- Status: Planned
- Scopes: files.readwrite

**iCloud**
- Status: Planned
- Scopes: TBD

## Performance Considerations

### Caching Strategy

- Redis for session storage
- User profile caching
- OAuth token caching

### Database Optimization

- Indexes on frequently queried fields
- Connection pooling (HikariCP)
- Prepared statement caching

### API Rate Limiting

- Per-user rate limits
- Provider API quota management

## Deployment Architecture

### Development

```
Docker Compose
├── PostgreSQL (5432)
├── Redis (6379)
└── Backend (8080)
```

### Production

```
Load Balancer
    │
    ├─ Backend Instance 1
    ├─ Backend Instance 2
    └─ Backend Instance N
         │
    ┌────┴─────┐
PostgreSQL   Redis
(Managed)   (Managed)
```

## Monitoring

### Health Checks

- `/api/actuator/health`
- Database connectivity
- Redis connectivity

### Metrics

- JVM metrics (memory, threads)
- HTTP request metrics
- Database query performance

## Future Enhancements

### Planned Features

- Real-time file synchronization
- Conflict resolution
- Offline mode support
- Multi-device sync
- File versioning
- Sharing & collaboration

### Scalability

- Horizontal scaling of backend
- Database read replicas
- CDN for static assets
- Message queue for async operations
