Introduction to JHP (Java Hypertext Preprocessor) - the integrated template engine for Java WebServer.

## Table of Contents

- [What is JHP?](#what-is-jhp)
- [How JHP Works](#how-jhp-works)
- [Getting Started](#getting-started)
- [Automatic Rendering](#automatic-rendering)
- [Manual Rendering](#manual-rendering)
- [Template Context](#template-context)
- [Built-in Functions](#built-in-functions)

## What is JHP?

JHP (Java Hypertext Preprocessor) is a server-side template engine that allows you to create dynamic web pages by embedding Java expressions in HTML.

### Key Features

- **Automatic `.jhp` file rendering** - No configuration needed
- **Expression syntax** - `{{ expression }}`
- **Built-in functions** - String, Math, Date, Collection, HTML utilities
- **Request context** - Access request data in templates
- **Custom functions** - Register your own functions
- **Type-safe** - Compile-time checking for registered functions

### JHP vs Other Template Engines

| Feature | JHP | JSP | Thymeleaf |
|---------|-----|-----|-----------|
| Syntax | `{{ }}` | `<% %>` | `th:*` |
| Auto-render | ✅ | ✅ | ❌ |
| Built-in functions | ✅ | ❌ | ✅ |
| Custom functions | ✅ | ✅ | ✅ |
| Learning curve | Easy | Medium | Medium |

## How JHP Works

### Processing Flow

```
1. Request: GET /page.jhp
         ↓
2. JHP Engine detects .jhp extension
         ↓
3. Parse template and extract expressions
         ↓
4. Evaluate expressions with context
         ↓
5. Replace expressions with results
         ↓
6. Return rendered HTML
```

### Example

**Template (page.jhp):**
```html
<h1>Hello, {{ username }}!</h1>
<p>Current time: {{ currentDateTime() }}</p>
```

**Context:**
```java
context.add("username", "Alice");
```

**Rendered Output:**
```html
<h1>Hello, Alice!</h1>
<p>Current time: 2025-10-06 02:35:40</p>
```

## Getting Started

### Step 1: Create a JHP Template

Create `www/hello.jhp`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Hello JHP</title>
</head>
<body>
    <h1>Hello from JHP!</h1>
    <p>Current time: {{ currentDateTime() }}</p>
    <p>Random number: {{ random() }}</p>
</body>
</html>
```

### Step 2: Start the Server

```java
public class App {
    public static void main(String[] args) {
        WebServer server = new WebServer(8080, "www");
        HybridRouter router = new HybridRouter();
        
        server.setRouter(router);
        server.start();
    }
}
```

### Step 3: Access the Template

Visit: `http://localhost:8080/hello.jhp`

The template is automatically rendered!

## Automatic Rendering

JHP automatically renders `.jhp` files when accessed through the web server.

### How It Works

```java
// No code needed!
// Just place .jhp files in web root

www/
├── index.jhp       → http://localhost:8080/index.jhp
├── about.jhp       → http://localhost:8080/about.jhp
└── pages/
    └── contact.jhp → http://localhost:8080/pages/contact.jhp
```

### Automatic Context

Automatically available in all `.jhp` templates:

```html
<!-- Request information -->
<p>Method: {{ __server.method }}</p>
<p>Path: {{ __server.path }}</p>
<p>Version: {{ __server.version }}</p>

<!-- Headers -->
<p>User-Agent: {{ __header.user-agent }}</p>
<p>Accept: {{ __header.accept }}</p>

<!-- Query parameters -->
<p>Name: {{ __get.name }}</p>
<p>Page: {{ __get.page }}</p>

<!-- POST data -->
<p>Username: {{ __post.username }}</p>
<p>Email: {{ __post.email }}</p>
```

### Example: Dynamic Page

**Template (info.jhp):**
```html
<!DOCTYPE html>
<html>
<head>
    <title>Request Info</title>
</head>
<body>
    <h1>Request Information</h1>
    
    <h2>Server</h2>
    <ul>
        <li>Method: {{ __server.method }}</li>
        <li>Path: {{ __server.path }}</li>
        <li>Version: {{ __server.version }}</li>
    </ul>
    
    <h2>Query Parameters</h2>
    <p>Name: {{ __get.name }}</p>
    <p>Age: {{ __get.age }}</p>
    
    <h2>Current Time</h2>
    <p>{{ currentDateTime() }}</p>
</body>
</html>
```

**Access:**
```
http://localhost:8080/info.jhp?name=Alice&age=30
```

## Manual Rendering

Render JHP templates programmatically with custom data.

### Basic Manual Rendering

```java
router.get("/profile", req -> {
    try {
        Context context = new Context(req);
        context.add("username", "Alice");
        context.add("email", "alice@example.com");
        
        File template = new File("www/profile.jhp");
        return Response.render(template, context);
    } catch (IOException e) {
        return Response.error(500);
    }
});
```

**Template (profile.jhp):**
```html
<!DOCTYPE html>
<html>
<body>
    <h1>Profile: {{ username }}</h1>
    <p>Email: {{ email }}</p>
</body>
</html>
```

### With Request Only

```java
router.get("/page", req -> {
    try {
        File template = new File("www/page.jhp");
        return Response.render(template, req);
    } catch (IOException e) {
        return Response.error(500);
    }
});
```

### With Complex Data

```java
router.get("/dashboard", req -> {
    try {
        Context context = new Context(req);
        context.add("title", "Dashboard");
        context.add("userCount", 42);
        context.add("activeUsers", 12);
        context.add("revenue", 15000.50);
        
        File template = new File("www/dashboard.jhp");
        return Response.render(template, context);
    } catch (IOException e) {
        return Response.error(500);
    }
});
```

**Template (dashboard.jhp):**
```html
<!DOCTYPE html>
<html>
<body>
    <h1>{{ title }}</h1>
    <div class="stats">
        <div>Total Users: {{ userCount }}</div>
        <div>Active: {{ activeUsers }}</div>
        <div>Revenue: ${{ revenue }}</div>
    </div>
</body>
</html>
```

## Template Context

The `Context` class holds data available to templates.

### Creating Context

```java
// Empty context
Context context = new Context();

// With request (includes __server, __header, __get, __post)
Context context = new Context(request);
```

### Adding Data

```java
Context context = new Context();

// Simple values
context.add("name", "Alice");
context.add("age", 30);
context.add("active", true);

// Numbers
context.add("count", 42);
context.add("price", 19.99);

// Objects (toString() will be called)
context.add("user", userObject);
```

### Reserved Keys

Keys starting with `__` are reserved for system values:

```java
// ❌ Not allowed
context.add("__custom", "value"); // Throws IllegalArgumentException

// ✅ Allowed
context.add("custom", "value");
```

### System Context Variables

Automatically available when using `new Context(request)`:

| Variable | Description | Example |
|----------|-------------|---------|
| `__server.method` | HTTP method | `GET`, `POST` |
| `__server.path` | Request path | `/api/users` |
| `__server.version` | HTTP version | `HTTP/1.1` |
| `__header.*` | Request headers | `__header.user-agent` |
| `__get.*` | Query parameters | `__get.page` |
| `__post.*` | POST body data | `__post.username` |

## Built-in Functions

JHP includes several built-in function libraries.

### String Functions

```html
<!-- Uppercase -->
{{ upper("hello") }}  → HELLO

<!-- Lowercase -->
{{ lower("HELLO") }}  → hello

<!-- Capitalize -->
{{ capitalize("hello world") }}  → Hello World

<!-- Length -->
{{ length("hello") }}  → 5

<!-- Substring -->
{{ substring("hello", 0, 3) }}  → hel

<!-- Replace -->
{{ replace("hello world", "world", "JHP") }}  → hello JHP

<!-- Trim -->
{{ trim("  hello  ") }}  → hello
```

### Math Functions

```html
<!-- Random number (0-1) -->
{{ random() }}  → 0.742

<!-- Absolute value -->
{{ abs(-5) }}  → 5

<!-- Maximum -->
{{ max(10, 20) }}  → 20

<!-- Minimum -->
{{ min(10, 20) }}  → 10

<!-- Round -->
{{ round(3.7) }}  → 4

<!-- Floor -->
{{ floor(3.7) }}  → 3

<!-- Ceiling -->
{{ ceil(3.2) }}  → 4
```

### Date Functions

```html
<!-- Current date and time -->
{{ currentDateTime() }}  → 2025-10-06 02:35:40

<!-- Current date -->
{{ currentDate() }}  → 2025-10-06

<!-- Current time -->
{{ currentTime() }}  → 02:35:40

<!-- Timestamp -->
{{ timestamp() }}  → 1728158140000
```

### Collection Functions

```html
<!-- Size of collection -->
{{ size(myList) }}  → 5

<!-- Check if empty -->
{{ isEmpty(myList) }}  → false

<!-- Contains element -->
{{ contains(myList, "item") }}  → true
```

### HTML Functions

```html
<!-- Escape HTML -->
{{ escapeHtml("<script>alert('xss')</script>") }}
→ &lt;script&gt;alert('xss')&lt;/script&gt;

<!-- URL encode -->
{{ urlEncode("hello world") }}  → hello+world
```

### Function Examples

**Template:**
```html
<!DOCTYPE html>
<html>
<body>
    <h1>{{ upper(title) }}</h1>
    <p>Length: {{ length(title) }}</p>
    <p>Random: {{ round(random() * 100) }}</p>
    <p>Time: {{ currentDateTime() }}</p>
    <p>Safe HTML: {{ escapeHtml(userInput) }}</p>
</body>
</html>
```

## Custom Functions

Register your own functions for use in templates.

### Registering Functions

```java
WebServer server = new WebServer(8080, "www");
server.start(); // Engine initialized

JhpEngine engine = WebServer.getEngine();

// Register custom function
engine.getFunctionLibrary().register("greet", (String name) -> {
    return "Hello, " + name + "!";
});

// Use in template: {{ greet("Alice") }}
```

### Multiple Parameters

```java
engine.getFunctionLibrary().register("add", (Integer a, Integer b) -> {
    return a + b;
});

// Use in template: {{ add(5, 3) }}  → 8
```

### Complex Functions

```java
engine.getFunctionLibrary().register("formatPrice", (Double price) -> {
    return String.format("$%.2f", price);
});

// Use in template: {{ formatPrice(19.99) }}  → $19.99
```

### Function Examples

```java
// Greeting function
engine.getFunctionLibrary().register("greet", (String name) -> {
    return "Hello, " + name + "!";
});

// Calculate discount
engine.getFunctionLibrary().register("discount", (Double price, Integer percent) -> {
    return price * (1 - percent / 100.0);
});

// Format date
engine.getFunctionLibrary().register("formatDate", (String date) -> {
    // Format date logic
    return "Formatted: " + date;
});
```

## Best Practices

### 1. Use Descriptive Variable Names

✅ **Good:**
```java
context.add("username", "Alice");
context.add("userEmail", "alice@example.com");
context.add("totalOrders", 42);
```

❌ **Bad:**
```java
context.add("u", "Alice");
context.add("e", "alice@example.com");
context.add("t", 42);
```

### 2. Separate Logic from Templates

✅ **Good:**
```java
// Prepare data in route handler
int total = calculateTotal();
context.add("total", total);

// Simple display in template
{{ total }}
```

❌ **Bad:**
```html
<!-- Complex logic in template -->
{{ add(multiply(price, quantity), tax) }}
```

### 3. Use Built-in Functions

✅ **Good:**
```html
{{ upper(title) }}
{{ currentDateTime() }}
{{ escapeHtml(userInput) }}
```

### 4. Validate Template Data

```java
router.get("/profile", req -> {
    String userId = req.params.get("id");
    
    if (userId == null) {
        return Response.redirect("/login");
    }
    
    try {
        Context context = new Context(req);
        context.add("userId", userId);
        // Add validated data...
        
        return Response.render(new File("www/profile.jhp"), context);
    } catch (IOException e) {
        return Response.error(500);
    }
});
```

### 5. Handle Missing Data

```html
<!-- Provide defaults or checks -->
<p>Name: {{ name }}</p>
<p>Age: {{ age }}</p>

<!-- Or handle in Java -->
context.add("name", user.getName() != null ? user.getName() : "Guest");
```

## Common Use Cases

### 1. Dynamic Navigation

```html
<nav>
    <a href="/">Home</a>
    <a href="/about">About</a>
    {{ __server.path == "/dashboard" ? "active" : "" }}
    <a href="/dashboard">Dashboard</a>
</nav>
```

### 2. User Profile

```html
<div class="profile">
    <h1>{{ username }}</h1>
    <p>Email: {{ email }}</p>
    <p>Member since: {{ memberSince }}</p>
    <p>Posts: {{ postCount }}</p>
</div>
```

### 3. Data Tables

```html
<table>
    <tr>
        <th>ID</th>
        <th>Name</th>
        <th>Status</th>
    </tr>
    <!-- In real app, you'd loop through data -->
    <tr>
        <td>{{ userId }}</td>
        <td>{{ userName }}</td>
        <td>{{ userStatus }}</td>
    </tr>
</table>
```

### 4. Forms with Pre-filled Data

```html
<form method="POST" action="/update">
    <input type="text" name="name" value="{{ username }}">
    <input type="email" name="email" value="{{ email }}">
    <button type="submit">Update</button>
</form>
```

## Next Steps

- **[JHP Syntax](JHP-Syntax)** - Learn the expression syntax
- **[JHP Context](JHP-Context)** - Deep dive into context
- **[JHP Functions](JHP-Functions)** - Complete function reference
- **[Web Application Tutorial](Web-Application-Tutorial)** - Build with JHP

---

**Ready to learn more?** → [JHP Syntax Guide](JHP-Syntax)
