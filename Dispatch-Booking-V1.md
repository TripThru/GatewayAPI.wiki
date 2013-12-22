### POST /bookings/dispatch

Dispatches a booking to a fleet.

#### Parameters

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>access_token</td><td>string</td><td>Required OAuth2.0 access token</td></tr>
</table>

#### Request body

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>passenger_ID</td><td>string</td><td>Passenger's unique identifier</td></tr>
 <tr><td>passenger_name</td><td>string</td><td>Passenger name (optional)</td></tr>
 <tr><td>passenger_phone</td><td>string</td><td>Passenger phone (optional)</td></tr>
 <tr><td>passenger_email</td><td>string</td><td>Passenger email (optional)</td></tr>
 <tr><td>pickup_time</td><td>timestamp</td><td>Pickup time</td></tr>
 <tr><td>return_time</td><td>timestamp</td><td>Return time (optional)</td></tr>
<tr><td>pickup_location</td><td>object</td><td>Pickup location object</td></tr>
<tr><td>pickup_location.lat</td><td>double</td><td>Pickup location latitude</td></tr>
<tr><td>pickup_location.lng</td><td>double</td><td>Pickup location longitude</td></tr>
<tr><td>dropoff_location</td><td>object</td><td>Dropoff location object</td></tr>
<tr><td>dropoff_location.lat</td><td>double</td><td>Dropoff location latitude</td></tr>
<tr><td>dropoff_location.lng</td><td>double</td><td>Dropoff location longitude</td></tr>
<tr><td>waypoints</td><td>list</td><td>List of waypoints in order they should be visited, first one with 0 index</td></tr>
<tr><td>waypoints[n]</td><td>object</td><td>Waypoint object; has same format as pickup_location and dropoff_location</td></tr>
<tr><td>payment_method</td><td>string</td><td>Can be "cash", "account" or "credit-card"</td></tr>
<tr><td>vehicle_type_ID</td><td>string</td><td>Vehicle type identifier</td></tr>
 <tr><td>extra_instructions</td><td>string</td><td>Passenger's extra instructions</td></tr>
 <tr><td>luggage</td><td>integer</td><td>Amount of luggage going to be in the car</td></tr>
 <tr><td>passengers</td><td>integer</td><td>Amount of persons going to be in the car</td></tr>
 <tr><td>payment_method</td><td>string</td><td>Payment method. Can be "cash", "account" or "credit-card"</td></tr>
 <tr><td>pre_paid</td><td>boolean</td><td>Sets the booking was pre paid via account or credit</td></tr>
 <tr><td>status</td><td>string</td><td>Booking status.<br/>For creation, only "draft" and "incoming" are accepted.</br>For update, this field is not updated, because it requires specific method for each status.</td></tr>
 <tr><td>quoted_price</td><td>string</td><td>Quoted price</td></tr>
</table>

#### Request body example

```json
{"passenger": "50a738966e77c308c60048bf",
 "passenger_name": "Pablo Picasso"
 "passenger_phone": "+49123470416",
 "passenger_email": "pablo@tdispatch.com",
 "pickup_time": "2013-05-07T10:30:00-02:00",
 "return_time": "2013-05-09T10:30:00-02:00",
 "pickup_location": {"lat": 52.552037, "lng": 13.387291},
 "way_points": [{"lat": 52.542381, "lng": 13.392463}],
 "dropoff_location": {"lat": 52.53673, "lng": 13.379416},
 "luggage": 5,
 "passengers": 3,
 "extra_instructions": "The three guys in blue.",
 "payment_method": "cash",
 "pre_paid": false
 }
```

#### Response

If successful, this method returns a response body with the following structure:

<table>
 <tr><th>Property name</th><th>Value</th><th>Description</th></tr>
 <tr><td>status</td><td>"OK"</td><td></td></tr>
 <tr><td>status_code</td><td>200</td><td></td></tr>
</table>
#### Response example

```json
{"status": "OK",
 "status_code": 200
}
```
