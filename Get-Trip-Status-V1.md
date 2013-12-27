### GET /trip/{tripID}/status

Returns the current trip status, and driver status (including location tracking) of a given trip.  Note that not all partners will fully support tracking so the response fields are all optional.  They will be supplied by the network / fleet to the degree that the network / fleet supports tracking.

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
 <tr><td>result</td><td>"OK"</td><td></td></tr>
 <tr><td>result_code</td><td>200</td><td></td></tr>
 <tr><td>status</td><td>string</td><td>
<ul>
 <li>confirmed</li>
 <li>completed</li>
 <li>rejected</li>
 <li>enroute</li>
 <li>pickedup</li>
 <li>droppedoff</li>
 <li>cancelled</li>
</ul>
 <tr><td>network</td><td>object</td><td>Current trip's network object</td></tr>
 <tr><td>network.ID</td><td>string</td><td>Current trip's network identifier</td></tr>
 <tr><td>network.name</td><td>string</td><td>Current trip's network name</td></tr>
 <tr><td>fleet</td><td>object</td><td>Current trip's fleet object</td></tr>
 <tr><td>fleet.ID</td><td>string</td><td>Current trip's fleet identifier</td></tr>
 <tr><td>fleet.name</td><td>string</td><td>Current trip's fleet name</td></tr>
 <tr><td>driver</td><td>object</td><td>Current trip's driver object</td></tr>
 <tr><td>driver.ID</td><td>string</td><td>Current trip's driver identifier</td></tr>
 <tr><td>driver.name</td><td>string</td><td>Current trip's driver name</td></tr>
 <tr><td>driver.location</td><td>object</td><td>Current trip's driver location information</td></tr>
 <tr><td>driver.location.lat</td><td>float</td><td>Driver location latitude</td></tr>
 <tr><td>driver.location.lng</td><td>float</td><td>Driver location longitude</td></tr>
 <tr><td>driver.location.last_updated</td><td>timestamp</td><td>Driver last location update date/time</td>
 <tr><td>vehicle_type</td><td>string</td><td>Vehicle type assigned</td></tr>

</tr>
</table>

#### Response example

```json
{
	"result": "OK",
	"result_code": 200,
	"status": "dispatched",
	"fleet": 
	{
		"ID": "503341000610",
		"name": "Yellow Cab"
	},
	"driver": 
	{
		"ID": "505978567c33341000610",
		"name": "Daniel",
		"location": 
		{
			"lat": 51.812321,
			"lng": 0.123843,
			"last_update": "2013-01-18T09:49:57Z"
		}
	}
}
```