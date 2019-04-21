## Description
An image of a **Resident**.

## Fields
+ id (int) -- implicit, auto-generated ID field.
+ resident (int) -- ID of the Resident that this ResidentImage is associated with.
+ image_bytes (binary string) -- binary data of the image.

## Example JSON Serialization
```javascript
{
    "id": 1,
    "resident": 1,
    "image_bytes": "Some binary string"
}
```

## Endpoints
### `lock_owners/api/resident-images/`
+ `GET` request - gets an array of all ResidentImages in the database.
+ `POST` request - adds a new ResidentImage to the database. On success, sends back the full database entry for the ResidentImage added.
+ `POST` request format:
```javascript
{
    "resident": 1,
    "image_bytes": "Some binary string"
}
```

### `lock_owners/api/resident-images/<d>`
+ Note: pass in the ID of a ResidentImage into the URL.
+ `GET` request - gets the ResidentImage entry corresponding with the ID passed in.
+ `PATCH` request - modifies the ResidentImage entry corresponding with the ID passed in, according to the data passed in with the request.
+ `DELETE` request - deletes the ResidentImage entry corresponding with the ID passed in.