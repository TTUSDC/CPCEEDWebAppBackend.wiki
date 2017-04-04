# Auth
| Method            | Endpoint             | Verb   | Description                                                      |
|-------------------|----------------------|--------|------------------------------------------------------------------|
| [Login](#login)   | `/auth`              | POST   | Start a session with a valid email/password and returns a token  |
| [Logout](#logout) | `/auth`              | DELETE | Given a token, destroy the given token                           |
| [Create](#create) | `/auth/create`       | POST   | Create a `auth_user` with a email/password                       |
| [Role](#role)     | `/auth`              | GET    | Given a token, returns the associated user role                  |

## More Info
### Login
Start a session by passing a valid email/password and returns a token.
-  **Endpoint**: `/auth`
-  **Verb**: POST
-  **Request**:
    ```json
    {
      "email" : STRING,
      "password": STRING
    }
    ```

-   **Response**:

    STATUS 201 - Success
    ```json
    { 
      "token": STRING
    }
    ```

    STATUS 401 - Error
    ```json
    { 
      "message": STRING
    }
    ```

### Logout
Given a token, destroy the given token.
-   **Endpoint**: `/auth`
-   **Verb**: DELETE
- **Request**:
    
-   **Response**:

    STATUS 201 - Success

    STATUS 401 - Error
    ```json
    { 
      "message": STRING
    }
    ```

### Create
Create a `auth_user` with a email/password and role.
-  **Endpoint**: `/auth/create`
-  **Verb**: POST
-  **Request**:
    ```json
    {
      "email" : STRING,
      "password": STRING,
      "role": ENUM [STUDENT, COORDINATOR]
    }
    ```

-  **Response**:

    STATUS 201 - Success

    STATUS 401 - Error
    ```json
    { 
      "message": STRING
    }
    ```

### Role
Given a token, returns the associated user role.
-  **Endpoint**: `/auth`
-  **Verb**: GET
-  **Request**:
    ```json
    {
      "token" : STRING
    }
    ```

-  **Response**:

    STATUS 201 - Success
    ```json
    { 
      "role": ENUM [STUDENT, COORDINATOR]
    }
    ```

    STATUS 401 - Error
    ```json
    { 
      "message": STRING
    }
    ```