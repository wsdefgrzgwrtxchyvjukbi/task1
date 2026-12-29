# Task 1 · Spring MVC Greetings

## About the Project

One Spring controller handles two kinds of responses. The home endpoint sends plain text directly to the browser. The greeting endpoint passes a name to a Thymeleaf template and returns a complete HTML page.

## Technologies Used

Java 17 · Spring Boot 4.2.1 · Spring Web MVC · Thymeleaf · Lombok · Maven

## Features

- Display a welcome message at the root URL.
- Personalize the greeting with a query parameter or use the default name, World.
- Load the Vistula logo from the application's static resources.

## Project Structure

```text
src/main/
├── java/pl/edu/vistula/firstprojectjavaspring/
│   ├── FirstProjectJavaSpringApplication.java
│   └── controller/HelloController.java
└── resources/
    ├── application.properties
    ├── static/images/vistula.png
    └── templates/greeting.html
```

## Endpoints

| Request | Response |
| --- | --- |
| [GET /](http://localhost:8080/) | Plain text welcome message |
| [GET /greeting](http://localhost:8080/greeting) | HTML displaying **Hello, World!** |
| [GET /greeting?name=Vistula](http://localhost:8080/greeting?name=Vistula) | HTML displaying **Hello, Vistula!** |

## How to Run

Install JDK 17 and open the repository root in a terminal. The Maven wrapper downloads dependencies on the first run.

| Platform | Command |
| --- | --- |
| Windows PowerShell | `.\mvnw.cmd spring-boot:run` |
| macOS or Linux | `./mvnw spring-boot:run` |

Both exercises use port 8080. Press Ctrl+C to stop one before starting the other.

## Screenshots and Use Cases

### 1. [Home](http://localhost:8080/)

`GET /` returned HTTP 200. Spring writes the value returned by `hello()` directly into the response because the method has `@ResponseBody`.

![Plain text response from the home page](screenshots/home.png)

### 2. [Default greeting](http://localhost:8080/greeting)

`GET /greeting` returned HTTP 200. With no query parameter, the controller uses the default name `World`.

![Hello, World! above the Vistula logo](screenshots/default.png)

### 3. [Personalized greeting](http://localhost:8080/greeting?name=Vistula)

`GET /greeting?name=Vistula` returned HTTP 200. Changing `name` changes the greeting without requiring another HTML file.

![Hello, Vistula! with the same logo](screenshots/named.png)

## Architecture

[HelloController](src/main/java/pl/edu/vistula/firstprojectjavaspring/controller/HelloController.java) adds `name` to the model and returns the view name `greeting`. Thymeleaf resolves [greeting.html](src/main/resources/templates/greeting.html) and renders the value with `th:text`. Spring serves the [logo](src/main/resources/static/images/vistula.png) as a static resource. The browser checks verified both the greeting text and that the image loaded.

## Learning Outcomes

- Use `@ResponseBody` to return text and a view name to render HTML.
- Bind an optional query parameter with `@RequestParam` and supply a default value.
- Pass data through the MVC model and render it in a reusable template.

## Author

**Danyil Danyliuk** · EN75634

Vistula University · Exercise 16 — First Two Spring Framework Apps
