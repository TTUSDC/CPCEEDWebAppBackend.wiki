# Event
|Method | Endpoint | Verb | Description |
|-------|----------|------|-------------|
| [createEvent](#createevent) | `/event/:eventuid`|POST | Creates a new event. |
|[getEventByID](#geteventbyid) |`/event/:eventuid` |GET| Gets a specific event. |
|[deleteEvent](#deleteevent) | `/event/:eventuid`|DELETE | Deletes an event. |
|[getAllEvents](#getallevents) |`/event/` |GET| Gets all events |

# More Info
## createEvent
Creates a new event.
-  **Endpoint**: `/event/`
- **Verb**: POST
- **Request**:
```json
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

- **Response**: Status 201
```json
{
  "eventuid": EVENT-UID
}
```



## getEventByID
[Database Schema Reference](https://github.com/TTUSDC/CPCEEDWebAppBackend/wiki/Database-Schema-Reference#events)

Gets a specific event
- **Endpoint**:`/event/:eventuid`
- **Verb**: GET
- **Request**:
```json
{
  "eventuid" : EVENT-UID
}
```
- **Response**: Status 200
```json
{
  "event": EVENT
}
```

## deleteEvent
Deletes an event.
- **Endpoint**: `/event/:eventuid`
- **Verb**: DELETE
- **Request**:
```json
{
  "eventuid": EVENT-UID
}
```

- **Response**: status 200


## getAllEvents
Gets all events.
- **Endpoint**: `/event/`
- **Verb**: GET
- **Request**: NULL
- **Response**: Status 200
```json
{
  "eventuid1": EVENT,
  "eventuid2": EVENT,
  ...
}
```
