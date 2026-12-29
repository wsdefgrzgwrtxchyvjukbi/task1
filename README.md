# Task 1 – Spring MVC

## About the project

I made a small Spring Boot app with one controller. The home page returns a plain text message. The greeting page uses Thymeleaf to display a name and the Vistula logo.

## Technologies used

- Java 17 and Maven
- Spring Boot and Spring Web MVC
- Thymeleaf

## Project structure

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

| Method | URL | Result |
| --- | --- | --- |
| GET | [/](http://localhost:8080/) | Welcome message |
| GET | [/greeting](http://localhost:8080/greeting) | Hello, World! |
| GET | [/greeting?name=Vistula](http://localhost:8080/greeting?name=Vistula) | Hello, Vistula! |

## How to run

Install JDK 17 and run the Maven wrapper from the project folder.

- Windows PowerShell — `.\mvnw.cmd spring-boot:run`
- macOS or Linux — `./mvnw spring-boot:run`

Open [localhost:8080](http://localhost:8080/) in your browser. Try replacing `Vistula` in the last URL with your own name.

## Screenshots

### Home page

![Plain text welcome message](screenshots/home.png)

### Default greeting

<img src="screenshots/default.png" alt="Hello, World! with the Vistula logo" width="440">

### Personalized greeting

<img src="screenshots/named.png" alt="Hello, Vistula! with the Vistula logo" width="440">

## Author

Danyil Danyliuk · EN75634
