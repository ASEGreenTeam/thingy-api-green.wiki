# 0: Endpoints
There are two types of endpoints the generics ones where everyone can access:
* [/thingys (GET)](#1-thingy-list)
* [/thingys (POST)](#2-creating-thingy)
* [/thingys/{id} (GET)](#3-get-specific-thingy)
* [/thingys{id} (PATCH)](#4-updating-thingy)
* [/thingys{id} (DELETE)](#5-delete-thingy)
* [/thingys (DELETE)](#6-delete-all-thingys)

And the ones that only the owner of the thingy can access. Meaning that the user that for example just want to return his thingy can use these endpoints:

* [/myThingy (GET)](#7-get-myThingy)
* [/myThingy (DELETE)](#8-delete-myThingy)
* [/myThingy{id} (PATCH)](#9-updating-myThingy)


# 1: Thingy list
To get a list of all thingys
The server return a list of all thingys where each one is in this format:

```json
{
  "id": "324132413515",
  "uuid: "uuid",
  "alarm":"true",
  "lightAlert":"true",
  "soundAlert":"true",
  "imagesCapture":"true",
  "url":"http://' + ctx.host + /thingy/ + thingy._id"
}
```

Remember that for that request and also for the others you need to be authenticate so sending with the request this header:
```
Authorization: Bearer eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiIxIiwiaWF0IjoxNTI0NjQzNDU3LCJleHAiOjE1MjQ2NDQzNTd9.5V7SlD3JYZCJ2W5mOvx9rcEfy4c8hrULuLeDQrG28mucHDu9mboRj7SL4aKbHccNyd4FgzNQUP8m2erPinwMjg
```

# 7: Get myThingy
The user can access to his thingy without sending his id or nothing, he just needs to ask to the api what his myThingy and the api throught his token will search and return his thingy

