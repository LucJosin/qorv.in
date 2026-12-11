# Generic Cursor Pagination in Go

## 1. Overview

Implement a generic, reusable cursor-based pagination package supporting:

- Generic cursor positions.
- Forward and backward pagination.
- Multiple sorting fields.
- Ascending and descending sort directions.
- Composite cursor positions.
- Deterministic ordering using unique tie-breakers.
- Repository-owned pagination execution.
- Transport-independent pagination types.

The pagination package must not depend on HTTP, SQL drivers, or database implementations.

## 2. Package structure

```text
internal/
├── pagination/
│   ├── cursor.go
│   ├── direction.go
│   ├── page.go
│   ├── request.go
│   └── sort.go
```

## 3. Pagination package

### 3.1 Sort

Sorting must be generic and independent of database column names.

```go
// internal/pagination/sort.go

package pagination

type SortDirection uint8

const (
    Asc SortDirection = iota
    Desc
)

type Sort struct {
    Field     string
    Direction SortDirection
}
```

A request can contain multiple sorting fields.

Example:

```go
sorts := []pagination.Sort{
    {Field: "created_at", Direction: pagination.Desc},
    {Field: "id", Direction: pagination.Desc},
}
```

The ordering is evaluated sequentially. The first field has the highest priority.

### 3.2 Direction

Pagination traversal direction is independent of sort direction.

```go
// internal/pagination/direction.go

package pagination

type Direction uint8

const (
    Forward Direction = iota
    Backward
)
```

- `Forward`: retrieve records after the cursor in the requested ordering.
- `Backward`: retrieve records before the cursor in the requested ordering.

For example, with `created_at DESC`, forward pagination retrieves older records.

### 3.3 Cursor

The cursor represents a position within an ordered dataset.

```go
// internal/pagination/cursor.go

package pagination

type Cursor[T any] struct {
    Position  T
    Direction Direction
}
```

The position is entity-specific.

```go
type UserCursor struct {
    CreatedAt time.Time
    ID        string
}
```

### 3.4 Request

```go
// internal/pagination/request.go

package pagination

type Request[T any] struct {
    Cursor *Cursor[T]
    Limit  int
    Sort   []Sort
}
```

The request contains:

- `Cursor`: current pagination position.
- `Limit`: maximum number of records.
- `Sort`: requested ordering.

Entity-specific filters remain separate from the pagination request.

### 3.5 Page

```go
// internal/pagination/page.go

package pagination

type Page[T any, C any] struct {
    Data       []T
    NextCursor *Cursor[C]
    PrevCursor *Cursor[C]
    HasMore    bool
}
```

The result preserves the concrete cursor type.

## 4. Sorting responsibilities

The pagination package defines sorting structures but does not validate database columns or build SQL.

The repository is responsible for:

1. Validating requested sort fields against an allowlist.
2. Applying default sorting when no sort is provided.
3. Appending a unique tie-breaker if necessary.
4. Building the SQL `ORDER BY` clause.
5. Building cursor conditions consistent with the ordering.
6. Calculating cursor positions from returned records.

### Default sorting

Every repository should define a deterministic default ordering.

Example:

```go
var defaultUserSort = []pagination.Sort{
    {Field: "created_at", Direction: pagination.Desc},
    {Field: "id", Direction: pagination.Desc},
}
```

The unique identifier prevents ambiguous ordering when multiple records share the same timestamp.

### Sort field validation

Never interpolate user-provided sort fields directly into SQL.

Use an allowlist:

```go
var userSortFields = map[string]string{
    "created_at": "users.created_at",
    "name":       "users.name",
    "email":      "users.email",
    "id":         "users.id",
}
```

The repository translates public sort fields into trusted SQL identifiers.

Sort direction must also be validated and translated into `ASC` or `DESC`.

## 5. Repository implementation

Example interface:

```go
type UserRepository interface {
    List(
        ctx context.Context,
        filters UserFilters,
        req pagination.Request[UserCursor],
    ) (pagination.Page[User, UserCursor], error)
}
```

Example invocation:

```go
req := pagination.Request[UserCursor]{
    Limit: 20,
    Sort: []pagination.Sort{
        {Field: "created_at", Direction: pagination.Desc},
        {Field: "id", Direction: pagination.Desc},
    },
}
```

The repository must ensure that the cursor position matches the requested sort definition.

For example, if the ordering is:

```sql
ORDER BY created_at DESC, id DESC
```

The cursor must contain both `created_at` and `id`.

The forward condition is:

```sql
WHERE (created_at, id) < ($1, $2)
```

For mixed sort directions, the repository must generate the appropriate lexicographical comparison rather than assuming a single tuple comparison operator works for every ordering.

When sorting backward, invert the database ordering and reverse the resulting records when necessary to preserve the requested response order.

## 6. Service implementation

The service validates business constraints and delegates pagination execution.

```go
func (s *userService) List(
    ctx context.Context,
    filters UserFilters,
    req pagination.Request[UserCursor],
) (pagination.Page[User, UserCursor], error) {

    if req.Limit <= 0 {
        req.Limit = 20
    }

    if req.Limit > 100 {
        req.Limit = 100
    }

    return s.repo.List(ctx, filters, req)
}
```

The service should not know SQL column names or cursor encoding.

## 7. HTTP representation

Example query:

```http
GET /api/v1/users?limit=20&sort=created_at:desc&sort=name:asc
```

Example response:

```json
{
    "data": [],
    "next_cursor": "eyJ2ZXJzaW9uIjoxLCJwb3NpdGlvbiI6e319",
    "prev_cursor": null,
    "has_more": true
}
```

The handler parses the sorting parameters into `[]pagination.Sort` and decodes the cursor into the appropriate typed cursor.

The cursor codec should also preserve the sort definition or bind the cursor to a canonical representation of the sorting configuration.

A cursor generated with one ordering must not silently be reused with another ordering.

## 8. Cursor and sorting consistency

Sorting is part of the cursor's logical context.

For example:

```go
type UserCursor struct {
    CreatedAt time.Time
    ID        string
}
```

This cursor is suitable for:

```sql
ORDER BY created_at DESC, id DESC
```

It is not automatically suitable for:

```sql
ORDER BY name ASC, id ASC
```

When the requested sorting changes, the client should restart pagination without using the previous cursor.

The implementation should reject mismatched cursor and sorting configurations.

## 9. Testing

### Pagination package

- Generic cursor positions.
- Multiple sort fields.
- Ascending and descending directions.
- Forward and backward traversal.

### Repository

- Default sorting.
- Single-field sorting.
- Multi-field sorting.
- Mixed ascending and descending sorting.
- Duplicate sort values.
- Automatic unique tie-breaker.
- Forward and backward cursor conditions.
- Invalid sort fields.
- Cursor and sort mismatch.
- Empty results.

### HTTP

- Multiple `sort` query parameters.
- Invalid sort direction.
- Unsupported sort field.
- Cursor encoding and decoding.
- Cursor/sort mismatch.

## 10. Responsibility overview

| Responsibility | Layer |
|---|---|
| Cursor representation | Pagination |
| Sort representation | Pagination |
| Pagination request | Pagination |
| Page result | Pagination |
| Sort validation against database fields | Repository |
| Default database ordering | Repository |
| SQL ordering and cursor conditions | Repository |
| Next/previous cursor calculation | Repository |
| Business validation | Service |
| Sort query parsing | HTTP |
| Cursor encoding/decoding | HTTP / Codec |
| HTTP response | Handler |

**Core principle:** Sorting defines the order of the dataset, while pagination defines how to traverse that ordered dataset. Both must be considered together when generating and consuming cursors.
