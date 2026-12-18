# Exercise 16: First two Spring Framework apps

**Student:** Mutagoma Igor
**University:** Vistula University

## Repository contents

| Item | Description |
|---|---|
| `first-project-java-spring/` | Task 1: Spring MVC application with a Thymeleaf view |
| `first-rest-api-spring/` | Task 2: REST API for products (POST, GET, PUT, DELETE, exception handling, Swagger, H2 + JPA) |
| `screenshots/` | Evidence of every tested step (listed below) |
| `REPORT.txt` | Written answer to the question from slide 62 |
| `README.md` | This file |

**Stack:** Java 17, Spring Boot 4.2.0, Maven, springdoc-openapi 3.0.0, H2, Spring Data JPA

## How to run

1. Open a project folder in IntelliJ IDEA (the folder that contains `pom.xml`) and let Maven load.
2. Run the main class (`FirstProjectJavaSpringApplication` or `FirstRestApiSpringApplication`).
3. Run only one application at a time, because both use port 8080.

Task 1 pages:
- `http://localhost:8080/`
- `http://localhost:8080/greeting?name=Vistula`

Task 2 addresses:
- API: `http://localhost:8080/api/v1/products`
- Swagger UI: `http://localhost:8080/swagger-ui/index.html`
- H2 console: `http://localhost:8080/console` (JDBC URL `jdbc:h2:mem:testdb`, user `sa`, empty password)

---

## Task 1: first-project-java-spring

A Spring MVC application. `HelloController` is annotated with `@Controller`:
- `/` uses `@ResponseBody`, so the returned text is written directly to the response.
- `/greeting` returns the view name `greeting`, which Thymeleaf renders from `greeting.html`, with the `name` request parameter (default `World`) and an image from `static/images/vistula.png`.

![Hello page](screenshots/01-hello-page.png)
![Greeting default](screenshots/02-greeting-default.png)
![Greeting with name Vistula](screenshots/03-greeting-vistula.png)

---

## Task 2: first-rest-api-spring

Layers: `ProductController` (API) → `ProductService` → `ProductMapper` → `ProductRepository` → H2 database. Request and response classes keep the API separate from the `Product` entity.

### Create product (POST) and Swagger

![POST 201](screenshots/04-post-201.png)
![Swagger UI](screenshots/05-swagger-ui.png)
![OpenAPI docs](screenshots/06-swagger-api-docs.png)

### Find product by id (GET) and error handling

First the application returned a raw 500 error for an unknown id. After adding `ProductNotFoundException`, `ProductExceptionSupplier` and the `@ControllerAdvice` class `ProductExceptionAdvisor`, it returns 404 with a JSON message.

![GET in browser](screenshots/07-get-browser.png)
![GET in Postman](screenshots/08-get-postman.png)
![GET in Swagger (request)](screenshots/09-get-swagger-request.png)
![GET in Swagger (response)](screenshots/10-get-swagger-response.png)
![500 error before the fix](screenshots/11-get-999-before-500.png)
![404 message in browser](screenshots/12-get-999-browser-404.png)
![404 message in Postman](screenshots/13-get-999-postman-404.png)

### Update product (PUT)

![PUT 200](screenshots/14-put-200.png)
![GET after update](screenshots/15-get-after-update.png)
![PUT 404 for unknown id](screenshots/16-put-404.png)
![Swagger PUT endpoint](screenshots/17-swagger-put-block.png)

### Find all products (GET) and delete (DELETE)

![GET all, empty](screenshots/18-get-all-empty.png)
![GET all, three products](screenshots/19-get-all-three.png)
![DELETE 204](screenshots/20-delete-204.png)
![GET all after delete](screenshots/21-get-all-after-delete.png)
![DELETE 404 for unknown id](screenshots/22-delete-404.png)
![Swagger with all endpoints](screenshots/23-swagger-all-blocks.png)

### Database (H2 + Spring Data JPA)

`Product` became a JPA entity and the hand-written `HashMap` repository was replaced by an interface that extends `JpaRepository`. The H2 console shows the `PRODUCTS` table and the rows created through the API.

![H2 table and SELECT result](screenshots/24-h2-table-and-select.png)



## Answer to the question from slide 62

`ProductRepository` is an empty interface, but it extends `JpaRepository`, which already declares `save`, `findById`, `findAll` and `deleteById`. At startup Spring Data generates the implementation automatically (based on `SimpleJpaRepository`) and injects it into `ProductService`. Hibernate turns the calls into SQL, visible in the console thanks to `logging.level.org.hibernate.SQL=DEBUG`.

The same text is in [REPORT.txt](REPORT.txt).
