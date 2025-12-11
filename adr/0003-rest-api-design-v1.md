# ADR 0003 – REST API Design (Version 1)

**Status:** Accepted  
**Date:** 2025-11-23  
**Context:**  
We need a RESTful API design that is predictable, versioned, testable, and consumable by mobile & web clients.

**Decision:**  
The API is versioned under `/api/v1` and follows standard HTTP semantics.

### Authentication Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/v1/auth/register | Register a user |
| POST | /api/v1/auth/login | Login & receive JWT |
| GET  | /api/v1/auth/me | Get current user profile |

### Task Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/v1/tasks | List tasks for current user |
| GET | /api/v1/tasks/{id} | Get a task (owned only) |
| POST | /api/v1/tasks | Create a new task |
| PUT | /api/v1/tasks/{id} | Replace a task |
| PATCH | /api/v1/tasks/{id} | Partial update |
| DELETE | /api/v1/tasks/{id} | Delete a task |

**Error Model (JSON):**
```json
{
  "timestamp": "2025-12-11T10:00:00Z",
  "status": 403,
  "error": "Forbidden",
  "message": "You are not allowed to access this resource",
  "path": "/api/v1/tasks/42"
}
```
## Consequences: ##

### Positive: ###
- Clear and consistent CRUD operations
- Easy to expose via Swagger/OpenAPI
- React Native / Vue / Angular friendly

### Negative: ###
- REST is not optimal for real-time collaboration (future WebSockets may be needed)
