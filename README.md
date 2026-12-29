# Task 1 · Spring MVC greetings

The same controller serves a plain text response and a personalized HTML page. The application uses Java 17, Spring Boot 4.2.1, Spring Web MVC, Thymeleaf, Lombok and Maven.

## Run locally

Use JDK 17. From the repository root, run `.\mvnw.cmd spring-boot:run` in Windows PowerShell or `./mvnw spring-boot:run` on macOS or Linux. Both exercises use port 8080, so stop the other app first.

## Browser results

### 1. [Home](http://localhost:8080/)

`GET /` returned HTTP 200. Spring writes the value returned by `hello()` directly into the response because the method has `@ResponseBody`.

![Plain text response from the home page](screenshots/home.png)

### 2. [Default greeting](http://localhost:8080/greeting)

`GET /greeting` returned HTTP 200. With no query parameter, the controller uses the default name `World`.

![Hello, World! above the Vistula logo](screenshots/default.png)

### 3. [Personalized greeting](http://localhost:8080/greeting?name=Vistula)

`GET /greeting?name=Vistula` returned HTTP 200. Changing `name` changes the greeting without requiring another HTML file.

![Hello, Vistula! with the same logo](screenshots/named.png)

## How the view works

[HelloController](src/main/java/pl/edu/vistula/firstprojectjavaspring/controller/HelloController.java) adds `name` to the model and returns the view name `greeting`. Thymeleaf resolves [greeting.html](src/main/resources/templates/greeting.html) and renders the value with `th:text`. Spring serves the [logo](src/main/resources/static/images/vistula.png) as a static resource. The browser checks verified both the greeting text and that the image loaded.
