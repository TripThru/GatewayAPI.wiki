## Resource Types

<table>
 <tr><th>Method</th><th>Resource path</th><th>Description</th></tr>
 <tr><td>get</td><td>POST /farequoate</td><td>Gets a fare quote for travel.</td></tr>
</table>

## Details

### POST /locations/fare

Searches for locations and returns a list of them.

### Visibility

Can be called anonymously.

#### Parameters

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>access_token</td><td>string</td><td>Required OAuth2.0 access token</td></tr>
</table>

#### Request body

<table>

<tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
<tr><td>pickup_location</td><td>object</td><td>Pickup location object</td></tr>
<tr><td>pickup_location.lat</td><td>double</td><td>Pickup location latitude</td></tr>
<tr><td>pickup_location.lng</td><td>double</td><td>Pickup location longitude</td></tr>
<tr><td>dropoff_location</td><td>object</td><td>Dropoff location object</td></tr>
<tr><td>dropoff_location.lat</td><td>double</td><td>Dropoff location latitude</td></tr>
<tr><td>dropoff_location.lng</td><td>double</td><td>Dropoff location longitude</td></tr>
<tr><td>waypoints</td><td>list</td><td>List of waypoints in order they should be visited, first one with 0 index</td></tr>
<tr><td>waypoints[n]</td><td>object</td><td>Waypoint object; has same format as pickup_location and dropoff_location</td></tr>
<tr><td>pickup_time</td><td>timestamp</td><td>Time informed for pickup. Follows ISO standard "%Y-%m-%dT%H:%M:%S"</td></tr>
<tr><td>payment_method</td><td>string</td><td>Can be "cash", "account" or "credit-card"</td></tr>
<tr><td>car_type</td><td>string</td><td>Vehicle type pk</td></tr>
<tr><td>minutes_waited</td><td>integer</td><td>The amount of minutes that the passenger waited</td></tr>
<tr><td>allocated_hours</td><td>decimal</td><td>The amount of the hours that the driver was allocated</td></tr>
<tr><td>extras[n]</td><td>object</td><td>A list of extra's object PKs (primary keys)</td></tr>

</table>

#### Request body example

```json
{
    "pickup_location": {
        "lat": 52.12588,
        "lng": 11.61150
    },
    "dropoff_location": {
        "lat": 52.5373399193,
        "lng": 13.378729824
    },
    "waypoints": [
        {
            "lat": 52.393385,
            "lng": 13.036222
        }
    ],
    "pickup_time": "2013-08-21T14:42:46Z",
    "payment_method": "cash",
    "minutes_waited": 5,
    "allocated_hours": 3.5,
    "car_type": "51fbd9d36e77c304c0fc4fea",
    "extras": [
        "5154a1256e77c322e4973765",
        "51b682aa6e77c375af324bcd"
    ]
}
```

#### Response

If successful, this method returns a response body with the following structure:

<table>
 <tr><th>Property name</th><th>Value</th><th>Description</th></tr>
 <tr><td>status</td><td>"OK"</td><td></td></tr>
 <tr><td>status_code</td><td>200</td><td></td></tr>
 <tr><td>formatted_total_cost</td><td>string</td><td>String containing formatted total cost</td></tr>
 <tr><td>distance</td><td>object</td><td>Distance object</td></tr>
 <tr><td>distance.miles</td><td>float</td><td>Distance in miles</td></tr>
 <tr><td>distance.km</td><td>float</td><td>Distance in kilometers</td></tr>
 <tr><td>duration</td><td>object</td><td>Duration object</td></tr>
 <tr><td>duration.raw_duration</td><td>int</td><td>Duration in seconds</td></tr>
 <tr><td>duration.hours</td><td>int</td><td>Number of hours in duration</td></tr>
 <tr><td>duration.minutes</td><td>int</td><td>Number of minutes in duration</td></tr>
 <tr><td>time_to_wait</td><td>int</td><td>Estimated time in seconds left till cab coming</td></tr>
</table>

#### Response example

```json
{
    "fare": {
        "duration": {
            "hours": 3,
            "raw_duration": 6959,
            "minutes": 0
        },
        "distance": {
            "miles": "98.5",
            "km": 158.588
        },
        "formatted_total_cost": "£ 160.65",
        "time_to_wait": 600
    },
    "status_code": 200,
    "status": "OK"
}
```