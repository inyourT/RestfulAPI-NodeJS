# Contact API Spec

## Create Contact API
Endpoint : POST /api/contacts

Headears :
- Authorization : token

Response Body :

```json
{
    "first_name" : "test",
    "last_name" : "test",
    "email" : "test@gmail.com",
    "phone" : "213125"
}
```

Response Body Success :

```json
{
    "data" : {
        "id" : 1,
        "first_name" : "test",
        "last_name" : "test",
        "email" : "test@gmail.com",
        "phone" : "232314"
    }
}
```

Response Body Error :

```json
{
    "errors" : "Email is not valid format"
}
```

## Update Contact API
Endpoint : PUT /api/contacts/:id

Headears :
- Authorization : token

Response Body :

```json
{
    "first_name" : "test",
    "last_name" : "test",
    "email" : "test@gmail.com",
    "phone" : "213125"
}
```

Response Body Success :

```json
{
    "data" : {
        "id" : 1,
        "first_name" : "test",
        "last_name" : "test",
        "email" : "test@gmail.com",
        "phone" : "232314"
    }
}
```

Response Body Error :

```json
{
    "errors" : "Email is not valid format"
}
```

## Get Contact API
Endpoint : GET /api/contacts

Headears :
- Authorization : token

Response Body Success :

```json
{
    "data" : {
        "id" : 1,
        "first_name" : "test",
        "last_name" : "test",
        "email" : "test@gmail.com",
        "phone" : "232314"
    }
}
```

Response Body Error :

```json
{
    "errors" : "Contact is not found"
}
```

## Search Contact API
Endpoint : GET /api/contacts

Query Params : 
- name : Search by first_name or last_name, using like, optional
- email : Search by email, using like, optional
- phone : Search by phone, using like, optional
- page : Number of page, default 1
- size : Size per page, default 10

Headears :
- Authorization : token

Response Body Success :

```json
{
    "data" : [
        {
           "id" : 1,
            "first_name" : "test",
            "last_name" : "test",
            "email" : "test@gmail.com",
            "phone" : "232314"
        },
        {
           "id" : 2,
            "first_name" : "test",
            "last_name" : "test",
            "email" : "test@gmail.com",
            "phone" : "232314"
        }
    ], 
    "paging" : {
        "page" : 1,
        "total_page": 3,
        "total_size" : 30
    }
}
```

Response Body Error :

## Remove Contact API
Endpoint : DELETE /api/contacts/:id

Headears :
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
    "errors" : "Contact is not found"
}
```