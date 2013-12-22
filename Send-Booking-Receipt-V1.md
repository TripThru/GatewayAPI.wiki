#### Pre constraints

* Booking status must be **"incoming"**, **"dispatched"** or **"active"**

### POST /bookings/{bookingID}/send-receipt

**STILL UNDER DEVELOPMENT**

Sends the booking receipt to the passenger e-mail address

#### Parameters

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>access_token</td><td>string</td><td>Required OAuth2.0 access token</td></tr>
</table>

#### Request body

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>e_mail</td><td>string</td><td>Optional. Informs the e-mail destination for sending the receipt PDF file</td></tr>
</table>

#### Request body example

```json
{"e_mail": "joseph@drivers.de"}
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
```
