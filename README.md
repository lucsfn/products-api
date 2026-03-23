# Products API

A simple REST API built for learning CRUD with Spring Boot.

This project demonstrates a basic product registration flow using:

- Spring Web to expose HTTP endpoints
- Spring Data JPA for persistence
- In-memory H2 database for easy local testing

## Project Goal

This project was built with a learning-focused approach. The idea is to practice the core concepts of a Java API:

- Layered structure (controller, repository, model)
- CRUD operations
- JPA entity mapping
- Endpoint testing with Postman

## Technologies

- Java 21
- Spring Boot 3.2.5
- Spring Web
- Spring Data JPA
- H2 Database (in-memory)
- Maven

## Code Structure

```text
src/main/java/com/github/lucsfn
|- ProductsApiApplication.java
|- controller/
|  |- ProductsController.java
|- model/
|  |- Product.java
|- repository/
   |- ProductRepository.java
```

### Layers

- `Product` (`model`): JPA entity that represents the `PRODUCT` table.
- `ProductRepository` (`repository`): interface extending `JpaRepository`, providing default database operations plus name-based search (`findByName`).
- `ProductsController` (`controller`): REST layer exposing create, read, update, and delete endpoints.

## Application Configuration

File: `src/main/resources/application.yml`

Key points:

- In-memory H2 database: `jdbc:h2:mem:products`
- H2 console enabled at: `http://localhost:8080/h2-console`
- Credentials:
  - username: `sa`
  - password: `password`

File: `src/main/resources/data.sql`

At startup, the `PRODUCT` table is created with the fields:

- `id` (PK, string)
- `name`
- `description`
- `price`

## Available Endpoints

Local base URL: `http://localhost:8080/products`

### 1) Create product

- Method: `POST`
- URL: `/products`
- Body (JSON):

```json
{
  "name": "Arroz",
  "description": "Arroz 5 Kg",
  "price": 30
}
```

Note: `id` is generated automatically in the controller using UUID.

### 2) Get product by ID

- Method: `GET`
- URL: `/products/{id}`

### 3) Get products by name

- Method: `GET`
- URL: `/products?name=Arroz`

Returns a list of products matching the provided name.

### 4) Update product

- Method: `PUT`
- URL: `/products/{id}`
- Body (JSON):

```json
{
  "name": "Feijao",
  "description": "Feijao 2 Kg",
  "price": 13
}
```

Note: the `id` used for update comes from the URL, not the request body.

### 5) Delete product

- Method: `DELETE`
- URL: `/products/{id}`

## How To Run

### Prerequisites

- Java 21
- Maven (or use the project's Maven Wrapper)

### Running locally

From the project root:

```bash
./mvnw spring-boot:run
```

On Windows (PowerShell or CMD):

```bat
mvnw.cmd spring-boot:run
```

The application runs on port `8080`.

## Tests

To run tests:

```bash
./mvnw test
```

On Windows:

```bat
mvnw.cmd test
```

At the moment, the project includes a basic context test (`contextLoads`) to validate application bootstrap.

## Postman Collection

A ready-to-use collection is available at:

- `src/main/resources/ProductsAPI.postman_collection.json`

It includes requests for:

- POST product
- GET by ID
- GET by name
- PUT (update)
- DELETE by ID
