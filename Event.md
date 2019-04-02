## Description
**Event** is the general database entity we use to represent things occurring around a **Lock**

## Fields:
+ id (int) - implicit auto-generated ID for each event.
+ event_type (string) - string description of the event.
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