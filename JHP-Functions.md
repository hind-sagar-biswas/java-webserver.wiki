Complete reference for all built-in JHP functions and how to create custom functions.

## Table of Contents

- [String Functions](#string-functions)
- [Math Functions](#math-functions)
- [Date Functions](#date-functions)
- [Collection Functions](#collection-functions)
- [HTML Functions](#html-functions)
- [Custom Functions](#custom-functions)

## String Functions

### upper()

Convert string to uppercase.

```html
{{ upper("hello") }}  → HELLO
{{ upper(username) }}
```

**Parameters:**
- `text` (String) - Text to convert

**Returns:** String in uppercase

### lower()

Convert string to lowercase.

```html
{{ lower("HELLO") }}  → hello
{{ lower(title) }}
```

**Parameters:**
- `text` (String) - Text to convert

**Returns:** String in lowercase

### capitalize()

Capitalize first letter of each word.

```html
{{ capitalize("hello world") }}  → Hello World
{{ capitalize(name) }}
```

**Parameters:**
- `text` (String) - Text to capitalize

**Returns:** Capitalized string

### length()

Get string length.

```html
{{ length("hello") }}  → 5
{{ length(message) }}
```

**Parameters:**
- `text` (String) - String to measure

**Returns:** Integer length

### substring()

Extract substring.

```html
{{ substring("hello", 0, 3) }}  → hel
{{ substring(text, 0, 10) }}
```

**Parameters:**
- `text` (String) - Source string
- `start` (Integer) - Start index (inclusive)
- `end` (Integer) - End index (exclusive)

**Returns:** Substring

### replace()

Replace text in string.

```html
{{ replace("hello world", "world", "JHP") }}  → hello JHP
{{ replace(text, "old", "new") }}
```

**Parameters:**
- `text` (String) - Source string
- `search` (String) - Text to find
- `replacement` (String) - Replacement text

**Returns:** Modified string

### trim()

Remove leading and trailing whitespace.

```html
{{ trim("  hello  ") }}  → hello
{{ trim(userInput) }}
```

**Parameters:**
- `text` (String) - String to trim

**Returns:** Trimmed string

### contains()

Check if string contains substring.

```html
{{ contains("hello world", "world") }}  → true
{{ contains(text, "search") }}
```

**Parameters:**
- `text` (String) - String to search in
- `search` (String) - Text to find

**Returns:** Boolean

### startsWith()

Check if string starts with prefix.

```html
{{ startsWith("hello", "hel") }}  → true
{{ startsWith(path, "/api") }}
```

**Parameters:**
- `text` (String) - String to check
- `prefix` (String) - Prefix to match

**Returns:** Boolean

### endsWith()

Check if string ends with suffix.

```html
{{ endsWith("hello", "lo") }}  → true
{{ endsWith(filename, ".jpg") }}
```

**Parameters:**
- `text` (String) - String to check
- `suffix` (String) - Suffix to match

**Returns:** Boolean

## Math Functions

### random()

Generate random number between 0 and 1.

```html
{{ random() }}  → 0.742
{{ round(random() * 100) }}  → Random 0-100
```

**Parameters:** None

**Returns:** Double (0.0 to 1.0)

### abs()

Absolute value.

```html
{{ abs(-5) }}  → 5
{{ abs(temperature) }}
```

**Parameters:**
- `number` (Number) - Number to process

**Returns:** Absolute value

### max()

Maximum of two numbers.

```html
{{ max(10, 20) }}  → 20
{{ max(score, 100) }}
```

**Parameters:**
- `a` (Number) - First number
- `b` (Number) - Second number

**Returns:** Larger number

### min()

Minimum of two numbers.

```html
{{ min(10, 20) }}  → 10
{{ min(price, budget) }}
```

**Parameters:**
- `a` (Number) - First number
- `b` (Number) - Second number

**Returns:** Smaller number

### round()

Round to nearest integer.

```html
{{ round(3.7) }}  → 4
{{ round(3.2) }}  → 3
{{ round(price) }}
```

**Parameters:**
- `number` (Number) - Number to round

**Returns:** Rounded integer

### floor()

Round down to integer.

```html
{{ floor(3.7) }}  → 3
{{ floor(price) }}
```

**Parameters:**
- `number` (Number) - Number to floor

**Returns:** Floored integer

### ceil()

Round up to integer.

```html
{{ ceil(3.2) }}  → 4
{{ ceil(price) }}
```

**Parameters:**
- `number` (Number) - Number to ceil

**Returns:** Ceiled integer

### pow()

Power/exponentiation.

```html
{{ pow(2, 3) }}  → 8
{{ pow(base, exponent) }}
```

**Parameters:**
- `base` (Number) - Base number
- `exponent` (Number) - Exponent

**Returns:** Result

### sqrt()

Square root.

```html
{{ sqrt(16) }}  → 4
{{ sqrt(number) }}
```

**Parameters:**
- `number` (Number) - Number to process

**Returns:** Square root

## Date Functions

### currentDateTime()

Get current date and time.

```html
{{ currentDateTime() }}  → 2025-10-06 02:41:02
```

**Parameters:** None

**Returns:** Current date and time string

### currentDate()

Get current date.

```html
{{ currentDate() }}  → 2025-10-06
```

**Parameters:** None

**Returns:** Current date string

### currentTime()

Get current time.

```html
{{ currentTime() }}  → 02:41:02
```

**Parameters:** None

**Returns:** Current time string

### timestamp()

Get current Unix timestamp.

```html
{{ timestamp() }}  → 1728158462000
```

**Parameters:** None

**Returns:** Long timestamp in milliseconds

## Collection Functions

### size()

Get collection size.

```html
{{ size(myList) }}  → 5
{{ size(items) }}
```

**Parameters:**
- `collection` (Collection) - Collection to measure

**Returns:** Integer size

### isEmpty()

Check if collection is empty.

```html
{{ isEmpty(myList) }}  → false
{{ isEmpty(items) }}
```

**Parameters:**
- `collection` (Collection) - Collection to check

**Returns:** Boolean

### contains()

Check if collection contains element.

```html
{{ contains(myList, "item") }}  → true
{{ contains(tags, "java") }}
```

**Parameters:**
- `collection` (Collection) - Collection to search
- `element` (Object) - Element to find

**Returns:** Boolean

## HTML Functions

### escapeHtml()

Escape HTML special characters to prevent XSS.

```html
{{ escapeHtml("<script>alert('xss')</script>") }}
→ &lt;script&gt;alert('xss')&lt;/script&gt;

{{ escapeHtml(userInput) }}
```

**Parameters:**
- `text` (String) - Text to escape

**Returns:** HTML-safe string

**Important:** Always use this for user-generated content!

### urlEncode()

URL-encode string.

```html
{{ urlEncode("hello world") }}  → hello+world
{{ urlEncode(searchQuery) }}
```

**Parameters:**
- `text` (String) - Text to encode

**Returns:** URL-encoded string

## Custom Functions

### Registering Custom Functions

Add your own functions to the JHP engine.

#### Basic Custom Function

```java
WebServer server = new WebServer(8080, "www");
server.start(); // Engine initialized

JhpEngine engine = WebServer.getEngine();

// Register function
engine.getFunctionLibrary().register("greet", (String name) -> {
    return "Hello, " + name + "!";
});
```

**Use in template:**
```html
{{ greet("Alice") }}  → Hello, Alice!
{{ greet(username) }}
```

#### Multiple Parameters

```java
engine.getFunctionLibrary().register("add", (Integer a, Integer b) -> {
    return a + b;
});

engine.getFunctionLibrary().register("multiply", (Double a, Double b) -> {
    return a * b;
});
```

**Use in template:**
```html
{{ add(5, 3) }}  → 8
{{ multiply(2.5, 4.0) }}  → 10.0
```

#### Complex Functions

```java
// Format currency
engine.getFunctionLibrary().register("formatPrice", (Double price) -> {
    return String.format("$%.2f", price);
});

// Format percentage
engine.getFunctionLibrary().register("percent", (Double value) -> {
    return String.format("%.1f%%", value * 100);
});

// Truncate text
engine.getFunctionLibrary().register("truncate", (String text, Integer length) -> {
    if (text.length() <= length) return text;
    return text.substring(0, length) + "...";
});
```

**Use in template:**
```html
{{ formatPrice(19.99) }}  → $19.99
{{ percent(0.75) }}  → 75.0%
{{ truncate(longText, 50) }}  → First 50 chars...
```

### Custom Function Examples

#### Date Formatting

```java
import java.text.SimpleDateFormat;
import java.util.Date;

engine.getFunctionLibrary().register("formatDate", (String pattern) -> {
    SimpleDateFormat sdf = new SimpleDateFormat(pattern);
    return sdf.format(new Date());
});
```

```html
{{ formatDate("yyyy-MM-dd") }}  → 2025-10-06
{{ formatDate("HH:mm:ss") }}  → 02:41:02
```

#### String Utilities

```java
// Reverse string
engine.getFunctionLibrary().register("reverse", (String text) -> {
    return new StringBuilder(text).reverse().toString();
});

// Repeat string
engine.getFunctionLibrary().register("repeat", (String text, Integer times) -> {
    return text.repeat(times);
});

// Slugify
engine.getFunctionLibrary().register("slugify", (String text) -> {
    return text.toLowerCase()
               .replaceAll("[^a-z0-9]+", "-")
               .replaceAll("^-|-$", "");
});
```

```html
{{ reverse("hello") }}  → olleh
{{ repeat("*", 5) }}  → *****
{{ slugify("Hello World!") }}  → hello-world
```

#### Number Formatting

```java
// Format with thousands separator
engine.getFunctionLibrary().register("formatNumber", (Integer number) -> {
    return String.format("%,d", number);
});

// Format file size
engine.getFunctionLibrary().register("fileSize", (Long bytes) -> {
    if (bytes < 1024) return bytes + " B";
    if (bytes < 1024 * 1024) return (bytes / 1024) + " KB";
    return (bytes / (1024 * 1024)) + " MB";
});
```

```html
{{ formatNumber(1000000) }}  → 1,000,000
{{ fileSize(2048) }}  → 2 KB
{{ fileSize(5242880) }}  → 5 MB
```

#### Validation Functions

```java
// Email validation
engine.getFunctionLibrary().register("isEmail", (String email) -> {
    return email.matches("^[A-Za-z0-9+_.-]+@(.+)$");
});

// URL validation
engine.getFunctionLibrary().register("isUrl", (String url) -> {
    return url.matches("^https?://.*");
});
```

```html
{{ isEmail("test@example.com") }}  → true
{{ isUrl("https://example.com") }}  → true
```

## Function Composition

Combine multiple functions:

```html
<!-- Nested functions -->
{{ upper(trim(username)) }}
{{ round(abs(temperature)) }}
{{ escapeHtml(truncate(comment, 100)) }}

<!-- With operators -->
{{ upper(firstName) + " " + upper(lastName) }}
{{ formatPrice(price * quantity) }}
{{ length(trim(text)) > 100 ? "Long" : "Short" }}
```

## Best Practices

### 1. Use Built-in Functions First

✅ **Good:**
```html
{{ upper(text) }}
{{ round(number) }}
{{ escapeHtml(input) }}
```

### 2. Create Reusable Custom Functions

✅ **Good:**
```java
// Reusable function
engine.getFunctionLibrary().register("formatPrice", (Double price) -> {
    return String.format("$%.2f", price);
});
```

```html
{{ formatPrice(price1) }}
{{ formatPrice(price2) }}
```

❌ **Bad:**
```html
<!-- Repeating logic -->
{{ "$" + round(price1 * 100) / 100 }}
{{ "$" + round(price2 * 100) / 100 }}
```

### 3. Keep Functions Simple

✅ **Good:**
```java
engine.getFunctionLibrary().register("greet", (String name) -> {
    return "Hello, " + name + "!";
});
```

❌ **Bad:**
```java
engine.getFunctionLibrary().register("complexFunction", (String input) -> {
    // 50 lines of complex logic
    // Database queries
    // External API calls
    return result;
});
```

### 4. Always Escape User Input

✅ **Good:**
```html
{{ escapeHtml(userComment) }}
{{ urlEncode(searchQuery) }}
```

❌ **Bad:**
```html
{{ userComment }}  <!-- XSS vulnerability! -->
```

### 5. Use Type-Safe Parameters

✅ **Good:**
```java
engine.getFunctionLibrary().register("add", (Integer a, Integer b) -> {
    return a + b;
});
```

## Complete Function Reference

### String Functions Summary

| Function | Parameters | Returns | Example |
|----------|------------|---------|---------|
| `upper()` | String | String | `{{ upper("hello") }}` |
| `lower()` | String | String | `{{ lower("HELLO") }}` |
| `capitalize()` | String | String | `{{ capitalize("hello") }}` |
| `length()` | String | Integer | `{{ length("hello") }}` |
| `substring()` | String, int, int | String | `{{ substring("hello", 0, 3) }}` |
| `replace()` | String, String, String | String | `{{ replace(text, "a", "b") }}` |
| `trim()` | String | String | `{{ trim(" hello ") }}` |
| `contains()` | String, String | Boolean | `{{ contains(text, "word") }}` |
| `startsWith()` | String, String | Boolean | `{{ startsWith(text, "pre") }}` |
| `endsWith()` | String, String | Boolean | `{{ endsWith(text, "fix") }}` |

### Math Functions Summary

| Function | Parameters | Returns | Example |
|----------|------------|---------|---------|
| `random()` | None | Double | `{{ random() }}` |
| `abs()` | Number | Number | `{{ abs(-5) }}` |
| `max()` | Number, Number | Number | `{{ max(10, 20) }}` |
| `min()` | Number, Number | Number | `{{ min(10, 20) }}` |
| `round()` | Number | Integer | `{{ round(3.7) }}` |
| `floor()` | Number | Integer | `{{ floor(3.7) }}` |
| `ceil()` | Number | Integer | `{{ ceil(3.2) }}` |
| `pow()` | Number, Number | Number | `{{ pow(2, 3) }}` |
| `sqrt()` | Number | Number | `{{ sqrt(16) }}` |

### Date Functions Summary

| Function | Parameters | Returns | Example |
|----------|------------|---------|---------|
| `currentDateTime()` | None | String | `{{ currentDateTime() }}` |
| `currentDate()` | None | String | `{{ currentDate() }}` |
| `currentTime()` | None | String | `{{ currentTime() }}` |
| `timestamp()` | None | Long | `{{ timestamp() }}` |

### HTML Functions Summary

| Function | Parameters | Returns | Example |
|----------|------------|---------|---------|
| `escapeHtml()` | String | String | `{{ escapeHtml(input) }}` |
| `urlEncode()` | String | String | `{{ urlEncode(query) }}` |

## Next Steps

- **[JHP Syntax](JHP-Syntax)** - Expression syntax guide
- **[JHP Context](JHP-Context)** - Working with context
- **[Web Application Tutorial](Web-Application-Tutorial)** - Build with JHP

---

**Need examples?** → [Basic Examples](Basic-Examples)
