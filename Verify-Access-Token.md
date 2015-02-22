## Resource Types

<table>
 <tr><th>Method</th><th>Resource path</th><th>Description</th></tr>
 <tr><td>post</td><td>POST /verify_access_token</td><td>Returns True if token and id are authorized.</td></tr>
</table>

## Details

### POST /verify

Check if token and id are authorized to make a braintree payment

#### Parameters

<table>
 <tr><th>Parameter name</th><th>method</th><th>Value</th><th>Description</th></tr>
 <tr><td>token</td><td>get</td><td>string</td><td>Required access token</td></tr>
 <tr><td>id</td><td>post</td><td>string</td><td>Application client ID</td></tr>
</table>

#### Request body

Do not supply a request body with this method.
Response example

It always returns a JSON object like below:

```json
{ 
  "result_code" : 200,
  "authorized" : true,
}
```