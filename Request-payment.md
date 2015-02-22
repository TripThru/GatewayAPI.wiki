## Resource Types

<table>
 <tr><th>Method</th><th>Resource path</th><th>Description</th></tr>
 <tr><td>post</td><td>POST /payment/{tripId}</td><td>Confirm payment.</td></tr>
</table>

## Details

### POST /payment/{tripId}

After trip reaches status complete the servicing partner must post a payment transaction which will be forwarded to the passenger for confirmation.

#### Parameters

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>token</td><td>string</td><td>Required access token</td></tr>
</table>

#### Request body

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>fare</td><td>float</td><td>Payment amount to be confirmed by passenger</td></tr>
 <tr><td>currency_code</td><td>string</td><td>Currency code</td></tr>
</table>

#### Request body example

```json
{
    "id": "12@tripthru.com",
    "fare": "12.05",
    "currency_code": "USD"

}
```

#### Response

If successful, this method returns a response body with the following structure:

<table>
 <tr><th>Property name</th><th>Value</th><th>Description</th></tr>
 <tr><td>result</td><td>"OK"</td><td></td></tr>
 <tr><td>result_code</td><td>200</td><td></td></tr>
</table>
#### Response example

```json
{
 "result": "OK",
 "result_code": 200
}
```