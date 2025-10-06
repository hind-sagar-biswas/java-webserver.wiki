Get your Java WebServer up and running in 5 minutes!

## Prerequisites

- Java 17+ installed
- Maven configured
- Java WebServer dependency added (see [Installation](Installation))

## Your First Server

### Step 1: Create the Main Class

Create `src/main/java/com/example/App.java`:

```java
package com.example;

import com.hindbiswas.server.core.WebServer;
import com.hindbiswas.server.http.Response;
import com.hindbiswas.server.routing.HybridRouter;

public class App {
    public static void main(String[] args) {
        // Create server on port 8080
        WebServer server = new WebServer(8080);
        
        // Create a router
        HybridRouter router = new HybridRouter();
        
        // Define a simple route
        router.get("/", req -> Response.text("Hello, World!"));
        
        // Set the router and start
        server.setRouter(router);
        server.start();
    }
}
```

### Step 2: Run the Server

```bash
mvn compile exec:java -Dexec.mainClass="com.example.App"
```

### Step 3: Test It

Open your browser and visit:
```
http://localhost:8080/
```

You should see: **Hello, World!**

🎉 **Congratulations!** Your server is running!

## Adding More Routes

Let's add more functionality:

```java
package com.example;

import com.hindbiswas.server.core.WebServer;
import com.hindbiswas.server.http.Response;
import com.hindbiswas.server.routing.HybridRouter;

public class App {
    public static void main(String[] args) {
        WebServer server = new WebServer(8080);
        HybridRouter router = new HybridRouter();
        
        // Home page
        router.get("/", req -> 
            Response.text("Welcome to Java WebServer!")
        );
        
        // JSON response
        router.get("/api/status", req -> 
            Response.json("{\"status\": \"running\", \"version\": \"1.0\"}")
        );
        
        // URL parameters
        router.get("/greet", req -> {
            String name = req.params.getOrDefault("name", "Guest");
            return Response.text("Hello, " + name + "!");
        });
        
        // POST request
        router.post("/api/echo", req -> 
            Response.json(req.body.get("raw"))
        );
        
        server.setRouter(router);
        System.out.println("Server running on http://localhost:8080");
        server.start();
    }
}
```

### Test the New Routes

```bash
# Home page
curl http://localhost:8080/

# JSON API
curl http://localhost:8080/api/status

# With query parameters
curl http://localhost:8080/greet?name=Alice

# POST request
curl -X POST http://localhost:8080/api/echo \
  -H "Content-Type: application/json" \
  -d '{"message": "Hello"}'
```

## Serving Static Files

### Step 1: Create Web Root

```bash
mkdir -p www
```

### Step 2: Add Static Files

Create `www/index.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My Web Server</title>
    <link rel="stylesheet" href="/css/style.css">
</head>
<body>
    <h1>Welcome to My Web Server!</h1>
    <p>This is a static HTML file.</p>
</body>
</html>
```

Create `www/css/style.css`:

```css
body {
    font-family: Arial, sans-serif;
    max-width: 800px;
    margin: 50px auto;
    padding: 20px;
    background-color: #f5f5f5;
}

h1 {
    color: #333;
}
```

### Step 3: Configure Server with Web Root

```java
package com.example;

import com.hindbiswas.server.core.WebServer;
import com.hindbiswas.server.http.Response;
import com.hindbiswas.server.routing.HybridRouter;

public class App {
    public static void main(String[] args) {
        // Specify web root directory
        WebServer server = new WebServer(8080, "www");
        HybridRouter router = new HybridRouter();
        
        // API routes
        router.get("/api/hello", req -> 
            Response.json("{\"message\": \"Hello from API!\"}")
        );
        
        // HybridRouter serves static files automatically for unmatched routes
        server.setRouter(router);
        server.start();
    }
}
```

Now visit:
- `http://localhost:8080/index.html` - Static HTML
- `http://localhost:8080/css/style.css` - CSS file
- `http://localhost:8080/api/hello` - API endpoint

## Using JHP Templates

### Step 1: Create a JHP Template

Create `www/hello.jhp`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>JHP Template</title>
</head>
<body>
    <h1>Hello from JHP!</h1>
    <p>Current time: {{ currentDateTime() }}</p>
    <p>Random number: {{ random() }}</p>
    <p>Request method: {{ __server.method }}</p>
</body>
</html>
```

### Step 2: Access the Template

Visit `http://localhost:8080/hello.jhp`

The JHP template is automatically rendered! No additional code needed.

### Step 3: Manual Rendering with Context

```java
import com.hindbiswas.server.facade.Context;
import java.io.File;

router.get("/profile", req -> {
    try {
        Context context = new Context(req);
        context.add("username", "Alice");
        context.add("role", "Administrator");
        
        File template = new File("www/profile.jhp");
        return Response.render(template, context);
    } catch (Exception e) {
        return Response.error(500);
    }
});
```

