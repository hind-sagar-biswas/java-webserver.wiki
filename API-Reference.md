Complete API reference for Java WebServer classes and methods.

## Table of Contents

- [WebServer](#webserver)
- [Router Classes](#router-classes)
- [Request](#request)
- [Response](#response)
- [Context](#context)
- [JhpEngine](#jhpengine)
- [Cookie](#cookie)
- [Session](#session)
- [SessionManager](#sessionmanager)
- [SessionConfig](#sessionconfig)
- [Logger](#logger)

## WebServer

Main server class for creating and managing the HTTP server.

### Package

```java
com.hindbiswas.server.core.WebServer
```

### Constructors

```java
// Default: port 8080, current directory, 10 threads
public WebServer()

// Custom port
public WebServer(int port)

// Custom web root
public WebServer(String webRoot)

// Custom port and web root
public WebServer(int port, String webRoot)

// Custom port and thread count
public WebServer(int port, int maxThreads)

// Full configuration
public WebServer(int port, int maxThreads, String webRoot)
```

### Methods

#### start()

Start the web server.

```java
public void start()
```

**Example:**
```java
WebServer server = new WebServer(8080, "www");
server.start();
```

#### stop()

Stop the web server gracefully.

```java
public void stop()
```

**Example:**
```java
server.stop();
```

#### setRouter()

Set the router for handling requests.

```java
public WebServer setRouter(Router router)
```

**Parameters:**
- `router` - Router instance

**Returns:** WebServer instance (for chaining)

**Throws:** `IllegalStateException` if server already started

**Example:**
```java
HybridRouter router = new HybridRouter();
server.setRouter(router).start();
```

#### getRouter()

Get the current router.

```java
public Router getRouter()
```

**Returns:** Current Router instance

#### getWebRoot()

Get the web root path.

```java
public String getWebRoot() throws IOException
```

**Returns:** Canonical path to web root

**Throws:** `IOException`

#### getEngine()

Get the JHP engine instance (static method).

```java
public static JhpEngine getEngine()
```

**Returns:** JhpEngine instance or null if not initialized

**Example:**
```java
JhpEngine engine = WebServer.getEngine();
```

## Router Classes

### Router Interface

```java
package com.hindbiswas.server.routing.Router

public interface Router {
    HttpResponse resolve(Request request, File webRoot);
}
```

### HybridRouter

Handles both API routes and static files.

```java
package com.hindbiswas.server.routing.HybridRouter

public class HybridRouter extends AbstractMethodRouter
```

#### Methods

```java
// Define GET route
public void get(String path, RouteHandler handler)

// Define POST route
public void post(String path, RouteHandler handler)

// Define PUT route
public void put(String path, RouteHandler handler)

// Define PATCH route
public void patch(String path, RouteHandler handler)

// Define DELETE route
public void delete(String path, RouteHandler handler)
```

**Example:**
```java
HybridRouter router = new HybridRouter();
router.get("/api/users", req -> Response.json("[]"));
router.post("/api/users", req -> Response.json("{}"));
```

### ApiRouter

Only handles defined routes, no static files.

```java
package com.hindbiswas.server.routing.ApiRouter

public class ApiRouter extends AbstractMethodRouter
```

**Methods:** Same as HybridRouter

**Example:**
```java
ApiRouter router = new ApiRouter();
router.get("/api/data", req -> Response.json("{}"));
```

### StaticRouter

Only serves static files.

```java
package com.hindbiswas.server.routing.StaticRouter

public class StaticRouter implements Router
```

**No route definition methods** - automatically serves files

**Example:**
```java
StaticRouter router = new StaticRouter();
server.setRouter(router);
```

### RouteHandler Interface

```java
package com.hindbiswas.server.handler.RouteHandler

@FunctionalInterface
public interface RouteHandler {
    Response handle(Request request);
}
```

## Request

Represents a parsed HTTP request.

### Package

```java
com.hindbiswas.server.http.Request
```

### Fields

```java
public final String method;              // HTTP method
public final String path;                // Request path
public final String version;             // HTTP version
public final Map<String, String> params; // Query parameters
public final Map<String, String> headers;// HTTP headers (lowercase keys)
public final Map<String, String> body;   // Request body
```

### Constructors

```java
// Parse from BufferedReader
public Request(BufferedReader reader) throws IOException

// Manual construction
public Request(String method, String fullPath, String version, 
               Map<String, String> headers, Map<String, String> body)
```

### Methods

#### getHeader()

Get header value by key.

```java
public String getHeader(String key)
```

**Parameters:**
- `key` - Header name (case-sensitive)

**Returns:** Header value or null

**Example:**
```java
String userAgent = request.getHeader("user-agent");
```

#### isHttp10()

Check if HTTP/1.0 request.

```java
public boolean isHttp10()
```

**Returns:** true if HTTP/1.0

**Example:**
```java
if (request.isHttp10()) {
    // Handle HTTP/1.0 specific logic
}
```

#### toString()

Get string representation for debugging.

```java
@Override
public String toString()
```

**Returns:** Formatted request details

### Usage Examples

```java
// Access request data
String method = request.method;           // "GET"
String path = request.path;               // "/api/users"
String version = request.version;         // "HTTP/1.1"

// Query parameters
String page = request.params.get("page");
String search = request.params.getOrDefault("q", "");

// Headers
String contentType = request.headers.get("content-type");
String auth = request.getHeader("authorization");

// Body data
String name = request.body.get("name");
String email = request.body.get("email");
String json = request.body.get("raw"); // For JSON
```

## Response

Factory class for creating HTTP responses.

### Package

```java
com.hindbiswas.server.http.Response
```

### Static Factory Methods

#### text()

Create plain text response.

```java
public static Response text(String text)
```

**Parameters:**
- `text` - Plain text content

**Returns:** Response with status 200 and text/plain

**Example:**
```java
return Response.text("Hello, World!");
```

#### json()

Create JSON response.

```java
public static Response json(String json)
public static Response json(String json, int statusCode)
```

**Parameters:**
- `json` - JSON string
- `statusCode` - HTTP status code (optional, default 200)

**Returns:** Response with application/json

**Example:**
```java
return Response.json("{\"status\": \"ok\"}");
return Response.json("{\"error\": \"Not found\"}", 404);
```

#### file()

Serve a file.

```java
public static Response file(File file) throws IOException
```

**Parameters:**
- `file` - File to serve

**Returns:** Response with file content and appropriate MIME type

**Throws:** `IOException`

**Example:**
```java
return Response.file(new File("www/document.pdf"));
```

#### redirect()

Create redirect response.

```java
public static Response redirect(String url)
public static Response redirect(String url, int statusCode)
```

**Parameters:**
- `url` - Redirect URL
- `statusCode` - 301, 302, or 303 (optional, default 302)

**Returns:** Redirect response

**Example:**
```java
return Response.redirect("/login");
return Response.redirect("/new-url", 301);
```

#### error()

Create HTML error response.

```java
public static Response error(int statusCode)
```

**Parameters:**
- `statusCode` - HTTP error code

**Returns:** Response with HTML error page

**Example:**
```java
return Response.error(404);
return Response.error(500);
```

#### jsonError()

Create JSON error response.

```java
public static Response jsonError(int statusCode)
```

**Parameters:**
- `statusCode` - HTTP error code

**Returns:** Response with JSON error

**Example:**
```java
return Response.jsonError(404);
// Returns: {"error": "Not Found", "code": 404}
```

#### render()

Render JHP template.

```java
public static Response render(File file, Context context) throws IOException
public static Response render(File file, Request request) throws IOException
```

**Parameters:**
- `file` - JHP template file
- `context` - Template context
- `request` - HTTP request (creates context automatically)

**Returns:** Response with rendered HTML

**Throws:** `IOException`

**Example:**
```java
Context context = new Context(request);
context.add("username", "Alice");
return Response.render(new File("www/profile.jhp"), context);
```

### Method

#### toHttpResponse()

Convert to HttpResponse for sending.

```java
public HttpResponse toHttpResponse()
```

**Returns:** HttpResponse instance

## Context

Template context for JHP rendering.

### Package

```java
com.hindbiswas.server.facade.Context
```

### Constructors

```java
// Empty context
public Context()

// Context with request data
public Context(Request request)
```

### Methods

#### add()

Add variable to context.

```java
public void add(String key, Object value)
```

**Parameters:**
- `key` - Variable name (cannot start with `__`)
- `value` - Variable value

**Throws:** `IllegalArgumentException` if key starts with `__`

**Example:**
```java
context.add("username", "Alice");
context.add("age", 30);
context.add("isActive", true);
```

#### merge()

Merge another context.

```java
public void merge(Context other)
```

**Parameters:**
- `other` - Context to merge

**Example:**
```java
Context base = new Context();
base.add("siteName", "My Site");

Context page = new Context();
page.add("title", "Home");

base.merge(page);
```

#### getContext()

Get underlying context map.

```java
public Map<String, Object> getContext()
```

**Returns:** Map of context variables

## JhpEngine

JHP template engine singleton.

### Package

```java
com.hindbiswas.server.facade.JhpEngine
```

### Static Methods

#### getInstance()

Get engine instance.

```java
public static JhpEngine getInstance()
```

**Returns:** JhpEngine instance or null if not initialized

**Example:**
```java
JhpEngine engine = JhpEngine.getInstance();
```

#### isInitialized()

Check if engine is initialized.

```java
public static boolean isInitialized()
```

**Returns:** true if initialized

#### initialize()

Initialize engine (called automatically by WebServer).

```java
public static void initialize(WebServer server) throws IOException
```

**Parameters:**
- `server` - WebServer instance

**Throws:** `IOException`

### Instance Methods

#### getFunctionLibrary()

Get function library for registering custom functions.

```java
public FunctionLibrary getFunctionLibrary()
```

**Returns:** FunctionLibrary instance

**Example:**
```java
JhpEngine engine = WebServer.getEngine();
engine.getFunctionLibrary().register("greet", (String name) -> {
    return "Hello, " + name + "!";
});
```

#### render()

Render template with context.

```java
public String render(String templatePath, Context context) throws Exception
```

**Parameters:**
- `templatePath` - Relative path to template
- `context` - Template context

**Returns:** Rendered HTML string

**Throws:** `Exception`

#### getWebRoot()

Get web root path.

```java
public String getWebRoot() throws IOException
```

**Returns:** Web root canonical path

**Throws:** `IOException`

## HttpUtils

Utility class for HTTP operations.

### Package

```java
com.hindbiswas.server.http.HttpUtils
```

### Static Methods

#### guessMime()

Guess MIME type from filename.

```java
public static String guessMime(String filename)
```

**Parameters:**
- `filename` - File name with extension

**Returns:** MIME type string

**Example:**
```java
String mime = HttpUtils.guessMime("style.css");
// Returns: "text/css"
```

#### getStatusMessage()

Get status message for code.

```java
public static String getStatusMessage(int statusCode)
```

**Parameters:**
- `statusCode` - HTTP status code

**Returns:** Status message

**Example:**
```java
String msg = HttpUtils.getStatusMessage(404);
// Returns: "Not Found"
```

#### isStatusCodeSupported()

Check if status code is supported.

```java
public static boolean isStatusCodeSupported(int statusCode)
```

**Parameters:**
- `statusCode` - HTTP status code

**Returns:** true if supported

## Complete Example

```java
import com.hindbiswas.server.core.WebServer;
import com.hindbiswas.server.facade.Context;
import com.hindbiswas.server.facade.JhpEngine;
import com.hindbiswas.server.http.Request;
import com.hindbiswas.server.http.Response;
import com.hindbiswas.server.routing.HybridRouter;

import java.io.File;

public class App {
    public static void main(String[] args) {
        // Create server
        WebServer server = new WebServer(8080, 10, "www");
        HybridRouter router = new HybridRouter();
        
        // Define routes
        router.get("/", req -> 
            Response.redirect("/home")
        );
        
        router.get("/api/status", req -> 
            Response.json("{\"status\": \"running\"}")
        );
        
        router.post("/api/users", req -> {
            String name = req.body.get("name");
            if (name == null) {
                return Response.jsonError(400);
            }
            return Response.json("{\"created\": true}", 201);
        });
        
        router.get("/profile", req -> {
            try {
                Context context = new Context(req);
                context.add("username", "Alice");
                
                File template = new File("www/profile.jhp");
                return Response.render(template, context);
            } catch (Exception e) {
                return Response.error(500);
            }
        });
        
        // Set router and start
        server.setRouter(router);
        
        // Register custom function
        server.start();
        JhpEngine engine = WebServer.getEngine();
        engine.getFunctionLibrary().register("greet", (String name) -> {
            return "Hello, " + name + "!";
        });
        
        Logger.info("Server running on http://localhost:8080");
    }
}
```

## Cookie

HTTP cookie class for managing client-side data.

### Package

```java
com.hindbiswas.server.http.Cookie
```

### Constructor

```java
public Cookie(String name, String value)
```

**Parameters:**
- `name` - Cookie name
- `value` - Cookie value

### Methods

#### setMaxAge()

Set cookie lifetime in seconds.

```java
public Cookie setMaxAge(int seconds)
```

**Example:**
```java
cookie.setMaxAge(3600); // 1 hour
```

#### setPath()

Set URL path scope.

```java
public Cookie setPath(String path)
```

#### setDomain()

Set domain scope.

```java
public Cookie setDomain(String domain)
```

#### setSecure()

Require HTTPS.

```java
public Cookie setSecure(boolean secure)
```

#### setHttpOnly()

Prevent JavaScript access.

```java
public Cookie setHttpOnly(boolean httpOnly)
```

#### setSameSite()

Set SameSite attribute.

```java
public Cookie setSameSite(String sameSite)
```

**Values:** `"Strict"`, `"Lax"`, `"None"`

## Session

Session object for storing user data.

### Package

```java
com.hindbiswas.server.session.Session
```

### Methods

#### setAttribute()

Store attribute in session.

```java
public void setAttribute(String key, Object value)
```

**Example:**
```java
session.setAttribute("userId", 12345);
session.setAttribute("username", "alice");
```

#### getAttribute()

Retrieve attribute with default value.

```java
public <T> T getAttribute(String key, T defaultValue)
```

**Example:**
```java
String username = session.getAttribute("username", "Guest");
int userId = session.getAttribute("userId", 0);
```

#### removeAttribute()

Remove attribute from session.

```java
public void removeAttribute(String key)
```

#### isExpired()

Check if session has expired.

```java
public boolean isExpired()
```

## SessionManager

Manages session lifecycle and storage.

### Package

```java
com.hindbiswas.server.session.SessionManager
```

### Constructor

```java
public SessionManager()
public SessionManager(SessionConfig config)
```

### Methods

#### getOrCreateSession()

Get existing or create new session.

```java
public Session getOrCreateSession(Request request, Response response)
```

**Example:**
```java
Session session = sessionManager.getOrCreateSession(req, res);
```

#### getSession()

Get existing session only.

```java
public Session getSession(Request request)
```

**Returns:** Session or null

#### invalidateSession()

Delete session.

```java
public void invalidateSession(Request request)
public void invalidateSession(String sessionId)
```

## SessionConfig

Configuration for session management.

### Package

```java
com.hindbiswas.server.session.SessionConfig
```

### Methods

```java
public SessionConfig setStorageType(StorageType type)
public SessionConfig setSessionTimeout(int seconds)
public SessionConfig setCookieName(String name)
public SessionConfig setCleanupInterval(int seconds)
```

**Example:**
```java
SessionConfig config = new SessionConfig()
    .setStorageType(StorageType.SQLITE)
    .setSessionTimeout(1800)
    .setCookieName("JSESSIONID");
```

## Logger

Thread-safe logging utility.

### Package

```java
com.hindbiswas.server.logger.Logger
```

### Static Methods

#### info()

Log informational message (cyan).

```java
public static void info(String message)
```

#### success()

Log success message (green).

```java
public static void success(String message)
```

#### warning()

Log warning message (yellow).

```java
public static void warning(String message)
```

#### error()

Log error message (red).

```java
public static void error(String message)
```

#### debug()

Log debug message (magenta).

```java
public static void debug(String message)
```

**Example:**
```java
Logger.info("Server starting...");
Logger.success("Server started on port 8080");
Logger.warning("High memory usage");
Logger.error("Database connection failed");
Logger.debug("Request headers: " + headers);
```

## Next Steps

- **[Sessions](Sessions)** - Learn session management
- **[Cookies](Cookies)** - Work with cookies
- **[Logger](Logger)** - Use the logging system
- **[Quick Start](Quick-Start)** - Get started quickly
- **[Basic Examples](Basic-Examples)** - See practical examples
- **[Best Practices](Best-Practices)** - Learn recommended patterns

---

**Need help?** → [Installation Guide](Installation)
