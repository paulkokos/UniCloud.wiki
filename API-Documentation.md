# API Documentation

REST API reference for UniCloud backend.

## Base URL

```
http://localhost:8080/api
```

## Authentication

All endpoints (except public auth endpoints) require JWT authentication.

**Header:**
```
Authorization: Bearer <jwt_token>
```

## Endpoints

### Authentication

#### Register User

```http
POST /api/auth/register
```

**Request Body:**
```json
{
  "username": "johndoe",
  "email": "john@example.com",
  "password": "SecurePass123",
  "firstName": "John",
  "lastName": "Doe"
}
```

**Response:** `201 Created`
```json
{
  "id": "uuid",
  "username": "johndoe",
  "email": "john@example.com",
  "firstName": "John",
  "lastName": "Doe",
  "accessToken": "eyJhbGc...",
  "refreshToken": "eyJhbGc..."
}
```

**Errors:**
- `400` - Validation error
- `409` - Email already exists

---

#### Login

```http
POST /api/auth/login
```

**Request Body:**
```json
{
  "email": "john@example.com",
  "password": "SecurePass123"
}
```

**Response:** `200 OK`
```json
{
  "accessToken": "eyJhbGc...",
  "refreshToken": "eyJhbGc...",
  "expiresIn": 86400
}
```

**Errors:**
- `401` - Invalid credentials
- `403` - Account locked

---

#### Refresh Token

```http
POST /api/auth/refresh
```

**Request Body:**
```json
{
  "refreshToken": "eyJhbGc..."
}
```

**Response:** `200 OK`
```json
{
  "accessToken": "eyJhbGc...",
  "expiresIn": 86400
}
```

---

### User Management

#### Get Current User

```http
GET /api/users/me
```

**Response:** `200 OK`
```json
{
  "id": "uuid",
  "username": "johndoe",
  "email": "john@example.com",
  "firstName": "John",
  "lastName": "Doe",
  "createdAt": "2024-01-01T00:00:00Z",
  "lastLoginAt": "2024-01-15T10:30:00Z"
}
```

---

#### Update User Profile

```http
PUT /api/users/me
```

**Request Body:**
```json
{
  "firstName": "John",
  "lastName": "Smith"
}
```

**Response:** `200 OK`

---

#### Request Password Reset

```http
POST /api/users/password-reset
```

**Request Body:**
```json
{
  "email": "john@example.com"
}
```

**Response:** `200 OK`
```json
{
  "message": "Password reset email sent"
}
```

---

#### Reset Password

```http
POST /api/users/password-reset/confirm
```

**Request Body:**
```json
{
  "token": "reset-token",
  "newPassword": "NewSecurePass123"
}
```

**Response:** `200 OK`

---

### Cloud Accounts

#### List Cloud Accounts

```http
GET /api/cloud-accounts
```

**Response:** `200 OK`
```json
[
  {
    "id": "uuid",
    "provider": "GOOGLE_DRIVE",
    "accountEmail": "user@gmail.com",
    "accountName": "Google Account",
    "isPrimary": true,
    "isActive": true,
    "createdAt": "2024-01-01T00:00:00Z"
  }
]
```

---

#### Connect Cloud Account

```http
POST /api/cloud-accounts
```

**Request Body:**
```json
{
  "provider": "GOOGLE_DRIVE",
  "authorizationCode": "code-from-oauth"
}
```

**Response:** `201 Created`

---

#### Disconnect Cloud Account

```http
DELETE /api/cloud-accounts/{id}
```

**Response:** `204 No Content`

---

### Files

#### List Files

```http
GET /api/files?provider=GOOGLE_DRIVE&limit=20&offset=0
```

**Query Parameters:**
- `provider` (optional) - Filter by cloud provider
- `limit` (optional) - Results per page (default: 20)
- `offset` (optional) - Pagination offset (default: 0)

**Response:** `200 OK`
```json
{
  "files": [
    {
      "id": "uuid",
      "originalFilename": "document.pdf",
      "fileSize": 1024000,
      "mimeType": "application/pdf",
      "status": "UPLOADED",
      "cloudFileUrl": "https://...",
      "uploadedAt": "2024-01-15T10:00:00Z"
    }
  ],
  "total": 150,
  "limit": 20,
  "offset": 0
}
```

---

#### Get File Details

```http
GET /api/files/{id}
```

**Response:** `200 OK`

---

#### Upload File

```http
POST /api/files
```

**Request:** `multipart/form-data`
- `file` - File to upload
- `cloudAccountId` - Target cloud account UUID

**Response:** `201 Created`

---

#### Delete File

```http
DELETE /api/files/{id}
```

**Response:** `204 No Content`

---

## Error Responses

### Standard Error Format

```json
{
  "timestamp": "2024-01-15T10:00:00Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed",
  "path": "/api/users"
}
```

### HTTP Status Codes

- `200` - Success
- `201` - Created
- `204` - No Content
- `400` - Bad Request (validation error)
- `401` - Unauthorized (missing/invalid token)
- `403` - Forbidden (no permission)
- `404` - Not Found
- `409` - Conflict (duplicate resource)
- `500` - Internal Server Error

## Rate Limiting

- **Rate:** 100 requests per minute per user
- **Header:** `X-RateLimit-Remaining`
- **Error:** `429 Too Many Requests`

## Pagination

Endpoints that return lists support pagination:

**Query Parameters:**
- `limit` - Items per page (max: 100, default: 20)
- `offset` - Number of items to skip (default: 0)

**Response Headers:**
- `X-Total-Count` - Total number of items
- `Link` - Pagination links (next, prev, first, last)

## Health Check

```http
GET /api/actuator/health
```

**Response:** `200 OK`
```json
{
  "status": "UP",
  "components": {
    "db": {
      "status": "UP"
    },
    "redis": {
      "status": "UP"
    }
  }
}
```
