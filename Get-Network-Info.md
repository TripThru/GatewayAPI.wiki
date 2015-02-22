## Resource Types

<table>
 <tr><th>Method</th><th>Resource path</th><th>Description</th></tr>
 <tr><td>get</td><td>GET /network/{id}</td><td>Get a network's information</td></tr>
</table>

## Details

### GET /network/{id}

This method is used by TripThru to get update the required information of a network.

#### Parameters  

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>token</td><td>string</td><td>Required access token</td></tr>
</table>

#### Response

If successful, this method returns a response body with the following structure:

<table>
 <tr><th>Property name</th><th>Value</th><th>Description</th></tr>
 <tr><td>result</td><td>"OK"</td><td></td></tr>
 <tr><td>resultCode</td><td>100</td><td></td></tr>
 <tr><td>products</td><td>list</td><td>Product objects list</td></tr>
 <tr><td>products[n]</td><td>object</td><td>Product object</td></tr>
 <tr><td>products[n].id</td><td>string</td><td>Product unique identifier</td></tr>
 <tr><td>products[n].name</td><td>string</td><td>Product display name</td></tr>
 <tr><td>products[n].imageURL</td><td>string</td><td>Product image URL</td></tr>
 <tr><td>products[n].accepts_prescheduled</td><td>boolean</td><td>Whether product accepts prescheduled trips</td></tr>
 <tr><td>products[n].accepts_ondemand</td><td>boolean</td><td>Whether product accepts on-demand trips</td></tr>
 <tr><td>products[n].accepts_cash_payment</td><td>boolean</td><td>Whether product accepts cash payment</td></tr>
 <tr><td>products[n].accepts_account_payment</td><td>boolean</td><td>Whether product accepts account payment</td></tr>
 <tr><td>products[n].accepts_creditcard_payment</td><td>boolean</td><td>Whether product accepts creditcard payment</td></tr>
 <tr><td>products[n].coverage</td><td>list</td><td>Zone objects list</td></tr>
 <tr><td>products[n].coverage[n].center</td><td>object</td><td>Zone location object</td></tr>
 <tr><td>products[n].coverage[n].center.lat</td><td>double</td><td>Coverage latitude</td></tr>
 <tr><td>products[n].coverage[n].center.lng</td><td>double</td><td>Coverage longitude</td></tr>
 <tr><td>products[n].coverage[n].radius</td><td>double</td><td>Coverage radius in km</td></tr>
</table>

#### Response example

```json
{
    "network": {
        "id": "azzdflkd",
        "name": "Mobile Knowledge"
    },
    "fleets": [{
        "id": "11lk34",
        "name": "Yellow Cab",
        "zone": [{
          "location": {
              "lat": 52.12588,
              "lng": 11.61150
          },
          "radius": 200.0 }],
        "vehicle_types": ["compact", "sedan"]
    }, {
        "id": "11lk34",
        "name": "Luxor Cab",
        "zone": [{
          "location": {
               "lat": 22.12588,
              "lng": 11.61150
          },
          "radius": 100.0 }],
        "vehicle_types": ["compact", "sedan"]
    }],
    "resultCode": 100,
    "result": "OK"
}
```