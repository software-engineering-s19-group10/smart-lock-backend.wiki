## Description
**Event** is the general database entity we use to represent things occurring around a **Lock**

## Fields:
+ id (int) - implicit auto-generated ID for each event.
+ event_type (string) - string description of the event. Possible types are shown below:
    + `Movement` - there was movement around the lock
    + `Stranger` - unrecognized person tried to unlock the lock.
    + `Unlocked by <name>` - recognized **Resident** tried to unlock the lock.
+ timestamp (datetime) - date and time for when the event happened (defaults to the current date and time).
+ duration (int) - number of seconds that the event occurred for, after _timestamp_.
+ lock (int) - integer ID of the lock that the event happened around.

## Example JSON Serialization:
```javascript
event = {
    id: 4
    event_type: "Movement",
    timestamp: Date(),
    duration: 5,
    lock: 1
}
```

## Endpoints
### `/lock_owners/api/events`
+ `GET` request - gets an array of all events for all locks
+ `POST` request - adds a new event (pass it in as payload data)

### `/lock_owners/api/events/<d>`
+ Note: d is an integer representing the id of the event.
+ Any requests to this endpoint will fail if the integer passed in does not match an id
+ `GET` request - gets the event with `id == d`
+ `PUT` or `PATCH` request - modify the fields of the event with `id == d` (pass in new info in payload data)
+ `DELETE` request - deletes the event with `id == d`

### `/lock_owners/api/events/lock/<d>`
+ Note: d is an integer representing the id of the **Lock**.
+ Any requests to this endpoint will fail if the integer passed in does not match an id
+ `GET` request - gets an array of events that occurred around the lock passed in (so, `lock == d`).
+ Response format:
```javascript
{
    "status": 200,             // 200 on success, 404 on error
    "message": "Success",      // Some message describing the result of the operation.
    "data": [                  // This won't be there on failure, check status first!
        {
            "id": 2,
            "event_type": "Stranger",
            "lock": 1,
            "timestamp": "23:04:33.425043",
            "duration": 15
        },
        {
            "id": 1,
            "event_type": "Movement",
            "lock": 1,
            "timestamp": "22:43:54.832514",
            "duration": 30
        }
    ]
}
```


### `/lock_owners/api/events/user/?owner=<id>`
+ Note: pass in the userID (you can get this from `sessionStorage.getItem("userId")` after the user logs in) into the URL.
+ `GET` request - gets all events that were logged for any locks that the owner owns.
+ Response format:
```javascript
{
    "status": 200,             // 200 on success, 404 on error
    "message": "Success",      // Some message describing the result of the operation.
    "data": [                  // This won't be there on failure, check status first!
        {
            "id": 2,
            "event_type": "Stranger",
            "lock": 1,
            "timestamp": "23:04:33.425043",
            "duration": 15
        },
        {
            "id": 1,
            "event_type": "Movement",
            "lock": 1,
            "timestamp": "22:43:54.832514",
            "duration": 30
        }
    ]
}
```