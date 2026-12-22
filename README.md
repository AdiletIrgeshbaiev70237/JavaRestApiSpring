# JavaRestApiSpring

A Spring Boot REST API for managing products. The application uses Spring Data JPA and an in-memory H2 database, with Swagger UI for trying requests.

## Technologies

- Java 21
- Spring Boot 4.2.0
- Spring Web MVC
- Spring Data JPA and Hibernate
- H2 Database
- springdoc-openapi 3.2.1
- Maven and Maven Wrapper

## Run locally

Install JDK 21. From the repository root, run

```bash
./mvnw spring-boot:run
```

On Windows, use `.\mvnw.cmd spring-boot:run`. Stop the application with Ctrl+C. Run tests with `./mvnw test` or `.\mvnw.cmd test` on Windows.

- [Swagger UI](http://localhost:8080/swagger-ui/index.html)
- [OpenAPI JSON](http://localhost:8080/v3/api-docs)
- [H2 Console](http://localhost:8080/console/)

## API endpoints

| Method | Path | Action | Success |
| --- | --- | --- | --- |
| POST | `/api/v1/products` | Create a product | 201 |
| GET | `/api/v1/products` | List products | 200 |
| GET | `/api/v1/products/{id}` | Find a product | 200 |
| PUT | `/api/v1/products/{id}` | Update a product | 200 |
| DELETE | `/api/v1/products/{id}` | Delete a product | 204 |

A missing product returns 404 for lookup, update or deletion. The list endpoint returns an empty array when there are no products.

### Example POST body

```json
{"name":"Java best"}
```

Use the ID returned by POST for subsequent requests. A PUT body can contain `{"id":1,"name":"Java > JavaScript"}`. The ID in the URL selects the product.

## Database

The H2 console uses JDBC URL `jdbc:h2:mem:testdb`, username `sa` and an empty password. To view the table, run

```sql
SELECT * FROM PRODUCTS;
```

The in-memory data is lost when the application stops.

## Project structure

- `product/api` handles HTTP requests and response models.
- `product/service` implements product operations.
- `product/repository` provides JPA persistence.
- `product/domain` defines the entity.
- `product/support` contains mapping and exception handling.

## Screenshots

### Create a product

POST returns 201 with the created product.

![POST response](src/main/resources/screenshots/post.png)

### List products

GET returns the product collection.

![GET all products](src/main/resources/screenshots/get-all.png)

### Find by ID

GET returns the selected product.

![GET by ID](src/main/resources/screenshots/get-by-id.png)

### Update a product

PUT returns the updated product.

![PUT response](src/main/resources/screenshots/put.png)

### Verify the update

GET retrieves the updated name.

![GET after PUT](src/main/resources/screenshots/get-after-put.png)

### Delete a product

DELETE returns 204 with no response body.

![DELETE response](src/main/resources/screenshots/delete.png)

### Verify deletion

A subsequent GET for the deleted ID returns 404.

![GET after DELETE](src/main/resources/screenshots/get-after-delete.png)

### H2 Console

The SQL query displays the remaining products.

![H2 products table](src/main/resources/screenshots/h2-console.png)

