# Events
Events and users model have a many to many relationship. This is achieved by `has_many: through:` Rails `ActiveRecord` relationship.

Despite the many to many relationship, the events model still depends on the users model for queries. Each event belongs to a organiser and the actions: `POST`, `PUT` and `DELETE` on an event can only be performed by an authorized organiser.
```
events {
  id: int
  name: string
  start_time: date-time
  end_time: date-time
  organiser_id: int
}
```
___

### GET `events/:id`
Request headers: `{"Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Response code: 200  
Response body:
```
events: {...},
users: [
  {
    first_name: string,
    last_name: string,    
    photo: IMAGE,
    location: { lat: string, lon: string }
  }
]
```
___

### GET `/users/:id/events`
Request headers: `{"Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Response code: 200  
Response body:
```
events [
  {
    id: int,
    name: string,
    start_time: date-time,
    end_time: date-time,
    location: { lat: string, lon: string }
  }
]
```

### POST `/users/:id/events`
Request headers: `{"Content-Type":"application/json", "Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Request Body:
```
events {
  name: string,
  start_time: date-time,
  end_time: date-time,
  location: { lat: string, lon: string }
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
  start_time: date-time,
  end_time: date-time,
  location: { lat: string, lon: string }
}
```  
Response code: 200  
Response body:  
```
events {
  id: int,
  name: string,
  start_time: date-time,
  end_time: date-time,
  location: { lat: string, lon: string }
}
```

### DELETE `/users/:id/events/:id`
Request headers: `{"Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Response code: 204  
Response body: `{}`  
