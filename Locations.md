# Locations
Locations model has a polymorphic association with user and events tables, which means it can either belong to a user or an event. This model is dependent on its owner model and will be destroyed along with its owner.

Actions like `POST`,`PUT` and `DELETE` for event locations are handled in the event's endpoint. For user locations, the client will be responsible for making a `POST`as soon as the location services are enabled. A `PUT` request to a user's location will respond with locations of all the users from all the events.
```
locations {
  id: int,
  lat: decimal,
  lng: decimal,
  area_id: int,
  area_type: string
}
```
___

### GET `events/:event_id/location`
Request headers: `{"Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}` 
 
Response code: 200  
Response body:
```
locations: {
  lat: decimal,
  lng: decimal
}
```

### GET `events/:event_id/users/locations`
Request headers: `{"Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}` 
 
Response code: 200  
Response body:
```
[
    {
      id: int,
      locations: { lat: decimal, lng: decimal }
    },
]
```
___

### GET `/users/:user_id/locations`
Request headers: `{"Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Response code: 200  
Response body:
```
locations: {
  lat: decimal,
  lng: decimal
}
```

### POST `/users/:user_id/locations`
Request headers: `{"Content-Type":"application/json", "Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Request Body:
```
{
  lat: decimal,
  lng: decimal
}
```
Response code: 201  
Response body: 
```
locations: {
  lat: decimal,
  lng: decimal
}
``` 

### PUT `/users/:user_id/locations`
Request headers: `{"Content-Type":"application/json", "Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Request Body:  
```
{
  lat: decimal,
  lng: decimal
}
```  
Response code: 200  
Response body:  
```
locations: {
  lat: decimal,
  lng: decimal
}
```

### PUT `/users/:user_id/events/:event_id/location`
Request headers: `{"Content-Type":"application/json", "Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Request Body:  
```
{
  lat: decimal,
  lng: decimal
}
```  
Response code: 200  
Response body:  
```
[
    {
      id: int,
      locations: { lat: decimal, lng: decimal }
    },
]
```