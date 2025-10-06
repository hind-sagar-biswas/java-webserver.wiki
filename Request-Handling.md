Learn how to process and extract data from HTTP requests in Java WebServer.

## Table of Contents

- [Request Object](#request-object)
- [Request Properties](#request-properties)
- [Query Parameters](#query-parameters)
- [Request Headers](#request-headers)
- [Request Body](#request-body)
- [Content Types](#content-types)
- [Best Practices](#best-practices)

## Request Object

The `Request` class represents a parsed HTTP request with all its components.

### Request Structure

```java
public class Request {
    public final String method;              // HTTP method (GET, POST, etc.)
    public final String path;                // Request path (/api/users)
    public final String version;             // HTTP version (HTTP/1.1)
    public final Map<String, String> params; // Query parameters
    public final Map<String, String> headers;// HTTP headers
    public final Map<String, String> body;   // Request body
}
```

### Accessing Request Data

```java
router.get("/api/users", req -> {
    // Access request properties
    String method = req.method;        // "GET"
    String path = req.path;            // "/api/users"
    String version = req.version;      // "HTTP/1.1"
    
    return Response.json("{...}");
});
```

## Request Properties

### HTTP Method

The HTTP method indicates the type of operation.

```java
router.get("/api/data", req -> {
    String method = req.method; // "GET"
    
    if (method.equals("GET")) {
        return Response.json("{\"data\": [...]}");
    }
    
    return Response.error(405);
});
```

**Common Methods:**
- `GET` - Retrieve data
- `POST` - Create data
- `PUT` - Update data
- `PATCH` - Partial update
- `DELETE` - Remove data

### Request Path

The path component of the URL.

```java
router.get("/api/users", req -> {
    String path = req.path; // "/api/users"
    
    System.out.println("Handling request to: " + path);
    
    return Response.json("[]");
});
```

**Examples:**
- `/` → Root path
- `/api/users` → API endpoint
- `/images/logo.png` → Static file

### HTTP Version

The HTTP protocol version.

```java
router.get("/api/data", req -> {
    String version = req.version; // "HTTP/1.1"
    
    // Check if HTTP/1.0
    if (req.isHttp10()) {
        // Handle HTTP/1.0 specific logic
    }
    
    return Response.json("{}");
});
```

## Query Parameters

Query parameters are key-value pairs in the URL after `?`.

### URL Format

```
http://localhost:8080/search?q=java&page=2&limit=10
                              └─────────────────────┘
                                Query Parameters
```

### Accessing Parameters

```java
router.get("/search", req -> {
    // Get parameter with default value
    String query = req.params.getOrDefault("q", "");
    String page = req.params.getOrDefault("page", "1");
    String limit = req.params.getOrDefault("limit", "10");
    
    return Response.json(
        "{\"query\": \"" + query + "\", " +
        "\"page\": " + page + ", " +
        "\"limit\": " + limit + "}"
    );
});

// GET /search?q=java&page=2&limit=10
// → {"query": "java", "page": 2, "limit": 10}
```

### Checking Parameter Existence

```java
router.get("/api/users", req -> {
    if (req.params.containsKey("id")) {
        String id = req.params.get("id");
        return Response.json("{\"id\": " + id + "}");
    }
    
    // Return all users if no ID specified
    return Response.json("[...]");
});
```

### Multiple Parameters

```java
router.get("/filter", req -> {
    String category = req.params.getOrDefault("category", "all");
    String sort = req.params.getOrDefault("sort", "name");
    String order = req.params.getOrDefault("order", "asc");
    
    return Response.json(
        "{\"category\": \"" + category + "\", " +
        "\"sort\": \"" + sort + "\", " +
        "\"order\": \"" + order + "\"}"
    );
});

// GET /filter?category=books&sort=price&order=desc
```

### Parameter Validation

```java
router.get("/api/users", req -> {
    String idParam = req.params.get("id");
    
    if (idParam == null) {
        return Response.jsonError(400);
    }
    
    try {
        int id = Integer.parseInt(idParam);
        
        if (id < 1) {
            return Response.jsonError(400);
        }
        
        return Response.json("{\"id\": " + id + "}");
    } catch (NumberFormatException e) {
        return Response.jsonError(400);
    }
});
```

## Request Headers

Headers provide metadata about the request.

### Accessing Headers

```java
router.get("/api/data", req -> {
    // Get specific header (lowercase key)
    String contentType = req.headers.get("content-type");
    String userAgent = req.headers.get("user-agent");
    String accept = req.headers.get("accept");
    
    return Response.json("{...}");
});
```

### Using getHeader() Method

```java
router.get("/api/data", req -> {
    String auth = req.getHeader("authorization");
    
    if (auth == null) {
        return Response.jsonError(401);
    }
    
    return Response.json("{\"authenticated\": true}");
});
```

### Common Headers

```java
router.post("/api/data", req -> {
    // Content-Type
    String contentType = req.headers.get("content-type");
    // "application/json", "application/x-www-form-urlencoded", etc.
    
    // Content-Length
    String contentLength = req.headers.get("content-length");
    // "123"
    
    // User-Agent
    String userAgent = req.headers.get("user-agent");
    // "Mozilla/5.0 ..."
    
    // Accept
    String accept = req.headers.get("accept");
    // "application/json", "text/html", etc.
    
    // Authorization
    String auth = req.headers.get("authorization");
    // "Bearer token123..."
    
    return Response.json("{}");
});
```

### Header-Based Logic

```java
router.get("/api/data", req -> {
    String accept = req.headers.getOrDefault("accept", "application/json");
    
    if (accept.contains("application/xml")) {
        return Response.text("<data>...</data>");
    } else if (accept.contains("text/html")) {
        return Response.text("<html>...</html>");
    } else {
        return Response.json("{\"data\": [...]}");
    }
});
```

### Custom Headers

```java
router.get("/api/data", req -> {
    // Access custom headers
    String apiKey = req.headers.get("x-api-key");
    String clientId = req.headers.get("x-client-id");
    
    if (apiKey == null || !apiKey.equals("secret123")) {
        return Response.jsonError(403);
    }
    
    return Response.json("{\"authorized\": true}");
});
```

## Request Body

The body contains data sent with POST, PUT, and PATCH requests.

### Body Structure

The `body` map contains parsed data based on Content-Type:

```java
public final Map<String, String> body;
```

### Form Data (application/x-www-form-urlencoded)

```java
router.post("/api/users", req -> {
    // Access form fields
    String name = req.body.get("name");
    String email = req.body.get("email");
    String age = req.body.get("age");
    
    return Response.json(
        "{\"name\": \"" + name + "\", " +
        "\"email\": \"" + email + "\", " +
        "\"age\": " + age + "}"
    );
});

// POST /api/users
// Content-Type: application/x-www-form-urlencoded
// Body: name=Alice&email=alice@example.com&age=30
```

### JSON Data (application/json)

```java
router.post("/api/data", req -> {
    // Raw JSON string in "raw" key
    String jsonData = req.body.get("raw");
    
    // Parse JSON manually or return as-is
    return Response.json(jsonData);
});

// POST /api/data
// Content-Type: application/json
// Body: {"name": "Alice", "email": "alice@example.com"}
```

### Plain Text (text/plain)

```java
router.post("/api/text", req -> {
    // Plain text in "text" key
    String text = req.body.get("text");
    
    return Response.text("Received: " + text);
});

// POST /api/text
// Content-Type: text/plain
// Body: Hello, World!
```

### Checking Body Data

```java
router.post("/api/users", req -> {
    if (!req.body.containsKey("name")) {
        return Response.jsonError(400);
    }
    
    String name = req.body.get("name");
    
    if (name == null || name.isEmpty()) {
        return Response.jsonError(400);
    }
    
    return Response.json("{\"name\": \"" + name + "\"}");
});
```

## Content Types

### Supported Content Types

| Content-Type | Body Key | Description |
|--------------|----------|-------------|
| `application/x-www-form-urlencoded` | Field names | Form data |
| `application/json` | `raw` | JSON string |
| `text/plain` | `text` | Plain text |

### Handling Different Content Types

```java
router.post("/api/data", req -> {
    String contentType = req.headers.get("content-type");
    
    if (contentType == null) {
        return Response.jsonError(400);
    }
    
    if (contentType.startsWith("application/json")) {
        String json = req.body.get("raw");
        return Response.json(json);
    } else if (contentType.startsWith("application/x-www-form-urlencoded")) {
        String name = req.body.get("name");
        return Response.json("{\"name\": \"" + name + "\"}");
    } else if (contentType.startsWith("text/plain")) {
        String text = req.body.get("text");
        return Response.text(text);
    } else {
        return Response.jsonError(415); // Unsupported Media Type
    }
});
```

## Advanced Request Handling

### Request Validation

```java
public class RequestValidator {
    public static boolean validateUserRequest(Request req) {
        // Check required fields
        if (!req.body.containsKey("name") || !req.body.containsKey("email")) {
            return false;
        }
        
        String name = req.body.get("name");
        String email = req.body.get("email");
        
        // Validate data
        if (name == null || name.length() < 2) {
            return false;
        }
        
        if (email == null || !email.contains("@")) {
            return false;
        }
        
        return true;
    }
}

// Usage
router.post("/api/users", req -> {
    if (!RequestValidator.validateUserRequest(req)) {
        return Response.jsonError(400);
    }
    
    String name = req.body.get("name");
    String email = req.body.get("email");
    
    // Process valid request...
    return Response.json("{\"created\": true}");
});
```

### Request Logging

```java
router.get("/api/data", req -> {
    // Log request details
    System.out.println("=== Request ===");
    System.out.println("Method: " + req.method);
    System.out.println("Path: " + req.path);
    System.out.println("Version: " + req.version);
    System.out.println("Params: " + req.params);
    System.out.println("Headers: " + req.headers);
    System.out.println("===============");
    
    return Response.json("{}");
});
```

### Request Debugging

```java
router.post("/debug", req -> {
    // Return request details for debugging
    StringBuilder debug = new StringBuilder();
    debug.append("Method: ").append(req.method).append("\n");
    debug.append("Path: ").append(req.path).append("\n");
    debug.append("Version: ").append(req.version).append("\n");
    debug.append("\nQuery Parameters:\n");
    req.params.forEach((k, v) -> 
        debug.append("  ").append(k).append(" = ").append(v).append("\n")
    );
    debug.append("\nHeaders:\n");
    req.headers.forEach((k, v) -> 
        debug.append("  ").append(k).append(" = ").append(v).append("\n")
    );
    debug.append("\nBody:\n");
    req.body.forEach((k, v) -> 
        debug.append("  ").append(k).append(" = ").append(v).append("\n")
    );
    
    return Response.text(debug.toString());
});
```

### Authentication from Headers

```java
router.get("/api/protected", req -> {
    String auth = req.headers.get("authorization");
    
    if (auth == null) {
        return Response.jsonError(401);
    }
    
    // Bearer token format
    if (auth.startsWith("Bearer ")) {
        String token = auth.substring(7);
        
        if (isValidToken(token)) {
            return Response.json("{\"data\": \"protected\"}");
        }
    }
    
    return Response.jsonError(403);
});

private static boolean isValidToken(String token) {
    // Validate token logic
    return token.equals("valid-token-123");
}
```

## Best Practices

### 1. Always Validate Input

✅ **Good:**
```java
router.post("/api/users", req -> {
    String name = req.body.get("name");
    
    if (name == null || name.trim().isEmpty()) {
        return Response.jsonError(400);
    }
    
    return Response.json("{\"name\": \"" + name + "\"}");
});
```

❌ **Bad:**
```java
router.post("/api/users", req -> {
    String name = req.body.get("name");
    // No validation - could be null!
    return Response.json("{\"name\": \"" + name + "\"}");
});
```

### 2. Use Default Values

✅ **Good:**
```java
String page = req.params.getOrDefault("page", "1");
String limit = req.params.getOrDefault("limit", "10");
```

❌ **Bad:**
```java
String page = req.params.get("page"); // Could be null
String limit = req.params.get("limit"); // Could be null
```

### 3. Check Content-Type

✅ **Good:**
```java
router.post("/api/data", req -> {
    String contentType = req.headers.get("content-type");
    
    if (contentType == null || !contentType.startsWith("application/json")) {
        return Response.jsonError(415);
    }
    
    String json = req.body.get("raw");
    return Response.json(json);
});
```

### 4. Handle Missing Data Gracefully

✅ **Good:**
```java
router.get("/api/users", req -> {
    if (!req.params.containsKey("id")) {
        return Response.json("[]"); // Return all users
    }
    
    String id = req.params.get("id");
    return Response.json("{\"id\": " + id + "}");
});
```

### 5. Sanitize User Input

```java
router.post("/api/comment", req -> {
    String comment = req.body.get("text");
    
    if (comment == null) {
        return Response.jsonError(400);
    }
    
    // Sanitize input
    comment = comment.trim();
    comment = comment.replaceAll("<", "&lt;");
    comment = comment.replaceAll(">", "&gt;");
    
    return Response.json("{\"comment\": \"" + comment + "\"}");
});
```

## Complete Examples

### REST API with Full Request Handling

```java
router.post("/api/users", req -> {
    // Validate Content-Type
    String contentType = req.headers.get("content-type");
    if (contentType == null || !contentType.startsWith("application/x-www-form-urlencoded")) {
        return Response.jsonError(415);
    }
    
    // Validate required fields
    if (!req.body.containsKey("name") || !req.body.containsKey("email")) {
        return Response.json("{\"error\": \"Missing required fields\"}", 400);
    }
    
    // Extract and validate data
    String name = req.body.get("name");
    String email = req.body.get("email");
    
    if (name.length() < 2) {
        return Response.json("{\"error\": \"Name too short\"}", 400);
    }
    
    if (!email.contains("@")) {
        return Response.json("{\"error\": \"Invalid email\"}", 400);
    }
    
    // Process request
    String json = "{\"id\": 123, \"name\": \"" + name + "\", \"email\": \"" + email + "\"}";
    return Response.json(json, 201);
});
```

### Search API with Parameters

```java
router.get("/api/search", req -> {
    // Extract parameters with defaults
    String query = req.params.getOrDefault("q", "");
    String pageStr = req.params.getOrDefault("page", "1");
    String limitStr = req.params.getOrDefault("limit", "10");
    
    // Validate and parse
    int page, limit;
    try {
        page = Integer.parseInt(pageStr);
        limit = Integer.parseInt(limitStr);
        
        if (page < 1 || limit < 1 || limit > 100) {
            return Response.jsonError(400);
        }
    } catch (NumberFormatException e) {
        return Response.jsonError(400);
    }
    
    // Build response
    String json = "{\"query\": \"" + query + "\", " +
                  "\"page\": " + page + ", " +
                  "\"limit\": " + limit + ", " +
                  "\"results\": []}";
    
    return Response.json(json);
});
```

## Next Steps

- **[Response Building](Response-Building)** - Learn to create responses
- **[JHP Context](JHP-Context)** - Use requests in templates
- **[REST API Tutorial](REST-API-Tutorial)** - Build a complete API

---

**Need more examples?** → [Basic Examples](Basic-Examples)
