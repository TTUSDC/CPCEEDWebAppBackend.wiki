| Method         	| Endpoint  		| Verb 		| Description                              	|
|----------------	|-----------		|------		|------------------------------------------	|
| CreateEvent   	| /coordinator/event 	| POST  	| Coordinators have the ability to create new events 	|
| UpdateReport   	| /coordinator/report 	| PUT  	 	| Coordinators have the ability to update existing reports 	|
| SubmitReport   	| /student/report 	| POST  	| Students have the ability to submit new reports 	|
| RegisterUser   	| /user/register 	| POST  	| Users have the ability to register themselves 	|
| UserAuth   	| /auth/login 	| POST  	| Users have the ability to login in using their username and password 	|
| UserObjectCreation `?`   	| /user/create 	| POST  	| Users have the ability to create new user objects (_in progress_) 	|


# CreateEvent
_POST_  _/coordinator/event_

### Request
Example
```json
{
    "name": "Meeting with the President",
    "location": "The White House",
    "points": "9",
    ...
}
```

### Response
Example

Status 201 - _application/json_ Returns a link to the created event.
```json
{
  "id": "5",
  "self": "http://www.websitename.com/event/5"
}
```

Status 400 - Returned if the input is invalid (i.e. missing required fields, invalid field values).
```json
{
  "errors": [
    "Event name is required",
    "Event points must be a numeric value greater than 0"
  ]
}
```

# UpdateReport

# SubmitReport

# RegisterUser
