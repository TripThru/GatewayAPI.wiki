### GET /bookings/{bookingID}/status

Returns the current stasus, sub statuses and driver status (including location tracking) of a given booking

#### Parameters

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>access_token</td><td>string</td><td>Required OAuth2.0 access token</td></tr>
</table>

#### Request body

Do not supply a request body with this method.

#### Response

If successful, this method returns a response body with the following structure:

<table>
 <tr><th>Property name</th><th>Value</th><th>Description</th></tr>
 <tr><td>status</td><td>"OK"</td><td></td></tr>
 <tr><td>status_code</td><td>200</td><td></td></tr>
 <tr><td>booking_status</td><td>string</td><td>Current booking status</td></tr>
 <tr><td>sub_status</td><td>object</td><td>The booking's multiple substatus</td></tr>
 <tr><td>fleet</td><td>object</td><td>Current booking's fleet object</td></tr>
 <tr><td>fleet.ID</td><td>string</td><td>Current booking's fleet identifier</td></tr>
 <tr><td>fleet.name</td><td>string</td><td>Current booking's fleet name</td></tr>
 <tr><td>driver</td><td>object</td><td>Current booking's driver object</td></tr>
 <tr><td>driver.ID</td><td>string</td><td>Current booking's driver identifier</td></tr>
 <tr><td>driver.name</td><td>string</td><td>Current booking's driver name</td></tr>
 <tr><td>driver.location</td><td>object</td><td>Current booking's driver location information</td></tr>
 <tr><td>driver.location.lat</td><td>float</td><td>Driver location latitude</td></tr>
 <tr><td>driver.location.lng</td><td>float</td><td>Driver location longitude</td></tr>
 <tr><td>driver.location.last_updated</td><td>timestampe</td><td>Driver last location update date/time</td></tr>
</table>

#### Response example

```json
{"status": "OK",
 "status_code": 200,
 "booking": {
   "status": "dispatched",
   "sub_status": {
     "is_coa": false,
     "is_arrived_waiting": false,
     "is_drop": false,
     "is_on_way_to_job": false,
     "is_passenger_on_board": false},
   "fleet": {
     "ID": "503341000610",
     "name": "Yellow Cab",
   "driver": {
     "ID": "505978567c33341000610",
     "name": "Daniel",
     "location": {
       "lat": 51.812321,
       "lng": 0.123843,
       "last_update": "2013-01-18T09:49:57+00:00"}
     }
    }
  }
