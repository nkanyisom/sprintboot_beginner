# Spring Boot Application Development Guide for IntelliJ IDEA

## Complete Step-by-Step Tutorial for Beginners

This guide will walk you through creating your first Spring Boot application using IntelliJ IDEA, from installation to running your first web application.

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Installing Required Software](#installing-required-software)
3. [Setting Up IntelliJ IDEA](#setting-up-intellij-idea)
4. [Creating Your First Spring Boot Project](#creating-your-first-spring-boot-project)
5. [Understanding the Project Structure](#understanding-the-project-structure)
6. [Writing Your First Controller](#writing-your-first-controller)
7. [Running Your Application](#running-your-application)
8. [Testing Your Application](#testing-your-application)
9. [Adding More Features](#adding-more-features)
10. [Troubleshooting Common Issues](#troubleshooting-common-issues)

## Prerequisites

Before we start, you'll need:
- A computer with Windows, macOS, or Linux
- Internet connection for downloading software and dependencies
- Basic understanding of Java (helpful but not mandatory)

## Installing Required Software

### 1. Install Java Development Kit (JDK)

**Step 1:** Download JDK
- Go to [Oracle JDK Downloads](https://www.oracle.com/java/technologies/downloads/) or [OpenJDK](https://openjdk.org/)
- Download JDK 17 or later (recommended: JDK 17 LTS)
- Choose the appropriate version for your operating system

**Step 2:** Install JDK
- Run the downloaded installer
- Follow the installation wizard
- Note the installation path (you'll need this later)

**Step 3:** Verify Installation
- Open Command Prompt (Windows) or Terminal (macOS/Linux)
- Type: `java -version`
- You should see output showing the Java version

### 2. Install IntelliJ IDEA

**Step 1:** Download IntelliJ IDEA
- Go to [JetBrains IntelliJ IDEA](https://www.jetbrains.com/idea/)
- Choose either:
  - **Community Edition** (Free, perfect for learning)
  - **Ultimate Edition** (Paid, with advanced features)

**Step 2:** Install IntelliJ IDEA
- Run the downloaded installer
- Follow the installation wizard
- Choose default settings if unsure

## Setting Up IntelliJ IDEA

### 1. First Launch Setup

**Step 1:** Launch IntelliJ IDEA
- Open IntelliJ IDEA from your applications

**Step 2:** Configure Settings
- When prompted, choose your UI theme (Dark or Light)
- Select default keymap scheme
- Choose plugins to install (you can skip this for now)

**Step 3:** Configure JDK
- Go to `File` → `Project Structure` → `Platform Settings` → `SDKs`
- Click the `+` button and select `Add JDK`
- Navigate to your JDK installation directory
- Click `OK`

## Creating Your First Spring Boot Project

### Method 1: Using IntelliJ's Built-in Spring Boot Template (Recommended for Beginners)

**Step 1:** Start New Project
- Click `New Project` on the welcome screen
- Or go to `File` → `New` → `Project`

**Step 2:** Choose Spring Boot
- Select `Spring Boot` from the left panel
- Click `Next`

**Step 3:** Configure Project Metadata
Fill in the following details:
- **Name:** `my-first-spring-app`
- **Location:** Choose where to save your project
- **Language:** Java
- **Type:** Maven (recommended for beginners)
- **Group:** `com.example`
- **Artifact:** `my-first-spring-app`
- **Package name:** `com.example.myfirstspringapp`
- **Project SDK:** Select your installed JDK
- **Java Version:** 17 (or your JDK version)
- **Packaging:** Jar

**Step 4:** Select Dependencies
On the dependencies screen, add:
- **Spring Web** (Essential for web applications)
- **Spring Boot DevTools** (Helpful for development)
- **Thymeleaf** (Template engine - optional)

**Step 5:** Create Project
- Click `Next`
- Review your settings
- Click `Finish`
- Wait for IntelliJ to download dependencies (this may take a few minutes)

**Why this method is recommended:**
- Fully integrated with IntelliJ IDEA
- Better IDE integration and project setup
- Automatic configuration of IntelliJ-specific settings
- Seamless development experience

### Method 2: Using Spring Initializr (Alternative Method)

**Step 1:** Start New Project
- Click `New Project` on the welcome screen
- Or go to `File` → `New` → `Project`

**Step 2:** Choose Spring Initializr
- Select `Spring Initializr` from the left panel
- Click `Next`

**Step 3:** Configure Project
- Choose your JDK version
- Fill in project details as described above
- Select dependencies

**Step 4:** Generate Project
- Click `Next` and then `Finish`

**When to use this method:**
- When you need specific Spring Boot versions not available in IntelliJ's template
- When working with custom Spring Initializr servers
- When you prefer the web-based Spring Initializr interface

## Understanding the Project Structure

After creating your project, you'll see this structure:

```
my-first-spring-app/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── example/
│   │   │           └── myfirstspringapp/
│   │   │               └── MyFirstSpringAppApplication.java
│   │   └── resources/
│   │       ├── static/          # CSS, JS, images
│   │       ├── templates/       # HTML templates
│   │       └── application.properties
│   └── test/
│       └── java/
│           └── com/
│               └── example/
│                   └── myfirstspringapp/
│                       └── MyFirstSpringAppApplicationTests.java
├── target/                      # Compiled files
├── pom.xml                      # Maven configuration
└── README.md
```

### Key Files Explained:

**1. `MyFirstSpringAppApplication.java`** - Main application class
**2. `pom.xml`** - Maven dependencies and build configuration
**3. `application.properties`** - Application configuration
**4. `src/main/resources/static/`** - Static web content (CSS, JS, images)
**5. `src/main/resources/templates/`** - HTML templates

## Writing Your First Controller

### Step 1: Create a Controller Package

**In IntelliJ:**
- Right-click on `com.example.myfirstspringapp` package
- Select `New` → `Package`
- Name it `controller`

### Step 2: Create Your First Controller

**Create the Controller Class:**
- Right-click on the `controller` package
- Select `New` → `Java Class`
- Name it `HelloController`

**Add the Controller Code:**

```java
package com.example.myfirstspringapp.controller;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloController {
    
    @GetMapping("/")
    public String home() {
        return "Welcome to my first Spring Boot application!";
    }
    
    @GetMapping("/hello")
    public String hello() {
        return "Hello, World! This is my Spring Boot app.";
    }
    
    @GetMapping("/about")
    public String about() {
        return "This is a simple Spring Boot application created with IntelliJ IDEA.";
    }
}
```

### Understanding the Code:

- `@RestController`: Tells Spring this class handles web requests
- `@GetMapping("/")`: Maps HTTP GET requests to the method
- The methods return strings that will be displayed in the browser

## Running Your Application

### Method 1: Using IntelliJ's Run Button

**Step 1:** Find the Main Class
- Open `MyFirstSpringAppApplication.java`
- Look for the `main` method

**Step 2:** Run the Application
- Click the green triangle (▶️) next to the `main` method
- Or right-click on the file and select `Run 'MyFirstSpringAppApplication'`

**Step 3:** Wait for Startup
- Watch the console output
- Look for: `Started MyFirstSpringAppApplication in X.XXX seconds`
- Default port is 8080

### Method 2: Using Maven

**In IntelliJ Terminal:**
- Open the Terminal tab at the bottom
- Type: `mvn spring-boot:run`
- Press Enter

### Method 3: Using the Run Configuration

**Step 1:** Create Run Configuration
- Go to `Run` → `Edit Configurations`
- Click `+` → `Spring Boot`
- Name: `My Spring Boot App`
- Main class: `com.example.myfirstspringapp.MyFirstSpringAppApplication`
- Click `OK`

**Step 2:** Run Using Configuration
- Select your configuration from the dropdown
- Click the run button

## Testing Your Application

### Using a Web Browser

**Step 1:** Open Your Browser
- Go to: `http://localhost:8080`
- You should see: "Welcome to my first Spring Boot application!"

**Step 2:** Test Other Endpoints
- Visit: `http://localhost:8080/hello`
- Visit: `http://localhost:8080/about`

### Using IntelliJ's HTTP Client

**Step 1:** Create HTTP Request File
- Right-click on your project root
- Select `New` → `HTTP Request`
- Name it `test-requests.http`

**Step 2:** Add Test Requests

```http
### Test home page
GET http://localhost:8080/

### Test hello endpoint
GET http://localhost:8080/hello

### Test about endpoint
GET http://localhost:8080/about
```

**Step 3:** Run Requests
- Click the green arrow next to each request
- View responses in the output panel

## Adding More Features

### 1. Adding a Simple HTML Page

**Step 1:** Create Controller for HTML
```java
@Controller
public class PageController {
    
    @GetMapping("/welcome")
    public String welcomePage() {
        return "welcome"; // This refers to welcome.html
    }
}
```

**Step 2:** Create HTML Template
- Create file: `src/main/resources/templates/welcome.html`

```html
<!DOCTYPE html>
<html>
<head>
    <title>Welcome Page</title>
</head>
<body>
    <h1>Welcome to Spring Boot!</h1>
    <p>This is a simple HTML page served by Spring Boot.</p>
    <a href="/">Back to Home</a>
</body>
</html>
```

### 2. Adding CSS Styling

**Step 1:** Create CSS File
- Create file: `src/main/resources/static/css/style.css`

```css
body {
    font-family: Arial, sans-serif;
    background-color: #f0f0f0;
    margin: 0;
    padding: 20px;
}

h1 {
    color: #333;
    text-align: center;
}

.container {
    max-width: 800px;
    margin: 0 auto;
    background-color: white;
    padding: 20px;
    border-radius: 10px;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}
```

**Step 2:** Link CSS in HTML
```html
<head>
    <title>Welcome Page</title>
    <link rel="stylesheet" href="/css/style.css">
</head>
```

### 3. Adding Application Properties

**Edit `application.properties`:**
```properties
# Server configuration
server.port=8080
server.servlet.context-path=/

# Application name
spring.application.name=My First Spring App

# Logging level
logging.level.com.example.myfirstspringapp=DEBUG
```

## Troubleshooting Common Issues

### 1. Port Already in Use Error

**Problem:** `Port 8080 was already in use`

**Solutions:**
- Change port in `application.properties`: `server.port=8081`
- Kill the process using port 8080
- Restart IntelliJ IDEA

### 2. JDK Not Found

**Problem:** `Cannot resolve JDK`

**Solutions:**
- Go to `File` → `Project Structure` → `Project Settings` → `Project`
- Set correct Project SDK
- Ensure JDK is properly installed

### 3. Dependencies Not Downloaded

**Problem:** Cannot resolve Spring Boot dependencies

**Solutions:**
- Check internet connection
- Go to `View` → `Tool Windows` → `Maven`
- Click refresh button (↻)
- Run `mvn clean install` in terminal

### 4. Application Won't Start

**Problem:** Application fails to start

**Solutions:**
- Check console for error messages
- Ensure main class has `@SpringBootApplication` annotation
- Verify `pom.xml` has correct dependencies

### 5. 404 Error in Browser

**Problem:** Page not found

**Solutions:**
- Check if application is running (look for "Started" message)
- Verify URL spelling
- Check controller mappings
- Ensure controller is in the correct package

## Next Steps

Congratulations! You've created your first Spring Boot application. Here's what you can learn next:

### Immediate Next Steps:
1. **Add a database** (H2, MySQL, PostgreSQL)
2. **Learn about Spring Data JPA** for database operations
3. **Create REST APIs** with proper HTTP methods
4. **Add form handling** with Thymeleaf
5. **Implement basic authentication**

### Learning Resources:
- [Spring Boot Official Documentation](https://spring.io/projects/spring-boot)
- [Spring Boot Guides](https://spring.io/guides)
- [Baeldung Spring Boot Tutorials](https://www.baeldung.com/spring-boot)

### Project Ideas:
- **To-Do List Application**
- **Simple Blog**
- **Contact Management System**
- **Weather App with REST API**

## Conclusion

You've successfully created and run your first Spring Boot application using IntelliJ IDEA! This foundation will help you build more complex applications as you continue learning Spring Boot and Java development.

Remember:
- Practice regularly
- Read error messages carefully
- Use IntelliJ's built-in tools and debugging features
- Don't hesitate to consult documentation and tutorials

Happy coding! 🚀

---

## Additional Resources

### Useful IntelliJ IDEA Shortcuts:
- `Ctrl + Shift + F10` (Windows/Linux) or `Cmd + Shift + R` (Mac): Run current file
- `Ctrl + F9` (Windows/Linux) or `Cmd + F9` (Mac): Build project
- `Shift + F10` (Windows/Linux) or `Ctrl + R` (Mac): Run last configuration
- `Ctrl + Shift + F9` (Windows/Linux) or `Cmd + Shift + F9` (Mac): Debug mode

### Maven Commands:
- `mvn clean`: Clean project
- `mvn compile`: Compile source code
- `mvn test`: Run tests
- `mvn package`: Create JAR file
- `mvn spring-boot:run`: Run Spring Boot application

### Spring Boot Annotations Quick Reference:
- `@SpringBootApplication`: Main application class
- `@RestController`: REST API controller
- `@Controller`: MVC controller
- `@GetMapping`: Handle GET requests
- `@PostMapping`: Handle POST requests
- `@RequestMapping`: General request mapping
- `@Autowired`: Dependency injection