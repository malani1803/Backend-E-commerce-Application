# 🛒 Backend E-commerce Application

A backend E-commerce application developed using **Java and Spring Boot**. This project focuses on building REST APIs, managing product data, handling database operations, and creating a scalable backend application.

## 🚀 Technologies Used

- **Java 21**
- **Spring Boot 4.1.1**
- **Spring Web MVC**
- **Spring Data JPA**
- **PostgreSQL**
- **Hibernate**
- **Lombok**
- **Maven**
- **IntelliJ IDEA**

## ✨ Project Overview

The Backend E-commerce Application is designed to provide backend functionality for an online shopping system.

It uses Spring Boot to develop REST APIs and Spring Data JPA to interact with the PostgreSQL database.

## ⚙️ Key Features

Add the features below that are implemented in your project:

- Product management
- REST API development
- Database integration using PostgreSQL
- Data persistence using Spring Data JPA
- Entity management using Hibernate
- Simplified Java code using Lombok

## 🏗️ Project Architecture

The application follows a layered architecture:

1. **Controller Layer:** Handles incoming HTTP requests.
2. **Service Layer:** Contains business logic.
3. **Repository Layer:** Communicates with the database.
4. **Entity Layer:** Represents database tables.

## 🛠️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/malani1803/Backend-E-commerce-Application.git
```

### 2. Open the Project

Open the cloned project in IntelliJ IDEA.

### 3. Configure PostgreSQL

Create a PostgreSQL database and configure the database credentials in `application.properties`.

Example:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/ecommerce
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Set `DB_USERNAME` and `DB_PASSWORD` as environment variables before running the application.

### 4. Run the Application

Using Maven:

```bash
mvn spring-boot:run
```

Or on Windows using Maven Wrapper:

```bash
mvnw.cmd spring-boot:run
```

## 📂 Project Structure

```text
Backend-E-commerce-Application
│
├── src
│   ├── main
│   │   ├── java
│   │   │   └── com.tanish
│   │   └── resources
│   │       └── application.properties
│   │
│   └── test
│
├── .mvn
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

## 🔗 GitHub Repository

[Backend E-commerce Application](https://github.com/malani1803/Backend-E-commerce-Application)

## 👨‍💻 Author

**Sarvesh Malani**

- GitHub: [malani1803](https://github.com/malani1803)

---

⭐ If you find this project useful, feel free to explore the repository!
