## Description
Represents a Lock in the system. Has an **Owner** and an address.

## Fields
+ id (int) -- implicit auto-generated ID field for each object that is created.
+ lock_owner (int) -- **Owner** ID who owns this particular lock.
+ address (string) -- the street address of the lock. We don't really ever check this to make sure it's accurate, so it can be any string (but it SHOULD be the address).

## Example JSON Serialization
The serialization below can be used to create a new **Lock**.
```javascript
{
    "lock_owner": 1,
    "address": "123 My Street, New Brunswick, NJ"
}
```

## Endpoints
### `lock_owners/api/locks/owner/?owner=<id>`
+ Note: Pass in the owner ID in the URL.
+ `GET` request - gets all of the locks that have the passed in lock_owner field.
+ Example response:
    ```javascript
    {
        "status": 200,           // 200 on success, 404 on failure.
        "message": "Success",    // Message describing the result of the operation.
        "data": [                // This will not be there on failure, check the status first!
            {
                "id": 1,
                "lock_owner": 1,
                "address": "123 My Street, New Brunswick, NJ"
            }
        ]
    }
    ```