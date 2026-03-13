The DSViz backend is an Express API written in TypeScript. It serves algorithm metadata and handles optional user authentication. All endpoints are prefixed with the base URL configured in `VITE_API_URL` (default: `http://localhost:4000`).

---

## Health Check

### `GET /health`

Confirms the API is running.

**Response**
```json
{
  "status": "ok"
}
```

---

## Algorithm Catalog

### `GET /api/algorithms`

Returns the full list of algorithms and data structures supported by the app.

**Response**
```json
[
  {
    "id": "bubble-sort",
    "name": "Bubble Sort",
    "category": "Sorting",
    "timeComplexity": {
      "best": "O(n)",
      "average": "O(n²)",
      "worst": "O(n²)"
    },
    "spaceComplexity": "O(1)",
    "description": "Repeatedly swaps adjacent elements that are in the wrong order.",
    "stable": true
  }
]
```

---

### `GET /api/algorithms/:id`

Returns metadata for a single algorithm by its ID.

**Parameters**
| Parameter | Type | Description |
|---|---|---|
| `id` | string | Algorithm ID (e.g. `bubble-sort`, `dijkstra`) |

**Response**
```json
{
  "id": "dijkstra",
  "name": "Dijkstra's Algorithm",
  "category": "Graphs",
  "timeComplexity": {
    "best": "O((V + E) log V)",
    "average": "O((V + E) log V)",
    "worst": "O((V + E) log V)"
  },
  "spaceComplexity": "O(V)",
  "description": "Finds the shortest path from a source node to all other nodes in a weighted graph."
}
```

**Error Response (404)**
```json
{
  "error": "Algorithm not found"
}
```

---

## Authentication

### `POST /api/auth/register`

Creates a new user account.

**Request Body**
```json
{
  "email": "user@example.com",
  "password": "yourpassword"
}
```

**Response (201)**
```json
{
  "token": "<jwt>",
  "user": {
    "id": "uuid",
    "email": "user@example.com"
  }
}
```

---

### `POST /api/auth/login`

Authenticates an existing user.

**Request Body**
```json
{
  "email": "user@example.com",
  "password": "yourpassword"
}
```

**Response (200)**
```json
{
  "token": "<jwt>",
  "user": {
    "id": "uuid",
    "email": "user@example.com"
  }
}
```

**Error Response (401)**
```json
{
  "error": "Invalid credentials"
}
```

---

## Authentication Header

Protected endpoints require a Bearer token in the `Authorization` header:
```
Authorization: Bearer <jwt>
```

---

## Error Format

All errors follow this shape:
```json
{
  "error": "Human-readable error message"
}
```

| Status Code | Meaning |
|---|---|
| 400 | Bad request — missing or invalid fields |
| 401 | Unauthorized — missing or invalid token |
| 404 | Resource not found |
| 500 | Internal server error |