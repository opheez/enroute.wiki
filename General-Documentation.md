Stops
- user inputted stops that they want to go to

```
stops: [
 {
  id: <number>,
  address: <string>,
  latlng: <google.maps.LatLng>,
  hrStay: <number>
 }
]
```

NotableStops
- list of all of the stops that user will pass through, derived from stops 

```
stops: [
 {
  city: <string>,
  country: <string>,
  secondsElapsed: <number> (in seconds),
  lat: <number>,
  lng: <number>,
  state: <string>
 }
]
```