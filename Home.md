*Note: This documentation/wiki has been generated using A.I. and has not been proofread. Thus there can be mistakes and accuracy issues. Please report any errors to the author.*

Welcome to the comprehensive documentation for **Java WebServer** - a minimal yet powerful HTTP 1.1 server built from scratch in Java with integrated JHP (Java Hypertext Preprocessor) template engine.

## 🚀 Quick Links

### Getting Started
- **[Installation](Installation)** - Install and set up the server
- **[Quick Start](Quick-Start)** - Get your server running in 5 minutes
- **[Configuration](Configuration)** - Configure your server instance

### Core Concepts
- **[Routing](Routing)** - Define routes and handle requests
- **[Request Handling](Request-Handling)** - Working with HTTP requests
- **[Response Building](Response-Building)** - Creating HTTP responses
- **[Static Files](Static-Files)** - Serving static content
- **[Sessions](Sessions)** - Session management and storage
- **[Cookies](Cookies)** - HTTP cookie handling
- **[Logger](Logger)** - Thread-safe logging system

### Template Engine
- **[JHP Overview](JHP-Overview)** - Introduction to JHP template engine
- **[JHP Syntax](JHP-Syntax)** - Template syntax and expressions
- **[JHP Context](JHP-Context)** - Working with template context
- **[JHP Functions](JHP-Functions)** - Built-in and custom functions

### Advanced Topics
- **[Middleware](Middleware)** - Request/response middleware
- **[Error Handling](Error-Handling)** - Custom error pages and handlers
- **[Performance Tuning](Performance-Tuning)** - Optimize your server
- **[Security](Security)** - Security best practices

### Reference
- **[API Reference](API-Reference)** - Complete API documentation
- **[HTTP Methods](HTTP-Methods)** - Supported HTTP methods
- **[Status Codes](Status-Codes)** - HTTP status code handling
- **[MIME Types](MIME-Types)** - Content type detection

### Examples & Tutorials
- **[Basic Examples](Basic-Examples)** - Simple usage examples
- **[REST API Tutorial](REST-API-Tutorial)** - Build a REST API
- **[Web Application Tutorial](Web-Application-Tutorial)** - Build a web app with JHP
- **[Best Practices](Best-Practices)** - Recommended patterns and practices

## 📖 About

Java WebServer is a lightweight, educational HTTP server implementation that demonstrates:

- **Raw Socket Programming** - Built on `ServerSocket` with multithreaded connection handling
- **HTTP/1.1 Protocol** - Custom HTTP parsing and response generation
- **Flexible Routing** - Multiple router types for different use cases
- **Template Engine** - Integrated JHP for server-side rendering
- **Zero Dependencies** - Pure Java implementation (except JHP library)

## 🎯 Key Features

| Feature | Description |
|---------|-------------|
| **Multiple Router Types** | `HybridRouter`, `ApiRouter`, `StaticRouter` for different needs |
| **Session Management** | Complete session system with In-Memory, File, and SQLite storage |
| **Cookie Support** | Full HTTP cookie implementation with security attributes |
| **Logger System** | Thread-safe, color-coded logging with multiple levels |
| **JHP Templates** | Server-side rendering with automatic `.jhp` file detection |
| **Static File Serving** | Automatic MIME type detection and directory indexing |
| **Request Parsing** | Full support for headers, query params, and body parsing |
| **Response Builders** | Fluent API for text, JSON, redirects, and file responses |
| **Multithreaded** | Concurrent request handling with configurable thread pool |
| **Extensible** | Clean architecture for easy customization |

## 🏗️ Architecture Overview

```
┌──────────────────────────────────────────────────────────────┐
│                           WebServer                          │
│  ┌──────────────┐   ┌───────────────────┐   ┌──────────────┐ │
│  │ ServerSocket │ → │ ConnectionHandler │ → │ RouteHandler │ │
│  └──────────────┘   └───────────────────┘   └──────────────┘ │
└──────────────────────────────────────────────────────────────┘
                               ↓
            ┌──────────────────┴───────────────────┐
            ↓                                      ↓
    ┌───────────────┐                    ┌─────────────────┐
    │    Router     │                    │   JHP Engine    │
    │  ┌─────────┐  │                    │  ┌───────────┐  │
    │  │ Hybrid  │  │                    │  │ Parser    │  │
    │  │  API    │  │                    │  │ Renderer  │  │
    │  │ Static  │  │                    │  │ Functions │  │
    │  └─────────┘  │                    │  └───────────┘  │
    └───────────────┘                    └─────────────────┘
            ↓                                      ↓
    ┌───────────────────────────────────────────────────────┐
    │                 Request / Response                    │
    │      ┌──────────┐   ┌──────────┐   ┌──────────┐       │
    │      │  Parse   │ → │ Process  │ → │  Build   │       │
    │      └──────────┘   └──────────┘   └──────────┘       │
    └───────────────────────────────────────────────────────┘
```

## 💡 Quick Example

```java
import com.hindbiswas.server.core.WebServer;
import com.hindbiswas.server.http.Response;
import com.hindbiswas.server.routing.HybridRouter;

public class App {
    public static void main(String[] args) {
        WebServer server = new WebServer(8080, "/var/www");
        HybridRouter router = new HybridRouter();

        // Define routes
        router.get("/api/hello", req -> 
            Response.json("{\"message\": \"Hello, World!\"}")
        );

        router.post("/api/echo", req -> 
            Response.json(req.body.get("raw"))
        );

        server.setRouter(router);
        server.start();
    }
}
```

## 📚 Learning Path

**New to Java WebServer?** Follow this learning path:

1. **[Installation](Installation)** - Set up your environment
2. **[Quick Start](Quick-Start)** - Create your first server
3. **[Routing](Routing)** - Learn to define routes
4. **[Request Handling](Request-Handling)** - Process incoming requests
5. **[Response Building](Response-Building)** - Send responses
6. **[JHP Overview](JHP-Overview)** - Start using templates
7. **[REST API Tutorial](REST-API-Tutorial)** - Build a complete API

## 🤝 Contributing

This is an educational project. Contributions are welcome! See the main repository for contribution guidelines.

## 📄 License

MIT License - See LICENSE file for details

---

**Ready to get started?** → [Installation Guide](Installation)
