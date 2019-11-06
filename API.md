_What the API expect and what they return_

***

## Table of contents
- [login](#user-content-apilogin)
- [register](#user-content-apiregister)
- admin
  - [admin/approved](#user-content-apiadminapproved)
  - [admin/to-approve](#user-content-apiadminto-approve)
  - [admin/approve/:id](#user-content-apiadminapproveid)
- profile
  - [profile/load](#user-content-apiprofileload)
  - [profile/save](#user-content-apiprofilesave)

***

## /api/login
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

## /api/register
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

## /api/admin/approved
### expects

```javascript
```

### returns
#### success
```javascript
statusCode = 200

[
{
  "id":1,
  "firstName": "Jane",
  "lastName": "Doe",
  "email": "jane@doe.com"
},
{
  "id":2,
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
  'msg': 'Error, there is not user list'
}
```

***

## /api/admin/to-approve
### expects

```javascript
```

### returns
#### success
```javascript
statusCode = 200

[
{
  "id":1,
  "firstName": "Jane",
  "lastName": "Doe",
  "email": "jane@doe.com"
},
{
  "id":2,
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
  'msg': 'Error, there is not user list'
}
```

***

## /api/admin/approve/:id
### expects

```javascript
```

### returns

```javascript
```

***

## /api/profile/load
### expects

```javascript
```

### returns

```javascript
{
  "email": "jane@doe.com",
  "id": "123",
  "firstName": "Jane",
  "lastName": "Doe",
  "gender": "Female",
  "birthday": "YYYY-MM-DDTHH:mmZ",
  "phone": "123 456 78 90",
  "street": "Any Street",
  "postalCode": "12345",
  "city": "Any City",
  "country": "Any Country",
  "isServiceProvider": "true",
  "isEventManager": "false",
}
```

***

## /api/profile/save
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
  "isServiceProvider": "true",
  "isEventManager": "false",
}
```

### returns

```javascript
```