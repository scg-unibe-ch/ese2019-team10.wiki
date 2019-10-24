_What the API expect and what they return_

***

## Table of contents
- [login](#user-content-apilogin)
- [register](#user-content-apiregister)
  - [register/approved](#user-content-apiregisterapproved)
  - [register/to-approve](#user-content-apiregisterto-approve)
  - [register/approve:id](#user-content-apiregisterapproveid)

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

```javascript
```

***

## /api/register/approved
### expects

```javascript
```

### returns

```javascript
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


***

## /api/register/to-approve
### expects

```javascript
```

### returns

```javascript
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

***

## /api/register/approve/:id
### expects

```javascript
```

### returns

```javascript
```