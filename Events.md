# Events
Events and users model have two types of relations between them.
 - Host - Hosting: A one-to-many relation through `has_many` and `belongs_to` association
 - Participants - Events: A many-to-many relation through `has_many: through:` association

The one-to-many relationship accounts for the ownership of the event. Each event belongs to a host and the actions: `POST`, `PUT` and `DELETE` on an event can only be performed by an authorized host.

The many-to-many relationship between users and events is responsible for querying the list of users participating in an event, and a list of events user participates in.
```
events {
  id: int
  name: string
  host_id: int
  start_time: unix-time
  end_time: unix-time
}
```

___

## Response Types

### UserPublic
```
{
  id: int,
  first_name: string,
  last_name: string,
  photo: string, 
  email: string
}
```

### Location
```
{
  lat: decimal,
  lon: decimal
}
```
### Event
```
{
  id: int,
  name: string,
  start_time: date-time,
  end_time: date-time,
  location: Location
}
```
### EventWithParticipants
```
{
  id: int,
  name: string,
  start_time: unix-time,
  end_time: unix-time,
  location: Location,
  host: UserPublic,
  participants: [ UserPublic ]
}
```
___

## Requests

### GET `users/:user_id/events/:id`
Request headers: `{"Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Response code: 200  
Response body: `EventWithParticipants`
___

### GET `/users/:user_id/events`
Request headers: `{"Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Response code: 200  
Response body: `[ Event ]` 

### GET `/users/:user_id/events/attends`
Request headers: `{"Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Response code: 200  
Response body: `[ Event ]`

### GET `/users/:user_id/events/invites`
Request headers: `{"Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Response code: 200  
Response body: `[ Event ]`

### GET `/users/:user_id/events/hosts`
Request headers: `{"Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Response code: 200  
Response body: `[ Event ]`
___

### POST `/users/:user_id/events`
Request headers: `{"Content-Type":"application/json", "Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Request Body:
```
{
  name: string,
  start_time: unix-time,
  end_time: unix-time,
  location: { lat: decimal, lon: decimal },
  participants: [ { id: int } ]
}
```
Response code: 201  
Response body: `EventWithParticipants`  

### PUT `/users/:user_id/events/:id`
Request headers: `{"Content-Type":"application/json", "Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Request Body:  
```
{
  name: string,
  start_time: unix-time,
  end_time: unix-time,
  location: { lat: decimal, lon: decimal }
  participants: [ { id: int } ]
}
```  
Response code: 200  
Response body: `EventWithParticipants`

### DELETE `/users/:user_id/events/:id`
Request headers: `{"Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Response code: 204  
Response body: `{}`  
