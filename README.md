# Task 1 – Spring MVC

Danyil Danyliuk · EN75634

I used one controller for both pages. At `/`, `@ResponseBody` sends the welcome message straight to the browser. At `/greeting`, the controller passes the name to `greeting.html` and Thymeleaf renders the page.

With Java 17 installed, run `.\mvnw.cmd spring-boot:run` on Windows or `./mvnw spring-boot:run` on macOS or Linux.

Open [the home page](http://localhost:8080/), then try [the default greeting](http://localhost:8080/greeting). Without a name it says “Hello, World!”. Here’s what I got with [name=Vistula](http://localhost:8080/greeting?name=Vistula).

<img src="screenshots/named.png" alt="Hello, Vistula! above the university logo" width="440">
