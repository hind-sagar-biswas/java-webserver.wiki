Learn how to work with HTTP cookies in Java WebServer for session management, user preferences, and tracking.

## Table of Contents

- [Overview](#overview)
- [Quick Start](#quick-start)
- [Cookie Attributes](#cookie-attributes)
- [Creating Cookies](#creating-cookies)
- [Reading Cookies](#reading-cookies)
- [Cookie Security](#cookie-security)
- [Best Practices](#best-practices)
- [Examples](#examples)

## Overview

Java WebServer provides full HTTP cookie support with all standard attributes:

- **MaxAge / Expires** - Cookie lifetime control
- **Path** - URL path scope
- **Domain** - Domain scope
- **Secure** - HTTPS-only flag
- **HttpOnly** - JavaScript access prevention
- **SameSite** - CSRF protection

### Cookie Class

```java
package com.hindbiswas.server.http.Cookie
```

The `Cookie` class provides a fluent API for creating and managing HTTP cookies.

## Quick Start

### Setting a Cookie

```java
import com.hindbiswas.server.http.Cookie;
import com.hindbiswas.server.http.Response;

router.get("/set-cookie", req -> {
    Response response = Response.text("Cookie set!");
    
    Cookie cookie = new Cookie("username", "alice")
        .setMaxAge(3600)      // 1 hour
        .setPath("/")
        .setHttpOnly(true);
    
    response.addCookie(cookie);
    return response;
});
```

### Reading a Cookie

```java
router.get("/get-cookie", req -> {
    Map<String, Cookie> cookies = req.getCookies();
    
    if (cookies.containsKey("username")) {
        String username = cookies.get("username").getValue();
        return Response.text("Hello, " + username);
    }
    
    return Response.text("No cookie found");
});
```

### Deleting a Cookie

```java
router.get("/delete-cookie", req -> {
    Response response = Response.text("Cookie deleted");
    
    Cookie cookie = new Cookie("username", "")
        .setMaxAge(0)         // Expire immediately
        .setPath("/");
    
    response.addCookie(cookie);
    return response;
});
```

## Cookie Attributes

### Name and Value

Every cookie requires a name and value.

```java
Cookie cookie = new Cookie("sessionId", "abc123");
```

**Restrictions:**
- Names cannot contain: `=`, `,`, `;`, whitespace
- Values are URL-encoded automatically

### MaxAge

Set cookie lifetime in seconds.

```java
public Cookie setMaxAge(int seconds)
```

**Values:**
- Positive number: Cookie expires after N seconds
- `0`: Delete cookie immediately
- Negative (default): Session cookie (expires when browser closes)

**Example:**
```java
// 1 hour
cookie.setMaxAge(3600);

// 1 day
cookie.setMaxAge(86400);

// 1 week
cookie.setMaxAge(604800);

// Delete
cookie.setMaxAge(0);

// Session cookie
cookie.setMaxAge(-1);
```

### Expires

Alternative to MaxAge using a specific date.

```java
public Cookie setExpires(String date)
```

**Format:** HTTP date format (e.g., "Wed, 21 Oct 2025 07:28:00 GMT")

**Example:**
```java
cookie.setExpires("Wed, 21 Oct 2025 07:28:00 GMT");
```

**Note:** MaxAge is preferred over Expires for better compatibility.

### Path

Restrict cookie to specific URL path.

```java
public Cookie setPath(String path)
```

**Default:** Current path

**Example:**
```java
// Available on all paths
cookie.setPath("/");

// Only on /admin and subpaths
cookie.setPath("/admin");

// Only on /api and subpaths
cookie.setPath("/api");
```

### Domain

Restrict cookie to specific domain.

```java
public Cookie setDomain(String domain)
```

**Default:** Current domain only

**Example:**
```java
// Available on example.com and all subdomains
cookie.setDomain(".example.com");

// Only on api.example.com
cookie.setDomain("api.example.com");
```

### Secure

Require HTTPS for cookie transmission.

```java
public void setSecure(boolean secure)
```

**Default:** `false`

**Example:**
```java
cookie.setSecure(true); // HTTPS only
```

**Important:** Always use for sensitive cookies in production.

### HttpOnly

Prevent JavaScript access to cookie.

```java
public void setHttpOnly(boolean httpOnly)
```

**Default:** `false`

**Example:**
```java
cookie.setHttpOnly(true); // No JavaScript access
```

**Security:** Protects against XSS attacks.

### SameSite

Control cross-site cookie behavior.

```java
public void setSameSite(SameSite sameSite)
```

**Values:** `SameSite.STRICT`, `SameSite.LAX`, `SameSite.NONE`

**Example:**
```java
// Strict CSRF protection
cookie.setSameSite(Cookie.SameSite.STRICT);

// Balanced protection
cookie.setSameSite(Cookie.SameSite.LAX);

// Allow cross-site (must be Secure)
cookie.setSameSite(Cookie.SameSite.NONE);
cookie.setSecure(true);
```

## Creating Cookies

### Basic Cookie

```java
Cookie cookie = new Cookie("theme", "dark");
```

### Session Cookie

Expires when browser closes.

```java
Cookie cookie = new Cookie("sessionId", "xyz789");
cookie.setPath("/");
cookie.setHttpOnly(true);
cookie.setSecure(true);
```

### Persistent Cookie

Stored for specific duration.

```java
Cookie cookie = new Cookie("rememberMe", "true");
cookie.setMaxAge(2592000);  // 30 days
cookie.setPath("/");
cookie.setHttpOnly(true);
cookie.setSecure(true);
```

### Secure Cookie

For sensitive data in production.

```java
Cookie cookie = new Cookie("authToken", token);
cookie.setMaxAge(3600);
cookie.setPath("/");
cookie.setHttpOnly(true);
cookie.setSecure(true);
cookie.setSameSite(Cookie.SameSite.STRICT);
```

### Configuring Cookies

```java
Cookie cookie = new Cookie("preferences", "value");
cookie.setMaxAge(86400);
cookie.setPath("/");
cookie.setDomain(".example.com");
cookie.setSecure(true);
cookie.setHttpOnly(true);
cookie.setSameSite(Cookie.SameSite.LAX);
```

## Reading Cookies

### Get All Cookies

```java
Map<String, Cookie> cookies = request.getCookies();
```

### Get Specific Cookie

```java
Map<String, Cookie> cookies = request.getCookies();

if (cookies.containsKey("sessionId")) {
    Cookie sessionCookie = cookies.get("sessionId");
    String sessionId = sessionCookie.getValue();
}
```

### Check Cookie Exists

```java
boolean hasAuth = request.getCookies().containsKey("authToken");
```

### Get Cookie Value with Default

```java
String theme = request.getCookies()
    .getOrDefault("theme", new Cookie("theme", "light"))
    .getValue();
```

## Cookie Security

### Security Best Practices

#### 1. Always Use HttpOnly for Session Cookies

```java
Cookie sessionCookie = new Cookie("JSESSIONID", sessionId)
    .setHttpOnly(true);  // Prevents XSS attacks
```

#### 2. Use Secure Flag in Production

```java
boolean isProduction = System.getenv("ENV").equals("production");

Cookie cookie = new Cookie("authToken", token)
    .setSecure(isProduction);  // HTTPS only in production
```

#### 3. Set Appropriate SameSite

```java
// For authentication cookies
Cookie authCookie = new Cookie("auth", token)
    .setSameSite("Strict");

// For general cookies
Cookie prefCookie = new Cookie("theme", "dark")
    .setSameSite("Lax");
```

#### 4. Limit Cookie Scope

```java
// ✅ Good - Specific path
Cookie cookie = new Cookie("adminToken", token)
    .setPath("/admin");

// ❌ Bad - Too broad
Cookie cookie = new Cookie("adminToken", token)
    .setPath("/");
```

#### 5. Set Reasonable Expiration

```java
// ✅ Good - Reasonable timeout
Cookie cookie = new Cookie("session", id)
    .setMaxAge(3600);  // 1 hour

// ❌ Bad - Too long
Cookie cookie = new Cookie("session", id)
    .setMaxAge(31536000);  // 1 year
```

### Common Security Patterns

#### Secure Session Cookie

```java
Cookie sessionCookie = new Cookie("JSESSIONID", sessionId)
    .setMaxAge(1800)           // 30 minutes
    .setPath("/")
    .setHttpOnly(true)
    .setSecure(true)
    .setSameSite("Strict");
```

#### Remember Me Cookie

```java
Cookie rememberCookie = new Cookie("rememberToken", token)
    .setMaxAge(2592000)        // 30 days
    .setPath("/")
    .setHttpOnly(true)
    .setSecure(true)
    .setSameSite("Lax");
```

#### CSRF Token Cookie

```java
Cookie csrfCookie = new Cookie("XSRF-TOKEN", csrfToken)
    .setMaxAge(3600)
    .setPath("/")
    .setSecure(true)
    .setSameSite("Strict");
```

## Best Practices

### 1. Use Descriptive Names

```java
// ✅ Good
Cookie cookie = new Cookie("userPreferences", data);
Cookie cookie = new Cookie("sessionId", id);

// ❌ Bad
Cookie cookie = new Cookie("data", data);
Cookie cookie = new Cookie("x", id);
```

### 2. Minimize Cookie Size

```java
// ✅ Good - Store ID only
Cookie cookie = new Cookie("userId", "12345");

// ❌ Bad - Store entire object
Cookie cookie = new Cookie("user", serializedUserObject);
```

### 3. Set Appropriate Paths

```java
// API cookies
Cookie apiCookie = new Cookie("apiToken", token)
    .setPath("/api");

// Admin cookies
Cookie adminCookie = new Cookie("adminSession", id)
    .setPath("/admin");
```

### 4. Handle Cookie Deletion Properly

```java
// Delete cookie by setting MaxAge to 0
Cookie deleteCookie = new Cookie("oldCookie", "")
    .setMaxAge(0)
    .setPath("/");  // Must match original path
```

### 5. Validate Cookie Values

```java
router.get("/protected", req -> {
    Map<String, Cookie> cookies = req.getCookies();
    
    if (!cookies.containsKey("authToken")) {
        return Response.redirect("/login");
    }
    
    String token = cookies.get("authToken").getValue();
    
    if (!isValidToken(token)) {
        return Response.error(401);
    }
    
    // Process request
});
```

## Examples

### User Preferences

```java
// Save preferences
router.post("/api/preferences", req -> {
    String theme = req.body.get("theme");
    String language = req.body.get("language");
    
    Response response = Response.json("{\"success\": true}");
    
    response.addCookie(new Cookie("theme", theme)
        .setMaxAge(31536000)  // 1 year
        .setPath("/"));
    
    response.addCookie(new Cookie("language", language)
        .setMaxAge(31536000)
        .setPath("/"));
    
    return response;
});

// Load preferences
router.get("/", req -> {
    Map<String, Cookie> cookies = req.getCookies();
    
    String theme = cookies.containsKey("theme") 
        ? cookies.get("theme").getValue() 
        : "light";
    
    String language = cookies.containsKey("language")
        ? cookies.get("language").getValue()
        : "en";
    
    Context context = new Context(req);
    context.add("theme", theme);
    context.add("language", language);
    
    return Response.render(new File("www/index.jhp"), context);
});
```

### Shopping Cart Tracking

```java
router.post("/api/cart/add", req -> {
    String productId = req.body.get("productId");
    
    Map<String, Cookie> cookies = req.getCookies();
    String cartData = cookies.containsKey("cart")
        ? cookies.get("cart").getValue()
        : "";
    
    cartData += productId + ",";
    
    Response response = Response.json("{\"success\": true}");
    response.addCookie(new Cookie("cart", cartData)
        .setMaxAge(86400)  // 1 day
        .setPath("/"));
    
    return response;
});
```

### Remember Me Functionality

```java
router.post("/login", req -> {
    String username = req.body.get("username");
    String password = req.body.get("password");
    boolean rememberMe = Boolean.parseBoolean(req.body.get("rememberMe"));
    
    if (authenticate(username, password)) {
        Response response = Response.json("{\"success\": true}");
        
        // Session cookie
        response.addCookie(new Cookie("sessionId", generateSessionId())
            .setPath("/")
            .setHttpOnly(true)
            .setSecure(true)
            .setSameSite("Strict"));
        
        // Remember me cookie (if requested)
        if (rememberMe) {
            response.addCookie(new Cookie("rememberToken", generateRememberToken())
                .setMaxAge(2592000)  // 30 days
                .setPath("/")
                .setHttpOnly(true)
                .setSecure(true)
                .setSameSite("Lax"));
        }
        
        return response;
    }
    
    return Response.json("{\"error\": \"Invalid credentials\"}", 401);
});
```

### Cookie Consent Banner

```java
router.post("/api/consent", req -> {
    boolean accepted = Boolean.parseBoolean(req.body.get("accepted"));
    
    Response response = Response.json("{\"success\": true}");
    
    response.addCookie(new Cookie("cookieConsent", String.valueOf(accepted))
        .setMaxAge(31536000)  // 1 year
        .setPath("/"));
    
    return response;
});

router.get("/", req -> {
    Map<String, Cookie> cookies = req.getCookies();
    boolean showBanner = !cookies.containsKey("cookieConsent");
    
    Context context = new Context(req);
    context.add("showCookieBanner", showBanner);
    
    return Response.render(new File("www/index.jhp"), context);
});
```

## Next Steps

- **[Sessions](Sessions)** - Learn about session management
- **[Security](Security)** - Secure your application
- **[Request Handling](Request-Handling)** - Process requests

---

**Need help?** See [API Reference](API-Reference) for complete documentation.
