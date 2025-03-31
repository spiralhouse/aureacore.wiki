# API Documentation

AureaCore provides both REST and GraphQL APIs for accessing service catalog information.

## API Overview

The API provides access to:
- Service catalog information
- Service dependencies
- Configuration management
- Metadata and status

## REST API

> Note: The REST API is currently in development.

### Endpoints

#### Services

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/services` | List all services |
| GET | `/api/services/{name}` | Get service details |
| POST | `/api/services` | Register a new service |
| PUT | `/api/services/{name}` | Update service |
| DELETE | `/api/services/{name}` | Remove service |

#### Configuration

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/config` | Get root configuration |
| GET | `/api/config/{service}` | Get service configuration |
| PUT | `/api/config/{service}` | Update service configuration |

#### Dependencies

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/dependencies/{service}` | Get service dependencies |
| GET | `/api/dependents/{service}` | Get services that depend on this service |

### Example Requests

#### List all services
```
GET /api/services
```

Response:
```json
{
  "services": [
    {
      "name": "auth-service",
      "namespace": "auth",
      "status": "Active",
      "last_updated": "2023-01-01T12:00:00Z"
    },
    {
      "name": "user-service",
      "namespace": "users",
      "status": "Active",
      "last_updated": "2023-01-02T12:00:00Z"
    }
  ]
}
```

## GraphQL API

> Note: The GraphQL API is currently in development.

AureaCore provides a GraphQL API for more flexible queries. The API is available at `/graphql`.

### Example Queries

#### Get services with their dependencies
```graphql
query {
  services {
    name
    namespace
    status
    lastUpdated
    dependencies {
      name
      type
    }
  }
}
```

#### Get specific service details
```graphql
query {
  service(name: "auth-service") {
    name
    namespace
    config {
      version
      parameters
    }
    status
    lastUpdated
    dependencies {
      name
      type
    }
  }
}
```

## Authentication

> Note: Authentication is currently in development.

The API will support multiple authentication methods:
- API keys
- OAuth2
- JWT tokens

## Rate Limiting

The API includes rate limiting to prevent abuse. Default limits:
- 100 requests per minute for authenticated users
- 20 requests per minute for unauthenticated users

## Error Handling

The API returns standard HTTP status codes and error responses:

```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "Service 'missing-service' not found",
    "details": {
      "request_id": "abc123"
    }
  }
}
```
