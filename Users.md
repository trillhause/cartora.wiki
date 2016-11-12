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
### GET `/users/:id`
Request headers: None  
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

### POST `/users`
Request headers: `{"Content-Type":"application/json"}`  
Response code: 201  
Response body: `{}`  

### PUT `/users/:id`
Request headers: `{"Content-Type":"application/json", "Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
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

### DELETE `/users/:id`
Request headers: `{"Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Response code: 204  
Response body: `{}`  
