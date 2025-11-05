# TodoRails

A full stack web application for managing tasks.

![TodoRails Logo](image.png)

## Features
- User registration and login
- Task management (add, edit, delete)
- Dashboard view
- Password change functionality
- Secure password encoding and validation
- Responsive design for desktop and mobile

## Backend
- **Framework:** Spring Boot (Java)
- **Database:** Configurable (default: H2, MySQL, or PostgreSQL)
- **ORM:** Spring Data JPA
- **Security:** Spring Security for authentication and password management
- **RESTful APIs:** For task and user operations
- **Validation:** Server-side validation for user input

## Frontend
- **Templating:** Thymeleaf
- **Styling:** Custom CSS (located in `src/main/resources/static/css/`)
- **JavaScript:** For interactive UI features (located in `src/main/resources/static/js/`)
- **Responsive UI:** Dashboard and forms optimized for all devices
- **User Experience:** Intuitive navigation, error messages, and feedback

## Getting Started
1. Clone the repository.
2. Configure your database in `src/main/resources/application.properties`.
3. Run the app:
   ```
   .\mvnw.cmd spring-boot:run
   ```
4. Access at [http://localhost:8080](http://localhost:8080)

## License
MIT
