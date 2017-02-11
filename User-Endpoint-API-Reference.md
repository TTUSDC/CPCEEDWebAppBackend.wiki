
# User
| Method         	        | Endpoint  		| Verb 		| Description                              	|
|-------------------------------|-----------------------|---------------|------------------------------------------	|
| [CreateUser](#createuser)   	| `/user         `      | POST  	| Creates a user     |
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
      "student" : {
        "approvalStatus" : BOOLEAN,
        "email" : STRING,
        "firstName" : STRING,
        "lastName" : STRING,
        "points" : NUMBER,
        "role" : ENUM/STRING,
        "studentId" : NUMBER
      },
      "admin" : {
        "email" : STRING ,
        "firstName" : STRING,
        "lastName" : STRING,
        "role" : ENUM/STRING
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

    Uid passed to endpoint suffices for request
    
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

    Uid passed to endpoint suffices for request

-   **Response**:

    STATUS 200 - Returns a user and a link to somewhere else

    ```json
    {
      "user" : {
        "student" : {
          "approvalStatus" : BOOLEAN,
          "email" : STRING,
          "firstName" : STRING,
          "lastName" : STRING,
          "points" : NUMBER,
          "role" : ENUM/STRING,
          "studentId" : NUMBER
        },
        "admin" : {
          "email" : STRING ,
          "firstName" : STRING,
          "lastName" : STRING,
          "role" : ENUM/STRING
        }
      }, 
      "url" : "www.this.com/elsewhere"
    }
    ```