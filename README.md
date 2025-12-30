# Microservices Bookstore Project

This project is a microservices-based application demonstrating a basic bookstore system with observability and resilience features. It is built using Spring Boot, MySQL, and Docker Compose.

## 📺 Video Demo
[Watch the Video Demo](https://drive.google.com/file/d/12FctFqFU6WbvDvoqxQangicj6HENWDlq/view?usp=sharing)

## 🏗️ Architecture

The application consists of the following components:

- **MySQL Database**: Central database for storing book information.
- **Pricing Service**: A service that provides pricing information for books. It includes simulated failures to test resilience.
- **Book Service**: The core service for managing books and handling borrowing operations. Multiple instances are deployed for load balancing.

## 🚀 Getting Started

### Prerequisites
- [Docker](https://www.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)

### Running the Project

To build and start all services, run the following command in the project root:

```bash
docker-compose up --build -d
```

This command will:
1. Build the Docker images for `book-service` and `pricing-service`.
2. Start a MySQL container.
3. Start one instance of `pricing-service`.
4. Start three instances of `book-service` (`book-service-1`, `book-service-2`, `book-service-3`).

## 📡 API Endpoints

### Book Service (Port 8081, 8083, 8084)
- `GET /api/books`: List all books.
- `POST /api/books`: Create a new book.
- `POST /api/books/{id}/borrow`: Borrow a book (decrements stock).

### Pricing Service (Port 8082)
- `GET /api/prices/{bookId}`: Get the price for a specific book.
  - Query Param: `fail=true` to force a failure.
  - Includes a 30% random failure rate to simulate instability.

## 🛠️ Observability & Health

Each service includes Spring Boot Actuator for health monitoring.

- **Book Service Health**: `http://localhost:8081/actuator/health`
- **Pricing Service Health**: `http://localhost:8082/actuator/health`

## 🐳 Docker Services

| Container Name | Internal Port | External Port |
| :--- | :--- | :--- |
| `mysql-bookstore` | `3306` | `3306` |
| `pricing-service` | `8082` | `8082` |
| `book-service-1` | `8081` | `8081` |
| `book-service-2` | `8081` | `8083` |
| `book-service-3` | `8081` | `8084` |
