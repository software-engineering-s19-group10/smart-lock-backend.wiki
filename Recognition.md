## Description
General endpoints relating to facial recognition on the server.

## Endpoints
### `lock_owners/api/recognition/get_embedded_data/?force=1`
+ Note: the `?force=1` parameter is optional.
+ `GET` request - gets the data embedding for facial recognition, only if new images have been added to the dataset. If not, then it returns an error. Additionally, if `?force=1` is specified, the embedded data will be delivered, regardless of whether new images were added or not.
+ Response format (success): 
```javascript
{
    "status": 200,
    "message": "Success",
    "encodings": "binary data here",
    "names": "binary data here"
}
```
+ Response format (failure):
```javascript
{
    "status": 404,
    "message": "No new images added"
}
```