# Users
### Model
```
users {
  id: int
  name: string                              #Not Available yet
  photo: IMAGE                              #Not Available yet
  email: string
  password: string<encrypted>
  password_confirmation: string<encrypted>
  auth_token: string
}
```
___
### GET `/users/:id`
Request headers: None  
Response code: 200  
Response body:  
```
users {
  id: int,
  name: string,
  photo: IMAGE,
  email: string,
  auth_token: string
}
```

### POST `/users`
Request headers: `{"Content-Type":"application/json"}`  
Request Body:
```
users {
  email: string,
  password: string,
  password_confirmation: string
}
```
Response code: 201  
Response body: `{}`  

### PUT `/users/:id`
Request headers: `{"Content-Type":"application/json", "Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Request Body: 
```
users {
  email: string
}
```  
Response code: 200  
Response body:  
```
users {
  id: int,
  name: string,
  photo: IMAGE,
  email: string,
  auth_token: string
}
```

### DELETE `/users/:id`
Request headers: `{"Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Response code: 204  
Response body: `{}`  
