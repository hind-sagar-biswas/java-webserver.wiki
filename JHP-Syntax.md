Complete guide to JHP template syntax and expressions.

## Table of Contents

- [Expression Syntax](#expression-syntax)
- [Variables](#variables)
- [Function Calls](#function-calls)
- [Operators](#operators)
- [Nested Access](#nested-access)
- [Escaping](#escaping)
- [Comments](#comments)

## Expression Syntax

JHP uses double curly braces `{{ }}` for expressions.

### Basic Syntax

```html
{{ expression }}
```

### Examples

```html
<!-- Variable -->
{{ username }}

<!-- Function call -->
{{ currentDateTime() }}

<!-- Expression -->
{{ 5 + 3 }}

<!-- Nested property -->
{{ user.name }}
```

## Variables

### Simple Variables

```html
<!-- String -->
{{ name }}

<!-- Number -->
{{ age }}

<!-- Boolean -->
{{ isActive }}
```

### Setting Variables in Java

```java
Context context = new Context();
context.add("name", "Alice");
context.add("age", 30);
context.add("isActive", true);
```

### Using Variables

```html
<!DOCTYPE html>
<html>
<body>
    <h1>Welcome, {{ name }}!</h1>
    <p>Age: {{ age }}</p>
    <p>Status: {{ isActive }}</p>
</body>
</html>
```

### System Variables

Automatically available with `new Context(request)`:

```html
<!-- Server info -->
{{ __server.method }}
{{ __server.path }}
{{ __server.version }}

<!-- Headers -->
{{ __header.user-agent }}
{{ __header.content-type }}

<!-- Query parameters -->
{{ __get.page }}
{{ __get.search }}

<!-- POST data -->
{{ __post.username }}
{{ __post.email }}
```

## Function Calls

### Built-in Functions

```html
<!-- No parameters -->
{{ currentDateTime() }}
{{ random() }}

<!-- Single parameter -->
{{ upper("hello") }}
{{ abs(-5) }}

<!-- Multiple parameters -->
{{ substring("hello", 0, 3) }}
{{ max(10, 20) }}
{{ replace("hello world", "world", "JHP") }}
```

### Function with Variables

```html
<!-- Variable as parameter -->
{{ upper(username) }}
{{ length(message) }}

<!-- Mixed -->
{{ substring(text, 0, 10) }}
{{ max(score, 100) }}
```

### Nested Function Calls

```html
<!-- Nested calls -->
{{ upper(trim(username)) }}
{{ round(random() * 100) }}
{{ length(upper(text)) }}
```

### Custom Functions

```java
// Register in Java
engine.getFunctionLibrary().register("greet", (String name) -> {
    return "Hello, " + name + "!";
});
```

```html
<!-- Use in template -->
{{ greet("Alice") }}
{{ greet(username) }}
```

## Operators

### Arithmetic Operators

```html
<!-- Addition -->
{{ 5 + 3 }}  → 8
{{ price + tax }}

<!-- Subtraction -->
{{ 10 - 3 }}  → 7
{{ total - discount }}

<!-- Multiplication -->
{{ 5 * 3 }}  → 15
{{ price * quantity }}

<!-- Division -->
{{ 10 / 2 }}  → 5
{{ total / count }}

<!-- Modulo -->
{{ 10 % 3 }}  → 1
```

### String Concatenation

```html
<!-- Using + operator -->
{{ "Hello, " + name }}
{{ firstName + " " + lastName }}
```

### Comparison Operators

```html
<!-- Equal -->
{{ age == 18 }}

<!-- Not equal -->
{{ status != "active" }}

<!-- Greater than -->
{{ score > 100 }}

<!-- Less than -->
{{ price < 50 }}

<!-- Greater than or equal -->
{{ age >= 18 }}

<!-- Less than or equal -->
{{ price <= 100 }}
```

### Logical Operators

```html
<!-- AND -->
{{ age >= 18 && hasLicense }}

<!-- OR -->
{{ isAdmin || isModerator }}

<!-- NOT -->
{{ !isBlocked }}
```

### Ternary Operator

```html
<!-- condition ? trueValue : falseValue -->
{{ age >= 18 ? "Adult" : "Minor" }}
{{ isActive ? "Active" : "Inactive" }}
{{ score > 50 ? "Pass" : "Fail" }}

<!-- With variables -->
{{ userRole == "admin" ? "Administrator" : "User" }}

<!-- Nested ternary -->
{{ score >= 90 ? "A" : score >= 80 ? "B" : "C" }}
```

### Operator Examples

```html
<!DOCTYPE html>
<html>
<body>
    <h1>{{ firstName + " " + lastName }}</h1>
    
    <!-- Arithmetic -->
    <p>Total: ${{ price * quantity }}</p>
    <p>Discount: ${{ total * 0.1 }}</p>
    
    <!-- Comparison -->
    <p>Eligible: {{ age >= 18 }}</p>
    
    <!-- Ternary -->
    <p>Status: {{ isActive ? "Active" : "Inactive" }}</p>
    <p>Role: {{ isAdmin ? "Admin" : "User" }}</p>
    
    <!-- Complex expression -->
    <p>Final Price: ${{ price - (price * discount / 100) }}</p>
</body>
</html>
```

## Nested Access

### Object Properties

Access nested properties using dot notation:

```java
// Java
Map<String, Object> user = new HashMap<>();
user.put("name", "Alice");
user.put("email", "alice@example.com");
context.add("user", user);
```

```html
<!-- Template -->
{{ user.name }}
{{ user.email }}
```

### Map Access

```html
<!-- System maps -->
{{ __server.method }}
{{ __header.user-agent }}
{{ __get.page }}
{{ __post.username }}

<!-- Custom maps -->
{{ settings.theme }}
{{ config.maxUsers }}
```

### Nested Objects

```java
// Java
Map<String, Object> address = new HashMap<>();
address.put("city", "New York");
address.put("country", "USA");

Map<String, Object> user = new HashMap<>();
user.put("name", "Alice");
user.put("address", address);

context.add("user", user);
```

```html
<!-- Template -->
{{ user.name }}
{{ user.address.city }}
{{ user.address.country }}
```

## Escaping

### HTML Escaping

Use `escapeHtml()` function to prevent XSS:

```html
<!-- Without escaping (dangerous!) -->
{{ userInput }}

<!-- With escaping (safe) -->
{{ escapeHtml(userInput) }}
```

**Example:**

```java
context.add("userInput", "<script>alert('xss')</script>");
```

```html
<!-- Dangerous -->
{{ userInput }}
→ <script>alert('xss')</script>  (executes!)

<!-- Safe -->
{{ escapeHtml(userInput) }}
→ &lt;script&gt;alert('xss')&lt;/script&gt;  (displayed as text)
```

### URL Encoding

```html
<!-- Encode for URL -->
{{ urlEncode(searchQuery) }}

<!-- Example -->
<a href="/search?q={{ urlEncode(query) }}">Search</a>
```

### Escaping Curly Braces

To display literal `{{` or `}}`:

```html
<!-- Use HTML entities -->
&#123;&#123; expression &#125;&#125;

<!-- Or escape in different ways -->
\{\{ expression \}\}
```

## Comments

### HTML Comments

Standard HTML comments work normally:

```html
<!-- This is an HTML comment -->
<!-- It will appear in the rendered HTML source -->

<h1>{{ title }}</h1>  <!-- This comment is visible in source -->
```

### Template Comments

JHP doesn't have special comment syntax. Use HTML comments:

```html
<!-- TODO: Add user profile section -->
<!-- {{ oldVariable }} - Commented out expression -->
```

### Conditional Comments

```html
<!-- Show only in development -->
<!-- Debug: {{ __server.method }} {{ __server.path }} -->
```

## Advanced Syntax

### Complex Expressions

```html
<!-- Multiple operations -->
{{ (price * quantity) - discount }}
{{ round((total * taxRate) / 100) }}

<!-- String manipulation -->
{{ upper(substring(text, 0, 10)) + "..." }}

<!-- Conditional with functions -->
{{ age >= 18 ? upper("adult") : lower("MINOR") }}
```

### Chained Functions

```html
<!-- Chain multiple functions -->
{{ upper(trim(username)) }}
{{ round(abs(temperature)) }}
{{ escapeHtml(trim(userInput)) }}
```

### Mixed Expressions

```html
<!-- Variables + functions + operators -->
{{ upper(firstName) + " " + upper(lastName) }}
{{ "Total: $" + round(price * quantity) }}
{{ length(message) > 100 ? substring(message, 0, 100) + "..." : message }}
```

## Practical Examples

### User Profile

```html
<!DOCTYPE html>
<html>
<head>
    <title>{{ username }}'s Profile</title>
</head>
<body>
    <h1>{{ upper(username) }}</h1>
    <p>Email: {{ email }}</p>
    <p>Member since: {{ memberSince }}</p>
    <p>Status: {{ isActive ? "Active" : "Inactive" }}</p>
    <p>Role: {{ isAdmin ? "Administrator" : "User" }}</p>
</body>
</html>
```

### Product Page

```html
<!DOCTYPE html>
<html>
<body>
    <h1>{{ productName }}</h1>
    <p>Price: ${{ price }}</p>
    <p>Discount: {{ discount }}%</p>
    <p>Final Price: ${{ round(price - (price * discount / 100)) }}</p>
    <p>Stock: {{ stock > 0 ? "In Stock" : "Out of Stock" }}</p>
    <p>Rating: {{ round(rating * 10) / 10 }} / 5</p>
</body>
</html>
```

### Dashboard

```html
<!DOCTYPE html>
<html>
<body>
    <h1>{{ upper(title) }}</h1>
    
    <div class="stats">
        <div>
            <h3>Users</h3>
            <p>{{ userCount }}</p>
            <p>{{ userCount > 1000 ? "1K+" : userCount }}</p>
        </div>
        
        <div>
            <h3>Revenue</h3>
            <p>${{ round(revenue) }}</p>
            <p>{{ revenue > lastMonth ? "↑" : "↓" }}</p>
        </div>
        
        <div>
            <h3>Active Now</h3>
            <p>{{ activeUsers }}</p>
            <p>{{ round(activeUsers / userCount * 100) }}%</p>
        </div>
    </div>
    
    <p>Last updated: {{ currentDateTime() }}</p>
</body>
</html>
```

### Form with Validation

```html
<!DOCTYPE html>
<html>
<body>
    <h1>{{ formTitle }}</h1>
    
    <form method="POST" action="/submit">
        <div>
            <label>Name:</label>
            <input type="text" name="name" value="{{ name }}" required>
            <span>{{ length(name) }}/50 characters</span>
        </div>
        
        <div>
            <label>Email:</label>
            <input type="email" name="email" value="{{ email }}" required>
        </div>
        
        <div>
            <label>Age:</label>
            <input type="number" name="age" value="{{ age }}" required>
            <span>{{ age >= 18 ? "✓ Eligible" : "✗ Must be 18+" }}</span>
        </div>
        
        <button type="submit">Submit</button>
    </form>
</body>
</html>
```

### Search Results

```html
<!DOCTYPE html>
<html>
<body>
    <h1>Search Results for "{{ escapeHtml(query) }}"</h1>
    <p>Found {{ resultCount }} result{{ resultCount == 1 ? "" : "s" }}</p>
    <p>Page {{ currentPage }} of {{ totalPages }}</p>
    
    <div class="results">
        <!-- Results would be rendered here -->
        <p>Showing {{ (currentPage - 1) * pageSize + 1 }} 
           to {{ min(currentPage * pageSize, resultCount) }} 
           of {{ resultCount }}</p>
    </div>
    
    <div class="pagination">
        {{ currentPage > 1 ? "<a href='?page=" + (currentPage - 1) + "'>Previous</a>" : "" }}
        {{ currentPage < totalPages ? "<a href='?page=" + (currentPage + 1) + "'>Next</a>" : "" }}
    </div>
</body>
</html>
```

## Best Practices

### 1. Keep Expressions Simple

✅ **Good:**
```html
{{ username }}
{{ upper(title) }}
{{ price * quantity }}
```

❌ **Bad:**
```html
{{ upper(substring(trim(replace(text, "old", "new")), 0, 10)) + "..." }}
```

### 2. Use Meaningful Variable Names

✅ **Good:**
```html
{{ userName }}
{{ totalPrice }}
{{ isActive }}
```

❌ **Bad:**
```html
{{ u }}
{{ t }}
{{ a }}
```

### 3. Escape User Input

✅ **Good:**
```html
{{ escapeHtml(userComment) }}
{{ urlEncode(searchQuery) }}
```

❌ **Bad:**
```html
{{ userComment }}  <!-- XSS vulnerability! -->
```

### 4. Prepare Complex Logic in Java

✅ **Good:**
```java
// Java
context.add("displayName", user.getFullName().toUpperCase());
```
```html
<!-- Template -->
{{ displayName }}
```

❌ **Bad:**
```html
{{ upper(firstName + " " + lastName) }}
```

### 5. Use Ternary for Simple Conditions

✅ **Good:**
```html
{{ isActive ? "Active" : "Inactive" }}
{{ count > 0 ? count : "None" }}
```

## Common Patterns

### Conditional CSS Classes

```html
<div class="user {{ isActive ? 'active' : 'inactive' }}">
    {{ username }}
</div>

<button class="{{ isPrimary ? 'btn-primary' : 'btn-secondary' }}">
    {{ buttonText }}
</button>
```

### Default Values

```html
<!-- Using ternary -->
{{ username != null ? username : "Guest" }}
{{ count > 0 ? count : "No items" }}
```

### Number Formatting

```html
<!-- Currency -->
${{ round(price * 100) / 100 }}

<!-- Percentage -->
{{ round(ratio * 100) }}%

<!-- Thousands separator (manual) -->
{{ count > 1000 ? round(count / 1000) + "K" : count }}
```

### Text Truncation

```html
<!-- Truncate long text -->
{{ length(text) > 100 ? substring(text, 0, 100) + "..." : text }}

<!-- Truncate with word boundary -->
{{ length(description) > 50 ? substring(description, 0, 50) + "..." : description }}
```

## Next Steps

- **[JHP Context](JHP-Context)** - Working with context data
- **[JHP Functions](JHP-Functions)** - Complete function reference
- **[Web Application Tutorial](Web-Application-Tutorial)** - Build with JHP

---

**Need more examples?** → [Basic Examples](Basic-Examples)
