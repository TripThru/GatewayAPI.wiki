### POST /network

Registers the partner WebHook callback URL.  This is how TripThru knows about a new network.  Since all networks support the "Get network info" API call, it is through that method that the network details are revealed.

#### Parameters

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>token</td><td>string</td><td>Required access token</td></tr>
</table>

#### Request body

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>name</td><td>string</td><td>Network name</td></tr>
 <tr><td>callbackUrl</td><td>string</td><td>WebHook callback URL</td></tr>
</table>

#### Request body example

```json
{"name": "network", "callback_url": "http://api.network.com/tripthru"}
```

#### Response

If successful, this method returns a response body with the following structure:

<table>
 <tr><th>Property name</th><th>Value</th><th>Description</th></tr>
 <tr><td>result</td><td>"OK"</td><td></td></tr>
 <tr><td>resultCode</td><td>200</td><td></td></tr>

</table>

#### Response example

```3json
{"result": "OK", "resultCode": 200}
```