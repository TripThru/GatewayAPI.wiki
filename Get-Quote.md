## Resource Types

<table>
 <tr><th>Method</th><th>Resource path</th><th>Description</th></tr>
 <tr><td>get</td><td>GET /quote</td><td>Get a quote's current state.</td></tr>
</table>

## Details

### GET /quote

After receiving a POST /quote, you can call GET /quote to receive the current quote state with whatever information is available.

#### Parameters

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>token</td><td>string</td><td>Required access token</td></tr>
</table>

#### Request body

<table>
 <tr><th>Property name</th><th>Value</th><th>Description</th></tr>
<tr><td>passenger</td><td>string</td><td>passenger (optional)</td></tr>
<tr><td>passenger.id</td><td>string</td><td>passenger identifier (optional)</td></tr>
<tr><td>passenger.name</td><td>string</td><td>passenger name (optional)</td></tr>
<tr><td>pickupTime</td><td>timestamp</td><td>GMT time of the pickup. </td></tr>
<tr><td>pickupLocation</td><td>object</td><td>Pickup location object</td></tr>
<tr><td>pickupLocation.lat</td><td>double</td><td>Pickup location latitude</td></tr>
<tr><td>pickupLocation.lng</td><td>double</td><td>Pickup location longitude</td></tr>
<tr><td>dropoffLocation</td><td>object</td><td>Dropoff location object (optional)</td></tr>
<tr><td>dropoffLocation.lat</td><td>double</td><td>Dropoff location latitude (optional)</td></tr>
<tr><td>dropoffLocation.lng</td><td>double</td><td>Dropoff location longitude (optional)</td></tr>
<tr><td>paymentMethod</td><td>string</td><td>Can be "cash", "account" or "credit-card"</td></tr>
<tr><td>vehicleType</td><td>string</td><td>Vehicle type identifier (optional)</td></tr>
<tr><td>maxPrice</td><td>double</td><td>Max price (optional)</td></tr>
</tr>

</table>

#### Request body example

```json
{
    "passenger": {
       "id": "51fbc4fea"
    },
    "pickupLocation": {
        "lat": 52.12588,
        "lng": 11.61150
    },
    "dropoffLocation": {
        "lat": 52.5373399193,
        "lng": 13.378729824
    },
    "pickupTime": "2013-08-21T14:42:46Z",
    "paymentMethod": "cash",
    "vehicleType": "51fbd9d36e77c304c0fc4fea"
}
```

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