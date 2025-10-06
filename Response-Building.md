Master the art of creating HTTP responses in Java WebServer.

## Table of Contents

- [Response Object](#response-object)
- [Response Types](#response-types)
- [Status Codes](#status-codes)
- [Response Headers](#response-headers)
- [File Responses](#file-responses)
- [Template Responses](#template-responses)
- [Best Practices](#best-practices)

## Response Object

The `Response` class provides static factory methods for creating HTTP responses.

### Response Structure

```java
Response response = Response.text("Hello");
// Internally contains:
// - Status code (200)
// - Status message ("OK")
// - Body (byte[])
// - MIME type ("text/plain")
// - Headers (Map<String, String>)
```

### Creating Responses

All responses are created using static factory methods:

```java
Response.text("Hello");           // Plain text
Response.json("{...}");           // JSON
Response.file(new File("..."));   // File
Response.redirect("/path");       // Redirect
Response.error(404);              // Error page
```

## Response Types

### Text Response

Return plain text content.

```java
router.get("/hello", req -> 
    Response.text("Hello, World!")
);

// Response:
// HTTP/1.1 200 OK
// Content-Type: text/plain
// 
// Hello, World!
```

**Use Cases:**
- Simple messages
- Plain text APIs
- Debug output

### JSON Response

Return JSON data with proper Content-Type.

```java
router.get("/api/users", req -> 
    Response.json("{\"name\": \"Alice\", \"age\": 30}")
);

// Response:
// HTTP/1.1 200 OK
// Content-Type: application/json
// 
// {"name": "Alice", "age": 30}
```

**With Custom Status Code:**

```java
router.post("/api/users", req -> {
    String json = "{\"id\": 123, \"name\": \"Alice\"}";
    return Response.json(json, 201); // 201 Created
});
```

**Use Cases:**
- REST APIs
- AJAX responses
- Data interchange

### HTML Response

Return HTML content using text response.

```java
router.get("/page", req -> {
    String html = """
        <!DOCTYPE html>
        <html>
        <head><title>Page</title></head>
        <body><h1>Hello!</h1></body>
        </html>
        """;
    return Response.text(html);
});
```

**Better: Use JHP templates for HTML** (see [Template Responses](#template-responses))

### Redirect Response

Redirect to another URL.

```java
// 302 Temporary Redirect (default)
router.get("/old-page", req -> 
    Response.redirect("/new-page")
);

// 301 Permanent Redirect
router.get("/old-url", req -> 
    Response.redirect("/new-url", 301)
);

// 303 See Other
router.post("/submit", req -> 
    Response.redirect("/success", 303)
);
```

**Redirect Types:**

| Code | Type | Use Case |
|------|------|----------|
| 301 | Permanent | URL permanently moved |
| 302 | Temporary | Temporary redirect (default) |
| 303 | See Other | After POST, redirect to GET |

**Examples:**

```java
// After login
router.post("/login", req -> {
    // Authenticate user...
    return Response.redirect("/dashboard");
});

// Canonical URL
router.get("/product", req -> 
    Response.redirect("/products/item", 301)
);

// After form submission
router.post("/contact", req -> {
    // Process form...
    return Response.redirect("/thank-you", 303);
});
```

### Error Response

Return error pages with appropriate status codes.

```java
// HTML error page
router.get("/not-found", req -> 
    Response.error(404)
);

// JSON error response
router.get("/api/error", req -> 
    Response.jsonError(500)
);
```

**HTML Error:**
```java
Response.error(404);
// Returns:
// <html>
//   <head><title>404 Not Found</title></head>
//   <body><h1>404 Not Found</h1></body>
// </html>
```

**JSON Error:**
```java
Response.jsonError(404);
// Returns:
// {"error": "Not Found", "code": 404}
```

## Status Codes

### Common Status Codes

#### 2xx Success

```java
// 200 OK - Standard success
Response.json("{...}");

// 201 Created - Resource created
Response.json("{\"id\": 123}", 201);

// 204 No Content - Success with no body
Response.error(204);
```

#### 3xx Redirection

```java
// 301 Moved Permanently
Response.redirect("/new-url", 301);

// 302 Found (Temporary)
Response.redirect("/temp-url", 302);

// 303 See Other
Response.redirect("/other", 303);

// 304 Not Modified
Response.error(304);
```

#### 4xx Client Errors

```java
// 400 Bad Request
Response.jsonError(400);

// 401 Unauthorized
Response.jsonError(401);

// 403 Forbidden
Response.jsonError(403);

// 404 Not Found
Response.error(404);

// 405 Method Not Allowed
Response.error(405);

// 415 Unsupported Media Type
Response.jsonError(415);
```

#### 5xx Server Errors

```java
// 500 Internal Server Error
Response.error(500);

// 503 Service Unavailable
Response.jsonError(503);
```

### Status Code Usage

```java
router.post("/api/users", req -> {
    // Validate input
    if (!req.body.containsKey("name")) {
        return Response.jsonError(400); // Bad Request
    }
    
    String name = req.body.get("name");
    
    try {
        // Create user...
        String json = "{\"id\": 123, \"name\": \"" + name + "\"}";
        return Response.json(json, 201); // Created
    } catch (DatabaseException e) {
        return Response.jsonError(503); // Service Unavailable
    } catch (Exception e) {
        return Response.jsonError(500); // Internal Server Error
    }
});
```

## Response Headers

### Default Headers

Responses automatically include appropriate headers:

```java
Response.json("{...}");
// Headers:
// Content-Type: application/json
// Content-Length: <calculated>

Response.text("Hello");
// Headers:
// Content-Type: text/plain
// Content-Length: <calculated>
```

### Redirect Headers

```java
Response.redirect("/new-page");
// Headers:
// Location: /new-page
// Content-Length: 0
```

### Custom Headers

Currently, custom headers are set internally. For advanced header manipulation, you can extend the Response class or use the HttpResponse directly.

## File Responses

### Serving Static Files

```java
router.get("/download", req -> {
    try {
        File file = new File("www/document.pdf");
        return Response.file(file);
    } catch (IOException e) {
        return Response.error(404);
    }
});
```

### Automatic MIME Type Detection

The server automatically detects MIME types:

```java
Response.file(new File("image.png"));
// Content-Type: image/png

Response.file(new File("style.css"));
// Content-Type: text/css

Response.file(new File("script.js"));
// Content-Type: application/javascript

Response.file(new File("data.json"));
// Content-Type: application/json
```

### Directory Index

When serving a directory, `index.html` is automatically served:

```java
Response.file(new File("www/"));
// Serves: www/index.html (if exists)
```

### File Response Examples

```java
// Download endpoint
router.get("/files/download", req -> {
    String filename = req.params.get("file");
    
    try {
        File file = new File("uploads/" + filename);
        
        if (!file.exists()) {
            return Response.error(404);
        }
        
        return Response.file(file);
    } catch (IOException e) {
        return Response.error(500);
    }
});

// Image serving
router.get("/images/avatar", req -> {
    String userId = req.params.get("id");
    
    try {
        File avatar = new File("avatars/" + userId + ".png");
        return Response.file(avatar);
    } catch (IOException e) {
        // Return default avatar
        try {
            return Response.file(new File("avatars/default.png"));
        } catch (IOException ex) {
            return Response.error(404);
        }
    }
});
```

## Template Responses

### JHP Template Rendering

Render JHP templates with dynamic data.

#### With Context

```java
router.get("/profile", req -> {
    try {
        Context context = new Context(req);
        context.add("username", "Alice");
        context.add("email", "alice@example.com");
        context.add("role", "Admin");
        
        File template = new File("www/profile.jhp");
        return Response.render(template, context);
    } catch (IOException e) {
        return Response.error(500);
    }
});
```

**Template (profile.jhp):**
```html
<!DOCTYPE html>
<html>
<body>
    <h1>Profile: {{ username }}</h1>
    <p>Email: {{ email }}</p>
    <p>Role: {{ role }}</p>
</body>
</html>
```

#### With Request Only

```java
router.get("/info", req -> {
    try {
        File template = new File("www/info.jhp");
        return Response.render(template, req);
    } catch (IOException e) {
        return Response.error(500);
    }
});
```

**Template (info.jhp):**
```html
<!DOCTYPE html>
<html>
<body>
    <h1>Request Info</h1>
    <p>Method: {{ __server.method }}</p>
    <p>Path: {{ __server.path }}</p>
    <p>User Agent: {{ __header.user-agent }}</p>
</body>
</html>
```

### Template Response Examples

```java
// Dashboard with data
router.get("/dashboard", req -> {
    try {
        Context context = new Context(req);
        context.add("title", "Dashboard");
        context.add("userCount", 42);
        context.add("postCount", 156);
        context.add("activeUsers", 12);
        
        File template = new File("www/dashboard.jhp");
        return Response.render(template, context);
    } catch (IOException e) {
        return Response.error(500);
    }
});

// User list
router.get("/users", req -> {
    try {
        Context context = new Context(req);
        // In real app, fetch from database
        context.add("users", "[{\"name\": \"Alice\"}, {\"name\": \"Bob\"}]");
        
        File template = new File("www/users.jhp");
        return Response.render(template, context);
    } catch (IOException e) {
        return Response.error(500);
    }
});
```

## Advanced Response Patterns

### Conditional Responses

```java
router.get("/api/data", req -> {
    String format = req.params.getOrDefault("format", "json");
    
    return switch (format) {
        case "json" -> Response.json("{\"data\": [...]}");
        case "text" -> Response.text("Data: ...");
        case "html" -> Response.text("<html>...</html>");
        default -> Response.jsonError(400);
    };
});
```

### Response Based on Accept Header

```java
router.get("/data", req -> {
    String accept = req.headers.getOrDefault("accept", "application/json");
    
    if (accept.contains("application/json")) {
        return Response.json("{\"data\": [...]}");
    } else if (accept.contains("text/html")) {
        return Response.text("<html>...</html>");
    } else if (accept.contains("text/plain")) {
        return Response.text("Data: ...");
    } else {
        return Response.jsonError(406); // Not Acceptable
    }
});
```

### Paginated Responses

```java
router.get("/api/users", req -> {
    int page = Integer.parseInt(req.params.getOrDefault("page", "1"));
    int limit = Integer.parseInt(req.params.getOrDefault("limit", "10"));
    
    // Fetch paginated data...
    
    String json = """
        {
            "page": %d,
            "limit": %d,
            "total": 100,
            "data": [...]
        }
        """.formatted(page, limit);
    
    return Response.json(json);
});
```

### Error Response with Details

```java
router.post("/api/users", req -> {
    if (!req.body.containsKey("name")) {
        String error = """
            {
                "error": "Validation failed",
                "details": {
                    "field": "name",
                    "message": "Name is required"
                }
            }
            """;
        return Response.json(error, 400);
    }
    
    // Process...
    return Response.json("{\"created\": true}", 201);
});
```

## Best Practices

### 1. Use Appropriate Status Codes

✅ **Good:**
```java
// Creating resource
router.post("/api/users", req -> {
    // Create user...
    return Response.json("{...}", 201); // Created
});

// Validation error
if (!isValid) {
    return Response.jsonError(400); // Bad Request
}

// Not found
if (user == null) {
    return Response.error(404); // Not Found
}
```

❌ **Bad:**
```java
// Everything returns 200
router.post("/api/users", req -> {
    return Response.json("{\"error\": \"Invalid\"}", 200); // Wrong!
});
```

### 2. Use Correct Content Types

✅ **Good:**
```java
// JSON API
Response.json("{...}");  // Content-Type: application/json

// Plain text
Response.text("...");    // Content-Type: text/plain

// HTML template
Response.render(file, context); // Content-Type: text/html
```

❌ **Bad:**
```java
// Returning JSON as text
Response.text("{\"data\": [...]}"); // Wrong Content-Type!
```

### 3. Handle Errors Gracefully

✅ **Good:**
```java
router.get("/api/users", req -> {
    try {
        String users = fetchUsers();
        return Response.json(users);
    } catch (DatabaseException e) {
        return Response.jsonError(503);
    } catch (Exception e) {
        return Response.jsonError(500);
    }
});
```

❌ **Bad:**
```java
router.get("/api/users", req -> {
    String users = fetchUsers(); // May throw exception!
    return Response.json(users);
});
```

### 4. Use Redirects Appropriately

✅ **Good:**
```java
// After POST, redirect with 303
router.post("/submit", req -> {
    // Process...
    return Response.redirect("/success", 303);
});

// Permanent URL change
router.get("/old", req -> 
    Response.redirect("/new", 301)
);
```

### 5. Validate Before Processing

✅ **Good:**
```java
router.post("/api/users", req -> {
    // Validate first
    if (!req.body.containsKey("name")) {
        return Response.jsonError(400);
    }
    
    // Then process
    String name = req.body.get("name");
    return Response.json("{\"name\": \"" + name + "\"}");
});
```

### 6. Return Meaningful Error Messages

✅ **Good:**
```java
if (!isValid) {
    String error = "{\"error\": \"Invalid email format\"}";
    return Response.json(error, 400);
}
```

❌ **Bad:**
```java
if (!isValid) {
    return Response.jsonError(400); // Generic error
}
```

## Complete Examples

### REST API CRUD

```java
// List all
router.get("/api/users", req -> {
    try {
        String users = "[{\"id\": 1, \"name\": \"Alice\"}]";
        return Response.json(users);
    } catch (Exception e) {
        return Response.jsonError(500);
    }
});

// Get one
router.get("/api/users/show", req -> {
    String id = req.params.get("id");
    
    if (id == null) {
        return Response.jsonError(400);
    }
    
    try {
        String user = "{\"id\": " + id + ", \"name\": \"Alice\"}";
        return Response.json(user);
    } catch (Exception e) {
        return Response.error(404);
    }
});

// Create
router.post("/api/users", req -> {
    if (!req.body.containsKey("name")) {
        return Response.json("{\"error\": \"Name required\"}", 400);
    }
    
    try {
        String name = req.body.get("name");
        String user = "{\"id\": 123, \"name\": \"" + name + "\"}";
        return Response.json(user, 201);
    } catch (Exception e) {
        return Response.jsonError(500);
    }
});

// Update
router.put("/api/users/update", req -> {
    String id = req.params.get("id");
    
    if (id == null || !req.body.containsKey("name")) {
        return Response.jsonError(400);
    }
    
    try {
        String name = req.body.get("name");
        String user = "{\"id\": " + id + ", \"name\": \"" + name + "\"}";
        return Response.json(user);
    } catch (Exception e) {
        return Response.jsonError(500);
    }
});

// Delete
router.delete("/api/users/delete", req -> {
    String id = req.params.get("id");
    
    if (id == null) {
        return Response.jsonError(400);
    }
    
    try {
        return Response.json("{\"deleted\": true}", 200);
    } catch (Exception e) {
        return Response.jsonError(500);
    }
});
```

### Web Application with Templates

```java
// Home page
router.get("/", req -> 
    Response.redirect("/home")
);

// Home with template
router.get("/home", req -> {
    try {
        Context context = new Context(req);
        context.add("title", "Welcome");
        context.add("message", "Hello, World!");
        
        return Response.render(new File("www/home.jhp"), context);
    } catch (IOException e) {
        return Response.error(500);
    }
});

// User profile
router.get("/profile", req -> {
    String userId = req.params.get("id");
    
    if (userId == null) {
        return Response.redirect("/login");
    }
    
    try {
        Context context = new Context(req);
        context.add("userId", userId);
        context.add("username", "Alice");
        
        return Response.render(new File("www/profile.jhp"), context);
    } catch (IOException e) {
        return Response.error(500);
    }
});
```

## Next Steps

- **[JHP Overview](JHP-Overview)** - Learn template rendering
- **[Error Handling](Error-Handling)** - Advanced error handling
- **[REST API Tutorial](REST-API-Tutorial)** - Build a complete API

---

**Need examples?** → [Basic Examples](Basic-Examples)
