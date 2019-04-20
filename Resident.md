## Description
A person with access to a home through facial recognition.

## Fields
+ id (int) -- implicit auto-generated ID field.
+ full_name (string) -- the name of the person.
+ lock (int) -- the ID of the lock that the person has access to.

## Example JSON serialization
```javascript
{
    "id": 1,
    "full_name": "My Resident",
    "lock": 1
}
```

## Endpoints
### `lock_owners/api/residents/`
+ `GET` request - gets an array of all residents for all locks. Response will look like an array of the objects shown above.
+ `POST` request - adds a resident to the database. On success, returns the full entry of the Resident added.
+ `POST` request format:
```javascript
{
    "full_name": "My Resident",
    "lock": 1
}
```

### `lock_owners/api/residents/<d>`
+ Note: pass in the ID of a resident into the URL
+ `GET` request - gets the full entry for the resident ID passed into the URL.
+ `PATCH` request - modifies the fields of the Resident associated with the resident ID passed in.
+ `DELETE` request - deletes the Resident associated with the resident ID passed in.


### `lock_owners/api/residents/lock/?lock=<id>`
+ Note: pass in a lock ID into the URL.
+ `GET` request - gets an array of residents associated with a particular lock.
+ Response format:
```javascript
{
    "status": 200,           // 404 on error
    "message": "Success",    // If status==200 and data is empty, this will tell you why.
    "data": [                // This can be blank, not blank, or non-existent. Check status and message first.
        {
            "id": 1,
            "full_name": "My Resident",
            "lock": 1
        }
    ]
}
```

### `lock_owners/api/residents/owner/?l=owner=<id>`
+ Note: pass in an owner ID into the URL.
+ `GET` request - gets an array of residents associated with the locks that a particular Owner owns.
+ Response format:
```javascript
{
    "status": 200,           // 404 on error
    "message": "Success",    // If status==200 and data is empty, this will tell you why.
    "data": [                // This can be blank, not blank, or non-existent. Check status and message first.
        {
            "id": 1,
            "full_name": "My Resident",
            "lock": 1
        }
    ]
}
``` 