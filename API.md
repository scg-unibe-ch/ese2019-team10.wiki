_What the APIs expect and what they return._

***

## Table of contents
- [login | post](#user-content-apilogin--post)
- [register | post](#user-content-apiregister--post)
- [search | post](#user-content-apisearch--post)
- admin
  - [admin/approved | get](#user-content-apiadminapproved--get)
  - [admin/to-approve | get](#user-content-apiadminto-approve--get)
  - [admin/approve/:id | put](#user-content-apiadminapproveid--put)
- user
  - profile
    - [user/profile/:id | get](#user-content-apiuserprofileid--get)
    - [user/profile/:id | put](#user-content-apiuserprofileid--put)
  - public
    - [user/public/:id | get](#user-content-apiuserpublicid--get)
  - service
    - [user/service/:id | get](#apiuserserviceid--get)
    - [user/service | post](#user-content-apiuserservice--post)
    - [user/service | put](#user-content-apiuserservice--put)
    - [user/service/:id | delete](#user-content-apiuserserviceid--delete)
  - event
    - [user/event/:id | get](#apiusereventid--get)
    - [user/event | post](#user-content-apiuserevent--post)
    - [user/event/:id | put](#user-content-apiuserevent--put)
    - [user/event/:id | delete](#user-content-apiusereventid--delete)
  - book
    - [user/service/book | post](#user-content-apiuserservicebook--post)
    - [user/service/confirm | post](#user-content-apiuserserviceconfirm--post)
    - [user/service/to-confirm/:id | get](#apiuserserviceto-confirmid--get)
    - [user/service/list-requests/:id | get](#apiuserservicelist-requestsid--get)
    - [user/service/request/:evenId/:serviceId | delete](#apiuserservicerequestevenIdserviceId--delete)
  - category
    - [category/list | get](#user-content-apicategorylist--get)

***

## /api/login | post
### expects

```javascript
{
  "email": "jane@doe.com",
  "password": "Password123"
}
```

### returns

```javascript
{
    "idToken": "[long.token.string]",
    "userId": 2,
    "expiresIn": 120
}
```

***

## /api/register | post
### expects

```javascript
{
  "email": "jane@doe.com",
  "password": "Password123",
  "firstName": "Jane",
  "lastName": "Doe",
  "street": "Any Street",
  "postalCode": "12345",
  "city": "Any City"
}
```

### returns
#### success
```javascript
statusCode = 201

{
  'msg': 'User created'
}
```
#### error
```javascript
statusCode = 500

{
  'msg': 'Error, user not created'
}
```

***

## /api/search | post
### expects

```javascript
{
  "searchCategory": "category",
  "searchTerm": "term"
  "searchAttribute": "term"
}
```
"term" is any string. "category" is "everything" in the default case, "events" to search all event attributes, "services" to search all service attributes, or any specific event or service attribute, e.g. "name", or "place".

### returns
#### success
```javascript
{
  "services": [
  {
  "category": "food",
  "name": "appetisers"
  "description": "Lorem ipsum dolor sit amet",
  "price": "250CHF",
  "availability": "Saturday and Sunday, from 8am to 12pm",
  "place": "Zurich",
  "quantity": "5 plates of appetisers",
  "serviceId": 1223,
  "userId": 987,
   },
  {
   }
  ],
  "events": [
  {
  "name": "Christmas party",
  "description": "Ut enim ad minim veniam",
  "date": "Friday evening, December 20, 2019",
  "place": "Zurich",
  "eventId": 1223,
  "userId": 987,
  },
  ],
  "users": [
  ]
}
```
#### error
```javascript
```

***

## /api/admin/approved | get
### expects

```javascript
```

### returns
#### success
```javascript
statusCode = 200

[
{
  "id": 1,
  "firstName": "Jane",
  "lastName": "Doe",
  "email": "jane@doe.com"
},
{
  "id": 2,
  "firstName": "John",
  "lastName": "Doe",
  "email": "john@doe.com"
}
]
```
#### error
```javascript
statusCode = 500

{
  'msg': 'Error, there is no user list'
}
```

***

## /api/admin/to-approve | get
### expects

```javascript
```

### returns
#### success
```javascript
statusCode = 200

[
{
  "id": 1,
  "firstName": "Jane",
  "lastName": "Doe",
  "email": "jane@doe.com"
},
{
  "id": 2,
  "firstName": "John",
  "lastName": "Doe",
  "email": "john@doe.com"
}
]
```
#### error
```javascript
statusCode = 500

{
  'msg': 'Error, there is no user list'
}
```

***

## /api/admin/approve/:id | put
### expects

```
the users's id as an url paramter
```

### returns

```javascript
```

***

## /api/user/profile/:id | get
### expects

```
the user's id as an url paramter
```

### returns

```javascript
{
  "email": "jane@doe.com",
  "id": 123,
  "firstName": "Jane",
  "lastName": "Doe",
  "gender": "Female",
  "birthday": "YYYY-MM-DDTHH:mmZ",
  "phone": "123 456 78 90",
  "street": "Any Street",
  "postalCode": "12345",
  "city": "Any City",
  "country": "Any Country",
  "isServiceProvider": true,
  "isEventManager": false,
  "isAdmin": false,
  "services": [
    {
    "id": 1,
    "name": "appetisers"
    "description": "Lorem ipsum dolor sit amet",
    "price": "250CHF",
    "available": true,
    "availability": "Saturday and Sunday, from 8am to 12pm",
    "place": "Zurich",
    "quantity": "5 plates of appetisers"
    "category": {
         "id": 1,
         "name": "Objects"
      }
    }
  ],
  "events": [
    {
    "id": 1,
    "name": "Christmas party",
    "description": "Ut enim ad minim veniam",
    "date": "Friday evening, December 20, 2019",
    "place": "Zurich"
    }
  ]
}
```

***

## /api/user/profile/:id | put
### expects

```javascript
{
  "email": "jane@doe.com",
  "password": "Password123",
  "firstName": "Jane",
  "lastName": "Doe",
  "gender": "Female",
  "birthday": "YYYY-MM-DDTHH:mmZ",
  "phone": "123 456 78 90",
  "street": "Any Street",
  "postalCode": "12345",
  "city": "Any City",
  "country": "Any Country",
  "isServiceProvider": true,
  "isEventManager": false,
}
```

### returns

```javascript
```

***

## /api/user/public/:id | get
### expects

```
the user's id as an url paramter
```

### returns

```javascript
{
  "email": "jane@doe.com",
  "id": 123,
  "firstName": "Jane",
  "lastName": "Doe",
  "gender": "Female",
  "birthday": "YYYY-MM-DDTHH:mmZ",
  "phone": "123 456 78 90",
  "street": "Any Street",
  "postalCode": "12345",
  "city": "Any City",
  "country": "Any Country",
  "isServiceProvider": true,
  "isEventManager": false,
  "services": [
    {
    "category": "food",
    "name": "appetisers"
    "description": "Lorem ipsum dolor sit amet",
    "price": "250CHF",
    "availability": "Saturday and Sunday, from 8am to 12pm",
    "place": "Zurich",
    "quantity": "5 plates of appetisers"
    }
  ],
  "events": [
    {
    "name": "Christmas party",
    "description": "Ut enim ad minim veniam",
    "date": "Friday evening, December 20, 2019",
    "place": "Zurich"
    }
  ]
}
```

***

## /api/user/service/:id | get
### expects

```
the service's id as an url paramter
```

### returns

```javascript
{
  "category": "food",
  "name": "appetisers"
  "description": "Lorem ipsum dolor sit amet",
  "price": "250CHF",
  "availability": "Saturday and Sunday, from 8am to 12pm",
  "place": "Zurich",
  "quantity": "5 plates of appetisers",
  "serviceId": 1223,
  "userId": 987,
}
```

***

## /api/user/service | post
### expects

```javascript
{
  "name": "appetisers"
  "description": "Lorem ipsum dolor sit amet",
  "price": "250CHF",
  "availability": "Saturday and Sunday, from 8am to 12pm",
  "place": "Zurich",
  "available": 1,
  "quantity": "5 plates of appetisers",
  "categoryId": 3,
  "userId": 1223,
}
```

### returns

```javascript
```

***

## /api/user/service/:id | put
### expects

```javascript
{  
  "name": "appetisers",
  "description": "Lorem ipsum dolor sit amet",
  "price": "250CHF",
  "available": 1,
  "availability": "Saturday and Sunday, from 8am to 12pm",
  "place": "Zurich",
  "quantity": "5 plates of appetisers",
  "categoryId": 1,
  "userId": 1223
}
```

### returns

```javascript
```

***

## /api/user/service/:id | delete
### expects

```javascript
the service's id as an url paramter
```

### returns

```javascript
```

***

## /api/user/event/:id | get
### expects

```
the event's id as an url paramter
```

### returns

```javascript
{
  "name": "Christmas party",
  "description": "Ut enim ad minim veniam",
  "date": "Friday evening, December 20, 2019",
  "place": "Zurich",
  "userId": 987,
}
```


***

## /api/user/event | post
### expects

```javascript
{
  "name": "Christmas party",
  "description": "Ut enim ad minim veniam",
  "date": "Friday evening, December 20, 2019",
  "place": "Zurich",
  "userId": 1223,
}
```

### returns

```javascript
```

***

## /api/user/event/:id | put
### expects

```javascript
{
  "name": "Christmas party",
  "description": "Ut enim ad minim veniam",
  "date": "Friday evening, December 20, 2019",
  "place": "Zurich",
  "userId": 1223,
}
```

### returns

```javascript
```

***

## /api/user/event/:id | delete
### expects

```
the event's id as an url parameter
```

### returns

```javascript
```


***

## /api/user/service/book | post
### expects

```javascript
{
  "serviceProviderId": 1223,
  "serviceId": 309,
  "eventManagerId": 923,
  "eventId": 313,
  "message": "Hi, I'd like to book your service under such and such conditions."
}
```

### returns

```javascript
```

***

## /api/user/service/confirm | post
### expects

```javascript
{
  "serviceProviderId": 1223,
  "serviceId": 309,
  "eventManagerId": 923,
  "eventId": 313,
  "reply": "Yeah, sure.",
  "responded": true,
  "booked": true,
}
```

### returns

```javascript
```
***

## /api/user/service/to-confirm/:id | get
### expects

```javascript
```

### returns

```javascript
[
    {
        "id": 1,
        "name": "Service 1",
        "eventServices": [
            {
                "eventId": 1,
                "message": "Message 1",
                "event": {
                    "name": "Event 1",
                    "user": {
                        "firstName": "The Name",
                        "email": "thename@email.com"
                    }
                }
            }
        ]
    },
    {
        "id": 2,
        "name": "Service 2",
        "eventServices": [
            {
                "eventId": 1,
                "message": "Message 2",
                "event": {
                    "name": "Event 1",
                    "user": {
                        "firstName": "The Name",
                        "email": "thename@email.com"
                    }
                }
            }
        ]
    }
]
```

***

## /api/user/service/list-requests/:id | get
### expects

```javascript
```

### returns

```javascript
[
    {
        "id": 1,
        "name": "Service 1",
        "eventServices": [
            {
                "eventId": 1,
                "message": "Message 1",
                "event": {
                    "name": "Event 1",
                    "user": {
                        "firstName": "The Name",
                        "email": "thename@email.com"
                    }
                }
            }
        ]
    },
    {
        "id": 2,
        "name": "Service 2",
        "eventServices": [
            {
                "eventId": 1,
                "message": "Message 2",
                "event": {
                    "name": "Event 1",
                    "user": {
                        "firstName": "The Name",
                        "email": "thename@email.com"
                    }
                }
            }
        ]
    }
]
```

***

## /api/user/service/request/:evenId/:serviceId | delete
### expects

```javascript
```

### returns

```javascript
```
***
## /api/category/list | get

### expects 

### returns
```javascript
[
  {
  "id": number_1, 
  "name": "string_1"
  },
  ...
  {
  "id": number_n, 
  "name": "string_n"
  }
]
```