Build a complete RESTful API with Java WebServer from scratch.

## Table of Contents

- [What We'll Build](#what-well-build)
- [Project Setup](#project-setup)
- [Data Model](#data-model)
- [CRUD Operations](#crud-operations)
- [Testing the API](#testing-the-api)
- [Error Handling](#error-handling)
- [Final Code](#final-code)

## What We'll Build

A complete REST API for managing a blog with:
- **Posts** - Create, read, update, delete blog posts
- **Comments** - Add comments to posts
- **Validation** - Input validation and error handling
- **Status Codes** - Proper HTTP status codes

### API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/posts` | List all posts |
| GET | `/api/posts/show?id=1` | Get single post |
| POST | `/api/posts` | Create new post |
| PUT | `/api/posts/update?id=1` | Update post |
| DELETE | `/api/posts/delete?id=1` | Delete post |
| GET | `/api/posts/comments?id=1` | Get post comments |
| POST | `/api/posts/comments?id=1` | Add comment |

## Project Setup

### 1. Create Project Structure

```
blog-api/
├── pom.xml
└── src/
    └── main/
        └── java/
            └── com/
                └── example/
                    ├── App.java
                    ├── model/
                    │   ├── Post.java
                    │   └── Comment.java
                    └── controller/
                        └── PostController.java
```

### 2. Configure pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>blog-api</artifactId>
    <version>1.0.0</version>

    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
    </properties>

    <repositories>
        <repository>
            <id>github</id>
            <url>https://maven.pkg.github.com/hind-sagar-biswas/java-webserver</url>
        </repository>
    </repositories>

    <dependencies>
        <dependency>
            <groupId>com.github.hind-sagar-biswas</groupId>
            <artifactId>java-webserver</artifactId>
            <version>1.2.0</version>
        </dependency>
    </dependencies>
</project>
```

## Data Model

### Post Model

```java
package com.example.model;

import java.util.ArrayList;
import java.util.List;

public class Post {
    private int id;
    private String title;
    private String content;
    private String author;
    private long createdAt;
    private List<Comment> comments;
    
    public Post(int id, String title, String content, String author) {
        this.id = id;
        this.title = title;
        this.content = content;
        this.author = author;
        this.createdAt = System.currentTimeMillis();
        this.comments = new ArrayList<>();
    }
    
    // Getters and setters
    public int getId() { return id; }
    public String getTitle() { return title; }
    public void setTitle(String title) { this.title = title; }
    public String getContent() { return content; }
    public void setContent(String content) { this.content = content; }
    public String getAuthor() { return author; }
    public long getCreatedAt() { return createdAt; }
    public List<Comment> getComments() { return comments; }
    
    public void addComment(Comment comment) {
        comments.add(comment);
    }
    
    public String toJson() {
        return "{" +
            "\"id\":" + id + "," +
            "\"title\":\"" + escapeJson(title) + "\"," +
            "\"content\":\"" + escapeJson(content) + "\"," +
            "\"author\":\"" + escapeJson(author) + "\"," +
            "\"createdAt\":" + createdAt + "," +
            "\"commentCount\":" + comments.size() +
            "}";
    }
    
    public String toJsonDetailed() {
        StringBuilder commentsJson = new StringBuilder("[");
        for (int i = 0; i < comments.size(); i++) {
            commentsJson.append(comments.get(i).toJson());
            if (i < comments.size() - 1) commentsJson.append(",");
        }
        commentsJson.append("]");
        
        return "{" +
            "\"id\":" + id + "," +
            "\"title\":\"" + escapeJson(title) + "\"," +
            "\"content\":\"" + escapeJson(content) + "\"," +
            "\"author\":\"" + escapeJson(author) + "\"," +
            "\"createdAt\":" + createdAt + "," +
            "\"comments\":" + commentsJson +
            "}";
    }
    
    private String escapeJson(String str) {
        return str.replace("\"", "\\\"").replace("\n", "\\n");
    }
}
```

### Comment Model

```java
package com.example.model;

public class Comment {
    private int id;
    private String author;
    private String content;
    private long createdAt;
    
    public Comment(int id, String author, String content) {
        this.id = id;
        this.author = author;
        this.content = content;
        this.createdAt = System.currentTimeMillis();
    }
    
    public int getId() { return id; }
    public String getAuthor() { return author; }
    public String getContent() { return content; }
    public long getCreatedAt() { return createdAt; }
    
    public String toJson() {
        return "{" +
            "\"id\":" + id + "," +
            "\"author\":\"" + escapeJson(author) + "\"," +
            "\"content\":\"" + escapeJson(content) + "\"," +
            "\"createdAt\":" + createdAt +
            "}";
    }
    
    private String escapeJson(String str) {
        return str.replace("\"", "\\\"").replace("\n", "\\n");
    }
}
```

## CRUD Operations

### Post Controller

```java
package com.example.controller;

import com.example.model.Comment;
import com.example.model.Post;
import com.hindbiswas.server.http.Request;
import com.hindbiswas.server.http.Response;

import java.util.ArrayList;
import java.util.List;

public class PostController {
    private static List<Post> posts = new ArrayList<>();
    private static int nextPostId = 1;
    private static int nextCommentId = 1;
    
    // List all posts
    public static Response listPosts(Request req) {
        StringBuilder json = new StringBuilder("[");
        for (int i = 0; i < posts.size(); i++) {
            json.append(posts.get(i).toJson());
            if (i < posts.size() - 1) json.append(",");
        }
        json.append("]");
        
        return Response.json(json.toString());
    }
    
    // Get single post
    public static Response getPost(Request req) {
        String idStr = req.params.get("id");
        
        if (idStr == null) {
            return Response.json("{\"error\":\"Missing id parameter\"}", 400);
        }
        
        try {
            int id = Integer.parseInt(idStr);
            
            for (Post post : posts) {
                if (post.getId() == id) {
                    return Response.json(post.toJsonDetailed());
                }
            }
            
            return Response.json("{\"error\":\"Post not found\"}", 404);
            
        } catch (NumberFormatException e) {
            return Response.json("{\"error\":\"Invalid id format\"}", 400);
        }
    }
    
    // Create post
    public static Response createPost(Request req) {
        String title = req.body.get("title");
        String content = req.body.get("content");
        String author = req.body.get("author");
        
        // Validation
        if (title == null || title.trim().isEmpty()) {
            return Response.json("{\"error\":\"Title is required\"}", 400);
        }
        
        if (content == null || content.trim().isEmpty()) {
            return Response.json("{\"error\":\"Content is required\"}", 400);
        }
        
        if (author == null || author.trim().isEmpty()) {
            return Response.json("{\"error\":\"Author is required\"}", 400);
        }
        
        // Create post
        Post post = new Post(nextPostId++, title, content, author);
        posts.add(post);
        
        return Response.json(post.toJson(), 201);
    }
    
    // Update post
    public static Response updatePost(Request req) {
        String idStr = req.params.get("id");
        
        if (idStr == null) {
            return Response.json("{\"error\":\"Missing id parameter\"}", 400);
        }
        
        try {
            int id = Integer.parseInt(idStr);
            
            for (Post post : posts) {
                if (post.getId() == id) {
                    // Update fields if provided
                    if (req.body.containsKey("title")) {
                        String title = req.body.get("title");
                        if (title != null && !title.trim().isEmpty()) {
                            post.setTitle(title);
                        }
                    }
                    
                    if (req.body.containsKey("content")) {
                        String content = req.body.get("content");
                        if (content != null && !content.trim().isEmpty()) {
                            post.setContent(content);
                        }
                    }
                    
                    return Response.json(post.toJson());
                }
            }
            
            return Response.json("{\"error\":\"Post not found\"}", 404);
            
        } catch (NumberFormatException e) {
            return Response.json("{\"error\":\"Invalid id format\"}", 400);
        }
    }
    
    // Delete post
    public static Response deletePost(Request req) {
        String idStr = req.params.get("id");
        
        if (idStr == null) {
            return Response.json("{\"error\":\"Missing id parameter\"}", 400);
        }
        
        try {
            int id = Integer.parseInt(idStr);
            
            boolean removed = posts.removeIf(post -> post.getId() == id);
            
            if (removed) {
                return Response.json("{\"deleted\":true}");
            } else {
                return Response.json("{\"error\":\"Post not found\"}", 404);
            }
            
        } catch (NumberFormatException e) {
            return Response.json("{\"error\":\"Invalid id format\"}", 400);
        }
    }
    
    // Get post comments
    public static Response getComments(Request req) {
        String idStr = req.params.get("id");
        
        if (idStr == null) {
            return Response.json("{\"error\":\"Missing id parameter\"}", 400);
        }
        
        try {
            int id = Integer.parseInt(idStr);
            
            for (Post post : posts) {
                if (post.getId() == id) {
                    List<Comment> comments = post.getComments();
                    StringBuilder json = new StringBuilder("[");
                    for (int i = 0; i < comments.size(); i++) {
                        json.append(comments.get(i).toJson());
                        if (i < comments.size() - 1) json.append(",");
                    }
                    json.append("]");
                    
                    return Response.json(json.toString());
                }
            }
            
            return Response.json("{\"error\":\"Post not found\"}", 404);
            
        } catch (NumberFormatException e) {
            return Response.json("{\"error\":\"Invalid id format\"}", 400);
        }
    }
    
    // Add comment
    public static Response addComment(Request req) {
        String idStr = req.params.get("id");
        
        if (idStr == null) {
            return Response.json("{\"error\":\"Missing id parameter\"}", 400);
        }
        
        String author = req.body.get("author");
        String content = req.body.get("content");
        
        if (author == null || author.trim().isEmpty()) {
            return Response.json("{\"error\":\"Author is required\"}", 400);
        }
        
        if (content == null || content.trim().isEmpty()) {
            return Response.json("{\"error\":\"Content is required\"}", 400);
        }
        
        try {
            int id = Integer.parseInt(idStr);
            
            for (Post post : posts) {
                if (post.getId() == id) {
                    Comment comment = new Comment(nextCommentId++, author, content);
                    post.addComment(comment);
                    
                    return Response.json(comment.toJson(), 201);
                }
            }
            
            return Response.json("{\"error\":\"Post not found\"}", 404);
            
        } catch (NumberFormatException e) {
            return Response.json("{\"error\":\"Invalid id format\"}", 400);
        }
    }
}
```

## Main Application

```java
package com.example;

import com.example.controller.PostController;
import com.hindbiswas.server.core.WebServer;
import com.hindbiswas.server.http.Response;
import com.hindbiswas.server.routing.ApiRouter;

public class App {
    public static void main(String[] args) {
        WebServer server = new WebServer(8080);
        ApiRouter router = new ApiRouter();
        
        // Health check
        router.get("/api/health", req -> 
            Response.json("{\"status\":\"healthy\",\"timestamp\":" + 
                          System.currentTimeMillis() + "}")
        );
        
        // Post routes
        router.get("/api/posts", PostController::listPosts);
        router.get("/api/posts/show", PostController::getPost);
        router.post("/api/posts", PostController::createPost);
        router.put("/api/posts/update", PostController::updatePost);
        router.delete("/api/posts/delete", PostController::deletePost);
        
        // Comment routes
        router.get("/api/posts/comments", PostController::getComments);
        router.post("/api/posts/comments", PostController::addComment);
        
        // 404 handler
        router.get("/*", req -> Response.jsonError(404));
        
        server.setRouter(router);
        
        System.out.println("========================================");
        System.out.println("Blog API Server");
        System.out.println("========================================");
        System.out.println("URL: http://localhost:8080");
        System.out.println();
        System.out.println("Endpoints:");
        System.out.println("  GET    /api/health");
        System.out.println("  GET    /api/posts");
        System.out.println("  GET    /api/posts/show?id=1");
        System.out.println("  POST   /api/posts");
        System.out.println("  PUT    /api/posts/update?id=1");
        System.out.println("  DELETE /api/posts/delete?id=1");
        System.out.println("  GET    /api/posts/comments?id=1");
        System.out.println("  POST   /api/posts/comments?id=1");
        System.out.println("========================================");
        
        server.start();
    }
}
```

## Testing the API

### Using cURL

#### Health Check

```bash
curl http://localhost:8080/api/health
```

#### Create Posts

```bash
# Create first post
curl -X POST http://localhost:8080/api/posts \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "title=First Post&content=This is my first blog post&author=Alice"

# Create second post
curl -X POST http://localhost:8080/api/posts \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "title=Second Post&content=Another great post&author=Bob"
```

#### List Posts

```bash
curl http://localhost:8080/api/posts
```

#### Get Single Post

```bash
curl http://localhost:8080/api/posts/show?id=1
```

#### Update Post

```bash
curl -X PUT http://localhost:8080/api/posts/update?id=1 \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "title=Updated Title&content=Updated content"
```

#### Add Comment

```bash
curl -X POST http://localhost:8080/api/posts/comments?id=1 \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "author=Charlie&content=Great post!"
```

#### Get Comments

```bash
curl http://localhost:8080/api/posts/comments?id=1
```

#### Delete Post

```bash
curl -X DELETE http://localhost:8080/api/posts/delete?id=1
```

### Using Postman

1. **Create Collection** - "Blog API"
2. **Add Requests:**
   - GET Health Check
   - GET List Posts
   - POST Create Post
   - GET Get Post
   - PUT Update Post
   - DELETE Delete Post
   - POST Add Comment
   - GET Get Comments

## Error Handling

The API returns appropriate status codes:

| Status | Meaning | When |
|--------|---------|------|
| 200 | OK | Successful GET, PUT, DELETE |
| 201 | Created | Successful POST |
| 400 | Bad Request | Missing/invalid parameters |
| 404 | Not Found | Resource not found |
| 500 | Internal Error | Server error |

**Error Response Format:**
```json
{
  "error": "Error message here"
}
```

## Run the Application

```bash
# Compile
mvn compile

# Run
mvn exec:java -Dexec.mainClass="com.example.App"
```

## Next Steps

### Enhancements

1. **Add Pagination**
```java
router.get("/api/posts", req -> {
    int page = Integer.parseInt(req.params.getOrDefault("page", "1"));
    int limit = Integer.parseInt(req.params.getOrDefault("limit", "10"));
    // Implement pagination
});
```

2. **Add Search**
```java
router.get("/api/posts/search", req -> {
    String query = req.params.get("q");
    // Search posts by title/content
});
```

3. **Add Authentication**
```java
private static boolean isAuthenticated(Request req) {
    String token = req.headers.get("authorization");
    return token != null && token.equals("Bearer secret-token");
}
```

4. **Add Database**
- Use JDBC for database connectivity
- Implement proper data persistence
- Add connection pooling

## Complete Working Example

The complete code is ready to run! Just:

1. Create the project structure
2. Copy the code files
3. Run `mvn compile`
4. Run `mvn exec:java -Dexec.mainClass="com.example.App"`
5. Test with cURL or Postman

## Learn More

- **[Basic Examples](Basic-Examples)** - More examples
- **[Best Practices](Best-Practices)** - API best practices
- **[Error Handling](Error-Handling)** - Advanced error handling

---

**Congratulations!** You've built a complete REST API with Java WebServer! 🎉
