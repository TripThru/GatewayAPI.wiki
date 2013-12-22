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
 <tr><td>substatus_type</td><td>string</td><td>Required. Must be "is_on_way_to_job", "is_arrived_waiting" or "is_passenger_on_board"</td></tr>
 <tr><td>value</td><td>boolean</td><td>Required. Sets the value value (true or false) for that substatus</td></tr>
</table>

#### Request body example

```json
{"substatus_type": "is_on_way_to_job", "value":true}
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
