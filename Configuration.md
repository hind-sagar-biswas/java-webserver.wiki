Learn how to configure your Java WebServer instance for optimal performance and functionality.

## Table of Contents

- [WebServer Configuration](#webserver-configuration)
- [Constructor Options](#constructor-options)
- [Router Configuration](#router-configuration)
- [Thread Pool Configuration](#thread-pool-configuration)
- [JHP Engine Configuration](#jhp-engine-configuration)
- [Environment-Based Configuration](#environment-based-configuration)
- [Session Configuration](#session-configuration)

## WebServer Configuration

The `WebServer` class provides multiple constructors for different configuration needs.

### Basic Configuration

#### Default Configuration

```java
WebServer server = new WebServer();
// Port: 8080
// Web root: current directory (".")
// Max threads: 10
```

#### Custom Port

```java
WebServer server = new WebServer(3000);
// Port: 3000
// Web root: current directory
// Max threads: 10
```

#### Custom Web Root

```java
WebServer server = new WebServer("/var/www/html");
// Port: 8080
// Web root: /var/www/html
// Max threads: 10
```

#### Port and Web Root

```java
WebServer server = new WebServer(8080, "/var/www");
// Port: 8080
// Web root: /var/www
// Max threads: 10
```

### Advanced Configuration

#### Custom Thread Pool Size

```java
WebServer server = new WebServer(8080, 50);
// Port: 8080
// Web root: current directory
// Max threads: 50
```

#### Full Configuration

```java
WebServer server = new WebServer(8080, 50, "/var/www");
// Port: 8080
// Max threads: 50
// Web root: /var/www
```

## Constructor Options

### Available Constructors

| Constructor | Parameters | Description |
|-------------|------------|-------------|
| `WebServer()` | None | Default: port 8080, current dir, 10 threads |
| `WebServer(int port)` | port | Custom port, current dir, 10 threads |
| `WebServer(String webRoot)` | webRoot | Port 8080, custom web root, 10 threads |
| `WebServer(int port, String webRoot)` | port, webRoot | Custom port and web root, 10 threads |
| `WebServer(int port, int maxThreads)` | port, maxThreads | Custom port and threads, current dir |
| `WebServer(int port, int maxThreads, String webRoot)` | port, maxThreads, webRoot | Full customization |

### Parameter Details

#### Port

- **Type:** `int`
- **Valid Range:** 1-65535
- **Recommended:** 8080 (development), 80 (production HTTP), 443 (production HTTPS)
- **Note:** Ports below 1024 require root/admin privileges

```java
// Development
WebServer devServer = new WebServer(8080);

// Production (requires elevated privileges)
WebServer prodServer = new WebServer(80);
```

#### Web Root

- **Type:** `String`
- **Description:** Path to directory containing static files
- **Validation:** Must be an existing directory
- **Throws:** `IllegalArgumentException` if invalid

```java
// Absolute path
WebServer server = new WebServer("/var/www/html");

// Relative path
WebServer server = new WebServer("./public");

// User home directory
String home = System.getProperty("user.home");
WebServer server = new WebServer(home + "/www");
```

#### Max Threads

- **Type:** `int`
- **Default:** 10
- **Description:** Maximum concurrent connections
- **Recommendation:** 
  - Low traffic: 10-20
  - Medium traffic: 50-100
  - High traffic: 200-500

```java
// Low traffic
WebServer server = new WebServer(8080, 10);

// High traffic
WebServer server = new WebServer(8080, 200);
```

## Router Configuration

### Router Types

Java WebServer provides three router types:

#### 1. HybridRouter (Recommended)

Handles both API routes and static files.

```java
HybridRouter router = new HybridRouter();

// API routes
router.get("/api/users", req -> Response.json("[...]"));

// Unmatched routes serve static files
// GET /index.html → serves www/index.html
```

**Use Case:** Most web applications with both API and static content.

#### 2. ApiRouter

Only handles defined routes, no static file serving.

```java
ApiRouter router = new ApiRouter();

// Only defined routes work
router.get("/api/data", req -> Response.json("[...]"));

// GET /index.html → 404 Not Found
```

**Use Case:** Pure API servers, microservices.

#### 3. StaticRouter

Only serves static files, no custom routes.

```java
StaticRouter router = new StaticRouter();

// No route definitions needed
// All requests serve static files from web root
```

**Use Case:** Simple file servers, CDN-like functionality.

### Setting the Router

```java
WebServer server = new WebServer(8080, "www");
HybridRouter router = new HybridRouter();

// Configure routes
router.get("/api/status", req -> Response.json("{\"status\": \"ok\"}"));

// Set router before starting
server.setRouter(router);
server.start();
```

**Important:** Router must be set before calling `start()`.

```java
// ❌ WRONG - Cannot set router after starting
server.start();
server.setRouter(router); // Throws IllegalStateException

// ✅ CORRECT
server.setRouter(router);
server.start();
```

## Thread Pool Configuration

### Understanding Thread Pools

The server uses a fixed thread pool to handle concurrent connections.

```java
ExecutorService pool = Executors.newFixedThreadPool(maxThreads);
```

### Choosing Thread Count

#### Formula

```
maxThreads = (expected_concurrent_users * average_request_time) / target_response_time
```

#### Examples

**Low Traffic Blog:**
```java
// 10 concurrent users, 100ms avg request time
WebServer server = new WebServer(8080, 10);
```

**Medium Traffic API:**
```java
// 50 concurrent users, 200ms avg request time
WebServer server = new WebServer(8080, 50);
```

**High Traffic Application:**
```java
// 200 concurrent users, 300ms avg request time
WebServer server = new WebServer(8080, 200);
```

### Monitoring Thread Usage

```java
public class App {
    public static void main(String[] args) {
        int maxThreads = 50;
        WebServer server = new WebServer(8080, maxThreads, "www");
        
        System.out.println("Server configured with " + maxThreads + " threads");
        
        // Monitor active threads
        Runtime.getRuntime().addShutdownHook(new Thread(() -> {
            System.out.println("Shutting down server...");
            server.stop();
        }));
        
        server.start();
    }
}
```

## JHP Engine Configuration

The JHP template engine is automatically initialized when the server starts.

### Accessing the Engine

```java
WebServer server = new WebServer(8080, "www");
server.start(); // Engine initialized here

// Access engine after server starts
JhpEngine engine = WebServer.getEngine();
```

### Custom Functions

Add custom functions to the JHP engine:

```java
WebServer server = new WebServer(8080, "www");
HybridRouter router = new HybridRouter();

// Define routes first
router.get("/", req -> Response.text("Hello"));

server.setRouter(router);
server.start(); // Engine initialized

// Add custom functions after start
JhpEngine engine = WebServer.getEngine();
engine.getFunctionLibrary().register("greet", (String name) -> {
    return "Hello, " + name + "!";
});

// Use in templates: {{ greet("World") }}
```

### Engine Initialization

The engine is initialized automatically with:
- Web root path from server configuration
- Built-in function library (String, Math, Date, Collection, HTML utils)
- Request context support (`__server`, `__header`, `__get`, `__post`)

## Environment-Based Configuration

### Using Environment Variables

```java
public class App {
    public static void main(String[] args) {
        // Read from environment
        int port = Integer.parseInt(
            System.getenv().getOrDefault("PORT", "8080")
        );
        
        String webRoot = System.getenv().getOrDefault(
            "WEB_ROOT", "./www"
        );
        
        int maxThreads = Integer.parseInt(
            System.getenv().getOrDefault("MAX_THREADS", "10")
        );
        
        WebServer server = new WebServer(port, maxThreads, webRoot);
        
        System.out.println("Configuration:");
        System.out.println("  Port: " + port);
        System.out.println("  Web Root: " + webRoot);
        System.out.println("  Max Threads: " + maxThreads);
        
        server.start();
    }
}
```

### Using Properties File

Create `config.properties`:

```properties
server.port=8080
server.webroot=/var/www
server.threads=50
```

Load in your application:

```java
import java.io.FileInputStream;
import java.util.Properties;

public class App {
    public static void main(String[] args) throws Exception {
        Properties props = new Properties();
        props.load(new FileInputStream("config.properties"));
        
        int port = Integer.parseInt(props.getProperty("server.port"));
        String webRoot = props.getProperty("server.webroot");
        int threads = Integer.parseInt(props.getProperty("server.threads"));
        
        WebServer server = new WebServer(port, threads, webRoot);
        server.start();
    }
}
```

### Configuration Class Pattern

```java
public class ServerConfig {
    private final int port;
    private final String webRoot;
    private final int maxThreads;
    
    public ServerConfig() {
        this.port = getEnvInt("PORT", 8080);
        this.webRoot = getEnvString("WEB_ROOT", "./www");
        this.maxThreads = getEnvInt("MAX_THREADS", 10);
    }
    
    private int getEnvInt(String key, int defaultValue) {
        String value = System.getenv(key);
        return value != null ? Integer.parseInt(value) : defaultValue;
    }
    
    private String getEnvString(String key, String defaultValue) {
        String value = System.getenv(key);
        return value != null ? value : defaultValue;
    }
    
    public int getPort() { return port; }
    public String getWebRoot() { return webRoot; }
    public int getMaxThreads() { return maxThreads; }
}

// Usage
public class App {
    public static void main(String[] args) {
        ServerConfig config = new ServerConfig();
        WebServer server = new WebServer(
            config.getPort(),
            config.getMaxThreads(),
            config.getWebRoot()
        );
        server.start();
    }
}
```

## Production Configuration

### Recommended Production Setup

```java
public class ProductionApp {
    public static void main(String[] args) {
        // Production configuration
        int port = 8080;
        int maxThreads = 100; // Higher for production
        String webRoot = "/var/www/html";
        
        WebServer server = new WebServer(port, maxThreads, webRoot);
        HybridRouter router = new HybridRouter();
        
        // API routes
        router.get("/api/health", req -> 
            Response.json("{\"status\": \"healthy\"}")
        );
        
        // Error handling
        router.get("/api/*", req -> 
            Response.jsonError(404)
        );
        
        server.setRouter(router);
        
        // Graceful shutdown
        Runtime.getRuntime().addShutdownHook(new Thread(() -> {
            System.out.println("Shutting down gracefully...");
            server.stop();
        }));
        
        System.out.println("Production server starting...");
        System.out.println("Port: " + port);
        System.out.println("Threads: " + maxThreads);
        System.out.println("Web Root: " + webRoot);
        
        server.start();
    }
}
```

## Configuration Best Practices

### 1. Separate Configuration from Code

✅ **Good:**
```java
ServerConfig config = new ServerConfig();
WebServer server = new WebServer(config.getPort(), config.getWebRoot());
```

❌ **Bad:**
```java
WebServer server = new WebServer(8080, "/var/www");
```

### 2. Validate Configuration

```java
public class ServerConfig {
    public ServerConfig() {
        validatePort();
        validateWebRoot();
        validateThreads();
    }
    
    private void validatePort() {
        if (port < 1 || port > 65535) {
            throw new IllegalArgumentException("Invalid port: " + port);
        }
    }
    
    private void validateWebRoot() {
        File root = new File(webRoot);
        if (!root.exists() || !root.isDirectory()) {
            throw new IllegalArgumentException("Invalid web root: " + webRoot);
        }
    }
    
    private void validateThreads() {
        if (maxThreads < 1 || maxThreads > 1000) {
            throw new IllegalArgumentException("Invalid thread count: " + maxThreads);
        }
    }
}
```

### 3. Use Environment-Specific Configs

```java
String env = System.getenv().getOrDefault("ENV", "development");

ServerConfig config = switch (env) {
    case "production" -> new ProductionConfig();
    case "staging" -> new StagingConfig();
    default -> new DevelopmentConfig();
};
```

### 4. Log Configuration on Startup

```java
Logger.info("=== Server Configuration ===");
Logger.info("Environment: " + env);
Logger.info("Port: " + config.getPort());
Logger.info("Web Root: " + config.getWebRoot());
Logger.info("Max Threads: " + config.getMaxThreads());
Logger.info("===========================");
```

## Session Configuration

Configure session management for your application.

### Basic Session Setup

```java
import com.hindbiswas.server.session.SessionManager;
import com.hindbiswas.server.session.SessionConfig;
import com.hindbiswas.server.session.StorageType;

public class App {
    public static void main(String[] args) {
        // Configure sessions
        SessionConfig sessionConfig = new SessionConfig()
            .setStorageType(StorageType.SQLITE)
            .setSessionTimeout(1800)        // 30 minutes
            .setCookieName("JSESSIONID")
            .setCleanupInterval(300);       // 5 minutes
        
        SessionManager sessionManager = new SessionManager(sessionConfig);
        
        // Configure server
        WebServer server = new WebServer(8080, "www");
        HybridRouter router = new HybridRouter();
        
        // Use sessions in routes
        router.post("/login", req -> {
            Session session = sessionManager.getOrCreateSession(req, null);
            session.setAttribute("userId", "12345");
            return Response.json("{\"success\": true}");
        });
        
        server.setRouter(router);
        server.start();
    }
}
```

### Session Storage Types

#### In-Memory (Default)

```java
SessionConfig config = new SessionConfig()
    .setStorageType(StorageType.IN_MEMORY);
```

**Use for:** Development, testing

#### File-Based

```java
SessionConfig config = new SessionConfig()
    .setStorageType(StorageType.FILE);
```

**Storage location:** `./sessions/` directory

**Use for:** Small applications requiring persistence

#### SQLite (Recommended for Production)

```java
SessionConfig config = new SessionConfig()
    .setStorageType(StorageType.SQLITE);
```

**Storage location:** `./sessions.db` database

**Use for:** Production applications

### Session Timeout Configuration

```java
// Development - short timeout
SessionConfig devConfig = new SessionConfig()
    .setSessionTimeout(600);  // 10 minutes

// Production - longer timeout
SessionConfig prodConfig = new SessionConfig()
    .setSessionTimeout(3600); // 1 hour
```

### Environment-Based Session Config

```java
public class SessionConfigFactory {
    public static SessionConfig create() {
        String env = System.getenv().getOrDefault("ENV", "development");
        
        return switch (env) {
            case "production" -> new SessionConfig()
                .setStorageType(StorageType.SQLITE)
                .setSessionTimeout(3600)
                .setCleanupInterval(600);
            
            case "staging" -> new SessionConfig()
                .setStorageType(StorageType.FILE)
                .setSessionTimeout(1800)
                .setCleanupInterval(300);
            
            default -> new SessionConfig()
                .setStorageType(StorageType.IN_MEMORY)
                .setSessionTimeout(600)
                .setCleanupInterval(120);
        };
    }
}

// Usage
SessionManager sessionManager = new SessionManager(
    SessionConfigFactory.create()
);
```

## Next Steps

- **[Sessions](Sessions)** - Learn session management in detail
- **[Cookies](Cookies)** - Work with HTTP cookies
- **[Routing](Routing)** - Learn about routing configuration
- **[Security](Security)** - Secure your configuration

---

**Need help?** See [Quick Start](Quick-Start) for basic setup examples.
