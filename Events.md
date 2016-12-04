# Events
Events and users model have two types of relations between them.
 - Host - Hosting: A one-to-many relation through `has_many` and `belongs_to` association
 - Participants - Events: A many-to-many relation through `has_many: through:` association

The one-to-many relationship accounts for the ownership of the event. Each event belongs to a host and the actions: `POST`, `PUT` and `DELETE` on an event can only be performed by an authorized host.

The many-to-many relationship between users and events is responsible for querying list of users participating in an event, and list of events user participates in.
```
events {
  id: int
  name: string
  host_id: int
  start_time: date-time
  end_time: date-time
}
```

___

## Response Types

### EventSerializer
```
{
  id: int,
  name: string,
  start_time: date-time,
  end_time: date-time,
  host: {
    id: int
    first_name: string,
    last_name: string,    
    photo: IMAGE,
  }
}
```
___

### GET `events/:id`
Request headers: `{"Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Response code: 200  
Response body:
```
events {
  id: int
  name: string
  start_time: date-time
  end_time: date-time
  host: {
    id: int
    first_name: string,
    last_name: string,    
    photo: IMAGE,
  }
},
users: {
  attends: [ { ... } ],
  invites: [ { ... } ]
}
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

### GET `/users/:id/events/attends`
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

### GET `/users/:id/events/invites`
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

### GET `/users/:id/events/hosts`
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
___

### POST `/users/:id/events`
Request headers: `{"Content-Type":"application/json", "Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Request Body:
```
events {
  name: string,
  start_time: date-time,
  end_time: date-time,
  location: { lat: string, lon: string },
  participants: [ { id: int } ]
}
```
Response code: 201  
Response body: 
```
{
  id: int
  name: string
  start_time: date-time
  end_time: date-time
  host: {
    id: int
    first_name: string,
    last_name: string,    
    photo: IMAGE,
  }
}
```  

### PUT `/users/:id/events/:id`
Request headers: `{"Content-Type":"application/json", "Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Request Body:  
```
events {
  name: string,
  start_time: date-time,
  end_time: date-time,
  location: { lat: string, lon: string }
  participants: [ { id: int } ]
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
  participants: [ { ... } ]
}
```

### DELETE `/users/:id/events/:id`
Request headers: `{"Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Response code: 204  
Response body: `{}`  
