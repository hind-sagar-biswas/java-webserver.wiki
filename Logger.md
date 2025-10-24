Learn how to use the built-in Logger system for thread-safe, color-coded logging in Java WebServer.

## Table of Contents

- [Overview](#overview)
- [Quick Start](#quick-start)
- [Log Levels](#log-levels)
- [Logger Methods](#logger-methods)
- [Color Output](#color-output)
- [Best Practices](#best-practices)
- [Examples](#examples)

## Overview

Java WebServer includes a thread-safe logging system with:

- **Color-Coded Output** - Visual distinction between log levels
- **Thread-Safe Operations** - Safe for concurrent logging
- **Multiple Log Levels** - INFO, SUCCESS, WARNING, ERROR, DEBUG
- **Consistent Formatting** - Uniform log message structure
- **Zero Configuration** - Works out of the box

### Logger Class

```java
package com.hindbiswas.server.logger.Logger
```

Static utility class for logging throughout your application.

## Quick Start

### Basic Logging

```java
import com.hindbiswas.server.logger.Logger;

public class App {
    public static void main(String[] args) {
        Logger.log("Server starting...");
        Logger.log("Server started on port 8080");
        Logger.wrn("High memory usage detected");
        Logger.err("Failed to connect to database");
        Logger.dbg("Request headers: " + headers);
    }
}
```

### In Route Handlers

```java
router.get("/api/users", req -> {
    Logger.log("Fetching users list");
    
    try {
        List<User> users = getUsersFromDatabase();
        Logger.log("Retrieved " + users.size() + " users");
        return Response.json(users.toString());
    } catch (Exception e) {
        Logger.err("Failed to fetch users: " + e.getMessage());
        return Response.error(500);
    }
});
```

## Log Levels

### INFO (Green Label)

General informational messages.

```java
Logger.log("Server started on port 8080");
Logger.log("Processing request: GET /api/users");
Logger.log("Configuration loaded successfully");
```

**Use for:**
- Server lifecycle events
- Request processing
- Configuration loading
- General status updates

### WARN (Yellow Label)

Warning messages for potential issues.

```java
Logger.wrn("Session about to expire");
Logger.wrn("High memory usage: 85%");
Logger.wrn("Deprecated API endpoint used");
```

**Use for:**
- Non-critical issues
- Deprecation notices
- Resource warnings
- Potential problems

### ERROR (Red Label)

Error messages for failures.

```java
Logger.err("Failed to connect to database");
Logger.err("Invalid request format");
Logger.err("File not found: " + filename);
```

**Use for:**
- Operation failures
- Exception handling
- Critical errors
- System failures

### DEBUG (Cyan Label)

Detailed debugging information.

```java
Logger.dbg("Request headers: " + request.headers);
Logger.dbg("Session data: " + session.getAttributes());
Logger.dbg("Query params: " + request.params);
```

**Use for:**
- Development debugging
- Detailed diagnostics
- Variable inspection
- Flow tracing

## Logger Methods

### log()

Log informational message (INFO level).

```java
public static void log(String message, Object... args)
```

**Example:**
```java
Logger.log("Server listening on port " + port);
Logger.log("Processing request", requestData);
```

### wrn()

Log warning message (WARN level).

```java
public static void wrn(String message, Object... args)
```

**Example:**
```java
Logger.wrn("Cache miss for key: " + key);
Logger.wrn("High memory usage", memoryStats);
```

### err()

Log error message (ERROR level).

```java
public static void err(String message, Object... args)
```

**Example:**
```java
Logger.err("Database query failed: " + e.getMessage());
Logger.err("Connection error", exception);
```

### dbg()

Log debug message (DEBUG level).

```java
public static void dbg(String message, Object... args)
```

**Example:**
```java
Logger.dbg("Processing route: " + route);
Logger.dbg("Request headers", headers);
```

**Note:** All methods support varargs for additional context objects that will be printed on separate indented lines.

## Color Output

The Logger uses ANSI color codes with timestamps and labeled output:

| Level | Label Color | Format |
|-------|-------------|--------|
| DEBUG | Cyan | `[timestamp] [ DEBUG ] message` |
| INFO | Green | `[timestamp] [ INFO  ] message` |
| WARN | Yellow | `[timestamp] [ WARN  ] message` |
| ERROR | Red | `[timestamp] [ ERROR ] message` |

### Example Output

```
[2025-10-24 14:30:15] [ INFO  ] Server starting...
[2025-10-24 14:30:16] [ INFO  ] Server started on port 8080
[2025-10-24 14:30:20] [ WARN  ] High memory usage detected
[2025-10-24 14:30:25] [ ERROR ] Failed to connect to database
[2025-10-24 14:30:30] [ DEBUG ] Request headers: {user-agent=Mozilla/5.0}
```

**Note:** Timestamps are in cyan, and log level labels are color-coded as shown above.

### Disable Colors

If your terminal doesn't support ANSI colors, the output will still be readable without color formatting.

## Best Practices

### 1. Use Appropriate Log Levels

```java
// ✅ Good - Correct level usage
Logger.log("Processing request");
Logger.log("User created successfully");
Logger.wrn("Slow query detected");
Logger.err("Database connection failed");
Logger.dbg("Variable value: " + value);

// ❌ Bad - Wrong level usage
Logger.err("User logged in");  // Should be INFO
Logger.log("Critical failure"); // Should be ERROR
```

### 2. Include Context

```java
// ✅ Good - Includes context
Logger.err("Failed to save user " + userId + ": " + e.getMessage());
Logger.log("Request from " + req.getHeader("user-agent"));

// ❌ Bad - No context
Logger.err("Save failed");
Logger.log("Request received");
```

### 3. Log at Key Points

```java
router.post("/api/users", req -> {
    Logger.log("Creating new user");
    
    try {
        User user = createUser(req.body);
        Logger.log("User created: " + user.getId());
        return Response.json(user.toString());
    } catch (ValidationException e) {
        Logger.wrn("Validation failed: " + e.getMessage());
        return Response.json("{\"error\": \"" + e.getMessage() + "\"}", 400);
    } catch (Exception e) {
        Logger.err("Failed to create user: " + e.getMessage());
        return Response.error(500);
    }
});
```

### 4. Avoid Logging Sensitive Data

```java
// ✅ Good - No sensitive data
Logger.log("User authenticated: " + userId);
Logger.dbg("Request path: " + req.path);

// ❌ Bad - Logs sensitive data
Logger.log("User password: " + password);
Logger.dbg("Credit card: " + cardNumber);
```

### 5. Use Debug for Development

```java
boolean isDevelopment = System.getenv("ENV").equals("development");

if (isDevelopment) {
    Logger.dbg("Request body: " + req.body);
    Logger.dbg("Session attributes: " + session.getAttributes());
}
```

## Examples

### Server Startup Logging

```java
public class App {
    public static void main(String[] args) {
        Logger.log("Initializing server...");
        
        try {
            int port = 8080;
            String webRoot = "www";
            
            WebServer server = new WebServer(port, webRoot);
            Logger.log("Server configured: port=" + port + ", webRoot=" + webRoot);
            
            HybridRouter router = new HybridRouter();
            setupRoutes(router);
            Logger.log("Routes configured");
            
            server.setRouter(router);
            server.start();
            
            Logger.log("Server started successfully on port " + port);
        } catch (Exception e) {
            Logger.err("Failed to start server: " + e.getMessage());
            System.exit(1);
        }
    }
}
```

### Request Logging

```java
router.get("/api/users", req -> {
    Logger.log("GET /api/users from " + req.getHeader("user-agent"));
    
    long startTime = System.currentTimeMillis();
    
    try {
        List<User> users = fetchUsers();
        long duration = System.currentTimeMillis() - startTime;
        
        Logger.log("Fetched " + users.size() + " users in " + duration + "ms");
        return Response.json(users.toString());
    } catch (Exception e) {
        Logger.err("Failed to fetch users: " + e.getMessage());
        return Response.error(500);
    }
});
```

### Error Handling with Logging

```java
router.post("/api/upload", req -> {
    Logger.log("File upload request received");
    
    try {
        String filename = req.body.get("filename");
        
        if (filename == null || filename.isEmpty()) {
            Logger.wrn("Upload failed: No filename provided");
            return Response.json("{\"error\": \"Filename required\"}", 400);
        }
        
        File file = saveUploadedFile(filename, req.body.get("data"));
        Logger.log("File uploaded: " + filename + " (" + file.length() + " bytes)");
        
        return Response.json("{\"success\": true, \"filename\": \"" + filename + "\"}");
    } catch (IOException e) {
        Logger.err("File upload failed: " + e.getMessage());
        return Response.error(500);
    }
});
```

### Session Management Logging

```java
router.post("/login", req -> {
    String username = req.body.get("username");
    Logger.log("Login attempt for user: " + username);
    
    try {
        if (authenticate(username, req.body.get("password"))) {
            Session session = sessionManager.getOrCreateSession(req, null);
            session.setAttribute("userId", username);
            
            Logger.log("User logged in: " + username);
            return Response.json("{\"success\": true}");
        } else {
            Logger.wrn("Failed login attempt for user: " + username);
            return Response.json("{\"error\": \"Invalid credentials\"}", 401);
        }
    } catch (Exception e) {
        Logger.err("Login error for user " + username + ": " + e.getMessage());
        return Response.error(500);
    }
});

router.post("/logout", req -> {
    Session session = sessionManager.getSession(req);
    
    if (session != null) {
        String userId = session.getAttribute("userId", "unknown");
        sessionManager.invalidateSession(req);
        Logger.log("User logged out: " + userId);
    }
    
    return Response.redirect("/login");
});
```

### Performance Monitoring

```java
router.get("/api/data", req -> {
    long startTime = System.currentTimeMillis();
    Logger.log("Fetching data...");
    
    try {
        Data data = fetchData();
        long duration = System.currentTimeMillis() - startTime;
        
        if (duration > 1000) {
            Logger.wrn("Slow query detected: " + duration + "ms");
        } else {
            Logger.log("Data fetched in " + duration + "ms");
        }
        
        return Response.json(data.toString());
    } catch (Exception e) {
        Logger.err("Data fetch failed: " + e.getMessage());
        return Response.error(500);
    }
});
```

### Debug Mode

```java
public class App {
    private static final boolean DEBUG = 
        "true".equals(System.getenv("DEBUG"));
    
    public static void main(String[] args) {
        if (DEBUG) {
            Logger.log("Debug mode enabled");
        }
        
        router.get("/api/users", req -> {
            if (DEBUG) {
                Logger.dbg("Request headers: " + req.headers);
                Logger.dbg("Query params: " + req.params);
            }
            
            List<User> users = fetchUsers();
            
            if (DEBUG) {
                Logger.dbg("Fetched users: " + users);
            }
            
            return Response.json(users.toString());
        });
    }
}
```

## Thread Safety

The Logger is thread-safe and can be used safely from multiple threads:

```java
// Multiple concurrent requests can log safely
router.get("/api/endpoint1", req -> {
    Logger.log("Endpoint 1 called");
    return Response.text("OK");
});

router.get("/api/endpoint2", req -> {
    Logger.log("Endpoint 2 called");
    return Response.text("OK");
});

// Logs will not interleave or corrupt
```

## Next Steps

- **[Best Practices](Best-Practices)** - Learn recommended patterns
- **[Error Handling](Error-Handling)** - Handle errors effectively
- **[Performance Tuning](Performance-Tuning)** - Optimize your server

---

**Need help?** See [API Reference](API-Reference) for complete documentation.
