# Video Game Store

A simple e-commerce application built with Java and Spring Boot. This project represents an online video game store where users can browse products, view categories, and manage their shopping experience.

## Features

- Browse available video games and products.
- View product details and categories.
- Search and filter products.
- Manage product inventory and stock.
- Create, update, and delete categories (admin only).
- RESTful API built with Spring Boot.

## Technologies Used

- Java
- Spring Boot
- Spring Data JPA
- MySQL
- Maven
- Insomnia (API testing)

## Getting Started

1. Clone or download this repository.
2. Open the project in IntelliJ IDEA.
3. Configure your database connection in `application.properties`.
4. Run the Spring Boot application.
5. The API will run locally at:

   `http://localhost:8080`

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/products` | Get all products |
| GET | `/products/{id}` | Get a product by ID |
| GET | `/categories` | Get all categories |
| GET | `/categories/{id}` | Get a category by ID |
| GET | `/categories/{id}/products` | Get products in a category |
| POST | `/categories` | Create a category |
| PUT | `/categories/{id}` | Update a category |
| DELETE | `/categories/{id}` | Delete a category |

**Note:** Creating, updating, and deleting categories requires administrator authorization.

## Purpose

This project was created as part of the Pluralsight E-Commerce API Capstone project, using a Video Game Store as the chosen business scenario.
