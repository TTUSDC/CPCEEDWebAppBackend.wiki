This page will contain schemas and additional information on the objects in the Firebase database.

# cpceed 
`/`  
**Description**: This is the top layer of the database where all else spawns from.    
**Contents**:
```JSON
{
  "aepoints" : {
    ...
  },
  "users" : {
    ...
  }
}

```
_Note: This is not the final schema of the root object, just what is currently here._

## Activity & Event points
`/aepoints`  
**Description**: Static data containing various information about all Activities and Events such as description and point value.   
**Contents**: This is exactly how it appears in the database at `/aepoints`
```JSON
{
  "career" : {
    "description" : "University Career Center Testing & Events",
    "value" : 1
  },
  "community" : {
    "description" : "Community Involvement Activities",
    "value" : 1
  },
  "first" : {
    "description" : "FIRST Program Workshops, Presentations, and Socials",
    "value" : 3
  },
  "mentor" : {
    "description" : "Mentor Meetings",
    "value" : 2
  },
  "other" : {
    "description" : "Other College of Engineering Workshops & Engineering Company Info Sessions",
    "value" : 1
  },
  "outreach" : {
    "description" : "FIRST Program Outreach",
    "value" : 2
  },
  "professor" : {
    "description" : "Professor Meetings",
    "value" : 4
  },
  "staff" : {
    "description" : "Advisor/Faculty/Staff Meetings",
    "value" : 1
  }
}
```

## Users
`/users`  
**Description**: Modifiable fields about the user that is not related to authentication.


