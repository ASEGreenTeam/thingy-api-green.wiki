Welcome to the thingy-api-green wiki!

# API Documentation
The Thingy Server is divided up into multiple separate API's for different purposes. There are

* [[Authentication API|Authentication]]
* [[User API]]
* [[Thingy API]]

# HTTP Status Codes
The Thingy Server tries to follow the HTTP/1.1 specification as closely as possible. The following is a summary of the status codes the Thingy Server is using:

* `200 - OK` : The server has processed the request and is sending back the relevant data.
* `204 - NO CONTENT` : The server has processed the request but has no data to send back.
* `400 - BAD REQUEST` : The request payload was malformed or otherwise invalid.
* `401 - UNAUTHORIZED` : The endpoint requires authentication, invalid credentials or token.
* `403 - FORBIDDEN` : The user has insufficient authorisation to perform the requested action.
* `404 - NOT FOUND` : The requested entity could not be found.
* `405 - METHOD NOT ALLOWED` : The sent HTTP verb is not supported for the request URL.
* `500 - INTERNAL SERVER ERROR` : An unknown exception occurred.
* `501 - NOT IMPLEMENTED` : The endpoint has not yet been implemented.