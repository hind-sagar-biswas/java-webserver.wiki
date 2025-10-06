This guide will help you install and set up Java WebServer in your project.

## Prerequisites

Before installing Java WebServer, ensure you have:

- **Java 17 or higher** installed
- **Maven 3.6+** for dependency management
- Basic knowledge of Java and Maven

### Verify Java Installation

```bash
java -version
# Should show Java 17 or higher
```

### Verify Maven Installation

```bash
mvn -version
# Should show Maven 3.6 or higher
```

## Installation Methods

### Method 1: Maven Dependency (Recommended)

Add Java WebServer as a dependency to your existing Maven project.

#### Step 1: Configure GitHub Package Repository

Add the GitHub package repository to your `pom.xml`:

```xml
<repositories>
    <repository>
        <id>github</id>
        <name>GitHub hind-sagar-biswas Java WebServer</name>
        <url>https://maven.pkg.github.com/hind-sagar-biswas/java-webserver</url>
        <snapshots>
            <enabled>true</enabled>
        </snapshots>
        <releases>
            <enabled>true</enabled>
        </releases>
    </repository>
</repositories>
```

#### Step 2: Add the Dependency

Add the Java WebServer dependency:

```xml
<dependencies>
    <dependency>
        <groupId>com.github.hind-sagar-biswas</groupId>
        <artifactId>java-webserver</artifactId>
        <version>1.2.0</version>
    </dependency>
</dependencies>
```

#### Step 3: Install Dependencies

```bash
mvn clean install
```

### Method 2: Clone and Build from Source

Clone the repository and build it yourself.

#### Step 1: Clone the Repository

```bash
git clone https://github.com/hind-sagar-biswas/java-webserver.git
cd java-webserver
```

#### Step 2: Build the Project

```bash
mvn clean package
```

This creates a JAR file in the `target/` directory.

#### Step 3: Use as a Library

Include the generated JAR in your project's classpath, or install it to your local Maven repository:

```bash
mvn clean install
```

### Method 3: Standalone Executable

Run the server directly from the cloned repository.

#### Step 1: Clone the Repository

```bash
git clone https://github.com/hind-sagar-biswas/java-webserver.git
cd java-webserver
```

#### Step 2: Compile

```bash
mvn compile
```

#### Step 3: Run

```bash
mvn exec:java -Dexec.mainClass="com.hindbiswas.server.App"
```

## Project Setup

### Create a New Maven Project

If you're starting from scratch:

```bash
mvn archetype:generate \
  -DgroupId=com.example \
  -DartifactId=my-webserver \
  -DarchetypeArtifactId=maven-archetype-quickstart \
  -DinteractiveMode=false

cd my-webserver
```

### Configure pom.xml

Update your `pom.xml` with Java 17+ and the Java WebServer dependency:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>my-webserver</artifactId>
    <version>1.0.0</version>

    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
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

## Verify Installation

Create a simple test file to verify the installation:

**src/main/java/com/example/TestServer.java**

```java
package com.example;

import com.hindbiswas.server.core.WebServer;
import com.hindbiswas.server.http.Response;
import com.hindbiswas.server.routing.HybridRouter;

public class TestServer {
    public static void main(String[] args) {
        WebServer server = new WebServer(8080);
        HybridRouter router = new HybridRouter();
        
        router.get("/", req -> Response.text("Java WebServer is working!"));
        
        server.setRouter(router);
        System.out.println("Test server starting on http://localhost:8080");
        server.start();
    }
}
```

### Run the Test

```bash
mvn compile exec:java -Dexec.mainClass="com.example.TestServer"
```

Visit `http://localhost:8080` in your browser. You should see "Java WebServer is working!"

## Directory Structure

For a typical Java WebServer project:

```
my-webserver/
├── pom.xml
├── src/
│   └── main/
│       └── java/
│           └── com/
│               └── example/
│                   └── App.java
└── www/                    # Web root directory
    ├── index.html
    ├── index.jhp
    ├── css/
    ├── js/
    └── images/
```

## Create Web Root Directory

Create a directory to serve static files:

```bash
mkdir -p www
echo "<h1>Welcome!</h1>" > www/index.html
```

## Common Installation Issues

### Issue: GitHub Package Authentication

**Problem:** Cannot access GitHub packages without authentication.

**Solution:** Create a GitHub personal access token and configure Maven settings:

1. Generate a token at https://github.com/settings/tokens
2. Add to `~/.m2/settings.xml`:

```xml
<settings>
    <servers>
        <server>
            <id>github</id>
            <username>YOUR_GITHUB_USERNAME</username>
            <password>YOUR_PERSONAL_ACCESS_TOKEN</password>
        </server>
    </servers>
</settings>
```

### Issue: Java Version Mismatch

**Problem:** `Unsupported class file major version`

**Solution:** Ensure you're using Java 17 or higher:

```bash
export JAVA_HOME=/path/to/java17
java -version
```

### Issue: Port Already in Use

**Problem:** `Address already in use: bind`

**Solution:** Change the port or kill the process using port 8080:

```bash
# Linux/Mac
lsof -ti:8080 | xargs kill -9

# Windows
netstat -ano | findstr :8080
taskkill /PID <PID> /F
```

## Next Steps

Now that you have Java WebServer installed:

1. **[Quick Start](Quick-Start)** - Create your first server
2. **[Configuration](Configuration)** - Learn about configuration options
3. **[Routing](Routing)** - Define routes for your application

## Updating

To update to the latest version, change the version in your `pom.xml`:

```xml
<dependency>
    <groupId>com.github.hind-sagar-biswas</groupId>
    <artifactId>java-webserver</artifactId>
    <version>1.2.0</version> <!-- Update this -->
</dependency>
```

Then run:

```bash
mvn clean install
```

---

**Need help?** Check out the [Quick Start](Quick-Start) guide or see [Basic Examples](Basic-Examples).
