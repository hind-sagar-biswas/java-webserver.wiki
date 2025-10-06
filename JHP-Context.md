Deep dive into the Context system for passing data to JHP templates.

## Table of Contents

- [What is Context?](#what-is-context)
- [Creating Context](#creating-context)
- [Adding Data](#adding-data)
- [System Variables](#system-variables)
- [Context Merging](#context-merging)
- [Best Practices](#best-practices)

## What is Context?

The `Context` class is a container that holds data passed to JHP templates. It acts as a bridge between your Java code and template expressions.

### Context Flow

```
Java Code → Context → JHP Template → Rendered HTML
```

**Example:**

```java
// Java
Context context = new Context();
context.add("name", "Alice");

// Template
{{ name }}

// Output
Alice
```

## Creating Context

### Empty Context

```java
Context context = new Context();
```

Creates an empty context with no data.

### Context with Request

```java
Context context = new Context(request);
```

Creates a context pre-populated with request data:
- `__server` - Server information
- `__header` - Request headers
- `__get` - Query parameters
- `__post` - POST body data

### Usage Examples

```java
// Empty context
router.get("/page", req -> {
    Context context = new Context();
    context.add("message", "Hello!");
    
    return Response.render(new File("www/page.jhp"), context);
});

// With request
router.get("/info", req -> {
    Context context = new Context(req);
    context.add("title", "Request Info");
    
    return Response.render(new File("www/info.jhp"), context);
});
```

## Adding Data

### Basic Types

```java
Context context = new Context();

// String
context.add("name", "Alice");
context.add("email", "alice@example.com");

// Integer
context.add("age", 30);
context.add("count", 42);

// Double
context.add("price", 19.99);
context.add("rating", 4.5);

// Boolean
context.add("isActive", true);
context.add("isAdmin", false);
```

### Objects

```java
// Objects (toString() will be called)
User user = new User("Alice", "alice@example.com");
context.add("user", user);

// Date
Date now = new Date();
context.add("timestamp", now);
```

### Collections

```java
// List
List<String> items = Arrays.asList("Item 1", "Item 2", "Item 3");
context.add("items", items);

// Map
Map<String, Object> settings = new HashMap<>();
settings.put("theme", "dark");
settings.put("language", "en");
context.add("settings", settings);
```

### Nested Data

```java
// Nested map
Map<String, Object> address = new HashMap<>();
address.put("city", "New York");
address.put("country", "USA");

Map<String, Object> user = new HashMap<>();
user.put("name", "Alice");
user.put("email", "alice@example.com");
user.put("address", address);

context.add("user", user);
```

**Template access:**
```html
{{ user.name }}
{{ user.email }}
{{ user.address.city }}
{{ user.address.country }}
```

## System Variables

When creating context with `new Context(request)`, these variables are automatically available:

### __server

Server and request information:

```java
// Available in template
{{ __server.method }}   // "GET", "POST", etc.
{{ __server.path }}     // "/api/users"
{{ __server.version }}  // "HTTP/1.1"
```

**Example:**
```html
<!DOCTYPE html>
<html>
<body>
    <h1>Request Information</h1>
    <p>Method: {{ __server.method }}</p>
    <p>Path: {{ __server.path }}</p>
    <p>Version: {{ __server.version }}</p>
</body>
</html>
```

### __header

Request headers:

```java
// Available in template
{{ __header.user-agent }}
{{ __header.content-type }}
{{ __header.accept }}
{{ __header.authorization }}
```

**Example:**
```html
<div class="debug">
    <h2>Headers</h2>
    <p>User-Agent: {{ __header.user-agent }}</p>
    <p>Accept: {{ __header.accept }}</p>
    <p>Content-Type: {{ __header.content-type }}</p>
</div>
```

### __get

Query parameters from URL:

```java
// URL: /search?q=java&page=2&limit=10

// Available in template
{{ __get.q }}      // "java"
{{ __get.page }}   // "2"
{{ __get.limit }}  // "10"
```

**Example:**
```html
<h1>Search Results for "{{ __get.q }}"</h1>
<p>Page {{ __get.page }} of {{ __get.totalPages }}</p>
<p>Showing {{ __get.limit }} results per page</p>
```

### __post

POST request body data:

```java
// POST body: username=alice&email=alice@example.com

// Available in template
{{ __post.username }}  // "alice"
{{ __post.email }}     // "alice@example.com"
```

**Example:**
```html
<div class="confirmation">
    <h2>Form Submitted</h2>
    <p>Username: {{ __post.username }}</p>
    <p>Email: {{ __post.email }}</p>
</div>
```

### System Variables Example

```java
router.get("/debug", req -> {
    Context context = new Context(req);
    context.add("title", "Debug Information");
    
    return Response.render(new File("www/debug.jhp"), context);
});
```

**Template (debug.jhp):**
```html
<!DOCTYPE html>
<html>
<head>
    <title>{{ title }}</title>
</head>
<body>
    <h1>{{ title }}</h1>
    
    <section>
        <h2>Server</h2>
        <ul>
            <li>Method: {{ __server.method }}</li>
            <li>Path: {{ __server.path }}</li>
            <li>Version: {{ __server.version }}</li>
        </ul>
    </section>
    
    <section>
        <h2>Headers</h2>
        <ul>
            <li>User-Agent: {{ __header.user-agent }}</li>
            <li>Accept: {{ __header.accept }}</li>
        </ul>
    </section>
    
    <section>
        <h2>Query Parameters</h2>
        <p>Search: {{ __get.q }}</p>
        <p>Page: {{ __get.page }}</p>
    </section>
</body>
</html>
```

## Reserved Keys

Keys starting with `__` (double underscore) are reserved for system use.

### Allowed

```java
context.add("username", "Alice");
context.add("user_name", "Alice");
context.add("_private", "value");  // Single underscore OK
```

### Not Allowed

```java
// ❌ Throws IllegalArgumentException
context.add("__custom", "value");
context.add("__myvar", "value");
```

### Why Reserved?

System variables like `__server`, `__header`, `__get`, and `__post` use the `__` prefix to avoid conflicts with your custom variables.

## Context Merging

Merge multiple contexts together:

```java
Context baseContext = new Context();
baseContext.add("siteName", "My Site");
baseContext.add("year", 2025);

Context pageContext = new Context();
pageContext.add("title", "Home");
pageContext.add("content", "Welcome!");

// Merge pageContext into baseContext
baseContext.merge(pageContext);

// Now baseContext has all variables
// siteName, year, title, content
```

### Merge Example

```java
// Base context with common data
private Context createBaseContext(Request req) {
    Context context = new Context(req);
    context.add("siteName", "My Website");
    context.add("year", 2025);
    context.add("version", "1.0");
    return context;
}

// Page-specific route
router.get("/about", req -> {
    Context context = createBaseContext(req);
    context.add("title", "About Us");
    context.add("content", "We are a company...");
    
    return Response.render(new File("www/about.jhp"), context);
});

router.get("/contact", req -> {
    Context context = createBaseContext(req);
    context.add("title", "Contact");
    context.add("email", "contact@example.com");
    
    return Response.render(new File("www/contact.jhp"), context);
});
```

## Advanced Context Patterns

### Context Builder Pattern

```java
public class ContextBuilder {
    private final Context context;
    
    public ContextBuilder(Request request) {
        this.context = new Context(request);
    }
    
    public ContextBuilder withTitle(String title) {
        context.add("title", title);
        return this;
    }
    
    public ContextBuilder withUser(User user) {
        context.add("username", user.getName());
        context.add("email", user.getEmail());
        context.add("isAdmin", user.isAdmin());
        return this;
    }
    
    public ContextBuilder withStats(int users, int posts) {
        context.add("userCount", users);
        context.add("postCount", posts);
        return this;
    }
    
    public Context build() {
        return context;
    }
}

// Usage
router.get("/dashboard", req -> {
    Context context = new ContextBuilder(req)
        .withTitle("Dashboard")
        .withUser(currentUser)
        .withStats(42, 156)
        .build();
    
    return Response.render(new File("www/dashboard.jhp"), context);
});
```

### Context Factory

```java
public class ContextFactory {
    public static Context createPageContext(Request req, String title) {
        Context context = new Context(req);
        context.add("title", title);
        context.add("siteName", "My Website");
        context.add("year", 2025);
        return context;
    }
    
    public static Context createUserContext(Request req, User user) {
        Context context = createPageContext(req, "Profile");
        context.add("username", user.getName());
        context.add("email", user.getEmail());
        context.add("role", user.getRole());
        return context;
    }
    
    public static Context createAdminContext(Request req) {
        Context context = createPageContext(req, "Admin Panel");
        context.add("isAdmin", true);
        context.add("permissions", "all");
        return context;
    }
}

// Usage
router.get("/profile", req -> {
    User user = getCurrentUser(req);
    Context context = ContextFactory.createUserContext(req, user);
    
    return Response.render(new File("www/profile.jhp"), context);
});
```

### Context with Database Data

```java
router.get("/users", req -> {
    try {
        Context context = new Context(req);
        context.add("title", "User List");
        
        // Fetch from database
        List<User> users = userRepository.findAll();
        context.add("userCount", users.size());
        
        // Add user data
        for (int i = 0; i < users.size(); i++) {
            User user = users.get(i);
            context.add("user" + i + "Name", user.getName());
            context.add("user" + i + "Email", user.getEmail());
        }
        
        return Response.render(new File("www/users.jhp"), context);
    } catch (Exception e) {
        return Response.error(500);
    }
});
```

### Context with Calculations

```java
router.get("/report", req -> {
    Context context = new Context(req);
    context.add("title", "Sales Report");
    
    // Fetch data
    double totalSales = 15000.50;
    double lastMonth = 12000.00;
    int orderCount = 42;
    
    // Add raw data
    context.add("totalSales", totalSales);
    context.add("lastMonth", lastMonth);
    context.add("orderCount", orderCount);
    
    // Add calculated data
    double growth = ((totalSales - lastMonth) / lastMonth) * 100;
    context.add("growth", Math.round(growth * 100.0) / 100.0);
    
    double avgOrder = totalSales / orderCount;
    context.add("avgOrder", Math.round(avgOrder * 100.0) / 100.0);
    
    return Response.render(new File("www/report.jhp"), context);
});
```

## Best Practices

### 1. Use Descriptive Keys

✅ **Good:**
```java
context.add("userName", "Alice");
context.add("userEmail", "alice@example.com");
context.add("totalOrders", 42);
```

❌ **Bad:**
```java
context.add("u", "Alice");
context.add("e", "alice@example.com");
context.add("t", 42);
```

### 2. Prepare Data in Java

✅ **Good:**
```java
// Calculate in Java
double finalPrice = price * (1 - discount / 100.0);
context.add("finalPrice", finalPrice);
```

```html
<!-- Simple display in template -->
<p>Price: ${{ finalPrice }}</p>
```

❌ **Bad:**
```html
<!-- Complex calculation in template -->
<p>Price: ${{ price * (1 - discount / 100) }}</p>
```

### 3. Use Context with Request

✅ **Good:**
```java
// Include request data
Context context = new Context(req);
context.add("title", "Page Title");
```

❌ **Bad:**
```java
// Missing request data
Context context = new Context();
context.add("title", "Page Title");
// No access to __server, __header, etc.
```

### 4. Validate Data Before Adding

✅ **Good:**
```java
String name = req.params.get("name");
if (name != null && !name.isEmpty()) {
    context.add("userName", name);
} else {
    context.add("userName", "Guest");
}
```

### 5. Use Type-Safe Values

✅ **Good:**
```java
context.add("count", 42);           // Integer
context.add("price", 19.99);        // Double
context.add("isActive", true);      // Boolean
```

❌ **Bad:**
```java
context.add("count", "42");         // String instead of Integer
context.add("price", "19.99");      // String instead of Double
context.add("isActive", "true");    // String instead of Boolean
```

### 6. Group Related Data

✅ **Good:**
```java
Map<String, Object> user = new HashMap<>();
user.put("name", "Alice");
user.put("email", "alice@example.com");
user.put("role", "admin");
context.add("user", user);
```

```html
{{ user.name }}
{{ user.email }}
{{ user.role }}
```

## Complete Examples

### User Profile Page

```java
router.get("/profile", req -> {
    String userId = req.params.get("id");
    
    if (userId == null) {
        return Response.redirect("/login");
    }
    
    try {
        // Fetch user data
        User user = userService.getUser(userId);
        
        Context context = new Context(req);
        context.add("title", "User Profile");
        context.add("userName", user.getName());
        context.add("userEmail", user.getEmail());
        context.add("memberSince", user.getCreatedAt());
        context.add("postCount", user.getPostCount());
        context.add("isActive", user.isActive());
        context.add("role", user.getRole());
        
        return Response.render(new File("www/profile.jhp"), context);
    } catch (Exception e) {
        return Response.error(404);
    }
});
```

### Dashboard with Statistics

```java
router.get("/dashboard", req -> {
    try {
        Context context = new Context(req);
        context.add("title", "Dashboard");
        
        // Fetch statistics
        int totalUsers = userService.count();
        int activeUsers = userService.countActive();
        double revenue = orderService.getTotalRevenue();
        int todayOrders = orderService.countToday();
        
        context.add("totalUsers", totalUsers);
        context.add("activeUsers", activeUsers);
        context.add("revenue", Math.round(revenue * 100.0) / 100.0);
        context.add("todayOrders", todayOrders);
        
        // Calculate percentages
        double activePercent = (double) activeUsers / totalUsers * 100;
        context.add("activePercent", Math.round(activePercent));
        
        return Response.render(new File("www/dashboard.jhp"), context);
    } catch (Exception e) {
        return Response.error(500);
    }
});
```

### Search Results Page

```java
router.get("/search", req -> {
    String query = req.params.getOrDefault("q", "");
    int page = Integer.parseInt(req.params.getOrDefault("page", "1"));
    int limit = 10;
    
    try {
        Context context = new Context(req);
        context.add("title", "Search Results");
        context.add("query", query);
        context.add("currentPage", page);
        context.add("pageSize", limit);
        
        // Perform search
        List<SearchResult> results = searchService.search(query, page, limit);
        int totalResults = searchService.countResults(query);
        
        context.add("resultCount", totalResults);
        context.add("totalPages", (int) Math.ceil((double) totalResults / limit));
        
        // Add results (simplified)
        context.add("hasResults", !results.isEmpty());
        
        return Response.render(new File("www/search.jhp"), context);
    } catch (Exception e) {
        return Response.error(500);
    }
});
```

## Next Steps

- **[JHP Functions](JHP-Functions)** - Complete function reference
- **[JHP Syntax](JHP-Syntax)** - Expression syntax guide
- **[Web Application Tutorial](Web-Application-Tutorial)** - Build with JHP

---

**Need examples?** → [Basic Examples](Basic-Examples)
