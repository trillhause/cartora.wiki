# Users
Users model is generated using the devise gem. Devise provides flexible authentication for our user model. More info can be found [here](https://github.com/plataformatec/devise).

Each user contains a uniquely generated auth_token that can be used to make requests to the api. The token is automatically generated when the user is first created and gets updated with session. The client should automatically update sessions for the user every 2 months for security measures.    
```
users {
  id: int
  first_name: string
  last_name: string
  photo: IMAGE
  email: string
  password: string<encrypted>
  password_confirmation: string<encrypted>
  auth_token: string
}
```
___

## Response Serializers

### UserPublicSerializer
```
{
  id: int,
  first_name: string,
  last_name: string,
  photo: IMAGE
}
```

### UserSerializer
```
{
  id: int,
  first_name: string,
  last_name: string,
  photo: IMAGE,
  email: string,
  auth_token: string,
}
```
___

### GET `/users/:id`
Request headers: None  
Response code: 200  
Response body:  
```
{
  id: int,
  first_name: string,
  last_name: string,
  photo: IMAGE
}
```

### POST `/users`
Request headers: `{"Content-Type: application/json", "Accept: application/vnd.traveltime.v1"}`  
Request Body:
```
users: {
  first_name: string,
  last_name: string,
  email: string,
  password: string,
  password_confirmation: string
}
```
Response code: 201  
Response body: 
```
{
  id: int,
  first_name: string,
  last_name: string,
  photo: IMAGE,
  email: string,
  auth_token: string,
}
```  

### PUT `/users/:id`
Request headers: `{"Content-Type":"application/json", "Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Request Body: 
```
users {
  email: string,
  first_name: string,
  last_name: string,
  photo: IMAGE
}
```  
Response code: 200  
Response body:  
```
users {
  id: int,
  first_name: string,
  last_name: string,
  photo: IMAGE,
  email: string,
  auth_token: string
}
```

### DELETE `/users/:id`
Request headers: `{"Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Response code: 204  
Response body: `{}`  
___

### POST `/sessions`
Request headers: `{"Content-Type":"application/json"}`  
Request body:  
```
sessions: {
  email: string,
  password: string
}
```
Response code: 201  
Response body: `{auth_token:string}`  

### DELETE `/sessions/:id`  
Request headers: `{"Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Request body: `{ id: <auth_token> }`  
Response code: 204  
Response body: `{}`  
