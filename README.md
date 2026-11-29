# 🎓 Student Management System

A web-based application developed using **Java and Spring Boot** to simplify student record management. The system provides a user-friendly interface for creating, viewing, updating and deleting student information.

The application uses Spring Boot for backend processing, Thymeleaf for server-side page rendering and H2 Database for storing student records.

---

## 📌 Project Overview

Managing student information manually can become time-consuming and difficult when records need to be frequently updated or retrieved.

The Student Management System provides a centralized web application that allows users to maintain student records through essential CRUD operations.

It demonstrates the integration of a Java backend, database operations and a web-based user interface using the Spring Boot framework.

## 🎯 Project Objectives

- Simplify student record management.
- Provide an organized way to store and retrieve student information.
- Reduce repetitive manual record-management work.
- Implement CRUD operations using Spring Boot and Spring Data JPA.
- Connect the backend with a database.
- Develop an interactive web interface using Thymeleaf.

## ✨ Key Features

### 1. Add Student
- Enter student information through a web form.
- Submit the details to the Spring Boot backend.
- Store the submitted record in the database.

### 2. View Students
- Retrieve and display saved student records.
- Present student information through a structured interface.

### 3. Update Student Details
- Select an existing student record.
- Edit the required information.
- Save the updated details.

### 4. Delete Student
- Remove an existing student record.
- Keep the displayed records updated after deletion.

## 🔄 CRUD Operations

The application implements the four fundamental database operations:

| Operation | Description |
|---|---|
| Create | Add a new student record. |
| Read | Retrieve and display student details. |
| Update | Modify existing student information. |
| Delete | Remove a student record. |

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Java | Core programming language |
| Spring Boot | Backend application development |
| Spring Data JPA | Database interaction and persistence |
| H2 Database | Student record storage |
| Thymeleaf | Dynamic server-side HTML rendering |
| HTML | Web page structure |
| CSS | User interface styling |
| Maven | Dependency management and project build |

## 🏗️ Application Architecture

The application follows a typical Spring Boot web application flow.

```text
       USER
         |
         v
   Web Interface
    (Thymeleaf)
         |
         v
    Controller
         |
         v
   Service Layer
         |
         v
 Spring Data JPA
         |
         v
     H2 Database
```

### Component Description

- **Presentation Layer:** Displays the application pages using Thymeleaf, HTML and CSS.
- **Controller Layer:** Handles incoming web requests and coordinates application operations.
- **Service Layer:** Contains the application logic for managing student records.
- **Repository Layer:** Communicates with the database through Spring Data JPA.
- **Database Layer:** Stores student information using H2 Database.

*This diagram represents the logical application flow.*

## 🗄️ Database

The application uses **H2 Database**, a lightweight Java-based relational database.

It is used to:
- Store student records.
- Retrieve existing information.
- Update student details.
- Delete records when required.

H2 is suitable for lightweight development and demonstration environments.

## 📂 Project Structure

The project follows the standard Maven and Spring Boot application structure.

```text
student-management-system/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── .../
│       │       ├── controller/
│       │       ├── service/
│       │       ├── repository/
│       │       └── entity/
│       │
│       └── resources/
│           ├── templates/
│           ├── static/
│           └── application.properties
│
├── pom.xml
├── mvnw
├── mvnw.cmd
└── README.md
```

*The package names above illustrate the typical layered organization. Refer to the source code for the exact package structure.*

## ⚙️ Installation and Setup

### Prerequisites

- Java Development Kit (JDK)
- Maven
- Visual Studio Code, IntelliJ IDEA or Spring Tool Suite
- Git

### Steps to Run

**1. Clone the repository**

```bash
git clone https://github.com/keerthana-767/student-management-system.git
```

**2. Navigate to the project directory**

```bash
cd student-management-system
```

**3. Build the project**

On Windows:

```bash
mvnw.cmd clean install
```

**4. Run the Spring Boot application**

```bash
mvnw.cmd spring-boot:run
```

Alternatively, open the project in your preferred Java IDE and run the main Spring Boot application class.

**5. Open the application**

Visit:

```text
http://localhost:8080
```

The application will be available locally when the Spring Boot server starts successfully.

## 💡 Learning Outcomes

Through this project, the following development concepts were practiced:

- Java-based backend development.
- Spring Boot application structure.
- Implementing CRUD functionality.
- Database connectivity and persistence.
- Spring Data JPA repository operations.
- Dynamic web page rendering using Thymeleaf.
- Maven-based project management.
- Integration of frontend and backend components.

## 🚀 Future Enhancements

The application can be extended with:

- Student search and filtering.
- Input validation and improved error handling.
- Student profile management.
- Authentication and role-based access.
- Pagination for large student datasets.
- A more responsive and modern user interface.

## 👩‍💻 Developer

**Keerthana V**  
B.Tech Information Technology

GitHub: [@keerthana-767](https://github.com/keerthana-767)

---

*Developed as a Java Spring Boot learning project.*