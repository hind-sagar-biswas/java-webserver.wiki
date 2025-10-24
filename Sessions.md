Learn how to manage user sessions in Java WebServer with multiple storage backends and automatic lifecycle management.

## Table of Contents

- [Overview](#overview)
- [Quick Start](#quick-start)
- [Session Configuration](#session-configuration)
- [Storage Backends](#storage-backends)
- [Session Operations](#session-operations)
- [Session Lifecycle](#session-lifecycle)
- [Best Practices](#best-practices)
- [Examples](#examples)

## Overview

Java WebServer provides a complete session management system with:

- **Multiple Storage Backends** - In-Memory, File-based, SQLite
- **Automatic Lifecycle Management** - Session creation, timeout, cleanup
- **Thread-Safe Operations** - Safe for concurrent access
- **Cookie-Based Session IDs** - Automatic cookie handling
- **Configurable Timeouts** - Custom session expiration

### Key Components

| Component | Description |
|-----------|-------------|
| `Session` | Session object with attribute storage |
| `SessionManager` | Manages session lifecycle and storage |
| `SessionConfig` | Configuration for session behavior |
| `SessionStorage` | Interface for storage backends |

## Quick Start

### Basic Session Usage

```java
import com.hindbiswas.server.session.SessionManager;
import com.hindbiswas.server.session.SessionConfig;
import com.hindbiswas.server.session.Session;

public class App {
    public static void main(String[] args) {
        WebServer server = new WebServer(8080, "www");
        HybridRouter router = new HybridRouter();
        
        // Create session manager
        SessionManager sessionManager = new SessionManager();
        
        // Login route
        router.post("/login", req -> {
            String username = req.body.get("username");
            String password = req.body.get("password");
            
            // Authenticate user
            if (authenticate(username, password)) {
                Session session = sessionManager.getOrCreateSession(req, null);
                session.set("userId", getUserId(username));
                session.set("username", username);
                session.set("loggedIn", true);
                
                return Response.json("{\"success\": true}");
            }
            return Response.json("{\"error\": \"Invalid credentials\"}", 401);
        });
        
        // Protected route
        router.get("/dashboard", req -> {
            Session session = sessionManager.getSession(req);
            
            if (session == null || !(Boolean) session.get("loggedIn")) {
                return Response.redirect("/login");
            }
            
            String username = (String) session.get("username");
            Context context = new Context(req);
            context.add("username", username != null ? username : "Guest");
            
            return Response.render(new File("www/dashboard.jhp"), context);
        });
        
        // Logout route
        router.post("/logout", req -> {
            sessionManager.invalidateSession(req);
            return Response.redirect("/login");
        });
        
        server.setRouter(router);
        server.start();
    }
}
```

## Session Configuration

### SessionConfig Class

Configure session behavior with `SessionConfig`:

```java
import com.hindbiswas.server.session.SessionConfig;
import com.hindbiswas.server.session.StorageType;

SessionConfig config = new SessionConfig()
    .setStorageType(StorageType.SQLITE)
    .setSessionTimeout(1800)           // 30 minutes
    .setCookieName("JSESSIONID")
    .setCleanupInterval(300);          // 5 minutes

SessionManager sessionManager = new SessionManager(config);
```

### Configuration Options

#### setStorageType()

Set the storage backend.

```java
public SessionConfig setStorageType(StorageType type)
```

**Options:**
- `StorageType.IN_MEMORY` - Fast, volatile (default)
- `StorageType.FILE` - Persistent file storage
- `StorageType.SQLITE` - Database storage (recommended for production)

**Example:**
```java
config.setStorageType(StorageType.SQLITE);
```

#### setSessionTimeout()

Set session expiration time in seconds.

```java
public SessionConfig setSessionTimeout(int seconds)
```

**Default:** 1800 seconds (30 minutes)

**Example:**
```java
config.setSessionTimeout(3600); // 1 hour
```

#### setCookieName()

Set the session cookie name.

```java
public SessionConfig setCookieName(String name)
```

**Default:** `"JSESSIONID"`

**Example:**
```java
config.setCookieName("MY_SESSION_ID");
```

#### setCleanupInterval()

Set how often expired sessions are cleaned up (seconds).

```java
public SessionConfig setCleanupInterval(int seconds)
```

**Default:** 300 seconds (5 minutes)

**Example:**
```java
config.setCleanupInterval(600); // 10 minutes
```

## Storage Backends

### In-Memory Storage

Fast, volatile storage. Sessions lost on server restart.

```java
SessionConfig config = new SessionConfig()
    .setStorageType(StorageType.IN_MEMORY);
```

**Pros:**
- ✅ Fastest performance
- ✅ No disk I/O
- ✅ Simple setup

**Cons:**
- ❌ Sessions lost on restart
- ❌ Not suitable for distributed systems

**Use Case:** Development, single-server applications with acceptable session loss

### File Storage

Persistent file-based storage in `./sessions/` directory.

```java
SessionConfig config = new SessionConfig()
    .setStorageType(StorageType.FILE);
```

**Pros:**
- ✅ Persistent across restarts
- ✅ Easy to inspect/debug

**Cons:**
- ❌ Slower than in-memory
- ❌ File I/O overhead

**Use Case:** Small to medium applications requiring persistence

### SQLite Storage (Recommended)

Database-backed storage using SQLite in `./sessions.db`.

```java
SessionConfig config = new SessionConfig()
    .setStorageType(StorageType.SQLITE);
```

**Pros:**
- ✅ Persistent and reliable
- ✅ ACID transactions
- ✅ Production-ready

**Cons:**
- ❌ Requires SQLite JDBC driver

**Use Case:** Production applications (recommended)

## Session Operations

### Creating/Getting Sessions

#### getOrCreateSession()

Get existing session or create new one.

```java
Session session = sessionManager.getOrCreateSession(request, response);
session.set("userId", "12345");
```

#### getSession()

Get existing session only (returns null if none exists).

```java
Session session = sessionManager.getSession(request);
if (session != null) {
    String userId = (String) session.get("userId");
}
```

### Setting Attributes

```java
Session session = sessionManager.getOrCreateSession(req, res);

// Store different types
session.set("username", "alice");
session.set("userId", 12345);
session.set("isAdmin", true);
session.set("loginTime", System.currentTimeMillis());
```

### Getting Attributes

```java
// Get attribute (returns Object, need to cast)
String username = (String) session.get("username");
Integer userId = (Integer) session.get("userId");
Boolean isAdmin = (Boolean) session.get("isAdmin");

// Check if exists
if (session.exists("email")) {
    String email = (String) session.get("email");
}
```

### Removing Attributes

```java
session.remove("tempData");
```

### Invalidating Sessions

```java
// Invalidate by request
sessionManager.invalidateSession(request);

// Invalidate by session ID
sessionManager.invalidateSession(sessionId);
```

## Session Lifecycle

### Session Creation

1. Client makes request without session cookie
2. `getOrCreateSession()` called
3. New session ID generated (ULID-based)
4. Session object created and stored
5. Session cookie sent to client

```java
Session session = sessionManager.getOrCreateSession(req, res);
// New session created with unique ID
```

### Session Retrieval

1. Client sends request with session cookie
2. Session ID extracted from cookie
3. Session loaded from storage
4. Last access time updated

```java
Session session = sessionManager.getSession(req);
// Existing session retrieved
```

### Session Expiration

Sessions expire after configured timeout of inactivity.

```java
SessionConfig config = new SessionConfig()
    .setSessionTimeout(1800); // 30 minutes

// Session expires 30 minutes after last access
```

### Automatic Cleanup

Background task removes expired sessions at configured intervals.

```java
SessionConfig config = new SessionConfig()
    .setCleanupInterval(300); // Check every 5 minutes

// Expired sessions automatically deleted
```

## Best Practices

### 1. Always Check Session Validity

```java
router.get("/protected", req -> {
    Session session = sessionManager.getSession(req);
    
    if (session == null || session.isExpired()) {
        return Response.redirect("/login");
    }
    
    // Process authenticated request
});
```

### 2. Store Minimal Data

```java
// ✅ Good - Store IDs and references
session.set("userId", 12345);
session.set("role", "admin");

// ❌ Bad - Don't store large objects
session.set("userObject", largeUserObject);
session.set("allData", hugeDataset);
```

### 3. Use Appropriate Storage

```java
// Development
SessionConfig devConfig = new SessionConfig()
    .setStorageType(StorageType.IN_MEMORY);

// Production
SessionConfig prodConfig = new SessionConfig()
    .setStorageType(StorageType.SQLITE)
    .setSessionTimeout(3600);
```

### 4. Implement Logout

```java
router.post("/logout", req -> {
    sessionManager.invalidateSession(req);
    return Response.redirect("/login");
});
```

### 5. Regenerate Session on Login

```java
router.post("/login", req -> {
    // Invalidate old session
    sessionManager.invalidateSession(req);
    
    // Create new session after authentication
    Session session = sessionManager.getOrCreateSession(req, null);
    session.set("userId", userId);
    
    return Response.json("{\"success\": true}");
});
```

## Examples

### User Authentication System

```java
public class AuthApp {
    private static SessionManager sessionManager;
    private static Map<String, String> users; // username -> password
    
    public static void main(String[] args) {
        // Initialize
        SessionConfig config = new SessionConfig()
            .setStorageType(StorageType.SQLITE)
            .setSessionTimeout(3600);
        sessionManager = new SessionManager(config);
        
        users = Map.of(
            "alice", "password123",
            "bob", "secret456"
        );
        
        WebServer server = new WebServer(8080, "www");
        HybridRouter router = new HybridRouter();
        
        // Login page
        router.get("/login", req -> {
            Session session = sessionManager.getSession(req);
            if (session != null && session.getAttribute("loggedIn", false)) {
                return Response.redirect("/dashboard");
            }
            return Response.file(new File("www/login.html"));
        });
        
        // Login handler
        router.post("/api/login", req -> {
            String username = req.body.get("username");
            String password = req.body.get("password");
            
            if (users.containsKey(username) && users.get(username).equals(password)) {
                Session session = sessionManager.getOrCreateSession(req, null);
                session.set("userId", username);
                session.set("username", username);
                session.set("loggedIn", true);
                session.set("loginTime", System.currentTimeMillis());
                
                return Response.json("{\"success\": true}");
            }
            
            return Response.json("{\"error\": \"Invalid credentials\"}", 401);
        });
        
        // Protected dashboard
        router.get("/dashboard", req -> {
            Session session = sessionManager.getSession(req);
            
            if (session == null || !Boolean.TRUE.equals(session.get("loggedIn"))) {
                return Response.redirect("/login");
            }
            
            Context context = new Context(req);
            String username = (String) session.get("username");
            context.add("username", username != null ? username : "Guest");
            
            return Response.render(new File("www/dashboard.jhp"), context);
        });
        
        // Logout
        router.post("/api/logout", req -> {
            sessionManager.invalidateSession(req);
            return Response.json("{\"success\": true}");
        });
        
        server.setRouter(router);
        server.start();
    }
}
```

### Shopping Cart

```java
router.post("/api/cart/add", req -> {
    Session session = sessionManager.getOrCreateSession(req, null);
    
    String productId = req.body.get("productId");
    @SuppressWarnings("unchecked")
    List<String> cart = (List<String>) session.get("cart");
    if (cart == null) {
        cart = new ArrayList<>();
    }
    cart.add(productId);
    session.set("cart", cart);
    
    return Response.json("{\"itemCount\": " + cart.size() + "}");
});

router.get("/api/cart", req -> {
    Session session = sessionManager.getSession(req);
    
    if (session == null) {
        return Response.json("[]");
    }
    
    @SuppressWarnings("unchecked")
    List<String> cart = (List<String>) session.get("cart");
    if (cart == null) {
        cart = new ArrayList<>();
    }
    return Response.json(cart.toString());
});
```

### Session-Based Flash Messages

```java
router.post("/api/save", req -> {
    // Save data...
    
    Session session = sessionManager.getOrCreateSession(req, null);
    session.set("flashMessage", "Data saved successfully!");
    
    return Response.redirect("/dashboard");
});

router.get("/dashboard", req -> {
    Session session = sessionManager.getSession(req);
    Context context = new Context(req);
    
    if (session != null) {
        String flash = (String) session.get("flashMessage");
        if (flash != null) {
            context.add("message", flash);
            session.remove("flashMessage");
        }
    }
    
    return Response.render(new File("www/dashboard.jhp"), context);
});
```

## Next Steps

- **[Cookies](Cookies)** - Learn about cookie management
- **[Request Handling](Request-Handling)** - Process requests
- **[Security](Security)** - Secure your sessions

---

**Need help?** See [API Reference](API-Reference) for complete documentation.
