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
 <tr><td>customer</td><td>string</td><td>Customer object</td></tr>
 <tr><td>customer.id</td><td>string</td><td>Optional.  Unique identifier (to be used of experience optimization</td></tr>
 <tr><td>customer.name</td><td>string</td><td>First name only (recommended)</td></tr>
 <tr><td>customer.local_id</td><td>string</td><td>Language / local of customer (Java local ID)</td></tr>
 <tr><td>customer.phone_number</td><td>string</td><td>Virtual (recommended)</td></tr>
 <tr><td>passengers</td><td>integer</td><td>Number of passengers</td></tr>
 <tr><td>luggage</td><td>integer</td><td>Amount of luggage</td></tr></td></tr>
 <tr><td>quote_id</td><td>string</td><td>Optional. Unique identifier of quote</td></tr>
 <tr><td>network_id</td><td>string</td><td>Optional. Unique identifier of servicing network.</td></tr>
 <tr><td>product_id</td><td>string</td><td>Optional. Unique identifier of product.</td></tr>
 <tr><td>pickup_time</td><td>timestamp</td>timestamp<td>Pickup time (UTC)</td></tr>
 <tr><td>pickup_location</td><td>object</td><td>Pickup location object</td></tr>
 <tr><td>pickup_location.lat</td><td>double</td><td>Pickup location latitude</td></tr>
 <tr><td>pickup_location.lng</td><td>double</td><td>Pickup location longitude</td></tr>
 <tr><td>pickup_location.description</td><td>string</td><td>Description of pickup location.  This could just be the textual address.</td></tr>
 <tr><td>dropoff_location</td><td>object</td><td>Optional. Dropoff location object</td></tr>
 <tr><td>dropoff_location.lat</td><td>double</td><td>Dropoff location latitude</td></tr>
 <tr><td>dropoff_location.lng</td><td>double</td><td>Dropoff location longitude</td></tr>
 <tr><td>dropoff_location.description</td><td>string</td><td>Optional. Description of pickup location.  This could just be the textual address.</td></tr>
 <tr><td>payment_method_code</td><td>string</td><td>Can be "account", "cash",  or "credit-card"</td></tr>
 <tr><td>tip</td><td>object</td><td>Optional.  Guaranteed Tip</td></tr>
 <tr><td>tip.amount</td><td>float</td><td>Tip amount</td></tr>
 <tr><td>tip.currency_code</td><td>string</td><td>Currency code</td></tr>
</table>

#### Request body example

```json
{
    "customer": {
        "name": "Joe",
        "local_id": "en_US",
        "phone_number": "233-553-2343"
    },
    "pickup_location": {
        "lat": 25.037749,
        "lng": 121.536265,
        "description": "will be waiting at main entrance."
    },
    "pickup_time": "2015-01-26T14:22:50.018Z",
    "dropoff_location": {
        "lat": 25.037234,
        "lng": 121.532006
    },
    "product_id": "taxi",
    "passengers": "2",
    "luggage": "3",
    "payment_method_code": "account"
}
```

#### Response

If successful, this method returns a response body with the following structure:

<table>
 <tr><th>Property name</th><th>Value</th><th>Description</th></tr>
 <tr><td>result</td><td>"OK"</td><td></td></tr>
 <tr><td>result_code</td><td>100</td><td></td></tr>
</table>
#### Response example

```json
{
 "result": "OK",
 "result_code": 201
}
```