# JavaScript
Use the `fetch` API to make requests and process responses. See [here](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) for detailed info on `fetch`.

Example `GET` request:
```javascript
fetch(
    "http://example.com/your_endpoint_here", 
    {
        method: "GET", // Or POST, PATCH, PUT, DELETE
        data: {
            // Put any data you need to pass with request
        },
        headers: {
            // Put any headers in as a JSON object
            "HeaderName": "HeaderValue"
        }
    }
).then(
    response => response.json()
).then(
    response => {
        // Do something with the response JSON.
    }
)
```


# Python
Use the `requests` library to make your requests. See [here](http://docs.python-requests.org/en/master/) for more info.

Example `GET` request:
```python
r = requests.get(
    'http://example.com/your_endpoint',
    headers={header_dictionary},
    data={data_dictionary}
)
r.json()   # Gives result of request in JSON.
```