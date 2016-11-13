# Events
Events and users model have a many to many relationship. This is achieved `has_many: through:` relationship offered by rails active record api.

Despite the many to many relationship, the events model still depends on the users model for queries. Each event belongs to a organiser and actions like create, update and destroy on an event can only be performed by an authorized organiser.
```
events {
  id: int
  name: string
  time: date-time
  organiser_id: int
}
```

### GET `events/:id`
Request headers: `{"Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Response code: 200  
Response body:
```
events: {...},
users: [
  {
    name: string,    
    photo: IMAGE
  }
]
```

### GET `/users/:id/events`
Request headers: `{"Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Response code: 200  
Response body:
```
events [
  {
    id: int,
    name: string,
    time: date-time,
  }
]
```

### POST `/users/:id/events`
Request headers: `{"Content-Type":"application/json", "Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Request Body:
```
events {
  name: string,
  time: date-time,
}
```
Response code: 201  
Response body: `{}`  

### PUT `/users/:id/events/:id`
Request headers: `{"Content-Type":"application/json", "Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Request Body:  
```
events {
  name: string,
  time: date-time
}
```  
Response code: 200  
Response body:  
```
events {
  id: int,
  name: string,
  time: date-time
}
```

### DELETE `/users/:id/events/:id`
Request headers: `{"Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Response code: 204  
Response body: `{}`  
