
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
      "uid" : "69",
      "type" : "admin",
      "credentials" : {
        "uname" : "Applesauce",
        "password" : "hunter2"
      } 
    }
    ```
-   **Response**:

    STATUS 201 - Returns a link to somewhere else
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

-   **Response**:

## ModifyUser
Modifies a user as admin
-   **Endpoint**: `/user/:uid`
-   **Verb**: PUT
-   **Request**:

-   **Response**:

## DeleteUser
Deletes a user
-   **Endpoint**: `/user/:uid`
-   **Verb**: DELETE
-   **Request**:

-   **Response**:

## GetUser
Returns a user
-   **Endpoint**: `/user/:uid`
-   **Verb**: GET
-   **Request**:

-   **Response**:
