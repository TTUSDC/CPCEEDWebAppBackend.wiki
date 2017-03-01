
# User
| Method         	        | Endpoint  		| Verb 		| Description                              	|
|-------------------------------|-----------------------|---------------|------------------------------------------	|
| [CreateUser](#createuser)   	| `/user         `      | POST  	| Creates a user     |
| [ModifyUser](#modifyuser)   	| `/user/:uid`          | PUT  	        | Modifies a user                  |
| [DeleteUser](#deleteuser)   	| `/user/:uid`          | DELETE        | Deletes a user                                |
| [GetUser](#getuser)   	| `/user/:uid`          | GET  	        | Returns a user                                |

# More Info

## CreateUser
Creates a user
-   **Endpoint**: `/user`
-   **Verb**: POST
-   **Request**:

    ```json
    {
      "approvalStatus" : BOOLEAN,
      "email" : STRING ,
      "firstName" : STRING,
      "lastName" : STRING,
      "points" : {
        "career" : NUMBER,
        "community" : NUMBER,
        "firstother" : NUMBER,
        "firstworkshops" : NUMBER,
        "mentor" : NUMBER,
        "other" : NUMBER,
        "outreach" : NUMBER,
        "professor" : NUMBER,
        "staff" :NUMBER,
        "misc": NUMBER,
      },
      "role" : ENUM/STRING,
      "studentId" : STRING
    }
    ```
-   **Response**:

    STATUS 201 - Returns the new user's uid

    ```json
    {
      "uid" : NUMBER,
    }
    ```

## ModifyUser
Modifies a user
-   **Endpoint**: `/user/:uid`
-   **Verb**: PUT
-   **Request**:

    ```json
    {
      "requesterUid" : NUMBER,
      "approvalStatus" : BOOLEAN,
      "email" : STRING ,
      "firstName" : STRING,
      "lastName" : STRING,
      "points" : {
        "career" : NUMBER,
        "community" : NUMBER,
        "firstother" : NUMBER,
        "firstworkshops" : NUMBER,
        "mentor" : NUMBER,
        "other" : NUMBER,
        "outreach" : NUMBER,
        "professor" : NUMBER,
        "staff" :NUMBER,
        "misc": NUMBER,
      },
      "role" : ENUM/STRING,
      "studentId" : STRING
    }
    ```

-   **Response**:

    STATUS 200

## DeleteUser
Deletes a user
-   **Endpoint**: `/user/:uid`
-   **Verb**: DELETE
-   **Request**:

    None
    
-   **Response**:

    STATUS 200

## GetUser
Returns a user
-   **Endpoint**: `/user/:uid`
-   **Verb**: GET
-   **Request**:

    None

-   **Response**:

    STATUS 200 - Returns either a student or an admin, and a link to somewhere else

    ```json
    {
      "student" : {
        "approvalStatus" : BOOLEAN,
        "email" : STRING ,
        "firstName" : STRING,
        "lastName" : STRING,
        "points" : {
          "career" : NUMBER,
          "community" : NUMBER,
          "firstother" : NUMBER,
          "firstworkshops" : NUMBER,
          "mentor" : NUMBER,
          "other" : NUMBER,
          "outreach" : NUMBER,
          "professor" : NUMBER,
          "staff" :NUMBER,
          "misc": NUMBER,
        },
        "role" : ENUM/STRING,
        "studentId" : STRING
      },
      "url" : "www.this.com/elsewhere"
    }
    ```

    **OR**

    **Admin**
    ```json
    {
      "admin" : {
        "email" : STRING,
        "firstName" : STRING,
        "lastName" : STRING,
        "role" : ENUM/STRING,
      }, 
      "url" : "www.this.com/elsewhere"
    }
    ```
    