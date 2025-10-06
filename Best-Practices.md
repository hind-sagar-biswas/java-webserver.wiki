Recommended patterns and practices for building robust applications with Java WebServer.

## Table of Contents

- [Project Structure](#project-structure)
- [Code Organization](#code-organization)
- [Routing Best Practices](#routing-best-practices)
- [Request Handling](#request-handling)
- [Response Building](#response-building)
- [Error Handling](#error-handling)
- [Security](#security)
- [Performance](#performance)
- [Testing](#testing)

## Project Structure

### Recommended Structure

```
my-app/
├── pom.xml
├── README.md
├── src/
│   ├── main/
│   │   └── java/
│   │       └── com/
│   │           └── example/
│   │               ├── App.java
│   │               ├── config/
│   │               │   └── ServerConfig.java
│   │               ├── controller/
│   │               │   ├── UserController.java
│   │               │   └── PostController.java
│   │               ├── model/
│   │               │   ├── User.java
│   │               │   └── Post.java
│   │               ├── service/
│   │               │   ├── UserService.java
│   │               │   └── PostService.java
│   │               └── util/
│   │                   └── JsonUtil.java
│   └── test/
│       └── java/
│           └── com/
│               └── example/
│                   └── AppTest.java
└── www/
    ├── index.html
    ├── css/
    ├── js/
    └── templates/
        └── *.jhp
```

### Separate Concerns

✅ **Good:**
```
- Controllers handle HTTP requests/responses
- Services contain business logic
- Models represent data
- Utils provide helper functions
```

❌ **Bad:**
```
- Everything in App.java
- Mixed concerns
- No separation of logic
```

## Code Organization

### Use Controllers

✅ **Good:**
```java
public class UserController {
    private static UserService userService = new UserService();
    
    public static Response list(Request req) {
        List<User> users = userService.getAllUsers();
        return Response.json(JsonUtil.toJson(users));
    }
    
    public static Response create(Request req) {
        User user = userService.createUser(req.body);
        return Response.json(JsonUtil.toJson(user), 201);
    }
}

// In App.java
router.get("/api/users", UserController::list);
router.post("/api/users", UserController::create);
```

❌ **Bad:**
```java
// Everything in App.java
router.get("/api/users", req -> {
    // 50 lines of business logic
    // Database queries
    // Data transformation
    return Response.json(result);
});
```

### Use Services for Business Logic

✅ **Good:**
```java
public class UserService {
    public List<User> getAllUsers() {
        // Database query
        // Business logic
        return users;
    }
    
    public User createUser(Map<String, String> data) {
        // Validation
        // Business rules
        // Database insert
        return user;
    }
}
```

### Use Configuration Classes

✅ **Good:**
```java
public class ServerConfig {
    private static final int PORT = getEnvInt("PORT", 8080);
    private static final String WEB_ROOT = getEnvString("WEB_ROOT", "www");
    private static final int MAX_THREADS = getEnvInt("MAX_THREADS", 50);
    
    public static int getPort() { return PORT; }
    public static String getWebRoot() { return WEB_ROOT; }
    public static int getMaxThreads() { return MAX_THREADS; }
    
    private static int getEnvInt(String key, int defaultValue) {
        String value = System.getenv(key);
        return value != null ? Integer.parseInt(value) : defaultValue;
    }
    
    private static String getEnvString(String key, String defaultValue) {
        String value = System.getenv(key);
        return value != null ? value : defaultValue;
    }
}
```

## Routing Best Practices

### Use Consistent URL Patterns

✅ **Good:**
```java
// RESTful patterns
router.get("/api/users", ...);
router.post("/api/users", ...);
router.get("/api/users/show", ...);
router.put("/api/users/update", ...);
router.delete("/api/users/delete", ...);
```

❌ **Bad:**
```java
router.get("/users", ...);
router.get("/api/user-list", ...);
router.get("/getUsers", ...);
```

### Group Related Routes

✅ **Good:**
```java
private static void setupUserRoutes(HybridRouter router) {
    router.get("/api/users", UserController::list);
    router.post("/api/users", UserController::create);
    router.get("/api/users/show", UserController::show);
    router.put("/api/users/update", UserController::update);
    router.delete("/api/users/delete", UserController::delete);
}

private static void setupPostRoutes(HybridRouter router) {
    router.get("/api/posts", PostController::list);
    router.post("/api/posts", PostController::create);
}

// In main
setupUserRoutes(router);
setupPostRoutes(router);
```

### Use Method References

✅ **Good:**
```java
router.get("/api/users", UserController::list);
router.post("/api/users", UserController::create);
```

❌ **Bad:**
```java
router.get("/api/users", req -> UserController.list(req));
router.post("/api/users", req -> UserController.create(req));
```

## Request Handling

### Always Validate Input

✅ **Good:**
```java
router.post("/api/users", req -> {
    String name = req.body.get("name");
    String email = req.body.get("email");
    
    // Validate
    if (name == null || name.trim().isEmpty()) {
        return Response.json("{\"error\":\"Name is required\"}", 400);
    }
    
    if (email == null || !email.contains("@")) {
        return Response.json("{\"error\":\"Invalid email\"}", 400);
    }
    
    // Process
    return Response.json("{\"created\":true}", 201);
});
```

❌ **Bad:**
```java
router.post("/api/users", req -> {
    String name = req.body.get("name"); // Could be null!
    String email = req.body.get("email"); // No validation!
    
    // Process without validation
    return Response.json("{\"created\":true}", 201);
});
```

### Use Default Values

✅ **Good:**
```java
int page = Integer.parseInt(req.params.getOrDefault("page", "1"));
int limit = Integer.parseInt(req.params.getOrDefault("limit", "10"));
String sort = req.params.getOrDefault("sort", "name");
```

### Sanitize User Input

✅ **Good:**
```java
String comment = req.body.get("comment");
if (comment != null) {
    comment = comment.trim();
    comment = comment.replaceAll("<", "&lt;");
    comment = comment.replaceAll(">", "&gt;");
}
```

## Response Building

### Use Appropriate Status Codes

✅ **Good:**
```java
// Success
return Response.json(data, 200);

// Created
return Response.json(newResource, 201);

// Bad Request
return Response.json(error, 400);

// Not Found
return Response.jsonError(404);

// Server Error
return Response.jsonError(500);
```

### Use Consistent Response Format

✅ **Good:**
```java
// Success response
{
  "success": true,
  "data": { ... }
}

// Error response
{
  "success": false,
  "error": "Error message"
}
```

### Return Meaningful Error Messages

✅ **Good:**
```java
return Response.json(
    "{\"error\":\"Email already exists\"}", 
    400
);
```

❌ **Bad:**
```java
return Response.jsonError(400); // Generic error
```

## Error Handling

### Handle All Exceptions

✅ **Good:**
```java
router.get("/api/users", req -> {
    try {
        List<User> users = userService.getAll();
        return Response.json(JsonUtil.toJson(users));
    } catch (DatabaseException e) {
        System.err.println("Database error: " + e.getMessage());
        return Response.jsonError(503);
    } catch (Exception e) {
        System.err.println("Unexpected error: " + e.getMessage());
        e.printStackTrace();
        return Response.jsonError(500);
    }
});
```

### Log Errors

✅ **Good:**
```java
try {
    // Operation
} catch (Exception e) {
    System.err.println("Error in operation: " + e.getMessage());
    e.printStackTrace();
    return Response.jsonError(500);
}
```

### Provide Graceful Degradation

✅ **Good:**
```java
router.get("/api/stats", req -> {
    try {
        Stats stats = statsService.getStats();
        return Response.json(stats.toJson());
    } catch (Exception e) {
        // Return default stats instead of error
        return Response.json("{\"users\":0,\"posts\":0}");
    }
});
```

## Security

### Validate and Sanitize Input

✅ **Good:**
```java
String username = req.body.get("username");
if (username != null) {
    // Remove special characters
    username = username.replaceAll("[^a-zA-Z0-9_]", "");
    
    // Limit length
    if (username.length() > 50) {
        username = username.substring(0, 50);
    }
}
```

### Escape HTML Output

✅ **Good:**
```html
<!-- In JHP template -->
{{ escapeHtml(userComment) }}
{{ escapeHtml(userInput) }}
```

❌ **Bad:**
```html
{{ userComment }}  <!-- XSS vulnerability! -->
```

### Use HTTPS in Production

```java
// Redirect HTTP to HTTPS
router.get("/*", req -> {
    String protocol = req.headers.get("x-forwarded-proto");
    if ("http".equals(protocol)) {
        return Response.redirect("https://" + req.headers.get("host") + req.path, 301);
    }
    // Continue processing
});
```

### Implement Authentication

✅ **Good:**
```java
private static boolean isAuthenticated(Request req) {
    String token = req.headers.get("authorization");
    return token != null && validateToken(token);
}

router.get("/api/protected", req -> {
    if (!isAuthenticated(req)) {
        return Response.jsonError(401);
    }
    
    // Process authenticated request
    return Response.json("{\"data\":\"protected\"}");
});
```

### Rate Limiting

```java
private static Map<String, Integer> requestCounts = new HashMap<>();

private static boolean isRateLimited(String ip) {
    int count = requestCounts.getOrDefault(ip, 0);
    if (count > 100) { // 100 requests per minute
        return true;
    }
    requestCounts.put(ip, count + 1);
    return false;
}
```

## Performance

### Use Appropriate Thread Count

```java
// Calculate based on expected load
int cpuCores = Runtime.getRuntime().availableProcessors();
int maxThreads = cpuCores * 2; // Or based on testing

WebServer server = new WebServer(8080, maxThreads, "www");
```

### Cache Frequently Accessed Data

```java
private static Map<String, Object> cache = new HashMap<>();

public static Response getData(Request req) {
    String key = "data";
    
    if (cache.containsKey(key)) {
        return Response.json((String) cache.get(key));
    }
    
    // Fetch data
    String data = fetchFromDatabase();
    cache.put(key, data);
    
    return Response.json(data);
}
```

### Minimize Response Size

✅ **Good:**
```java
// Return only necessary fields
{
  "id": 1,
  "name": "Alice",
  "email": "alice@example.com"
}
```

❌ **Bad:**
```java
// Returning entire object with unnecessary fields
{
  "id": 1,
  "name": "Alice",
  "email": "alice@example.com",
  "internalId": "...",
  "metadata": { ... },
  "timestamps": { ... }
}
```

### Use Efficient Data Structures

✅ **Good:**
```java
// Use HashMap for O(1) lookups
Map<Integer, User> userMap = new HashMap<>();

// Use ArrayList for sequential access
List<Post> posts = new ArrayList<>();
```

## Testing

### Write Unit Tests

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

public class UserServiceTest {
    @Test
    public void testCreateUser() {
        UserService service = new UserService();
        User user = service.createUser("Alice", "alice@example.com");
        
        assertNotNull(user);
        assertEquals("Alice", user.getName());
        assertEquals("alice@example.com", user.getEmail());
    }
}
```

### Test API Endpoints

```bash
#!/bin/bash
# test-api.sh

echo "Testing API..."

# Test health check
curl -f http://localhost:8080/api/health || exit 1

# Test create user
curl -f -X POST http://localhost:8080/api/users \
  -d "name=Test&email=test@example.com" || exit 1

# Test list users
curl -f http://localhost:8080/api/users || exit 1

echo "All tests passed!"
```

### Use Integration Tests

```java
public class IntegrationTest {
    private static WebServer server;
    
    @BeforeAll
    public static void setup() {
        server = new WebServer(8081, "www");
        // Setup routes
        server.start();
    }
    
    @Test
    public void testEndToEnd() {
        // Test complete workflow
    }
    
    @AfterAll
    public static void teardown() {
        server.stop();
    }
}
```

## Documentation

### Document Your API

```java
/**
 * User API Controller
 * 
 * Endpoints:
 * - GET /api/users - List all users
 * - POST /api/users - Create new user
 * - GET /api/users/show?id=1 - Get user by ID
 */
public class UserController {
    /**
     * List all users
     * 
     * @param req HTTP request
     * @return JSON array of users
     */
    public static Response list(Request req) {
        // Implementation
    }
}
```

### Add README

```markdown
# My Application

## Setup
1. Install dependencies: `mvn install`
2. Configure environment variables
3. Run: `mvn exec:java`

## API Endpoints
- GET /api/users - List users
- POST /api/users - Create user

## Testing
Run tests: `mvn test`
```

## Deployment

### Use Environment Variables

```java
String dbUrl = System.getenv("DATABASE_URL");
String apiKey = System.getenv("API_KEY");
int port = Integer.parseInt(System.getenv().getOrDefault("PORT", "8080"));
```

### Graceful Shutdown

```java
Runtime.getRuntime().addShutdownHook(new Thread(() -> {
    System.out.println("Shutting down gracefully...");
    server.stop();
    // Close database connections
    // Clean up resources
}));
```

### Logging

```java
System.out.println("[" + new Date() + "] Server started on port " + port);
System.err.println("[" + new Date() + "] Error: " + e.getMessage());
```

## Summary Checklist

- ✅ Organized project structure
- ✅ Separated concerns (controllers, services, models)
- ✅ Input validation and sanitization
- ✅ Proper error handling
- ✅ Appropriate HTTP status codes
- ✅ Security measures (authentication, XSS prevention)
- ✅ Performance optimization
- ✅ Unit and integration tests
- ✅ Documentation
- ✅ Environment-based configuration
- ✅ Graceful shutdown

## Next Steps

- **[REST API Tutorial](REST-API-Tutorial)** - Build a complete API
- **[Security](Security)** - Advanced security practices
- **[Performance Tuning](Performance-Tuning)** - Optimize your server

---

**Follow these practices for robust, maintainable applications!**
