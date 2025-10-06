Complete guide to HTTP status codes in Java WebServer.

## Table of Contents

- [Overview](#overview)
- [2xx Success](#2xx-success)
- [3xx Redirection](#3xx-redirection)
- [4xx Client Errors](#4xx-client-errors)
- [5xx Server Errors](#5xx-server-errors)
- [Usage Examples](#usage-examples)

## Overview

HTTP status codes indicate the result of an HTTP request. Java WebServer supports all standard status codes.

### Status Code Categories

| Range | Category | Meaning |
|-------|----------|---------|
| 1xx | Informational | Request received, continuing |
| 2xx | Success | Request successfully received and processed |
| 3xx | Redirection | Further action needed to complete request |
| 4xx | Client Error | Request contains bad syntax or cannot be fulfilled |
| 5xx | Server Error | Server failed to fulfill valid request |

## 2xx Success

### 200 OK

Standard success response.

```java
// Default for most responses
router.get("/api/users", req -> 
    Response.json("[...]")  // Returns 200
);

router.put("/api/users/update", req -> 
    Response.json("{\"updated\":true}")  // Returns 200
);
```

**Use for:**
- Successful GET requests
- Successful PUT/PATCH/DELETE with response body

### 201 Created

Resource successfully created.

```java
router.post("/api/users", req -> {
    String name = req.body.get("name");
    
    // Create user
    int id = createUser(name);
    
    return Response.json(
        "{\"id\":" + id + ",\"name\":\"" + name + "\"}", 
        201  // Created
    );
});
```

**Use for:**
- Successful POST requests that create resources

### 204 No Content

Success with no response body.

```java
router.delete("/api/users/delete", req -> {
    String id = req.params.get("id");
    deleteUser(id);
    
    return Response.error(204);  // No Content
});
```

**Use for:**
- Successful DELETE requests
- Successful updates with no data to return

## 3xx Redirection

### 301 Moved Permanently

Resource permanently moved to new URL.

```java
router.get("/old-url", req -> 
    Response.redirect("/new-url", 301)
);
```

**Use for:**
- Permanent URL changes
- SEO-friendly redirects

### 302 Found (Temporary Redirect)

Resource temporarily at different URL.

```java
// Default redirect
router.get("/temp", req -> 
    Response.redirect("/other")  // Returns 302
);
```

**Use for:**
- Temporary redirects
- General redirects

### 303 See Other

Redirect to GET request after POST.

```java
router.post("/submit", req -> {
    // Process form
    processForm(req.body);
    
    return Response.redirect("/success", 303);
});
```

**Use for:**
- Redirecting after form submission
- POST-Redirect-GET pattern

### 304 Not Modified

Resource not modified since last request.

```java
router.get("/api/data", req -> {
    // Check if modified
    if (!isModified()) {
        return Response.error(304);
    }
    
    return Response.json("{...}");
});
```

**Use for:**
- Caching optimization
- Conditional requests

## 4xx Client Errors

### 400 Bad Request

Invalid request syntax or parameters.

```java
router.post("/api/users", req -> {
    String name = req.body.get("name");
    
    if (name == null || name.trim().isEmpty()) {
        return Response.json(
            "{\"error\":\"Name is required\"}", 
            400
        );
    }
    
    return Response.json("{...}", 201);
});
```

**Use for:**
- Missing required parameters
- Invalid parameter format
- Validation errors

### 401 Unauthorized

Authentication required.

```java
router.get("/api/protected", req -> {
    String token = req.headers.get("authorization");
    
    if (token == null) {
        return Response.jsonError(401);
    }
    
    return Response.json("{...}");
});
```

**Use for:**
- Missing authentication credentials
- Invalid authentication token

### 403 Forbidden

Authenticated but not authorized.

```java
router.delete("/api/users/delete", req -> {
    if (!isAdmin(req)) {
        return Response.json(
            "{\"error\":\"Admin access required\"}", 
            403
        );
    }
    
    return Response.json("{\"deleted\":true}");
});
```

**Use for:**
- Insufficient permissions
- Access denied to resource

### 404 Not Found

Resource does not exist.

```java
router.get("/api/users/show", req -> {
    String id = req.params.get("id");
    User user = findUser(id);
    
    if (user == null) {
        return Response.error(404);
        // or
        return Response.jsonError(404);
    }
    
    return Response.json(user.toJson());
});
```

**Use for:**
- Resource not found
- Invalid resource ID
- Non-existent endpoints

### 405 Method Not Allowed

HTTP method not supported for resource.

```java
// Automatically returned by ApiRouter for undefined methods
router.get("/api/users", req -> Response.json("[]"));

// POST to /api/users without handler returns 405
```

**Use for:**
- Unsupported HTTP methods
- Method not allowed for resource

### 409 Conflict

Request conflicts with current state.

```java
router.post("/api/users", req -> {
    String email = req.body.get("email");
    
    if (emailExists(email)) {
        return Response.json(
            "{\"error\":\"Email already exists\"}", 
            409
        );
    }
    
    return Response.json("{...}", 201);
});
```

**Use for:**
- Duplicate resources
- Conflicting updates
- Version conflicts

### 415 Unsupported Media Type

Request content type not supported.

```java
router.post("/api/data", req -> {
    String contentType = req.headers.get("content-type");
    
    if (!contentType.startsWith("application/json")) {
        return Response.jsonError(415);
    }
    
    return Response.json("{...}");
});
```

**Use for:**
- Unsupported Content-Type
- Invalid request format

### 422 Unprocessable Entity

Validation error with valid syntax.

```java
router.post("/api/users", req -> {
    String email = req.body.get("email");
    
    if (!isValidEmail(email)) {
        return Response.json(
            "{\"error\":\"Invalid email format\"}", 
            422
        );
    }
    
    return Response.json("{...}", 201);
});
```

**Use for:**
- Semantic validation errors
- Business rule violations

### 429 Too Many Requests

Rate limit exceeded.

```java
router.get("/api/data", req -> {
    if (isRateLimited(req)) {
        return Response.json(
            "{\"error\":\"Rate limit exceeded\"}", 
            429
        );
    }
    
    return Response.json("{...}");
});
```

**Use for:**
- Rate limiting
- Throttling

## 5xx Server Errors

### 500 Internal Server Error

Generic server error.

```java
router.get("/api/data", req -> {
    try {
        return Response.json(getData());
    } catch (Exception e) {
        System.err.println("Error: " + e.getMessage());
        return Response.error(500);
        // or
        return Response.jsonError(500);
    }
});
```

**Use for:**
- Unexpected errors
- Unhandled exceptions
- Generic server failures

### 503 Service Unavailable

Server temporarily unavailable.

```java
router.get("/api/data", req -> {
    try {
        return Response.json(fetchFromDatabase());
    } catch (DatabaseException e) {
        return Response.json(
            "{\"error\":\"Database unavailable\"}", 
            503
        );
    }
});
```

**Use for:**
- Database connection failures
- External service unavailable
- Maintenance mode

## Usage Examples

### Complete CRUD with Status Codes

```java
import com.hindbiswas.server.core.WebServer;
import com.hindbiswas.server.http.Response;
import com.hindbiswas.server.routing.ApiRouter;

public class StatusCodeExample {
    public static void main(String[] args) {
        WebServer server = new WebServer(8080);
        ApiRouter router = new ApiRouter();
        
        // List - 200 OK
        router.get("/api/posts", req -> {
            return Response.json("[]");  // 200
        });
        
        // Get - 200 OK or 404 Not Found
        router.get("/api/posts/show", req -> {
            String id = req.params.get("id");
            
            if (id == null) {
                return Response.jsonError(400);  // Bad Request
            }
            
            Post post = findPost(id);
            if (post == null) {
                return Response.jsonError(404);  // Not Found
            }
            
            return Response.json(post.toJson());  // 200 OK
        });
        
        // Create - 201 Created or 400 Bad Request
        router.post("/api/posts", req -> {
            String title = req.body.get("title");
            
            if (title == null || title.trim().isEmpty()) {
                return Response.json(
                    "{\"error\":\"Title required\"}", 
                    400  // Bad Request
                );
            }
            
            Post post = createPost(title);
            return Response.json(post.toJson(), 201);  // Created
        });
        
        // Update - 200 OK or 404 Not Found
        router.put("/api/posts/update", req -> {
            String id = req.params.get("id");
            
            if (id == null) {
                return Response.jsonError(400);  // Bad Request
            }
            
            Post post = findPost(id);
            if (post == null) {
                return Response.jsonError(404);  // Not Found
            }
            
            updatePost(post, req.body);
            return Response.json(post.toJson());  // 200 OK
        });
        
        // Delete - 200 OK or 204 No Content
        router.delete("/api/posts/delete", req -> {
            String id = req.params.get("id");
            
            if (id == null) {
                return Response.jsonError(400);  // Bad Request
            }
            
            boolean deleted = deletePost(id);
            if (!deleted) {
                return Response.jsonError(404);  // Not Found
            }
            
            return Response.error(204);  // No Content
        });
        
        server.setRouter(router);
        server.start();
    }
}
```

### Error Handling with Status Codes

```java
router.get("/api/data", req -> {
    try {
        // Validate
        if (!isValidRequest(req)) {
            return Response.jsonError(400);  // Bad Request
        }
        
        // Authenticate
        if (!isAuthenticated(req)) {
            return Response.jsonError(401);  // Unauthorized
        }
        
        // Authorize
        if (!isAuthorized(req)) {
            return Response.jsonError(403);  // Forbidden
        }
        
        // Fetch data
        Data data = fetchData();
        if (data == null) {
            return Response.jsonError(404);  // Not Found
        }
        
        return Response.json(data.toJson());  // 200 OK
        
    } catch (DatabaseException e) {
        return Response.jsonError(503);  // Service Unavailable
    } catch (Exception e) {
        return Response.jsonError(500);  // Internal Server Error
    }
});
```

## Status Code Decision Tree

```
Request Received
    ↓
Valid Syntax?
    No → 400 Bad Request
    Yes ↓
Authenticated?
    No → 401 Unauthorized
    Yes ↓
Authorized?
    No → 403 Forbidden
    Yes ↓
Resource Exists?
    No → 404 Not Found
    Yes ↓
Valid Content-Type?
    No → 415 Unsupported Media Type
    Yes ↓
Passes Validation?
    No → 422 Unprocessable Entity
    Yes ↓
Server Available?
    No → 503 Service Unavailable
    Yes ↓
Process Request
    Success → 200 OK / 201 Created / 204 No Content
    Error → 500 Internal Server Error
```

## Best Practices

### 1. Use Appropriate Status Codes

✅ **Good:**
```java
// Created resource
return Response.json("{...}", 201);

// Validation error
return Response.json("{\"error\":\"...\"}", 400);

// Not found
return Response.jsonError(404);
```

❌ **Bad:**
```java
// Everything returns 200
return Response.json("{\"error\":\"Not found\"}", 200);
```

### 2. Include Error Messages

✅ **Good:**
```java
return Response.json(
    "{\"error\":\"Email already exists\"}", 
    409
);
```

❌ **Bad:**
```java
return Response.jsonError(409);  // Generic error
```

### 3. Be Consistent

```java
// Consistent error format
{
  "error": "Error message",
  "code": 400,
  "field": "email"
}
```

### 4. Document Status Codes

```java
/**
 * Create user
 * 
 * @return 201 Created - User created successfully
 * @return 400 Bad Request - Invalid input
 * @return 409 Conflict - Email already exists
 * @return 500 Internal Server Error - Server error
 */
public static Response createUser(Request req) {
    // Implementation
}
```

## Quick Reference

| Code | Name | Use Case |
|------|------|----------|
| 200 | OK | Successful GET, PUT, PATCH, DELETE |
| 201 | Created | Successful POST |
| 204 | No Content | Successful DELETE with no body |
| 301 | Moved Permanently | Permanent redirect |
| 302 | Found | Temporary redirect |
| 303 | See Other | POST-Redirect-GET |
| 304 | Not Modified | Cached resource |
| 400 | Bad Request | Invalid input |
| 401 | Unauthorized | Authentication required |
| 403 | Forbidden | Access denied |
| 404 | Not Found | Resource not found |
| 405 | Method Not Allowed | Unsupported method |
| 409 | Conflict | Duplicate resource |
| 415 | Unsupported Media Type | Invalid Content-Type |
| 422 | Unprocessable Entity | Validation error |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Server error |
| 503 | Service Unavailable | Service down |

## Next Steps

- **[HTTP Methods](HTTP-Methods)** - Learn HTTP methods
- **[Error Handling](Error-Handling)** - Advanced error handling
- **[REST API Tutorial](REST-API-Tutorial)** - Build complete API

---

**Use proper status codes for clear API communication!**
