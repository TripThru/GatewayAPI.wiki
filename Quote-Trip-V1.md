## Resource Types

<table>
 <tr><th>Method</th><th>Resource path</th><th>Description</th></tr>
 <tr><td>get</td><td>POST /quote</td><td>Gets a list of quotes for trip.</td></tr>
</table>

## Details

### GET /quote

Gets a list of quotes (price, ETA, vehicle types, etc.)   This method may be called before dispatching.  It determines availability, price, and many other things.  Use in conjunction with max_quotes parameter, this method also serves to find "best" networks / fleets / drivers. Likewise, it up to the integrated partners do the same (within their network or fleet -- to the degree that they want to), when they receive a "Get Trip Quotes" request from TripThru.  Also note, that price, duration, and distance, can only be included in the response if the drop-off location has been given.

Note: for partners that fully support quoting, the quoteId can serve as a sort of guarantee on the quote.

#### Parameters

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>token</td><td>string</td><td>Required access token</td></tr>
</table>

#### Request body

<table>

<tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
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
<tr><td>minRating</td><td>int</td><td>Min rating (optional)</td></tr>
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

If successful, this method returns a response body with the following structure.  Note that all fields may not be returned.  It is up to the caller to reject a quote if the desired fields are not provided.

<table>
 <tr><th>Property name</th><th>Value</th><th>Description</th></tr>
 <tr><td>result</td><td>"OK"</td><td></td></tr>
 <tr><td>resultCode</td><td>200</td><td></td></tr>
 <tr><td>count</td><td>integer</td><td>The number of quotes in the list</td></tr>
 <tr><td>quotes</td><td>list</td><td>Quote objects list</td></tr>
 <tr><td>quotes[n]</td><td>object</td><td>Quote objects</td></tr>
 <tr><td>quotes[n].quoteId</td><td>string</td><td>Quote unique identifier (optional)</td></tr>
 <tr><td>quotes[n].network</td><td>object</td><td>Network</td></tr>
 <tr><td>quotes[n].network.id</td><td>string</td><td>Network unique identifier</td></tr>
 <tr><td>quotes[n].network.name</td><td>string</td><td>Network name</td></tr>
 <tr><td>quotes[n].network</td><td>object</td><td>Fleet</td></tr>
 <tr><td>quotes[n].fleet.id</td><td>string</td><td>Fleet unique identifier</td></tr>
 <tr><td>quotes[n].fleet.name</td><td>string</td><td>Fleet name</td></tr>
</table>