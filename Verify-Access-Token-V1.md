## Resource Types

<table>
 <tr><th>Method</th><th>Resource path</th><th>Description</th></tr>
 <tr><td>post</td><td>POST /fleet/verify-access-token</td><td>Returns True if access_token and client_id are authorized.</td></tr>
</table>

## Details

### POST /fleet/verify-access-token

Check if access_token and client_id are authorized to make a braintree payment

#### Parameters

<table>
 <tr><th>Parameter name</th><th>method</th><th>Value</th><th>Description</th></tr>
 <tr><td>key</td><td>get</td><td>string</td><td>Required OAuth2.0 access token</td></tr>
 <tr><td>client_id</td><td>post</td><td>string</td><td>Application client ID</td></tr>
</table>

#### Request body

Do not supply a request body with this method.
Response example

It always returns a JSON object like below:

```json
{ "authorized" : true,
}
```