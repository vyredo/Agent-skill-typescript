# Rule: API Design Guidelines

Conventions for designing REST and GraphQL APIs with consistent routes, error models, pagination, versioning, and
idempotency.

## When to Apply

- When designing new APIs
- When updating existing APIs
- When reviewing API specifications
- When documenting APIs

## REST API Conventions

### Routes

- Use nouns, not verbs: `/users` instead of `/getUsers`
- Pluralize resources: `/users` instead of `/user`
- Nested resources for relationships: `/users/123/orders`
- Query parameters for filtering/sorting: `/users?status=active&sort=createdAt`

### HTTP Methods

- GET: Retrieve resources
- POST: Create resources
- PUT: Replace entire resources
- PATCH: Partial updates
- DELETE: Remove resources

### Error Model

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid email address",
    "details": {
      "email": "must be a valid email format"
    },
    "requestId": "abc123"
  }
}
```

### Pagination

- Use `limit` and `offset` for offset-based pagination
- Or `cursor` for keyset pagination (for large datasets)
- Include pagination metadata in response:

```json
{
  "data": [...],
  "meta": {
    "total": 100,
    "limit": 10,
    "offset": 0,
    "hasNext": true
  }
}
```

### Versioning

- Use URL prefix: `/v1/users`
- Or accept header: `Accept: application/vnd.api.v1+json`

### Idempotency

- Use `Idempotency-Key` header for safe retries
- Cache responses for repeated requests with same key

## GraphQL Conventions

### Type Definitions

- Use meaningful type names (PascalCase)
- Use nullable fields for optional data
- Use connections for pagination

### Queries

- Named queries for clarity
- Request only needed fields

### Mutations

- Use imperative verbs (create, update, delete)
- Return modified data

### Error Handling

```json
{
  "errors": [
    {
      "message": "Field 'email' must not be empty",
      "locations": [{ "line": 2, "column": 3 }],
      "path": ["createUser", "email"],
      "extensions": { "code": "VALIDATION_ERROR" }
    }
  ]
}
```

## Output Format

When reviewing API designs, provide feedback on route structure, error handling, pagination, versioning, and
idempotency.
