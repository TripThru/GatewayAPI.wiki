## Resource Types

<table>
 <tr><th>Method</th><th>Resource path</th><th>Description</th></tr>
 <tr><td>get</td><td>GET /quote</td><td>Get a quote's current state.</td></tr>
</table>

## Details

### GET /quote

Requests a list of quotes (price, ETA, products, etc.) This method may be called before dispatching. It determines availability, price, and many other things. 

#### Parameters

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>token</td><td>string</td><td>Required access token</td></tr>
</table>

#### Request body

<table>
 <tr><th>Property name</th><th>Value</th><th>Description</th></tr>
<tr><td>customer_id</td><td>string</td><td>Optional.  Customer ID for (Customer experience optimization)</td></tr>
<tr><td>pickup_time</td><td>timestamp</td><td>GMT time of the pickup. </td></tr>
<tr><td>pickup_location</td><td>object</td><td>Pickup location object</td></tr>
<tr><td>pickup_location.lat</td><td>double</td><td>Pickup location latitude</td></tr>
<tr><td>pickup_location.lng</td><td>double</td><td>Pickup location longitude</td></tr>
<tr><td>dropoff_location</td><td>object</td><td>Dropoff location object (optional)</td></tr>
<tr><td>dropoff_location.lat</td><td>double</td><td>Dropoff location latitude (optional)</td></tr>
<tr><td>dropoff_location.lng</td><td>double</td><td>Dropoff location longitude (optional)</td></tr>
<tr><td>payment_method_id</td><td>string</td><td>Can be "account", "cash" or "credit-card"</td></tr>
<tr><td>product_id</td><td>string</td><td>Optional. Product unique identifier filter</td></tr>
<tr><td>passengers</td><td>integer</td><td>Number of passengers</td></tr>
<tr><td>luggage</td><td>integer</td><td>Amount of luggage</td></tr></td></tr>
</tr>

</table>

#### Request body example

```json
{
    "passenger": {
       "id": "51fbc4fea"
    },
    "pickup_location": {
        "lat": 52.12588,
        "lng": 11.61150
    },
    "dropoff_location": {
        "lat": 52.5373399193,
        "lng": 13.378729824
    },
    "pickup_time": "2013-08-21T14:42:46Z",
    "payment_method_code": "account",
    "product_id": "taxi",
    "passengers": "2",
    "luggage": "3"
}
```

#### Response

If successful, this method returns a response body with the following structure.  Note that all fields may not be returned.

<table>
 <tr><th>Property name</th><th>Value</th><th>Description</th></tr>
 <tr><td>result</td><td>"OK"</td><td></td></tr>
 <tr><td>result_code</td><td>100</td><td></td></tr>
 <tr><td>quote_id</td><td>string</td><td>Quote unique identifier</td></tr>
 <tr><td>quotes</td><td>list</td><td>Quote objects list</td></tr>
 <tr><td>quotes[n]</td><td>object</td><td>Quote objects</td></tr>
 <tr><td>quotes[n].quote_id</td><td>string</td><td>Quote unique identifier</td></tr>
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
 <tr><td>quotes[n].eta</td><td>timestamp</td><td>Estimated pickup time (UTC)</td></tr>
 <tr><td>quotes[n].distance</td><td>float</td><td>Estimated trip distance (km)</td></tr>
 <tr><td>quotes[n].duration</td><td>float</td><td>Estimated trip duration (seconds)</td></tr>
</table>

#### Response body example

```json
{
    "quotes": [
        {
            "quote_id": "1234",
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
    ],
    "result": "OK",
    "result_code": 100
}
```