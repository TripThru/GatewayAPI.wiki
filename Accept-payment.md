## Resource Types

<table>
 <tr><th>Method</th><th>Resource path</th><th>Description</th></tr>
 <tr><td>put</td><td>PUT /payment/{tripId}</td><td>Confirmation of payment transaction.</td></tr>
</table>

## Details

### PUT /payment/{tripId}

Confirmation of payment transaction, including optional tip decided by the passenger.

#### Parameters

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>token</td><td>string</td><td>Required access token</td></tr>
</table>

#### Request body

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>confirmation</td><td>bool</td><td>Boolean value to indicate if passenger confirmed the payment</td></tr>
 <tr><td>tip</td><td>float</td><td>Optional. Tip amount decided by passenger.</td></tr>
</table>

#### Request body example

```json
{
    "id": "12@tripthru.com",
    "confirmation": true,
    "tip": 1.00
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