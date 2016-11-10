# Users
```
users {
  id: int
  name: string
  photo: IMAGE
  email: string
  password: string<encrypted>
  password_confirmation: string<encrypted>
  auth_token: string
}
```
### GET `api.traveltime.com/users/:id`
Response code: 200
Response body:
```
users {
  id: int
  name: string
  photo: IMAGE
  email: string
}
```

### POST `api.traveltime.com/users`
Response code: 201
Response body: `{}`

### PUT `api.traveltime.com/users/:id`
Response code: 200
Response body:
```
users {
  id: int
  name: string
  photo: IMAGE
  email: string
}
```

### DELETE `api.traveltime.com/users/:id`
Response code: 204
Response body: `{}`
