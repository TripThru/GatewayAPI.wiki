### POST /partner/callback

Registers the partner WebHook callback URL.  This is how TripThru knows about a new partner.  Since all partners support the "Get Partners" API call, it is through that method that the partner details are revealed.

We will append /gateway/v1/ to the registered callback URL.  For example.

'http://api.tdispatch.com/tripthru'  would become 'http://api.tdispatch.com/tripthru/gateway/v1'
#### Parameters

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>access_token</td><td>string</td><td>Required OAuth2.0 access token</td></tr>
</table>

#### Request body

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>name</td><td>string</td><td>Partner name</td></tr>
 <tr><td>callback_url</td><td>string</td><td>WebHook callback URL</td></tr>
</table>

#### Request body example

```json
{"name": "partner", "callback_url": "http://api.tdispatch.com/tripthru"}
```

#### Response

If successful, this method returns a response body with the following structure:

<table>
 <tr><th>Property name</th><th>Value</th><th>Description</th></tr>
 <tr><td>result</td><td>"OK"</td><td></td></tr>
 <tr><td>result_code</td><td>200</td><td></td></tr>
 <tr><td>id</td><td>string</td><td>Unique identifier assigned by TripThru</td></tr>

</table>

#### Response example

```json
{"result": "OK", "result_code": 200, "id": 18}
```
