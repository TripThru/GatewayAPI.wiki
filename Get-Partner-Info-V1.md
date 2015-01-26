## Resource Types

<table>
 <tr><th>Method</th><th>Resource path</th><th>Description</th></tr>
 <tr><td>get</td><td>GET /network</td><td>Get a network's information</td></tr>
</table>

## Details

### GET /network

Returns all fleet that are partnered with TripThru.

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
 <tr><td>resultCode</td><td>200</td><td></td></tr>
 <tr><td>fleets</td><td>list</td><td>Fleet objects list</td></tr>
 <tr><td>fleets[n]</td><td>object</td><td>Fleet objects</td></tr>
 <tr><td>fleets[n].partner_ID</td><td>string</td><td>Partner unique identifier (assigned by TripThru)</td></tr>
 <tr><td>fleets[n].partner_name</td><td>string</td><td>Partner name</td></tr>
 <tr><td>fleets[n].fleet_ID</td><td>string</td><td>Fleet unique identifier</td></tr>
 <tr><td>fleets[n].fleet_name</td><td>string</td><td>Fleet name</td></tr>
 <tr><td>fleets[n].zone</td><td>list</td><td>Zone objects list</td></tr>
 <tr><td>fleets[n].zone[n].center</td><td>object</td><td>Zone location object</td></tr>
 <tr><td>fleets[n].zone[n].center.lat</td><td>double</td><td>Coverage latitude</td></tr>
 <tr><td>fleets[n].zone[n].center.lng</td><td>double</td><td>Coverage longitude</td></tr>
 <tr><td>fleets[n].zone[n].radius</td><td>double</td><td>Coverage radius in km</td></tr>
 <tr><td>fleets[n].vehicle_types</td><td>list</td><td>Vehicle type objects list</td></tr>
</table>

#### Response example

```json
{
    "fleets": [{
        "partner_ID": "abkdiekd",
        "partner_name": "T Dispatch",
        "fleet_ID": "11lk34",
        "fleet_name": "Yellow Cab",
        "zone": [{
          "location"; {
              "lat": 52.12588,
              "lng": 11.61150
          },
          "radius": 200.0 }],
        "vehicle_types": ["compact", "sedan"]
    }, {
        "partner_ID": "azzdflkd",
        "partner_name": "Mobile Knowledge",
        "fleet_ID": "11lk34",
        "fleet_name": "Luxor Cab",
        "zone": [{
          "location": {
               "lat": 22.12588,
              "lng": 11.61150
          },
          "radius": 100.0 }],
        "vehicle_types": ["compact", "sedan"]
    }],
    "result_code": 200,
    "result": "OK"
}
```