### POST /bookings/{bookingID}/status

Updates the booking status information

#### Parameters

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>access_token</td><td>string</td><td>Required OAuth2.0 access token</td></tr>
</table>

#### Request body

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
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
</table>

#### Request body example

```json
{"status": "enroute"}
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
{"status": "OK", "status_code": 200}
