# Contents
-   [Events](#events)
-   [Reports](#reports)
-   [Users](#users)
-   [Auth](#auth)

## Events
| Method         	| Endpoint  		| Verb 		| Description                              	|
|----------------	|-----------		|------		|------------------------------------------	|
| [CreateEvent](#createevent)   	| `/events` 	    | POST  	| Creates an event from a JSON representation |
| [GetEvent](#getevent)       	| `/events/:uid` 	| GET  	 	| Returns an event |
| [EditEvent](#editevent)      	| `/events/:uid` 	| PUT   	| Modify the event. Skipped fields will not change |
| [DeleteEvent](#deleteevent)   	| `/events/:uid` 	| DELETE 	| Delete an event |
[//]: # ( | [GetAllReports](#getallreports)  	| `/events/:uid/reports` 	| GET 	| Get all the reports associated to the event | )

### CreateEvent
Creates an event from a JSON representation.
-   **Endpoint**: `/events`
-   **Verb**: GET
-   **Request**:

    ```json
    {
      "creator": {
        "uid": "5"
      },
      "category": {
        "uid": "27",
        "name": "presentation",
        "points": "1"
      },
      "dateTime": "yyyyMMddhhmmss",
      "location": "1234 ABC Street",
      "title": "Time - A Presentation On Time Management",
      "description": "A presenter will come speak about the...",
      "image": ""
    }
    ```
-   **Response**:

    STATUS 200 - Returns a link to the created event
    ```json
    {
      "uid": "12",
      "url": "https://www.this.com/events/12"
    }
    ```

    STATUS 400 - Returned if input is invalid
    ```json
    {
      "errors": [
        "An event title is required",
        "Event time is invalid"
      ]
    }
    ```

### GetEvent

### EditEvent

### DeleteEvent


## Reports
| Method         	| Endpoint  		| Verb 		| Description                              	|
|----------------	|-----------		|------		|------------------------------------------	|
| [CreateReport](#createreport)   	| `/reports` 	  | POST  	| Creates an report from a JSON representation |
| [GetReport](#getreport)       | `/reports/:uid` | GET  	 	| Returns a report |
| [EditReport](#editreport)      | `/reports/:uid` | PUT   	| Modify the report. Skipped fields will not change |
| [DeleteReport](#deletereport)   	| `/reports/:uid` | DELETE 	| Delete a report |

### CreateReport

### GetReport

### EditReport

### DeleteReport

## Users
| Method         	| Endpoint  		| Verb 		| Description                              	|
|----------------	|-----------		|------		|------------------------------------------	|
| [CreateUser](#createuser)   	  | `/users` 	    | POST  	| Creates an user from a JSON representation |
| [GetUser](#getuser)         | `/users/:uid`   | GET  	 	| Returns a user |
| [EditUser](#edituser)        | `/users/:uid`   | PUT   	| Modify the user. Skipped fields will not change |
| [DeleteUser](#deleteuser)   	  | `/users/:uid`   | DELETE 	| Delete a user |

### CreateUser

### GetUser

### EditUser

### DeleteUser

## Auth
| Method            | Endpoint             | Verb   | Description                                                      |
|-------------------|----------------------|--------|------------------------------------------------------------------|
| [Login](#login)   | `/auth`              | POST   | Start a session with a valid email/password and returns a token  |
| [Logout](#logout) | `/auth`              | DELETE | Given a token, destroy the given token                           |
| [Create](#create) | `/auth/create`       | POST   | Create a `auth_user` with a email/password                       |
| [Role](#role)     | `/auth`              | GET    | Given a token, returns the associated user role                  |

### [Login](//github.com/TTUSDC/CPCEEDWebAppBackend/wiki/Auth-Endpoint-API-Reference#login)

### [Logout](//github.com/TTUSDC/CPCEEDWebAppBackend/wiki/Auth-Endpoint-API-Reference#logout)

### [Create](//github.com/TTUSDC/CPCEEDWebAppBackend/wiki/Auth-Endpoint-API-Reference#create)

### [Role](//github.com/TTUSDC/CPCEEDWebAppBackend/wiki/Auth-Endpoint-API-Reference#role)