## Resource Types

<table>
 <tr><th>Method</th><th>Resource path</th><th>Description</th></tr>
 <tr><td>get</td><td>GET /trip/quotes</td><td>Gets a list of quotes for trip.</td></tr>
</table>

## Details

### GET /trip/quotes

Gets a list of quotes (price, ETA, vehicle types, etc.)   This method is always called before dispatch.  It determines availability, price, and many other things.  Use in conjunction with max_quotes parameter, this method also serves to find "best" networks / fleets / drivers.   Within the max_quotes constraint, TripThru will return the max_quotes "best" quotes, given the request parameters.   Likewise, it up to the integrated partners do the same (within their network or fleet -- to the degree that they want to), when they receive a "Get Trip Quotes" request from TripThru.  Also note, that price, duration, and distance, can only be included in the response if the drop-off location has been given.

Note: for partners that fully support quoting, the quote_ID can serve as a sort of guarantee on the quote.

### Visibility

Can be called anonymously.

#### Parameters

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>access_token</td><td>string</td><td>Required OAuth2.0 access token</td></tr>
</table>

#### Request body

<table>

<tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
<tr><td>max_quotes</td><td>string</td><td>Max number of quotes</td></tr>
<tr><td>passenger_ID</td><td>string</td><td>passenger identifier (optional)</td></tr>
<tr><td>pickup_time</td><td>timestamp</td><td>GMT time of the pickup. </td></tr>
<tr><td>pickup_location</td><td>object</td><td>Pickup location object</td></tr>
<tr><td>pickup_location.lat</td><td>double</td><td>Pickup location latitude</td></tr>
<tr><td>pickup_location.lng</td><td>double</td><td>Pickup location longitude</td></tr>
<tr><td>dropoff_location</td><td>object</td><td>Dropoff location object (optional)</td></tr>
<tr><td>dropoff_location.lat</td><td>double</td><td>Dropoff location latitude (optional)</td></tr>
<tr><td>dropoff_location.lng</td><td>double</td><td>Dropoff location longitude (optional)</td></tr>
<tr><td>waypoints</td><td>list</td><td>List of waypoints in order they should be visited, first one with 0 index (optional)</td></tr>
<tr><td>waypoints[n]</td><td>object</td><td>Waypoint object; has same format as pickup_location and dropoff_location (optional)</td></tr>
<tr><td>payment_method</td><td>string</td><td>Can be "cash", "account" or "credit-card"</td></tr>
<tr><td>vehicle_type_ID</td><td>string</td><td>Vehicle type identifier (optional)</td></tr>
<tr><td>max_price</td><td>double</td><td>Max price (optional)</td></tr>
<tr><td>min_rating</td><td>int</td><td>Min rating (optional)</td></tr>
</tr>

</table>

#### Request body example

```json
{
    "passenger_ID": "51fbc4fea",
    "pickup_location": {
        "lat": 52.12588,
        "lng": 11.61150
    },
    "dropoff_location": {
        "lat": 52.5373399193,
        "lng": 13.378729824
    },
    "waypoints": [
        {
            "lat": 52.393385,
            "lng": 13.036222
        }
    ],
    "pickup_time": "2013-08-21T14:42:46Z",
    "payment_method": "cash",
    "vehicle_type_ID": "51fbd9d36e77c304c0fc4fea"
}
```

#### Response

If successful, this method returns a response body with the following structure.  Note that all fields may not be returned.  It is up to the caller to reject a quote if the desired fields are not provided.

<table>
 <tr><th>Property name</th><th>Value</th><th>Description</th></tr>
 <tr><td>result</td><td>"OK"</td><td></td></tr>
 <tr><td>result_code</td><td>200</td><td></td></tr>
`<tr><td>count</td><td>integer</td><td>The number of quotes in the list</td></tr>
 <tr><td>quotes</td><td>list</td><td>Quote objects list</td></tr>
 <tr><td>quotes[n]</td><td>object</td><td>Quote objects</td></tr>
 <tr><td>quotes[n].quote_ID</td><td>string</td><td>Quote unique identifier (optional)</td></tr>
 <tr><td>quotes[n].network_ID</td><td>string</td><td>Network unique identifier</td></tr>
 <tr><td>quotes[n].network_name</td><td>string</td><td>Network name</td></tr>
 <tr><td>quotes[n].fleet_ID</td><td>string</td><td>Fleet unique identifier (optional)</td></tr>
 <tr><td>quotes[n].fleet_name</td><td>string</td><td>Fleet name (optional)</td></tr>
 <tr><td>quotes[n].driver_ID</td><td>string</td><td>Driver unique identifier (optional)</td></tr>
 <tr><td>quotes[n].driver_name</td><td>string</td><td>Driver name (optional)</td></tr>
 <tr><td>quotes[n].rating</td><td>int</td><td>Netflix style rating matching passenger with fleet and/or driver (optional)</td></tr>
 <tr><td>quotes[n].vehicle_type_ID</td><td>string</td><td>Vehicle type identifier</td></tr>
 <tr><td>quotes[n].price</td><td>string</td><td>String containing formatted total price (optional)</td></tr>
 <tr><td>quotes[n].distance</td><td>object</td><td>Distance in km (optional)</td></tr>
 <tr><td>quotes[n].duration</td><td>int</td><td>Duration in seconds (optional)</td></tr>
 <tr><td>quotes[n].ETA</td><td>int</td><td>Estimated time of arrival in seconds (optional)</td></tr>
</table>

#### Response example

```json
{
    "quotes": [{
        "network_ID": "1aaa34",
        "network_name": "T Dispatch",
        "fleet_ID": "11lk34",
        "fleet_name": "Yellow Cab",
        "vehicle_type_ID": "3lkgrigkl",
        "duration": 6959,
        "distance": 158.588,
        "price": "£ 160.65",
        "ETA": 600
    }],
    "result_code": 200,
    "result": "OK"
}
```