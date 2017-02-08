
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
      "type" : "admin",
      "credentials" : {
        "uname" : "Applesauce",
        "password" : "hunter2"
      } 
    }
    ```
-   **Response**:

    STATUS 201 - Returns the new user's uid and a link to somewhere else
    ```json
    {
      "uid" : "70",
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
      "uid" : "71",
      "newCredentials" : {
        "uname" : "Mortimer",
        "password" : "qwerty",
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
      "uid" : "72",
      "newCredentials" : {
        "uname" : "Mortimer",
        "password" : "qwerty"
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
      "uid" : "73"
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
      "uid" : "74"
    }
    ```

-   **Response**:

    STATUS 200 - Returns a user and a link to somewhere else

    ```json
    {
      "user": {
        "uid" : "75",
        "uname" : "ElonMusk",
        "password" : "1234",
        "points" : "9001"
      },
      "url" : "www.this.com/elsewhere"
    }
    ```