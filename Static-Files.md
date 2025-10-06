Learn how to serve static files efficiently with Java WebServer.

## Table of Contents

- [Overview](#overview)
- [Web Root Configuration](#web-root-configuration)
- [File Serving](#file-serving)
- [MIME Types](#mime-types)
- [Directory Index](#directory-index)
- [Best Practices](#best-practices)

## Overview

Java WebServer can automatically serve static files (HTML, CSS, JavaScript, images, etc.) from a designated web root directory.

### How It Works

```
Request: GET /css/style.css
         ↓
Web Root: /var/www
         ↓
File Path: /var/www/css/style.css
         ↓
Response: File content with correct MIME type
```

## Web Root Configuration

### Setting Web Root

```java
// Default: current directory
WebServer server = new WebServer();

// Custom web root
WebServer server = new WebServer("www");

// Absolute path
WebServer server = new WebServer("/var/www/html");

// With port
WebServer server = new WebServer(8080, "www");
```

### Web Root Structure

```
www/
├── index.html
├── about.html
├── css/
│   ├── style.css
│   └── responsive.css
├── js/
│   ├── app.js
│   └── utils.js
├── images/
│   ├── logo.png
│   └── banner.jpg
└── downloads/
    └── document.pdf
```

### Accessing Web Root

```java
try {
    String webRoot = server.getWebRoot();
    System.out.println("Serving files from: " + webRoot);
} catch (IOException e) {
    e.printStackTrace();
}
```

## File Serving

### Automatic File Serving

With `HybridRouter` or `StaticRouter`, files are served automatically:

```java
WebServer server = new WebServer(8080, "www");
HybridRouter router = new HybridRouter();

server.setRouter(router);
server.start();

// Now accessible:
// http://localhost:8080/index.html
// http://localhost:8080/css/style.css
// http://localhost:8080/js/app.js
// http://localhost:8080/images/logo.png
```

### Router Behavior

#### HybridRouter

Checks routes first, then serves static files:

```java
HybridRouter router = new HybridRouter();

// API route takes precedence
router.get("/api/data", req -> Response.json("[...]"));

// Unmatched routes serve static files
// GET /index.html → serves www/index.html
// GET /api/data → returns JSON (not file)
```

#### StaticRouter

Only serves static files:

```java
StaticRouter router = new StaticRouter();

// All requests serve static files
// GET /index.html → serves www/index.html
// GET /css/style.css → serves www/css/style.css
// No custom routes allowed
```

#### ApiRouter

No static file serving:

```java
ApiRouter router = new ApiRouter();

// Only defined routes work
router.get("/api/data", req -> Response.json("[...]"));

// GET /index.html → 404 Not Found
```

### Manual File Serving

Serve files programmatically:

```java
router.get("/download", req -> {
    try {
        File file = new File("www/document.pdf");
        return Response.file(file);
    } catch (IOException e) {
        return Response.error(404);
    }
});
```

## MIME Types

### Automatic Detection

The server automatically detects MIME types based on file extensions:

```java
// HTML
GET /index.html
Content-Type: text/html

// CSS
GET /style.css
Content-Type: text/css

// JavaScript
GET /app.js
Content-Type: application/javascript

// Images
GET /logo.png
Content-Type: image/png

GET /photo.jpg
Content-Type: image/jpeg

// JSON
GET /data.json
Content-Type: application/json

// PDF
GET /document.pdf
Content-Type: application/pdf
```

### Supported MIME Types

| Extension | MIME Type | Category |
|-----------|-----------|----------|
| `.html`, `.htm` | `text/html` | HTML |
| `.css` | `text/css` | Stylesheet |
| `.js` | `application/javascript` | JavaScript |
| `.json` | `application/json` | JSON |
| `.xml` | `application/xml` | XML |
| `.txt` | `text/plain` | Text |
| `.png` | `image/png` | Image |
| `.jpg`, `.jpeg` | `image/jpeg` | Image |
| `.gif` | `image/gif` | Image |
| `.svg` | `image/svg+xml` | Image |
| `.ico` | `image/x-icon` | Icon |
| `.pdf` | `application/pdf` | Document |
| `.zip` | `application/zip` | Archive |
| `.mp4` | `video/mp4` | Video |
| `.mp3` | `audio/mpeg` | Audio |
| `.woff`, `.woff2` | `font/woff`, `font/woff2` | Font |

### Default MIME Type

Unknown file types default to `application/octet-stream`:

```java
GET /unknown.xyz
Content-Type: application/octet-stream
```

## Directory Index

### Index File Behavior

When requesting a directory, the server looks for `index.html`:

```
www/
├── index.html
└── about/
    └── index.html
```

```java
GET /
→ Serves: www/index.html

GET /about/
→ Serves: www/about/index.html

GET /about
→ Serves: www/about/index.html (if directory exists)
```

### No Index File

If no `index.html` exists, returns 404:

```
www/
└── css/
    └── style.css
```

```java
GET /css/
→ 404 Not Found (no index.html in css/)
```

## Common Patterns

### Serving a Website

```java
public class WebsiteServer {
    public static void main(String[] args) {
        WebServer server = new WebServer(8080, "www");
        HybridRouter router = new HybridRouter();
        
        // API endpoints
        router.get("/api/contact", req -> {
            // Handle contact form
            return Response.json("{\"sent\": true}");
        });
        
        // All other requests serve static files
        server.setRouter(router);
        server.start();
    }
}
```

**Directory Structure:**
```
www/
├── index.html
├── about.html
├── contact.html
├── css/
│   └── style.css
└── js/
    └── app.js
```

### Single Page Application (SPA)

```java
public class SPAServer {
    public static void main(String[] args) {
        WebServer server = new WebServer(8080, "www");
        HybridRouter router = new HybridRouter();
        
        // API routes
        router.get("/api/data", req -> Response.json("[...]"));
        router.post("/api/data", req -> Response.json("{...}"));
        
        // Serve index.html for all non-API routes (SPA routing)
        router.get("/*", req -> {
            try {
                return Response.file(new File("www/index.html"));
            } catch (IOException e) {
                return Response.error(404);
            }
        });
        
        server.setRouter(router);
        server.start();
    }
}
```

### File Download Server

```java
public class FileServer {
    public static void main(String[] args) {
        WebServer server = new WebServer(8080, "files");
        HybridRouter router = new HybridRouter();
        
        // List files
        router.get("/api/files", req -> {
            File dir = new File("files");
            String[] files = dir.list();
            
            StringBuilder json = new StringBuilder("[");
            for (int i = 0; i < files.length; i++) {
                json.append("\"").append(files[i]).append("\"");
                if (i < files.length - 1) json.append(",");
            }
            json.append("]");
            
            return Response.json(json.toString());
        });
        
        // Download file
        router.get("/download", req -> {
            String filename = req.params.get("file");
            
            if (filename == null) {
                return Response.jsonError(400);
            }
            
            try {
                File file = new File("files/" + filename);
                
                if (!file.exists() || !file.isFile()) {
                    return Response.error(404);
                }
                
                return Response.file(file);
            } catch (IOException e) {
                return Response.error(500);
            }
        });
        
        server.setRouter(router);
        server.start();
    }
}
```

### Image Gallery

```java
public class ImageGallery {
    public static void main(String[] args) {
        WebServer server = new WebServer(8080, "gallery");
        HybridRouter router = new HybridRouter();
        
        // Gallery page
        router.get("/", req -> {
            try {
                return Response.file(new File("gallery/index.html"));
            } catch (IOException e) {
                return Response.error(404);
            }
        });
        
        // List images
        router.get("/api/images", req -> {
            File dir = new File("gallery/images");
            String[] images = dir.list((d, name) -> 
                name.endsWith(".jpg") || name.endsWith(".png")
            );
            
            StringBuilder json = new StringBuilder("[");
            for (int i = 0; i < images.length; i++) {
                json.append("\"").append(images[i]).append("\"");
                if (i < images.length - 1) json.append(",");
            }
            json.append("]");
            
            return Response.json(json.toString());
        });
        
        // Images served automatically from gallery/images/
        
        server.setRouter(router);
        server.start();
    }
}
```

## Security Considerations

### Path Traversal Prevention

The server validates file paths to prevent directory traversal attacks:

```java
// ❌ Blocked
GET /../../../etc/passwd
→ 403 Forbidden or 404 Not Found

// ❌ Blocked
GET /files/../../config.properties
→ 403 Forbidden or 404 Not Found
```

### File Validation

Always validate file requests:

```java
router.get("/download", req -> {
    String filename = req.params.get("file");
    
    // Validate filename
    if (filename == null || filename.contains("..") || filename.contains("/")) {
        return Response.jsonError(400);
    }
    
    try {
        File file = new File("downloads/" + filename);
        
        // Check file exists and is within allowed directory
        if (!file.exists() || !file.isFile()) {
            return Response.error(404);
        }
        
        // Check canonical path is within web root
        String canonical = file.getCanonicalPath();
        String webRoot = new File("downloads").getCanonicalPath();
        
        if (!canonical.startsWith(webRoot)) {
            return Response.error(403);
        }
        
        return Response.file(file);
    } catch (IOException e) {
        return Response.error(500);
    }
});
```

### Hidden Files

Consider blocking access to hidden files:

```java
router.get("/files/*", req -> {
    String path = req.path.substring(7); // Remove "/files/"
    
    // Block hidden files
    if (path.startsWith(".")) {
        return Response.error(403);
    }
    
    try {
        File file = new File("files/" + path);
        return Response.file(file);
    } catch (IOException e) {
        return Response.error(404);
    }
});
```

## Performance Tips

### 1. Organize Files Logically

```
www/
├── index.html
├── css/           # All stylesheets
├── js/            # All scripts
├── images/        # All images
├── fonts/         # All fonts
└── downloads/     # Downloadable files
```

### 2. Use Appropriate File Names

✅ **Good:**
```
style.css
app.js
logo.png
user-avatar.jpg
```

❌ **Bad:**
```
style (1).css
my file.js
IMG_20230101.png
```

### 3. Minimize File Sizes

- Minify CSS and JavaScript
- Compress images
- Use appropriate image formats (WebP, SVG)

### 4. Cache Static Assets

Consider implementing caching headers (future enhancement):

```java
// Future: Add cache headers
Response.file(file)
    .withHeader("Cache-Control", "public, max-age=31536000");
```

## Best Practices

### 1. Use Consistent Directory Structure

✅ **Good:**
```
www/
├── css/
├── js/
├── images/
└── fonts/
```

### 2. Serve Static Files from Dedicated Directory

✅ **Good:**
```java
WebServer server = new WebServer(8080, "www");
```

❌ **Bad:**
```java
WebServer server = new WebServer(8080, "."); // Root directory
```

### 3. Use HybridRouter for Mixed Content

```java
// Serve both API and static files
HybridRouter router = new HybridRouter();
router.get("/api/data", req -> Response.json("[...]"));
// Static files served automatically
```

### 4. Validate File Access

Always validate file paths and permissions before serving.

### 5. Use Appropriate MIME Types

Let the server auto-detect MIME types by using correct file extensions.

## Troubleshooting

### File Not Found

**Problem:** `404 Not Found` for existing file

**Solutions:**
1. Check web root path
2. Verify file exists in web root
3. Check file permissions
4. Ensure correct router type (HybridRouter or StaticRouter)

```java
// Debug web root
try {
    System.out.println("Web root: " + server.getWebRoot());
} catch (IOException e) {
    e.printStackTrace();
}
```

### Wrong MIME Type

**Problem:** File served with incorrect Content-Type

**Solution:** Rename file with correct extension:
```
script.txt → script.js
style.txt → style.css
```

### Directory Listing Not Working

**Problem:** Accessing directory shows 404

**Solution:** Add `index.html` to the directory:
```
www/about/
└── index.html  # Required for /about/ to work
```

## Next Steps

- **[JHP Overview](JHP-Overview)** - Dynamic content with templates
- **[Routing](Routing)** - Combine static files with routes
- **[Response Building](Response-Building)** - Manual file serving

---

**Need examples?** → [Basic Examples](Basic-Examples)
