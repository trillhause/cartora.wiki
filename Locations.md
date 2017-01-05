# Locations
Locations model has a polymorphic association with user and events tables, which means it can either belong to a user or an event. This model is dependent on its owner model and will be destroyed along with its owner.

Actions like `POST`,`PUT` and `DELETE` for event locations are handled in the event's endpoint. For user locations, the client will be responsible for making a `POST`as soon as the location services are enabled. A `PUT` request to a user's location will respond with locations of all the users from all the events.
```
locations {
  id: int,
  lat: decimal,
  lon: decimal,
  area_id: int,
  area_type: string
}
```
___

### GET `events/:id/locations`
Request headers: `{"Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}` 
 
Response code: 200  
Response body:
```
locations: {
  lat: decimal,
  lon: decimal
}
```
___

### GET `/users/:id/locations`
Request headers: `{"Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Response code: 200  
Response body:
```
locations: {
  lat: decimal,
  lon: decimal
}
```

### POST `/users/:id/locations`
Request headers: `{"Content-Type":"application/json", "Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Request Body:
```
locations: {
  lat: decimal,
  lon: decimal
}
```
Response code: 201  
Response body: `{}`  

### PUT `/users/:id/locations`
Request headers: `{"Content-Type":"application/json", "Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Request Body:  
```
locations: {
  lat: decimal,
  lon: decimal
}
```  
Response code: 200  
Response body:  
```
[
  event_id: int,
  users: [
    {
      id: int,
      locations: { lat: decimal, lon: decimal }
    }
  ]
]
```