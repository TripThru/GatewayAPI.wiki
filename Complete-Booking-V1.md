#### Pre constraints

* Booking status must be **"incoming"**

### POST /bookings/{bookingID}/complete

**STILL UNDER DEVELOPMENT**

Sets a booking travel as finished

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
</table>

#### Response example

```json
{"status": "OK", "status_code": 200}
```