Create `www/profile.jhp`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>User Profile</title>
</head>
<body>
    <h1>User Profile</h1>
    <p>Username: {{ username }}</p>
    <p>Role: {{ role }}</p>
    <p>Path: {{ __server.path }}</p>
</body>
</html>
```

## Complete Example

Here's a complete example combining everything:

```java
package com.example;

import com.hindbiswas.server.core.WebServer;
import com.hindbiswas.server.facade.Context;
import com.hindbiswas.server.http.Response;
import com.hindbiswas.server.routing.HybridRouter;

import java.io.File;

public class App {
    public static void main(String[] args) {
        int port = 8080;
        String webRoot = "www";
        
        WebServer server = new WebServer(port, webRoot);
        HybridRouter router = new HybridRouter();
        
        // Home page - redirect to index.html
        router.get("/", req -> Response.redirect("/index.html"));
        
        // API endpoints
        router.get("/api/status", req -> 
            Response.json("{\"status\": \"running\", \"uptime\": " + 
                System.currentTimeMillis() + "}")
        );
        
        router.get("/api/greet", req -> {
            String name = req.params.getOrDefault("name", "Guest");
            return Response.json("{\"greeting\": \"Hello, " + name + "!\"}");
        });
        
        router.post("/api/echo", req -> {
            String data = req.body.getOrDefault("raw", "{}");
            return Response.json(data);
        });
        
        // JHP template with custom context
        router.get("/dashboard", req -> {
            try {
                Context context = new Context(req);
                context.add("title", "Dashboard");
                context.add("user", "Admin");
                context.add("stats", "42 users online");
                
                File template = new File(webRoot + "/dashboard.jhp");
                return Response.render(template, context);
            } catch (Exception e) {
                return Response.error(500);
            }
        });
        
        // Error handling
        router.get("/error", req -> Response.error(404));
        
        server.setRouter(router);
        
        System.out.println("========================================");
        System.out.println("Server started successfully!");
        System.out.println("========================================");
        System.out.println("URL: http://localhost:" + port);
        System.out.println("Web Root: " + webRoot);
        System.out.println();
        System.out.println("Available endpoints:");
        System.out.println("  GET  /                  - Home (redirects)");
        System.out.println("  GET  /api/status        - Server status");
        System.out.println("  GET  /api/greet?name=X  - Greeting API");
        System.out.println("  POST /api/echo          - Echo API");
        System.out.println("  GET  /dashboard         - JHP Dashboard");
        System.out.println("  GET  /hello.jhp         - JHP Template");
        System.out.println("========================================");
        
        server.start();
    }
}
```

## Testing Your Server

### Using cURL

```bash
# GET request
curl http://localhost:8080/api/status

# GET with query parameters
curl "http://localhost:8080/api/greet?name=Alice"

# POST request
curl -X POST http://localhost:8080/api/echo \
  -H "Content-Type: application/json" \
  -d '{"message": "Hello, Server!"}'
```

### Using Browser

Simply open your browser and navigate to:
- http://localhost:8080/
- http://localhost:8080/api/status
- http://localhost:8080/hello.jhp

## Next Steps

Now that you have a basic server running:

1. **[Routing](Routing)** - Learn advanced routing techniques
2. **[Request Handling](Request-Handling)** - Deep dive into request processing
3. **[Response Building](Response-Building)** - Master response creation
4. **[JHP Overview](JHP-Overview)** - Explore the template engine
5. **[REST API Tutorial](REST-API-Tutorial)** - Build a complete REST API

## Common Patterns

### Pattern 1: API Server Only

```java
WebServer server = new WebServer(8080);
ApiRouter router = new ApiRouter(); // No static file serving

router.get("/api/users", req -> Response.json("[...]"));
router.post("/api/users", req -> Response.json("{...}"));

server.setRouter(router);
server.start();
```

### Pattern 2: Static Files Only

```java
WebServer server = new WebServer(8080, "www");
StaticRouter router = new StaticRouter(); // Only static files

server.setRouter(router);
server.start();
```

### Pattern 3: Hybrid (Recommended)

```java
WebServer server = new WebServer(8080, "www");
HybridRouter router = new HybridRouter(); // API + static files

router.get("/api/data", req -> Response.json("[...]"));
// Unmatched routes serve static files

server.setRouter(router);
server.start();
```

## Troubleshooting

### Server Won't Start

**Check if port is in use:**
```bash
# Linux/Mac
lsof -i :8080

# Windows
netstat -ano | findstr :8080
```

### Static Files Not Found

**Verify web root path:**
```java
try {
    String webRoot = server.getWebRoot();
    System.out.println("Web root: " + webRoot);
} catch (IOException e) {
    e.printStackTrace();
}
```

### JHP Templates Not Rendering

**Ensure file has .jhp extension:**
- ✅ `template.jhp`
- ❌ `template.html`

---

**Ready for more?** → [Routing Guide](Routing)
