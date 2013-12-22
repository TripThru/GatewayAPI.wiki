## Resource Types

<table>
 <tr><th>Method</th><th>Resource path</th><th>Description</th></tr>
 <tr><td>list</td><td>GET /drivers/available</td><td>Returns a list with the available drivers for get jobs dispatched soon.</td></tr>
</table>

## Details

### GET /drivers/available

Returns a list with the available drivers for get jobs dispatched soon.

#### Parameters

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>access_token</td><td>string</td><td>Required OAuth2.0 access token</td></tr>
 <tr><td>dispatch_time</td><td>timestamp</td><td>Time to dispatch a booking</td></tr>
 <tr><td>status</td><td>string</td><td>Informs a list of driver status to filter by, separated by comma:
<ul>
 <li>sms</li>
 <li>out</li>
 <li>drop</li>
 <li>available</li>
 <li>on-a-break</li>
 <li>end-of-shift</li>
</ul>
</td></tr>
</table>

#### Request body

Do not supply a request body with this method.

#### Response

If successful, this method returns a response body with the following structure:

<table>
 <tr><th>Property name</th><th>Value</th><th>Description</th></tr>
 <tr><td>status</td><td>"OK"</td><td></td></tr>
 <tr><td>status_code</td><td>200</td><td></td></tr>
 <tr><td>count</td><td>integer</td><td>The amount of drivers in the list</td></tr>
 <tr><td>drivers</td><td>list</td><td>Drivers objects list</td></tr>
 <tr><td>drivers[n]</td><td>object</td><td>Location information objects</td></tr>
 <tr><td>drivers[n].pk</td><td>string</td><td>Driver PK unique identifier</td></tr>
 <tr><td>drivers[n].name</td><td>string</td><td>Driver's name</td></tr>
 <tr><td>drivers[n].location</td><td>object</td><td>Driver's current geographic location</td></tr>
 <tr><td>drivers[n].location.lat</td><td>float</td><td>Geographic latitude</td></tr>
 <tr><td>drivers[n].location.lng</td><td>float</td><td>Geographic longitude</td></tr>
 <tr><td>drivers[n].active_vehicle</td><td>object</td><td>Driver's current vehicle details</td></tr>
 <tr><td>drivers[n].active_vehicle.pk</td><td>string</td><td>Vehicle PK unique identifier</td></tr>
 <tr><td>drivers[n].active_vehicle.car_type</td><td>string</td><td>Vehicle type</td></tr>
 <tr><td>drivers[n].active_vehicle.passengers</td><td>integer</td><td>Passengers capacity in the vehicle</td></tr>
 <tr><td>drivers[n].active_vehicle.luggage</td><td>integer</td><td>Luggage capacity in the vehicle</td></tr>
 <tr><td>drivers[n].active_vehicle.display</td><td>string</td><td>Vehicle label to display</td></tr>
 <tr><td>drivers[n].last_location_update</td><td>timestamp</td><td>The last time the driver's geographic was updated</td></tr>
 <tr><td>drivers[n].simple_status</td><td>string</td><td>Driver's current status. Can be one of the following:
<ul>
 <li>sms</li>
 <li>drop</li>
 <li>available</li>
</ul>
</td></tr>
 <tr><td>drivers[n].online</td><td>bool</td><td>True if driver is online now in the smartphone application</td></tr>
 <tr><td>drivers[n].on_duty</td><td>bool</td><td>True if driver is available (on duty) now in the smartphone application</td></tr>
 <tr><td>drivers[n].active_booking</td><td>string</td><td>Driver's active booking PK</td></tr>
 <tr><td>drivers[n].allocated_plot</td><td>object</td><td>Driver's allocated plot object</td></tr>
 <tr><td>drivers[n].allocated_plot.pk</td><td>string</td><td>Plot's PK unique identifier</td></tr>
 <tr><td>drivers[n].allocated_plot.name</td><td>string</td><td>Plot's name</td></tr>
 <tr><td>drivers[n].current_plot</td><td>object</td><td>Driver's name</td></tr>
 <tr><td>drivers[n].current_plot.pk</td><td>string</td><td>Plot's PK unique identifier</td></tr>
 <tr><td>drivers[n].current_plot.name</td><td>string</td><td>Plot's name</td></tr>
 <tr><td>drivers[n].last_current_plot_change</td><td>timestamp</td><td>Driver's name</td></tr>
 <tr><td>drivers[n].availability_from</td><td>timestamp</td><td>Driver's name</td></tr>
</table>

#### Response example

It always returns a JSON object like below:

```json
{"status_code": 200,
 "status": "OK",
 "count": 50,
 "locations": [{
   "town": "",
   "source": "addresses",
   "door_number": "",
   "hash": "1501d1695340cfdb1554453a3945f94b31b6d24f",
   "name": "",
   "address": "",
   "type": "place",
   "postcode": "AB10 6YH",
   "location": {"lat": "57.1113256506", "lng": "-2.0940011766"}
   }]
 }
