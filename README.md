# Employee Management System

A RESTful Employee Management System developed using **Java, Spring Boot, Spring Data JPA, and MySQL**. This application allows users to manage employee records with CRUD operations, input validation, duplicate email prevention, searching, and filtering.

## Technologies Used

- Java 17
- Spring Boot
- Spring Data JPA
- Hibernate
- MySQL
- Maven
- REST APIs
- Postman
- IntelliJ IDEA

## Features

- Add a new employee
- View all employees
- View employee details by ID
- Update employee information
- Delete employee records
- Search employees by name
- Search employees by department
- Filter employees by employment status
- Validate employee input
- Prevent duplicate email addresses
- Global exception handling

## Project Structure

```text
employee-management/
├── src/
│   ├── main/
│   │   ├── java/com/employee_management/
│   │   │   ├── controller/
│   │   │   ├── entity/
│   │   │   ├── exception/
│   │   │   ├── repository/
│   │   │   ├── service/
│   │   │   └── EmployeeManagementApplication.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
├── pom.xml
├── mvnw
└── README.md
```

## Database Configuration

Create a MySQL database:

```sql
CREATE DATABASE employee_db;
```

Configure your database connection in `src/main/resources/application.properties`.

Example configuration:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/employee_db
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Set the `DB_USERNAME` and `DB_PASSWORD` environment variables before running the application.

**Note:** Never commit actual database passwords or sensitive credentials to GitHub.

## How to Run the Project

### Prerequisites

- Java JDK 17
- MySQL Server
- Maven
- IntelliJ IDEA or another Java IDE

### Steps

1. Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Open the project in IntelliJ IDEA.

3. Create the MySQL database:

```sql
CREATE DATABASE employee_db;
```

4. Configure the database credentials using environment variables.

5. Run the application:

```bash
mvn spring-boot:run
```

6. The application will start at:

```text
http://localhost:8080
```

## REST API Endpoints

Base URL: `http://localhost:8080/api/employees`

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/employees` | Add employee |
| GET | `/api/employees` | Get all employees |
| GET | `/api/employees/{id}` | Get employee by ID |
| PUT | `/api/employees/{id}` | Update employee |
| DELETE | `/api/employees/{id}` | Delete employee |
| GET | `/api/employees/search?name=Khushi` | Search by name |
| GET | `/api/employees/department?department=IT` | Search by department |
| GET | `/api/employees/status?status=ACTIVE` | Filter by status |

## Sample Employee JSON

```json
{
  "name": "Rahul Sharma",
  "email": "rahul@example.com",
  "department": "IT",
  "salary": 35000,
  "mobileNumber": "9876543210",
  "designation": "Software Developer",
  "joiningDate": "2026-01-15",
  "employeeStatus": "ACTIVE"
}
```

## Testing

The REST APIs can be tested using Postman.

Test the following operations:

- Create an employee
- Retrieve all employees
- Retrieve an employee by ID
- Update employee details
- Delete an employee
- Search by employee name
- Search by department
- Filter by employee status
- Verify validation errors
- Verify duplicate email prevention

## Future Enhancements

- Pagination and sorting
- Authentication and authorization
- Role-based access control
- Employee reporting dashboard

## Author

**Khushi Singh**

B.Tech – Computer Science and Engineering

GitHub: https://github.com/KHUSHI-SINGH-star

LinkedIn: https://www.linkedin.com/in/khushi-singh-4448572a7/

---

Developed as a Java Spring Boot Employee Management System project.
