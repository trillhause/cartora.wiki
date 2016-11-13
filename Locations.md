# Locations
Locations model has polymorphic association with user and events tables, which means it can either belong to an user or an event. This model is dependant on its owner model, and will be destroyed along with its owner.

Actions like `POST`,`PUT` and `DELETE` for event locations are handled in the event's endpoint. For user locations, client will be responsible for making a `POST`as soon as the location services are enabled. A `PUT` request to an user's location will respond with locations of all the users from all the events .
```
locations {
  id: int,
  lat: string,
  lon: string,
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
  lat: string,
  lon: string
}
```
___

### GET `/users/:id/locations`
Request headers: `{"Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Response code: 200  
Response body:
```
locations: {
  lat: string,
  lon: string
}
```

### POST `/users/:id/locations`
Request headers: `{"Content-Type":"application/json", "Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Request Body:
```
locations: {
  lat: string,
  lon: string
}
```
Response code: 201  
Response body: `{}`  

### PUT `/users/:id/locations/:id`
Request headers: `{"Content-Type":"application/json", "Accept":"application/vnd.traveltime.v1", "Authorization":<auth_token>}`  
Request Body:  
```
event_ids: [ { int } ]
locations: {
  lat: string,
  lon: string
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
      locations: { lat: string, lon: string }
    }
  ]
]
```