## Resource Types

<table>
 <tr><th>Method</th><th>Resource path</th><th>Description</th></tr>
 <tr><td>get</td><td>GET /quote/{quoteId}</td><td>Get a quote's current state.</td></tr>
</table>

## Details

### GET /quote/{quoteId}

After receiving a POST /quote, you can call GET /quote to receive the current quote state with whatever information is available.

#### Parameters

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>token</td><td>string</td><td>Required access token</td></tr>
</table>

#### Request body

<table>
 <tr><th>Property name</th><th>Value</th><th>Description</th></tr>
 <tr><td>quotes[n].quoteId</td><td>string</td><td>Quote unique identifier (optional)</td></tr>
 <tr><td>quotes[n].network</td><td>object</td><td>Network</td></tr>
 <tr><td>quotes[n].network.id</td><td>string</td><td>Network unique identifier</td></tr>
 <tr><td>quotes[n].network.name</td><td>string</td><td>Network name</td></tr>
 <tr><td>quotes[n].product</td><td>object</td><td>Optional.</td></tr>
 <tr><td>quotes[n].product.id</td><td>string</td><td>Product unique identifier</td></tr>
 <tr><td>quotes[n].product.name</td><td>string</td><td>Product name</td></tr>
 <tr><td>quotes[n].product.image_URL</td><td>string</td><td>Product image URL</td></tr>
 <tr><td>quotes[n].price</td><td>object</td><td>Estimate of trip fare</td></tr>
 <tr><td>quotes[n].price.estimate</td><td>string</td><td>Estimate of trip fare.</td></tr>
 <tr><td>quotes[n].price.low_estimate</td><td>float</td><td>Lower bound on trip fare</td></tr>
 <tr><td>quotes[n].price.high_estimate</td><td>float</td><td>Upper bound on trip fare</td></tr>
 <tr><td>quotes[n].price.currency_code</td><td>float</td><td>Currency code</td></tr>
 <tr><td>quotes[n].eta</td><td>string</td><td>Estimated pickup time (UTC)</td></tr>
 <tr><td>quotes[n].distance</td><td>float</td><td>Estimated trip distance (km)</td></tr>
 <tr><td>quotes[n].duration</td><td>float</td><td>Estimated trip duration (seconds)</td></tr>
</table>

#### Response

If successful, this method returns a response body with the following structure.  Note that all fields may not be returned.

<table>
 <tr><th>Property name</th><th>Value</th><th>Description</th></tr>
 <tr><td>result</td><td>"OK"</td><td></td></tr>
 <tr><td>resultCode</td><td>100</td><td></td></tr>
 <tr><td>state</td><td>string</td><td>State can be inProgress or complete.</td></tr>
 <tr><td>quotes</td><td>list</td><td>Quote objects list</td></tr>
 <tr><td>quotes[n]</td><td>object</td><td>Quote objects</td></tr>
 <tr><td>quotes[n].quoteId</td><td>string</td><td>Quote unique identifier (optional)</td></tr>
 <tr><td>quotes[n].network</td><td>object</td><td>Network</td></tr>
 <tr><td>quotes[n].network.id</td><td>string</td><td>Network unique identifier</td></tr>
 <tr><td>quotes[n].network.name</td><td>string</td><td>Network name</td></tr>
 <tr><td>quotes[n].product</td><td>object</td><td>Optional.</td></tr>
 <tr><td>quotes[n].product.id</td><td>string</td><td>Product unique identifier</td></tr>
 <tr><td>quotes[n].product.name</td><td>string</td><td>Product name</td></tr>
 <tr><td>quotes[n].product.image_URL</td><td>string</td><td>Product image URL</td></tr>
 <tr><td>quotes[n].price</td><td>object</td><td>Estimate of trip fare</td></tr>
 <tr><td>quotes[n].price.estimate</td><td>string</td><td>Estimate of trip fare.</td></tr>
 <tr><td>quotes[n].price.low_estimate</td><td>float</td><td>Lower bound on trip fare</td></tr>
 <tr><td>quotes[n].price.high_estimate</td><td>float</td><td>Upper bound on trip fare</td></tr>
 <tr><td>quotes[n].price.currency_code</td><td>float</td><td>Currency code</td></tr>
 <tr><td>quotes[n].eta</td><td>string</td><td>Estimated pickup time (UTC)</td></tr>
 <tr><td>quotes[n].distance</td><td>float</td><td>Estimated trip distance (km)</td></tr>
 <tr><td>quotes[n].duration</td><td>float</td><td>Estimated trip duration (seconds)</td></tr>
</table>

#### Response body example

```json
{
    "state": "inProgress",
    "quotes": [
        {
            "network": {
                "id": "gettaxi@tripthru.com",
                "name": "GetTaxi"
            },
            "product": {
                "id": "1234",
                "name": "Taxi"
            },
            "price": {
                "estimate": "12.5",
                "low_estimate": "11.5",
                "high_estimate": "13.0",
                "currency_code": "USD"
            },
            "eta": "2015-01-26T14:36:03.337Z",
            "duration": "875",
            "distance": "5.5"
        }
    ]
}
```