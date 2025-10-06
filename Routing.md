Master the routing system in Java WebServer to handle HTTP requests efficiently.

## Table of Contents

- [Introduction](#introduction)
- [Router Types](#router-types)
- [Defining Routes](#defining-routes)
- [HTTP Methods](#http-methods)
- [Route Handlers](#route-handlers)
- [Route Patterns](#route-patterns)
- [Router Selection Guide](#router-selection-guide)

## Introduction

Routing is the mechanism that maps incoming HTTP requests to specific handlers. Java WebServer provides three router types to suit different application needs.

### How Routing Works

```
HTTP Request → Router → Route Handler → HTTP Response
```

1. **Request arrives** at the server
2. **Router matches** the request path and method
3. **Handler executes** and returns a Response
4. **Response sent** back to client

## Router Types

### 1. HybridRouter

Combines API routing with static file serving.

```java
HybridRouter router = new HybridRouter();

// API routes take precedence
router.get("/api/users", req -> Response.json("[...]"));

// Unmatched routes serve static files
// GET /index.html → serves from web root
```

**Behavior:**
- Checks defined routes first
- Falls back to static files for GET/HEAD requests
- Returns 405 Method Not Allowed for other unmatched methods

**Use Cases:**
- Full-stack web applications
- API + frontend in one server
- Most common use case

### 2. ApiRouter

Only handles explicitly defined routes.

```java
ApiRouter router = new ApiRouter();

router.get("/api/data", req -> Response.json("[...]"));
router.post("/api/data", req -> Response.json("{...}"));

// GET /index.html → 404 Not Found
```

**Behavior:**
- Only defined routes work
- Returns 404 for unmatched routes
- No static file serving

**Use Cases:**
- Pure REST APIs
- Microservices
- Backend-only applications

### 3. StaticRouter

Only serves static files from web root.

```java
StaticRouter router = new StaticRouter();

// No route definitions needed
// All requests serve static files
```

**Behavior:**
- Serves files from web root
- Automatic MIME type detection
- Directory index support (index.html)
- Cannot define custom routes

**Use Cases:**
- Simple file servers
- Static website hosting
- CDN-like functionality

## Defining Routes

### Basic Route Definition

```java
HybridRouter router = new HybridRouter();

router.get("/path", request -> {
    // Handle request
    return Response.text("Hello");
});
```

### Route Components

```java
router.METHOD("/path", handler);
//     ^^^^^^  ^^^^^^  ^^^^^^^
//     HTTP    Route   Handler
//     Method  Path    Function
```

## HTTP Methods

Java WebServer supports all standard HTTP methods.

### GET

Retrieve data from the server.

```java
router.get("/users", req -> {
    // Fetch users from database
    String json = "[{\"id\": 1, \"name\": \"Alice\"}]";
    return Response.json(json);
});
```

### POST

Submit data to the server.

```java
router.post("/users", req -> {
    // Create new user
    String name = req.body.get("name");
    String email = req.body.get("email");
    
    // Save to database...
    
    return Response.json("{\"id\": 123, \"name\": \"" + name + "\"}");
});
```

### PUT

Update existing resource.

```java
router.put("/users/123", req -> {
    // Update user 123
    String name = req.body.get("name");
    
    // Update in database...
    
    return Response.json("{\"updated\": true}");
});
```

### PATCH

Partially update a resource.

```java
router.patch("/users/123", req -> {
    // Partial update of user 123
    if (req.body.containsKey("email")) {
        String email = req.body.get("email");
        // Update only email...
    }
    
    return Response.json("{\"updated\": true}");
});
```

### DELETE

Remove a resource.

```java
router.delete("/users/123", req -> {
    // Delete user 123
    
    // Remove from database...
    
    return Response.json("{\"deleted\": true}");
});
```

### Method Summary

| Method | Purpose | Has Body | Idempotent |
|--------|---------|----------|------------|
| GET | Retrieve data | No | Yes |
| POST | Create resource | Yes | No |
| PUT | Update resource | Yes | Yes |
| PATCH | Partial update | Yes | No |
| DELETE | Remove resource | No | Yes |

## Route Handlers

### Handler Interface

```java
@FunctionalInterface
public interface RouteHandler {
    Response handle(Request request);
}
```

### Lambda Handlers

**Single line:**
```java
router.get("/hello", req -> Response.text("Hello!"));
```

**Multi-line:**
```java
router.get("/users", req -> {
    String name = req.params.get("name");
    String greeting = "Hello, " + name;
    return Response.text(greeting);
});
```

### Method Reference Handlers

```java
public class UserController {
    public static Response getUsers(Request req) {
        return Response.json("[...]");
    }
    
    public static Response createUser(Request req) {
        return Response.json("{...}");
    }
}

// Use method references
router.get("/users", UserController::getUsers);
router.post("/users", UserController::createUser);
```

### Class-Based Handlers

```java
public class UserHandler implements RouteHandler {
    @Override
    public Response handle(Request request) {
        String userId = request.params.get("id");
        // Fetch user...
        return Response.json("{\"id\": " + userId + "}");
    }
}

// Usage
router.get("/users", new UserHandler());
```

## Route Patterns

### Static Routes

Exact path matching.

```java
router.get("/", req -> Response.text("Home"));
router.get("/about", req -> Response.text("About"));
router.get("/contact", req -> Response.text("Contact"));
```

### Query Parameters

Access via `request.params`.

```java
router.get("/search", req -> {
    String query = req.params.getOrDefault("q", "");
    String page = req.params.getOrDefault("page", "1");
    
    return Response.json(
        "{\"query\": \"" + query + "\", \"page\": " + page + "}"
    );
});

// GET /search?q=java&page=2
// → {"query": "java", "page": 2}
```

### Path-Based Routing

```java
// Exact match
router.get("/api/users", req -> Response.json("[...]"));

// Different paths, same method
router.get("/api/posts", req -> Response.json("[...]"));
router.get("/api/comments", req -> Response.json("[...]"));
```

### Nested Routes Pattern

```java
// Users
router.get("/api/users", req -> Response.json("[]"));
router.post("/api/users", req -> Response.json("{}"));
router.get("/api/users/profile", req -> Response.json("{}"));

// Posts
router.get("/api/posts", req -> Response.json("[]"));
router.post("/api/posts", req -> Response.json("{}"));
router.delete("/api/posts/delete", req -> Response.json("{}"));
```

### RESTful Route Patterns

```java
// Resource: users
router.get("/api/users", req -> {
    // List all users
    return Response.json("[...]");
});

router.post("/api/users", req -> {
    // Create new user
    return Response.json("{...}");
});

router.get("/api/users/details", req -> {
    // Get specific user (use query param ?id=123)
    String id = req.params.get("id");
    return Response.json("{\"id\": " + id + "}");
});

router.put("/api/users/update", req -> {
    // Update user (use query param ?id=123)
    String id = req.params.get("id");
    return Response.json("{\"updated\": true}");
});

router.delete("/api/users/remove", req -> {
    // Delete user (use query param ?id=123)
    String id = req.params.get("id");
    return Response.json("{\"deleted\": true}");
});
```

## Router Selection Guide

### Decision Tree

```
Do you need custom routes?
│
├─ No → Use StaticRouter
│        (Only static files)
│
└─ Yes → Do you need static files too?
         │
         ├─ Yes → Use HybridRouter
         │         (API + static files)
         │
         └─ No → Use ApiRouter
                  (API only)
```

### Comparison Table

| Feature | HybridRouter | ApiRouter | StaticRouter |
|---------|--------------|-----------|--------------|
| Custom routes | ✅ | ✅ | ❌ |
| Static files | ✅ | ❌ | ✅ |
| JHP templates | ✅ | ❌ | ✅ |
| Use case | Web apps | APIs | File server |

## Advanced Routing Patterns

### Route Organization

**Organize by feature:**

```java
public class App {
    public static void main(String[] args) {
        WebServer server = new WebServer(8080, "www");
        HybridRouter router = new HybridRouter();
        
        // User routes
        setupUserRoutes(router);
        
        // Post routes
        setupPostRoutes(router);
        
        // Admin routes
        setupAdminRoutes(router);
        
        server.setRouter(router);
        server.start();
    }
    
    private static void setupUserRoutes(HybridRouter router) {
        router.get("/api/users", req -> Response.json("[]"));
        router.post("/api/users", req -> Response.json("{}"));
    }
    
    private static void setupPostRoutes(HybridRouter router) {
        router.get("/api/posts", req -> Response.json("[]"));
        router.post("/api/posts", req -> Response.json("{}"));
    }
    
    private static void setupAdminRoutes(HybridRouter router) {
        router.get("/api/admin/stats", req -> Response.json("{}"));
    }
}
```

### Controller Pattern

```java
public class UserController {
    public static Response list(Request req) {
        return Response.json("[{\"id\": 1, \"name\": \"Alice\"}]");
    }
    
    public static Response create(Request req) {
        String name = req.body.get("name");
        return Response.json("{\"id\": 2, \"name\": \"" + name + "\"}");
    }
    
    public static Response show(Request req) {
        String id = req.params.get("id");
        return Response.json("{\"id\": " + id + "}");
    }
    
    public static Response update(Request req) {
        String id = req.params.get("id");
        return Response.json("{\"updated\": true}");
    }
    
    public static Response delete(Request req) {
        String id = req.params.get("id");
        return Response.json("{\"deleted\": true}");
    }
}

// Setup
router.get("/api/users", UserController::list);
router.post("/api/users", UserController::create);
router.get("/api/users/show", UserController::show);
router.put("/api/users/update", UserController::update);
router.delete("/api/users/delete", UserController::delete);
```

### Route Builder Pattern

```java
public class RouteBuilder {
    private final HybridRouter router;
    
    public RouteBuilder(HybridRouter router) {
        this.router = router;
    }
    
    public RouteBuilder resource(String path, Object controller) {
        // Assumes controller has standard methods
        router.get(path, req -> Response.json("[]"));
        router.post(path, req -> Response.json("{}"));
        return this;
    }
    
    public RouteBuilder api(String prefix) {
        // Add API prefix to all routes
        return this;
    }
}

// Usage
new RouteBuilder(router)
    .api("/api")
    .resource("/users", new UserController())
    .resource("/posts", new PostController());
```

### Conditional Routing

```java
router.get("/api/data", req -> {
    String format = req.params.getOrDefault("format", "json");
    
    if (format.equals("xml")) {
        return Response.text("<data>...</data>");
    } else {
        return Response.json("{\"data\": \"...\"}");
    }
});
```

### Error Route Handling

```java
router.get("/api/users", req -> {
    try {
        // Fetch users from database
        String users = fetchUsers();
        return Response.json(users);
    } catch (Exception e) {
        return Response.jsonError(500);
    }
});
```

## Best Practices

### 1. Use Consistent URL Patterns

✅ **Good:**
```java
router.get("/api/users", ...);
router.get("/api/posts", ...);
router.get("/api/comments", ...);
```

❌ **Bad:**
```java
router.get("/users", ...);
router.get("/api/posts", ...);
router.get("/comment-list", ...);
```

### 2. Use Appropriate HTTP Methods

✅ **Good:**
```java
router.get("/api/users", ...);      // Retrieve
router.post("/api/users", ...);     // Create
router.put("/api/users/update", ...);      // Update
router.delete("/api/users/delete", ...);   // Delete
```

❌ **Bad:**
```java
router.get("/api/users/create", ...);  // Should be POST
router.post("/api/users/list", ...);   // Should be GET
```

### 3. Keep Handlers Focused

✅ **Good:**
```java
router.get("/api/users", req -> {
    String users = userService.getAll();
    return Response.json(users);
});
```

❌ **Bad:**
```java
router.get("/api/users", req -> {
    // 100 lines of business logic
    // Database queries
    // Data transformation
    // ...
    return Response.json(result);
});
```

### 4. Use Controllers for Complex Logic

```java
// Extract complex logic to controllers
router.get("/api/users", UserController::getUsers);
router.post("/api/users", UserController::createUser);
```

### 5. Handle Errors Gracefully

```java
router.get("/api/users", req -> {
    try {
        return Response.json(getUsers());
    } catch (DatabaseException e) {
        return Response.jsonError(503);
    } catch (Exception e) {
        return Response.jsonError(500);
    }
});
```

## Examples

### Complete REST API

```java
public class App {
    public static void main(String[] args) {
        WebServer server = new WebServer(8080);
        HybridRouter router = new HybridRouter();
        
        // Health check
        router.get("/health", req -> 
            Response.json("{\"status\": \"healthy\"}")
        );
        
        // Users API
        router.get("/api/users", req -> 
            Response.json("[{\"id\": 1, \"name\": \"Alice\"}]")
        );
        
        router.post("/api/users", req -> {
            String name = req.body.get("name");
            return Response.json("{\"id\": 2, \"name\": \"" + name + "\"}");
        });
        
        router.get("/api/users/show", req -> {
            String id = req.params.get("id");
            return Response.json("{\"id\": " + id + ", \"name\": \"Alice\"}");
        });
        
        router.put("/api/users/update", req -> {
            String id = req.params.get("id");
            String name = req.body.get("name");
            return Response.json("{\"id\": " + id + ", \"name\": \"" + name + "\"}");
        });
        
        router.delete("/api/users/delete", req -> {
            String id = req.params.get("id");
            return Response.json("{\"deleted\": true, \"id\": " + id + "}");
        });
        
        server.setRouter(router);
        server.start();
    }
}
```

## Next Steps

- **[Request Handling](Request-Handling)** - Learn to process requests
- **[Response Building](Response-Building)** - Master response creation
- **[REST API Tutorial](REST-API-Tutorial)** - Build a complete API

---

**Need examples?** → [Basic Examples](Basic-Examples)
