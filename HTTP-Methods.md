Complete guide to HTTP methods supported by Java WebServer.

## Table of Contents

- [Overview](#overview)
- [GET](#get)
- [POST](#post)
- [PUT](#put)
- [PATCH](#patch)
- [DELETE](#delete)
- [HEAD](#head)
- [Method Comparison](#method-comparison)

## Overview

Java WebServer supports all standard HTTP methods for building RESTful APIs and web applications.

### Supported Methods

| Method | Purpose | Has Body | Idempotent | Safe |
|--------|---------|----------|------------|------|
| GET | Retrieve data | No | Yes | Yes |
| POST | Create resource | Yes | No | No |
| PUT | Update resource | Yes | Yes | No |
| PATCH | Partial update | Yes | No | No |
| DELETE | Remove resource | No | Yes | No |
| HEAD | Get headers only | No | Yes | Yes |

## GET

Retrieve data from the server.

### Characteristics

- **No request body**
- **Idempotent** - Multiple identical requests have same effect
- **Safe** - Does not modify server state
- **Cacheable** - Responses can be cached

### Usage

```java
router.get("/api/users", req -> {
    // Fetch users from database
    return Response.json("[{\"id\":1,\"name\":\"Alice\"}]");
});

router.get("/api/users/show", req -> {
    String id = req.params.get("id");
    // Fetch specific user
    return Response.json("{\"id\":" + id + ",\"name\":\"Alice\"}");
});
```

### Query Parameters

```java
router.get("/api/search", req -> {
    String query = req.params.getOrDefault("q", "");
    String page = req.params.getOrDefault("page", "1");
    String limit = req.params.getOrDefault("limit", "10");
    
    // Perform search with pagination
    return Response.json("{\"results\":[]}");
});
```

**Request:**
```bash
curl "http://localhost:8080/api/search?q=java&page=1&limit=10"
```

### Best Practices

✅ **Good:**
```java
// List resources
router.get("/api/posts", req -> Response.json("[]"));

// Get single resource
router.get("/api/posts/show", req -> {
    String id = req.params.get("id");
    return Response.json("{}");
});

// Search/filter
router.get("/api/posts/search", req -> {
    String query = req.params.get("q");
    return Response.json("[]");
});
```

❌ **Bad:**
```java
// Don't use GET for actions that modify data
router.get("/api/users/delete", req -> {
    // Delete user - WRONG! Use DELETE method
});
```

## POST

Create new resources or submit data.

### Characteristics

- **Has request body**
- **Not idempotent** - Multiple requests create multiple resources
- **Not safe** - Modifies server state
- **Not cacheable**

### Usage

```java
router.post("/api/users", req -> {
    String name = req.body.get("name");
    String email = req.body.get("email");
    
    // Validate
    if (name == null || email == null) {
        return Response.jsonError(400);
    }
    
    // Create user
    int id = createUser(name, email);
    
    return Response.json(
        "{\"id\":" + id + ",\"name\":\"" + name + "\"}", 
        201
    );
});
```

### Form Data

```bash
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "name=Alice&email=alice@example.com"
```

### JSON Data

```bash
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice","email":"alice@example.com"}'
```

### Best Practices

✅ **Good:**
```java
// Create resource
router.post("/api/posts", req -> {
    // Create and return 201 Created
    return Response.json("{\"id\":123}", 201);
});

// Submit form
router.post("/contact", req -> {
    // Process form
    return Response.redirect("/thank-you", 303);
});
```

## PUT

Update existing resource completely.

### Characteristics

- **Has request body**
- **Idempotent** - Multiple identical requests have same effect
- **Not safe** - Modifies server state
- **Replaces entire resource**

### Usage

```java
router.put("/api/users/update", req -> {
    String id = req.params.get("id");
    String name = req.body.get("name");
    String email = req.body.get("email");
    
    if (id == null) {
        return Response.jsonError(400);
    }
    
    // Update entire user resource
    updateUser(id, name, email);
    
    return Response.json("{\"updated\":true}");
});
```

**Request:**
```bash
curl -X PUT http://localhost:8080/api/users/update?id=1 \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "name=Alice Smith&email=alice.smith@example.com"
```

### PUT vs POST

**PUT:**
- Update existing resource
- Idempotent
- Client specifies resource ID

**POST:**
- Create new resource
- Not idempotent
- Server assigns resource ID

## PATCH

Partially update a resource.

### Characteristics

- **Has request body**
- **Not idempotent** (typically)
- **Not safe** - Modifies server state
- **Updates only specified fields**

### Usage

```java
router.patch("/api/users/update", req -> {
    String id = req.params.get("id");
    
    if (id == null) {
        return Response.jsonError(400);
    }
    
    // Update only provided fields
    if (req.body.containsKey("name")) {
        updateUserName(id, req.body.get("name"));
    }
    
    if (req.body.containsKey("email")) {
        updateUserEmail(id, req.body.get("email"));
    }
    
    return Response.json("{\"updated\":true}");
});
```

**Request:**
```bash
# Update only email
curl -X PATCH http://localhost:8080/api/users/update?id=1 \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "email=newemail@example.com"
```

### PATCH vs PUT

**PATCH:**
- Partial update
- Only send changed fields
- More efficient

**PUT:**
- Complete replacement
- Send all fields
- Simpler logic

## DELETE

Remove a resource.

### Characteristics

- **No request body**
- **Idempotent** - Multiple deletes have same effect
- **Not safe** - Modifies server state

### Usage

```java
router.delete("/api/users/delete", req -> {
    String id = req.params.get("id");
    
    if (id == null) {
        return Response.jsonError(400);
    }
    
    boolean deleted = deleteUser(id);
    
    if (deleted) {
        return Response.json("{\"deleted\":true}");
    } else {
        return Response.jsonError(404);
    }
});
```

**Request:**
```bash
curl -X DELETE http://localhost:8080/api/users/delete?id=1
```

### Best Practices

✅ **Good:**
```java
// Return 200 with confirmation
router.delete("/api/posts/delete", req -> {
    String id = req.params.get("id");
    deletePost(id);
    return Response.json("{\"deleted\":true}");
});

// Return 204 No Content
router.delete("/api/posts/delete", req -> {
    String id = req.params.get("id");
    deletePost(id);
    return Response.error(204);
});
```

## HEAD

Get response headers without body.

### Characteristics

- **No request body**
- **No response body**
- **Idempotent**
- **Safe**
- **Used to check resource existence**

### Usage

HEAD requests are automatically handled by `HybridRouter` for GET routes.

```java
// This route automatically supports HEAD
router.get("/api/users", req -> {
    return Response.json("[]");
});
```

**Request:**
```bash
curl -I http://localhost:8080/api/users
```

**Response:**
```
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 2
```

## Method Comparison

### RESTful CRUD Operations

| Operation | HTTP Method | Endpoint | Description |
|-----------|-------------|----------|-------------|
| Create | POST | `/api/users` | Create new user |
| Read (all) | GET | `/api/users` | List all users |
| Read (one) | GET | `/api/users/show?id=1` | Get user by ID |
| Update (full) | PUT | `/api/users/update?id=1` | Replace user |
| Update (partial) | PATCH | `/api/users/update?id=1` | Update user fields |
| Delete | DELETE | `/api/users/delete?id=1` | Delete user |

### Idempotency

**Idempotent Methods** (same result for multiple identical requests):
- GET
- PUT
- DELETE
- HEAD

**Non-Idempotent Methods**:
- POST
- PATCH

### Safety

**Safe Methods** (don't modify server state):
- GET
- HEAD

**Unsafe Methods**:
- POST
- PUT
- PATCH
- DELETE

## Complete Example

```java
import com.hindbiswas.server.core.WebServer;
import com.hindbiswas.server.http.Response;
import com.hindbiswas.server.routing.ApiRouter;

public class HTTPMethodsExample {
    public static void main(String[] args) {
        WebServer server = new WebServer(8080);
        ApiRouter router = new ApiRouter();
        
        // GET - List resources
        router.get("/api/posts", req -> {
            return Response.json("[{\"id\":1,\"title\":\"Post 1\"}]");
        });
        
        // GET - Single resource
        router.get("/api/posts/show", req -> {
            String id = req.params.get("id");
            return Response.json("{\"id\":" + id + ",\"title\":\"Post\"}");
        });
        
        // POST - Create resource
        router.post("/api/posts", req -> {
            String title = req.body.get("title");
            return Response.json("{\"id\":123,\"title\":\"" + title + "\"}", 201);
        });
        
        // PUT - Update resource (full)
        router.put("/api/posts/update", req -> {
            String id = req.params.get("id");
            String title = req.body.get("title");
            return Response.json("{\"id\":" + id + ",\"title\":\"" + title + "\"}");
        });
        
        // PATCH - Update resource (partial)
        router.patch("/api/posts/update", req -> {
            String id = req.params.get("id");
            if (req.body.containsKey("title")) {
                String title = req.body.get("title");
                // Update only title
            }
            return Response.json("{\"updated\":true}");
        });
        
        // DELETE - Remove resource
        router.delete("/api/posts/delete", req -> {
            String id = req.params.get("id");
            return Response.json("{\"deleted\":true}");
        });
        
        server.setRouter(router);
        server.start();
    }
}
```

## Testing Methods

### Using cURL

```bash
# GET
curl http://localhost:8080/api/posts

# POST
curl -X POST http://localhost:8080/api/posts \
  -d "title=New Post"

# PUT
curl -X PUT http://localhost:8080/api/posts/update?id=1 \
  -d "title=Updated Post"

# PATCH
curl -X PATCH http://localhost:8080/api/posts/update?id=1 \
  -d "title=Patched Post"

# DELETE
curl -X DELETE http://localhost:8080/api/posts/delete?id=1

# HEAD
curl -I http://localhost:8080/api/posts
```

## Best Practices Summary

1. **Use GET for retrieval** - Never modify data with GET
2. **Use POST for creation** - Return 201 Created
3. **Use PUT for full updates** - Replace entire resource
4. **Use PATCH for partial updates** - Update specific fields
5. **Use DELETE for removal** - Return 200 or 204
6. **Return appropriate status codes** - 200, 201, 204, 400, 404, etc.
7. **Make operations idempotent when possible** - PUT and DELETE should be idempotent
8. **Validate input for all methods** - Especially POST, PUT, PATCH

## Next Steps

- **[Routing](Routing)** - Learn about routing
- **[REST API Tutorial](REST-API-Tutorial)** - Build a complete API
- **[Status Codes](Status-Codes)** - HTTP status codes

---

**Master HTTP methods for robust APIs!**
