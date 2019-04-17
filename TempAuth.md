## Description
Represents the temporary visitor authentication system. Assigns a randomly generated code to each **Visitor** of a **Lock**, that will expire after 24 hours.

### Random Generation
The `uuid` library is used to generate a random UUID code. For our purposes, this is random enough and will not repeat.


### Expiring Codes
While codes do expire after 24 hours, there is no script that runs to make sure expired codes are deleted. Instead, we leave everything in the database, and we just delete when a user tries to use a timed out code. This is not the most optimal method, but as long as the user can view the codes and delete them manually, we should have no issues.


## Fields
+ id (int) - implicit auto-generated ID for each temporary authentication code.
+ visitor (int) - **Visitor** ID that the code exists for.
+ lock (int) - **Lock** ID that the code is valid for.
+ time_created (datetime) - time when the code was created. Not modifiable by the user. Defaults to the current time.
+ auth_code (string) - a string representation of a [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) code. Randomly generated per user. Not modifiable.


## Example JSON Serialization
For creation of an auth code (the other fields are auto-generated when we create the entry in the database):
```javascript
temp_auth = {
    visitor: 3,
    lock: 2,
}
```

For retrieval of an arbitrary code:
```javascript
temp_auth = {
    id: 2,
    visitor: 4,
    lock: 3,
    time_created: "2019-04-04T10:27:58-04:00", // Or a Date() object converted to a string
    auth_code: "8092acfb-ae28-4027-87c6-3f9a1dee5d72"
}
```

## Endpoints
### `lock_owners/api/temp_auth/`
+ `GET` request - Gets an array of all temp auth's for all locks.
+ `POST` request - Creates a new temp_auth. Use the format specified above.

### `lock_owners/api/temp_auth/<id>/`
+ Note: <id> should be an integer ID of an existing TempAuth instance.
+ `GET` request - Gets the temp auth instance with `id` matching the one in the URL.
+ `PATCH` request - Modifies the temp auth instance with `id` matching the one in the URL. Pass in the fields to be modified as a JSON payload.
+ `DELETE` request - Deletes the temp auth instance with `id` matching the one in the URL.

### `lock_owners/api/temp_auth/verify`
+ Note: pass in an auth_code with the request as data.
+ `GET` request - verify the auth_code that was passed in is valid. If it is valid, the code is deleted. If the code timed out, it is also deleted, but an error is returned.
+ Request format:
    ```javascript
    {
        auth_code: "8092acfb-ae28-4027-87c6-3f9a1dee5d72"
    }
    ```
+ Response format:
    ```javascript
    {
        message: "Message about the result of the operation",
        status: 200      // 200 for success, 404 for error
    }
    ```

### `lock_owners/api/temp_auth/get_id`
+ Note: pass in a visitor and lock ID in the request.
+ `GET` request - get the ID field of the temp auth entry given by the visitor id and lock id.
+ Request format:
    ```javascript
    {
        visitor: 1,
        lock: 3
    }
    ```
+ Response format:
    ```javascript
    {
        status: 200,      // 200 on success, 404 on failure
        id: 1,            // Only returned on success, check the status field before you try to access!
        message: "Some informative message"    // Only returned on failure, check the status field first! 
    }
    ```

### `lock_owners/api/temp_auth/get_code`
+ Note: pass in a given lock that you got from the `lock_owners/api/temp_auth/get_id` request
+ `GET` request - Gets the auth code for the temp auth ID given in the request.
+ Request format:
    ```javascript
    {
        id: 1
    }
    ```
+ Response format:
    ```javascript
    {
        status: 200,          // 200 on success, 404 on failure
        auth_code: "8092acfb-ae28-4027-87c6-3f9a1dee5d72",    // ONLY appears on success, check status first!
        message: "Error message"     // ONLY appears on failure, check status first!
    }
    ```