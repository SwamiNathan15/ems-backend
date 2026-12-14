# Employee Management System (EMS) – Backend

A RESTful backend application for an Employee Management System, developed using Java and Spring Boot. The application uses PostgreSQL for persistent data storage.

## Tech Stack

| Technology | Purpose |
|---|---|
| Java | Backend programming language |
| Spring Boot | Backend application framework |
| Spring Web | Building REST APIs |
| Spring Data JPA | Database interaction and ORM |
| Hibernate | Object-relational mapping |
| PostgreSQL | Relational database |
| Maven | Dependency management and build automation |

## Project Structure

```text
ems-backend/
├── .mvn/
├── src/
│   ├── main/
│   │   ├── java/com/swaminathan/ems_backend/
│   │   │   ├── controller/
│   │   │   │   └── HealthController.java
│   │   │   └── EmsBackendApplication.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
├── .gitignore
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

## Prerequisites

Before running the application, install:

- Java JDK
- PostgreSQL
- Git

## Database Configuration

Create a PostgreSQL database:

```sql
CREATE DATABASE ems_db;
```

Configure the database environment variables before starting the application:

```bash
export DB_URL="jdbc:postgresql://localhost:5432/ems_db"
export DB_USERNAME="ems_user"
export DB_PASSWORD="your_database_password"
```

Replace the username and password with your actual PostgreSQL credentials.

**Important:** Never commit actual database passwords or other secrets to GitHub.

## Run Locally

Clone the repository:

```bash
git clone https://github.com/SwamiNathan15/ems-backend.git
```

Navigate into the project:

```bash
cd ems-backend
```

Start the application:

```bash
./mvnw spring-boot:run
```

The Spring Boot application runs on:

```text
http://localhost:8080
```

## Build the Application

To build the project:

```bash
./mvnw clean package
```

## API

The project currently includes a health-check controller.

Additional employee management endpoints can be added as the application develops.

## Future Improvements

- Employee CRUD operations
- REST API integration with a frontend application
- Request validation and exception handling
- Spring Security and authentication
- Docker containerization
- Docker Compose integration with PostgreSQL
- Cloud deployment



This project is being developed as a hands-on learning project to understand Java backend development, REST APIs, database integration, and cloud deployment.
