# 0: Endpoints
The authentication system exposes multiple endpoints:
* [/login](#1-login)
* [/register](#3-register)

# 1: Login
The client contacts the authentication server with a POST-request to the `/login` endpoint with the following payload:
```json
{
  "username":"test",
  "password":"password"
}
```

The authentication server will authenticate the user and - if the credentials are valid - respond with a token pair of the following structure:

```json
{
  "token":"eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiIxIiwiaWF0IjoxNTI0NjQzNDU3LCJleHAiOjE1MjQ2NDQzNTd9.5V7SlD3JYZCJ2W5mOvx9rcEfy4c8hrULuLeDQrG28mucHDu9mboRj7SL4aKbHccNyd4FgzNQUP8m2erPinwMjg"
}
```
  
# 2: API Access
All API endpoints are protected and only accessible with proper authentication. Therefore in all API requests the client has to send its access token in the request header using the format:

```
Authorization: Bearer eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiIxIiwiaWF0IjoxNTI0NjQzNDU3LCJleHAiOjE1MjQ2NDQzNTd9.5V7SlD3JYZCJ2W5mOvx9rcEfy4c8hrULuLeDQrG28mucHDu9mboRj7SL4aKbHccNyd4FgzNQUP8m2erPinwMjg
```

# 3: Register
Same of login, the client contacts the authentication server with a POST-request to the `/register` endpoint with the following payload:
```json
{
  "username":"test",
  "password":"password"
}
```

The authentication server will authenticate the user and - if the credentials are valid - respond with a token pair of the following structure:

```json
{
  "token":"eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiIxIiwiaWF0IjoxNTI0NjQzNDU3LCJleHAiOjE1MjQ2NDQzNTd9.5V7SlD3JYZCJ2W5mOvx9rcEfy4c8hrULuLeDQrG28mucHDu9mboRj7SL4aKbHccNyd4FgzNQUP8m2erPinwMjg"
}
```
