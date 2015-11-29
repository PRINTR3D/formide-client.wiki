All error responses of the API are the same. They contain an error code (which is also in the http header), a plain text message and an error object with details (if the api is not running in production).

All errors are also logged to Google Cloud Logging, including error stacks in production.

**Response:**
``` json
{
    "statusCode": 404,
    "statusName": "Not Found",
    "message": "Printer not found"
}
```

``` json
{
    "statusCode": 500,
    "statusName": "Server Error",
    "message": "Internal server error occurred",
    "error": { AN_ERROR_STACK_OBJECT }
}
```