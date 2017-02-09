
# User
| Method         	        | Endpoint  		| Verb 		| Description                              	|
|-------------------------------|-----------------------|---------------|------------------------------------------	|
| [CreateUser](#createuser)   	| `/user/register`      | POST  	| Creates a user     |
| [ModifySelf](#modifyself)   	| `/user/:uid`          | PUT  	        | Modifies a user as self                  |
| [ModifyUser](#modifyuser)   	| `/user/:uid`          | PUT  	        | Modifies a user as admin                  |
| [DeleteUser](#deleteuser)   	| `/user/:uid`          | DELETE        | Deletes a user                                |
| [GetUser](#getuser)   	| `/user/:uid`          | GET  	        | Returns a user                                |

# More Info

## CreateUser
Creates a user
-   **Endpoint**: `/user/register`
-   **Verb**: POST
-   **Request**:

    ```json
    {
      "type" : STRING (user/admin),
      "user" : {
        "approvalStatus" : BOOLEAN,
        "email" : STRING,
        "firstName" : STRING,
        "lastName" : STRING,
        "points" : NUMBER,
        "role" : ENUM/STRING,
        "studentId" : NUMBER
      } 
    }
    ```
-   **Response**:

    STATUS 201 - Returns the new user's uid and a link to somewhere else
    ```json
    {
      "uid" : NUMBER,
      "url" : "https://www.this.com/somewhereelse"
    }
    ```

## ModifySelf
Modifies a user as self
-   **Endpoint**: `/user/:uid`
-   **Verb**: PUT
-   **Request**:

    ```json
    {
      "uid" : NUMBER,
      "userUpdate" : {
        "email" : STRING,
        "firstName" : STRING,
        "lastName" : STRING,
        "studentId" : NUMBER
      }
    }
    ```

-   **Response**:

    STATUS 200 - Returns a link to somewhere else

    ```json
    {
      "url" : "www.this.com/elsewhere"
    }
    ```

## ModifyUser
Modifies a user as admin
-   **Endpoint**: `/user/:uid`
-   **Verb**: PUT
-   **Request**:

    ```json
    {
      "uid" : NUMBER,
      "userUpdate" : {
        "approvalStatus" : BOOLEAN,
        "email" : STRING,
        "firstName" : STRING,
        "lastName" : STRING,
        "points" : NUMBER,
        "role" : ENUM/STRING,
        "studentId" : NUMBER
      }
    }
    ```

-   **Response**:

    STATUS 200 - Returns a link to somewhere else

    ```json
    {
      "url" : "www.this.com/elsewhere"
    }
    ```

## DeleteUser
Deletes a user
-   **Endpoint**: `/user/:uid`
-   **Verb**: DELETE
-   **Request**:

    ```json
    {
      "uid" : NUMBER
    }
    ```
    
-   **Response**:

    STATUS 200 - Returns a link to somewhere else

    ```json
    {
      "url" : "www.this.com/elsewhere"
    }
    ```

## GetUser
Returns a user
-   **Endpoint**: `/user/:uid`
-   **Verb**: GET
-   **Request**:

    ```json
    {
      "uid" : NUMBER
    }
    ```

-   **Response**:

    STATUS 200 - Returns a user and a link to somewhere else

    ```json
    {
      "user" : {
        "approvalStatus" : BOOLEAN,
        "email" : STRING,
        "firstName" : STRING,
        "lastName" : STRING,
        "points" : NUMBER,
        "role" : ENUM/STRING,
        "studentId" : NUMBER
      }, 
      "url" : "www.this.com/elsewhere"
    }
    ```