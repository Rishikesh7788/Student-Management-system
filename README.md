# Student Management System (SMS)

A Java-based Student Management System (SMS) that provides a clean, modular architecture for managing student records. This project demonstrates proficiency in Java, Object-Oriented Programming (OOP), Maven build management, and Spring Boot MVC framework.

## Project Overview

This Student Management System is a comprehensive Java application designed to manage student records in an educational institution. It implements full CRUD (Create, Read, Update, Delete) operations for student data, showcasing best practices in Java development, clean architecture, and RESTful API design.

## Key Features

- **Student Record Management**: Add, edit, delete, and view student records
- **Search and Filter**: Efficient search functionality for student data
- **RESTful API**: Well-structured REST endpoints for CRUD operations
- **Data Validation**: Input validation and error handling
- **Modular Architecture**: Clean separation of concerns with MVC pattern
- **Database Integration**: Persistent storage with proper data access layers

## Technologies Used

- **Java**: Core programming language
- **Spring Boot**: Application framework
- **Maven**: Dependency and build management
- **JPA/Hibernate**: Object-Relational Mapping
- **REST API**: RESTful web services
- **MVC Architecture**: Model-View-Controller pattern
- **JUnit**: Unit testing framework

## Project Structure

```
Student-Management-system/
├── pom.xml                 # Maven build configuration
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── in/entireskill/sms/
│   │   │       ├── controller/   # REST controllers
│   │   │       ├── service/      # Business logic layer
│   │   │       ├── repository/   # Data access layer
│   │   │       ├── model/        # Entity classes
│   │   │       └── config/       # Configuration classes
│   │   └── resources/
│   │       ├── application.properties
│   │       └── static/
│   └── test/
│       └── java/           # Unit tests
└── README.md
```

## Getting Started

### Prerequisites

- JDK 11 or higher
- Maven 3.6+
- IDE (IntelliJ IDEA, Eclipse, or VS Code)

### Installation

1. Clone the repository

   ```bash
   git clone https://github.com/Rishikesh7788/Student-Management-system.git
   cd Student-Management-system
   ```

2. Build the project

   ```bash
   mvn clean install
   ```

3. Run the application

   ```bash
   mvn spring-boot:run
   ```

4. Access the application

   The server will start at `http://localhost:8080`

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/students | Get all students |
| GET | /api/students/{id} | Get student by ID |
| POST | /api/students | Create a new student |
| PUT | /api/students/{id} | Update student |
| DELETE | /api/students/{id} | Delete student |

## Future Improvements

- Implement user authentication and authorization
- Add pagination and sorting for large datasets
- Integrate with a frontend framework (React/Angular)
- Add email notifications for student updates
- Implement data export to CSV/Excel

## Connect With Me

- **GitHub**: [Rishikesh7788](https://github.com/Rishikesh7788)
- **LinkedIn**: [Rishikesh](https://linkedin.com/in/rishikesh)
- **Email**: [Connect on GitHub](https://github.com/Rishikesh7788)

---
*Built with Java & Spring Boot | Open Source | Education | CRUD Operations*
