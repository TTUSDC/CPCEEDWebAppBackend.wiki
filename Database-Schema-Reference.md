**Note**: This page needs to stay in **sync** with the [Database Objects Page](https://github.com/TTUSDC/CPCEEDWebApp/wiki/Database-Objects)

This page will contain schemas and additional information on the objects in the Firebase database.  

# Contents
1. [cpceed](#cpceed)
2. [Activity & Event points](#activity--event-points)
3. [Users](#users)
4. [Events](#events)
5. [Reports](#reports)
6. [Auth](#auth)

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
  },
  "events" : {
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
  "firstother" : {
    "description" : "FIRST Program Presentations & Socials",
    "value" : 1
  },
  "firstworkshops" : {
    "description" : "FIRST Program Workshops",
    "value" : 3
  },
  "mentor" : {
    "description" : "Mentor Meetings",
    "value" : 1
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
  },
  "misc": {
    "description" : "For things that don't fit any category",
    "value" : 0
  }
}

```

## Users
`/users`  
**Description**: Modifiable fields about the user that is not related to authentication.  
**Contents:** Contains key, value pairs where the keys are user UIDs and the values are the corresponding User object.

### User  
`/users/[USER_UID]`  
**Description**: Information on the user that is solely related the user without authentication.  
**Contents:** Contains user-specific values. There are two variants of this object, a _student_ object and a admin_ object. For the time being, assume all fields are required.

**Student**
```JSON
{
  "approvalStatus" : BOOLEAN,
  "email" : STRING ,
  "firstName" : STRING,
  "lastName" : STRING,
  "points" : {
    {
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
    }
  },
  "role" : ENUM/STRING,
  "studentId" : STRING
}
```

**Admin**
```JSON
{
  "email" : STRING ,
  "firstName" : STRING,
  "lastName" : STRING,
  "role" : ENUM/STRING
}

```

## Events
`/events`   
**Description**: Contains all event objects   
**Contents:** Contains key, value pairs where the keys are event UIDs and the values are the corresponding Event object.

### Event
`/events/[EVENT-UID]`  
**Description:** Defined [here](https://github.com/TTUSDC/CPCEEDWebApp/wiki/Database-Objects#event)  
**Contents:** For the time being, assume all fields required.
```JSON
{
  "category" : ENUM/STRING,
  "contact" : STRING,
  "creator" : USER-UID,
  "datetime" : DATE-TIME STRING,
  "description" : STRING,
  "location" : STRING,
  "title" : STRING
}
```


## Reports

**in progress**

**Contents:** For the time being, assume all fields required.

For event reports:

```json
{
  "type" : ENUM/STRING,
  "student" : USER-UID,
  "event" : EVENT-UID,
}
```

For other reports:
```json
{
  "type" : ENUM/STRING,
  "student" : USER-UID,
  "category" : ENUM/STRING,
  "datetime" : DATE-TIME STRING,
  "location" : STRING,
  "title" : STRING,
  "description" : STRING
}
```

## Auth

### AuthUser
```JSON
{
  "email" : STRING,
  "password" : STRING,
  "role" : ENUM/STRING
}
```

### Session
```JSON
{
  "email" : STRING,
  "token" : STRING
}
```