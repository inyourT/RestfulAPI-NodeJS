# User API Spec

## Register User API

ENDPOINT : POST /api/users

Request Body :
```json
{
    "username" : "test",
    "password" : "rahasia",
    "name" : "test"
}
```

Response Body Success :
```json
{
    "data" : {
        "username" : "test",
        "name" : "test"
    },
}
```

Response Body Error :
```json
{
    "username" : "Username already registered",
}
```

## Login User API

Endpoint : POST api/users/login

Request Body: 

```json
{
    "username" : "test",
    "password" : "rahasia"
}
```

Response Body Success:

```json
{
    "data" : {
        "token" : "unique-token",
    }
}
```

Response Body Error :

```json
{
    "errors" : "Username or password wrong"
}
```

## Update User API

Endpoint : PATCH api/users/current

Headers : 
- Authorization : token

Request Body :

```json
{
    "name" : "test", // optional
    "password": "new password" // optional

}
```

Response Body Success :

```json
{
    "data" : {
        "username" : "test",
        "name" : "test"
    }
}
```

Response Body Error :

```json
{
    "errors" : "Name lengt max 100"
}
```

## Get User API

Endpoint : GET /api/users/current

Headers : 
- Authorization : token

Response Body Successs :

```json
{
    "data" : {
        "username" : "test",
        "name" : "test"
    }
}
```

Response Body Error : 

```json
{
    "errors" : "Unauthorize"
}
```

## Logout User API

Endpoint : DELETE /api/users/logout

Headers : 
- Authorization : token

Response Body Success : 

```json
{
    "data" : "ok"
}
```

Response Body Error :
```json
{
    "errors" : "Unauthorize"
}
```
