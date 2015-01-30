### POST /payment

After trip reaches status complete the servicing partner must post a payment transaction which will be forwarded to the passenger for confirmation.

#### Parameters

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>token</td><td>string</td><td>Required access token</td></tr>
</table>

#### Request body

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>id</td><td>string</td><td>Trip id of payment</td></tr>
 <tr><td>fare</td><td>float</td><td>Payment amount to be confirmed by passenger</td></tr>
</table>

#### Request body example

```json
{
    "id": "12@tripthru.com",
    "float": 12.05
}
```

#### Response

If successful, this method returns a response body with the following structure:

<table>
 <tr><th>Property name</th><th>Value</th><th>Description</th></tr>
 <tr><td>result</td><td>"OK"</td><td></td></tr>
 <tr><td>resultCode</td><td>100</td><td></td></tr>
</table>
#### Response example

```json
{
 "result": "OK",
 "resultCode": 100
}
```