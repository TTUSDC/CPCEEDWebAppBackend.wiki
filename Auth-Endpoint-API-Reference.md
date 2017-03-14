# Auth
| Method            | Endpoint             | Verb   | Description                                                      |
|-------------------|----------------------|--------|------------------------------------------------------------------|
| [Login](#login)   | `/auth/session`      | POST   | Start a session with a valid user/password and returns **thing** |
| [Logout](#logout) | `/auth/session/:uid` | DELETE | Logs the current user out and destroys their current session     |

## More Info
### Login
Start a session by passing a valid user/password and returns **thing**.
-   **Endpoint**: `/auth/session`
-   **Verb**: POST
-   **Request**:
    ```json
    {
      "userid" : STRING
    }
    ```

-   **Response**:

    STATUS 201 - **thing**
    ```json
    {
      "thing": { /* thing */}
    }
    ```

### Logout
Logs the current user out and destroys their current session.
-   **Endpoint**: `/auth/session/:uid`
-   **Verb**: DELETE
-   **Response**:

    STATUS 201