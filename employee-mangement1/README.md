# Employee Management System

A full-stack employee management system built with Spring Boot and Thymeleaf.

## Features

- View list of employees
- Add new employee
- Edit existing employee
- Delete employee
- REST API for CRUD operations

## Technologies

- Backend: Spring Boot, JPA, H2 Database
- Frontend: Thymeleaf, Bootstrap

## Prerequisites

- Java 17 or higher
- Maven (or use the included Maven wrapper)

## How to Build and Run

1. **Build the project:**
   ```
   .\mvnw.cmd clean install
   ```
   (On Unix/Linux: `./mvnw clean install`)

2. **Run the application:**
   ```
   .\mvnw.cmd spring-boot:run
   ```
   Or use the provided batch file:
   ```
   .\run.bat
   ```
   (On Unix/Linux: `./mvnw spring-boot:run`)

3. **Access the application:**
   - Web UI: `http://localhost:8080`
   - H2 Console: `http://localhost:8080/h2-console`

## Database Configuration

The application uses H2 in-memory database, which is automatically created when the application starts.

- JDBC URL: `jdbc:h2:mem:testdb`
- Username: `sa`
- Password: `password`
- Driver: `org.h2.Driver`

The database schema is automatically created using JPA/Hibernate with `spring.jpa.hibernate.ddl-auto=update`.

## API Endpoints

### REST API
- GET /api/employees - Get all employees (JSON)
- GET /api/employees/{id} - Get employee by ID
- POST /api/employees - Create new employee
- PUT /api/employees/{id} - Update employee
- DELETE /api/employees/{id} - Delete employee

### Web UI
- GET / - Redirect to employees list
- GET /employees - List all employees
- GET /employees/new - Show add employee form
- POST /employees - Save new employee
- GET /employees/edit/{id} - Show edit employee form
- GET /employees/delete/{id} - Delete employee

## Troubleshooting

### If Maven Wrapper Fails
If `mvnw.cmd` fails with "powershell is not recognized":

1. **Install Maven**: Download and install Apache Maven from https://maven.apache.org/download.cgi
2. **Add to PATH**: Make sure `mvn` command is available in your terminal
3. **Run with Maven**:
   ```
   mvn clean install
   mvn spring-boot:run
   ```

### Alternative: Use IDE
- Open the project in IntelliJ IDEA or Eclipse
- The IDE will handle Maven dependencies automatically
- Run the `Application.java` main method

### If Port 8080 is Busy
- Change the port in `application.properties`:
  ```
  server.port=8081
  ```
- Or find the process using port 8080 and stop it

### Check Java Version
Ensure you have Java 17+:
```
java -version
```

### Database Issues
- H2 database is in-memory, so data is lost on restart
- If you need persistent data, change to a file-based H2:
  ```
  spring.datasource.url=jdbc:h2:file:./data/testdb
  ```

### VS Code Terminal Issues
If running in VS Code PowerShell terminal fails:
1. Open VS Code terminal settings (Ctrl+Shift+P → "Terminal: Select Default Profile")
2. Choose "Command Prompt" instead of PowerShell
3. Open new terminal and run the commands