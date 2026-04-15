# Task Management System

A secure task management application built with Spring Boot, MySQL, and JWT for authentication.

## Getting Started

### Prerequisites

- **Java 17** or higher
- **Maven**
- **MySQL Server**

### Database Setup

1. Create a database named `task_db` in your MySQL server.
2. Update the database credentials in `src/main/resources/application.properties` if they differ from the defaults:
   ```properties
   spring.datasource.username=root
   spring.datasource.password=your_password
   ```

### Running the Application

In the root directory of the project, run:

```bash
mvn spring-boot:run
```

The application will start on `http://localhost:8080`.

---

## API Endpoints

### Authentication
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/auth/register` | Register a new user |
| `POST` | `/auth/login` | Login and receive a JWT token |

**Request Body (Auth):**
```json
{
  "username": "testuser",
  "password": "password123"
}
```

### Tasks (Protected)
Requires `Authorization: Bearer <your_token>`

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/tasks` | Get all tasks |
| `POST` | `/tasks` | Create a new task |
| `DELETE` | `/tasks/{id}` | Delete a task |

**Request Body (Task):**
```json
{
  "title": "Complete README",
  "description": "Write a guide for the project"
}
```

---

## Testing with Postman

1. **Register/Login**:
   - Create a new request in Postman.
   - Set the method to `POST`.
   - Enter `http://localhost:8080/auth/login`.
   - In the **Body** tab, select **raw** and **JSON**, then provide your credentials.
   - Copy the `token` from the response.

2. **Access Protected Endpoints**:
   - Create a new request (e.g., `GET http://localhost:8080/tasks`).
   - Go to the **Auth** tab.
   - Select **Bearer Token** from the Type dropdown.
   - Paste the token you copied earlier.
   - Click **Send**.

3. **Managing Tasks**:
   - To create a task, set the method to `POST` on `/tasks` and provide the JSON body.
   - To delete, set the method to `DELETE` on `/tasks/{id}`.