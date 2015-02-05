## Resource Types

<table>
 <tr><th>Method</th><th>Resource path</th><th>Description</th></tr>
 <tr><td>post</td><td>POST /trip/{tripId}</td><td>Request dispatch.</td></tr>
</table>

## Details

### POST /trip/{id}

Dispatches a trip to a fleet.  This method can be used in conjunction with "Get Trip Quotes", or without it.

#### Parameters

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>token</td><td>string</td><td>Required access token</td></tr>
</table>

#### Request body

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>passenger</td><td>string</td><td>Passenger (optional)</td></tr>
 <tr><td>passenger.id</td><td>string</td><td>Passenger's unique identifier</td></tr>
 <tr><td>passenger.name</td><td>string</td><td>Passenger's name</td></tr>
 <tr><td>quoteId</td><td>string</td><td>quoteId (optional)</td></tr>
 <tr><td>networkId</td><td>string</td><td>networkId to dispatch to a specific network (optional)</td></tr>
 <tr><td>fleetId</td><td>string</td><td>fleetId to dispatch to a specific fleet (optional)</td></tr>
 <tr><td>driverId</td><td>string</td><td>driverId to dispatch to a specific driver (optional)</td></tr>
 <tr><td>pickupTime</td><td>timestamp</td><td>Pickup time</td></tr>
<tr><td>pickupLocation</td><td>object</td><td>Pickup location object</td></tr>
<tr><td>pickupLocation.lat</td><td>double</td><td>Pickup location latitude</td></tr>
<tr><td>pickupLocation.lng</td><td>double</td><td>Pickup location longitude</td></tr>
<tr><td>dropoffLocation</td><td>object</td><td>Dropoff location object</td></tr>
<tr><td>dropoffLocation.lat</td><td>double</td><td>Dropoff location latitude</td></tr>
<tr><td>dropoffLocation.lng</td><td>double</td><td>Dropoff location longitude</td></tr>
<tr><td>paymentMethod</td><td>string</td><td>Can be "cash", "account" or "credit-card"</td></tr>
<tr><td>vehicleType</td><td>string</td><td>Vehicle type identifier</td></tr>
 <tr><td>luggage</td><td>integer</td><td>Amount of luggage going to be in the car</td></tr></td></tr>
</table>

#### Request body example

```json
{
    "passenger": {
        "id": "Martin Kim",
        "name": "Martin Kim"
    },
    "pickupLocation": {
        "lat": 25.037749,
        "lng": 121.536265
    },
    "pickupTime": "2015-01-26T14:22:50.018Z",
    "dropoffLocation": {
        "lat": 25.037234,
        "lng": 121.532006
    },
    "vehicleType": "sedan",
    "paymentMethod": "cash"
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