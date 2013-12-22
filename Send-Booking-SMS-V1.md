### POST /bookings/{bookingID}/send-sms

Sends an SMS message to the booking passenger

#### Parameters

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>access_token</td><td>string</td><td>Required OAuth2.0 access token</td></tr>
</table>

#### Request body

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>sms_message</td><td>string</td><td>Optional. Message string to send to the passenger. Limited to 250 characters</td></tr>
 <tr><td>sms_index</td><td>integer</td><td>Optional. Can be informed instead of **sms_message** to send a standard generic message</td></tr>
</table>

Available generic messages:

<table>
 <tr><th>sms_index</th><th>Message in english</th></tr>
 <tr><td>0</td><td>On my way now.</td></tr>
 <tr><td>1</td><td>Be there in 5 mins.</td></tr>
 <tr><td>2</td><td>Be there in 10 mins.</td></tr>
 <tr><td>3</td><td>I'm stuck in traffic. Be as quick as I can.</td></tr>
</table>

#### Request body example

```json
{"sms_message": "I will be there in a bit."}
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
