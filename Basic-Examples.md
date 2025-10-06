Practical examples to get you started with Java WebServer.

## Table of Contents

- [Hello World](#hello-world)
- [Static File Server](#static-file-server)
- [Simple API](#simple-api)
- [Form Handling](#form-handling)
- [File Upload](#file-upload)
- [Authentication](#authentication)
- [Error Handling](#error-handling)

## Hello World

The simplest possible server.

```java
import com.hindbiswas.server.core.WebServer;
import com.hindbiswas.server.http.Response;
import com.hindbiswas.server.routing.HybridRouter;

public class HelloWorld {
    public static void main(String[] args) {
        WebServer server = new WebServer(8080);
        HybridRouter router = new HybridRouter();
        
        router.get("/", req -> Response.text("Hello, World!"));
        
        server.setRouter(router);
        server.start();
    }
}
```

**Test:**
```bash
curl http://localhost:8080/
# Output: Hello, World!
```

## Static File Server

Serve static HTML, CSS, JavaScript, and images.

### Setup

**Directory structure:**
```
www/
├── index.html
├── about.html
├── css/
│   └── style.css
└── images/
    └── logo.png
```

**index.html:**
```html
<!DOCTYPE html>
<html>
<head>
    <title>My Website</title>
    <link rel="stylesheet" href="/css/style.css">
</head>
<body>
    <h1>Welcome!</h1>
    <img src="/images/logo.png" alt="Logo">
</body>
</html>
```

**style.css:**
```css
body {
    font-family: Arial, sans-serif;
    max-width: 800px;
    margin: 50px auto;
}
```

### Server Code

```java
import com.hindbiswas.server.core.WebServer;
import com.hindbiswas.server.routing.StaticRouter;

public class StaticServer {
    public static void main(String[] args) {
        WebServer server = new WebServer(8080, "www");
        StaticRouter router = new StaticRouter();
        
        server.setRouter(router);
        server.start();
        
        System.out.println("Static server running on http://localhost:8080");
    }
}
```

**Access:**
- http://localhost:8080/index.html
- http://localhost:8080/about.html
- http://localhost:8080/css/style.css

## Simple API

RESTful API for managing users.

```java
import com.hindbiswas.server.core.WebServer;
import com.hindbiswas.server.http.Response;
import com.hindbiswas.server.routing.ApiRouter;

import java.util.*;

public class SimpleAPI {
    private static List<Map<String, Object>> users = new ArrayList<>();
    private static int nextId = 1;
    
    public static void main(String[] args) {
        WebServer server = new WebServer(8080);
        ApiRouter router = new ApiRouter();
        
        // List all users
        router.get("/api/users", req -> {
            StringBuilder json = new StringBuilder("[");
            for (int i = 0; i < users.size(); i++) {
                Map<String, Object> user = users.get(i);
                json.append("{")
                    .append("\"id\":").append(user.get("id")).append(",")
                    .append("\"name\":\"").append(user.get("name")).append("\",")
                    .append("\"email\":\"").append(user.get("email")).append("\"")
                    .append("}");
                if (i < users.size() - 1) json.append(",");
            }
            json.append("]");
            return Response.json(json.toString());
        });
        
        // Get single user
        router.get("/api/users/show", req -> {
            String idStr = req.params.get("id");
            if (idStr == null) {
                return Response.jsonError(400);
            }
            
            int id = Integer.parseInt(idStr);
            for (Map<String, Object> user : users) {
                if ((int) user.get("id") == id) {
                    String json = "{\"id\":" + user.get("id") + 
                                  ",\"name\":\"" + user.get("name") + 
                                  "\",\"email\":\"" + user.get("email") + "\"}";
                    return Response.json(json);
                }
            }
            return Response.jsonError(404);
        });
        
        // Create user
        router.post("/api/users", req -> {
            String name = req.body.get("name");
            String email = req.body.get("email");
            
            if (name == null || email == null) {
                return Response.json("{\"error\":\"Missing fields\"}", 400);
            }
            
            Map<String, Object> user = new HashMap<>();
            user.put("id", nextId++);
            user.put("name", name);
            user.put("email", email);
            users.add(user);
            
            String json = "{\"id\":" + user.get("id") + 
                          ",\"name\":\"" + name + 
                          "\",\"email\":\"" + email + "\"}";
            return Response.json(json, 201);
        });
        
        // Update user
        router.put("/api/users/update", req -> {
            String idStr = req.params.get("id");
            if (idStr == null) {
                return Response.jsonError(400);
            }
            
            int id = Integer.parseInt(idStr);
            for (Map<String, Object> user : users) {
                if ((int) user.get("id") == id) {
                    if (req.body.containsKey("name")) {
                        user.put("name", req.body.get("name"));
                    }
                    if (req.body.containsKey("email")) {
                        user.put("email", req.body.get("email"));
                    }
                    return Response.json("{\"updated\":true}");
                }
            }
            return Response.jsonError(404);
        });
        
        // Delete user
        router.delete("/api/users/delete", req -> {
            String idStr = req.params.get("id");
            if (idStr == null) {
                return Response.jsonError(400);
            }
            
            int id = Integer.parseInt(idStr);
            users.removeIf(user -> (int) user.get("id") == id);
            return Response.json("{\"deleted\":true}");
        });
        
        server.setRouter(router);
        server.start();
        
        System.out.println("API server running on http://localhost:8080");
    }
}
```

**Test:**
```bash
# List users
curl http://localhost:8080/api/users

# Create user
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "name=Alice&email=alice@example.com"

# Get user
curl http://localhost:8080/api/users/show?id=1

# Update user
curl -X PUT http://localhost:8080/api/users/update?id=1 \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "name=Alice Smith"

# Delete user
curl -X DELETE http://localhost:8080/api/users/delete?id=1
```

## Form Handling

Handle HTML form submissions.

### HTML Form

**www/contact.html:**
```html
<!DOCTYPE html>
<html>
<head>
    <title>Contact Form</title>
</head>
<body>
    <h1>Contact Us</h1>
    <form method="POST" action="/submit">
        <div>
            <label>Name:</label>
            <input type="text" name="name" required>
        </div>
        <div>
            <label>Email:</label>
            <input type="email" name="email" required>
        </div>
        <div>
            <label>Message:</label>
            <textarea name="message" required></textarea>
        </div>
        <button type="submit">Send</button>
    </form>
</body>
</html>
```

### Server Code

```java
import com.hindbiswas.server.core.WebServer;
import com.hindbiswas.server.facade.Context;
import com.hindbiswas.server.http.Response;
import com.hindbiswas.server.routing.HybridRouter;

import java.io.File;

public class FormHandler {
    public static void main(String[] args) {
        WebServer server = new WebServer(8080, "www");
        HybridRouter router = new HybridRouter();
        
        // Show form
        router.get("/contact", req -> {
            try {
                return Response.file(new File("www/contact.html"));
            } catch (Exception e) {
                return Response.error(500);
            }
        });
        
        // Handle submission
        router.post("/submit", req -> {
            String name = req.body.get("name");
            String email = req.body.get("email");
            String message = req.body.get("message");
            
            // Validate
            if (name == null || email == null || message == null) {
                return Response.text("Missing required fields");
            }
            
            // Process form (save to database, send email, etc.)
            System.out.println("Form submitted:");
            System.out.println("Name: " + name);
            System.out.println("Email: " + email);
            System.out.println("Message: " + message);
            
            // Show success page
            try {
                Context context = new Context(req);
                context.add("name", name);
                
                return Response.render(
                    new File("www/success.jhp"), 
                    context
                );
            } catch (Exception e) {
                return Response.text("Thank you, " + name + "!");
            }
        });
        
        server.setRouter(router);
        server.start();
    }
}
```

**www/success.jhp:**
```html
<!DOCTYPE html>
<html>
<body>
    <h1>Thank You!</h1>
    <p>Thank you, {{ name }}! We received your message.</p>
    <a href="/contact">Send another message</a>
</body>
</html>
```

## File Upload

Handle file uploads (simplified example).

```java
import com.hindbiswas.server.core.WebServer;
import com.hindbiswas.server.http.Response;
import com.hindbiswas.server.routing.HybridRouter;

import java.io.File;

public class FileUpload {
    public static void main(String[] args) {
        WebServer server = new WebServer(8080, "www");
        HybridRouter router = new HybridRouter();
        
        // Upload form
        router.get("/upload", req -> {
            try {
                return Response.file(new File("www/upload.html"));
            } catch (Exception e) {
                return Response.error(500);
            }
        });
        
        // Handle upload
        router.post("/upload", req -> {
            // In real app, parse multipart/form-data
            // This is simplified
            
            String filename = req.body.get("filename");
            String content = req.body.get("content");
            
            if (filename == null || content == null) {
                return Response.json("{\"error\":\"Missing data\"}", 400);
            }
            
            // Save file
            System.out.println("File uploaded: " + filename);
            
            return Response.json("{\"uploaded\":true,\"filename\":\"" + 
                                 filename + "\"}");
        });
        
        server.setRouter(router);
        server.start();
    }
}
```

## Authentication

Simple authentication example.

```java
import com.hindbiswas.server.core.WebServer;
import com.hindbiswas.server.http.Response;
import com.hindbiswas.server.routing.HybridRouter;

import java.util.*;

public class AuthExample {
    private static Map<String, String> sessions = new HashMap<>();
    private static Map<String, String> users = new HashMap<>();
    
    static {
        users.put("admin", "password123");
        users.put("user", "pass456");
    }
    
    public static void main(String[] args) {
        WebServer server = new WebServer(8080, "www");
        HybridRouter router = new HybridRouter();
        
        // Login page
        router.get("/login", req -> {
            try {
                return Response.file(new File("www/login.html"));
            } catch (Exception e) {
                return Response.error(500);
            }
        });
        
        // Login handler
        router.post("/login", req -> {
            String username = req.body.get("username");
            String password = req.body.get("password");
            
            if (username == null || password == null) {
                return Response.json("{\"error\":\"Missing credentials\"}", 400);
            }
            
            // Validate credentials
            if (users.containsKey(username) && 
                users.get(username).equals(password)) {
                
                // Create session
                String sessionId = UUID.randomUUID().toString();
                sessions.put(sessionId, username);
                
                return Response.json("{\"success\":true,\"sessionId\":\"" + 
                                     sessionId + "\"}");
            }
            
            return Response.json("{\"error\":\"Invalid credentials\"}", 401);
        });
        
        // Protected route
        router.get("/dashboard", req -> {
            String sessionId = req.headers.get("x-session-id");
            
            if (sessionId == null || !sessions.containsKey(sessionId)) {
                return Response.redirect("/login");
            }
            
            String username = sessions.get(sessionId);
            return Response.text("Welcome, " + username + "!");
        });
        
        // Logout
        router.post("/logout", req -> {
            String sessionId = req.headers.get("x-session-id");
            
            if (sessionId != null) {
                sessions.remove(sessionId);
            }
            
            return Response.json("{\"success\":true}");
        });
        
        server.setRouter(router);
        server.start();
    }
}
```

## Error Handling

Comprehensive error handling.

```java
import com.hindbiswas.server.core.WebServer;
import com.hindbiswas.server.http.Response;
import com.hindbiswas.server.routing.HybridRouter;

public class ErrorHandling {
    public static void main(String[] args) {
        WebServer server = new WebServer(8080);
        HybridRouter router = new HybridRouter();
        
        // Success route
        router.get("/api/success", req -> {
            return Response.json("{\"status\":\"ok\"}");
        });
        
        // Route with validation
        router.get("/api/user", req -> {
            String id = req.params.get("id");
            
            if (id == null) {
                return Response.json(
                    "{\"error\":\"Missing id parameter\"}", 
                    400
                );
            }
            
            try {
                int userId = Integer.parseInt(id);
                
                if (userId < 1) {
                    return Response.json(
                        "{\"error\":\"Invalid id\"}", 
                        400
                    );
                }
                
                // Simulate user not found
                if (userId > 100) {
                    return Response.jsonError(404);
                }
                
                return Response.json("{\"id\":" + userId + 
                                     ",\"name\":\"User" + userId + "\"}");
                
            } catch (NumberFormatException e) {
                return Response.json(
                    "{\"error\":\"Invalid id format\"}", 
                    400
                );
            }
        });
        
        // Route with exception handling
        router.get("/api/data", req -> {
            try {
                // Simulate database operation
                String data = fetchData();
                return Response.json(data);
                
            } catch (DatabaseException e) {
                System.err.println("Database error: " + e.getMessage());
                return Response.json(
                    "{\"error\":\"Database unavailable\"}", 
                    503
                );
                
            } catch (Exception e) {
                System.err.println("Unexpected error: " + e.getMessage());
                e.printStackTrace();
                return Response.jsonError(500);
            }
        });
        
        // Catch-all for 404
        router.get("/*", req -> {
            return Response.jsonError(404);
        });
        
        server.setRouter(router);
        server.start();
    }
    
    private static String fetchData() throws DatabaseException {
        // Simulate database operation
        return "{\"data\":[]}";
    }
    
    static class DatabaseException extends Exception {
        public DatabaseException(String message) {
            super(message);
        }
    }
}
```

## Complete Web Application

Full example combining multiple features.

```java
import com.hindbiswas.server.core.WebServer;
import com.hindbiswas.server.facade.Context;
import com.hindbiswas.server.facade.JhpEngine;
import com.hindbiswas.server.http.Response;
import com.hindbiswas.server.routing.HybridRouter;

import java.io.File;
import java.util.*;

public class CompleteApp {
    private static List<Map<String, Object>> posts = new ArrayList<>();
    private static int nextId = 1;
    
    public static void main(String[] args) {
        WebServer server = new WebServer(8080, "www");
        HybridRouter router = new HybridRouter();
        
        // Home page
        router.get("/", req -> {
            try {
                Context context = new Context(req);
                context.add("title", "Home");
                context.add("postCount", posts.size());
                
                return Response.render(new File("www/index.jhp"), context);
            } catch (Exception e) {
                return Response.error(500);
            }
        });
        
        // API: List posts
        router.get("/api/posts", req -> {
            StringBuilder json = new StringBuilder("[");
            for (int i = 0; i < posts.size(); i++) {
                Map<String, Object> post = posts.get(i);
                json.append("{")
                    .append("\"id\":").append(post.get("id")).append(",")
                    .append("\"title\":\"").append(post.get("title")).append("\",")
                    .append("\"content\":\"").append(post.get("content")).append("\"")
                    .append("}");
                if (i < posts.size() - 1) json.append(",");
            }
            json.append("]");
            return Response.json(json.toString());
        });
        
        // API: Create post
        router.post("/api/posts", req -> {
            String title = req.body.get("title");
            String content = req.body.get("content");
            
            if (title == null || content == null) {
                return Response.json("{\"error\":\"Missing fields\"}", 400);
            }
            
            Map<String, Object> post = new HashMap<>();
            post.put("id", nextId++);
            post.put("title", title);
            post.put("content", content);
            posts.add(post);
            
            return Response.json("{\"id\":" + post.get("id") + "}", 201);
        });
        
        // View post
        router.get("/post", req -> {
            String idStr = req.params.get("id");
            
            if (idStr == null) {
                return Response.redirect("/");
            }
            
            try {
                int id = Integer.parseInt(idStr);
                
                for (Map<String, Object> post : posts) {
                    if ((int) post.get("id") == id) {
                        Context context = new Context(req);
                        context.add("title", post.get("title"));
                        context.add("content", post.get("content"));
                        
                        return Response.render(
                            new File("www/post.jhp"), 
                            context
                        );
                    }
                }
                
                return Response.error(404);
                
            } catch (Exception e) {
                return Response.error(500);
            }
        });
        
        server.setRouter(router);
        server.start();
        
        // Register custom functions
        JhpEngine engine = WebServer.getEngine();
        engine.getFunctionLibrary().register("excerpt", (String text, Integer length) -> {
            if (text.length() <= length) return text;
            return text.substring(0, length) + "...";
        });
        
        System.out.println("Application running on http://localhost:8080");
    }
}
```

## Next Steps

- **[REST API Tutorial](REST-API-Tutorial)** - Build a complete REST API
- **[Web Application Tutorial](Web-Application-Tutorial)** - Build a web app
- **[Best Practices](Best-Practices)** - Learn recommended patterns

---

**Need more help?** → [API Reference](API-Reference)
