# Product Management API

A Spring Boot REST API for managing products using Java, Spring Boot,
Spring Data JPA, Hibernate, and MySQL.

This project was developed as part of a Spring Boot technical assessment.

---

## Features

- Create a product
- Retrieve all products
- Retrieve a product by ID
- Update a product
- Delete a product
- Find products by category
- Input validation
- Global exception handling
- Product-not-found handling
- MySQL database persistence
- RESTful API design

---

## Technology Stack

| Technology | Usage |
|------------|-------|
| Java 17 | Programming Language |
| Spring Boot 4.1.1 | Backend Framework |
| Spring Web MVC | REST API |
| Spring Data JPA | Database Operations |
| Hibernate | ORM |
| MySQL 8 | Database |
| Maven | Build Tool |
| Postman | API Testing |
| IntelliJ IDEA | Development Environment |

---

## Project Structure

```text
src/main/java/com/example/productmanagementapi/

├── controller
│   └── ProductController.java
│
├── entity
│   └── Product.java
│
├── exception
│   ├── GlobalExceptionHandler.java
│   └── ProductNotFoundException.java
│
├── repository
│   └── ProductRepository.java
│
├── service
│   └── ProductService.java
│
└── ProductManagementApiApplication.java

## ⚙️ Prerequisites

Before running the application, ensure you have the following installed and set up on your machine:

1. **Java Development Kit (JDK):** Version 17 or higher
2. **Database:** MySQL Server 8.0 or higher
3. **Build Tool:** Apache Maven (Maven wrapper `mvnw` is included in the project root)
4. **IDE:** IntelliJ IDEA or Eclipse
5. **API Testing Tool:** Postman (or cURL)

### Database Configuration
1. Open MySQL Workbench or MySQL CLI.
2. Create the target database:
   ```sql
   CREATE DATABASE product_management;
