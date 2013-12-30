## Resource Types

<table>
 <tr><th>Method</th><th>Resource path</th><th>Description</th></tr>
 <tr><td>get</td><td>GET /PartnerInfo</td><td>Gets a list of all networks / fleets that TripThru is partnered with, and their coverage areas</td></tr>
</table>

## Details

### GET /PartnerInfo

Gets a list of all fleets that meet the filter criteria. If there is no filter defined, then it returns all fleet that are partnered with TripThru.   TripThru will use this method to populate its coverage map.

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
<tr><td>coverage</td><td>object</td><td>Filter -- coverage object (optional)</td></tr>
<tr><td>coverage.lat</td><td>double</td><td>Coverage center latitude (optional)</td></tr>
<tr><td>coverage.lng</td><td>double</td><td>Coverage center longitude (optional)</td></tr>
<tr><td>coverage.radius</td><td>double</td><td>Coverage radius in km (optional)</td></tr>
<tr><td>vehicle_type_ID</td><td>string</td><td>Filter -- Vehicle type identifier (optional)</td></tr>
</tr>

</table>

#### Request body example

```json
{
    "coverage": {
        "lat": 52.12588,
        "lng": 11.61150,
        "radius": 200.0
    },
    "vehicle_type_ID": "51fbd9d36e77c304c0fc4fea"
}
```

#### Response

If successful, this method returns a response body with the following structure:

<table>
 <tr><th>Property name</th><th>Value</th><th>Description</th></tr>
 <tr><td>result</td><td>"OK"</td><td></td></tr>
 <tr><td>result_code</td><td>200</td><td></td></tr>
`<tr><td>count</td><td>integer</td><td>The number of fleets in the list</td></tr>
 <tr><td>fleets</td><td>list</td><td>Fleet objects list</td></tr>
 <tr><td>fleets[n]</td><td>object</td><td>Fleet objects</td></tr>
 <tr><td>fleets[n].partner_ID</td><td>string</td><td>Partner unique identifier (assigned by TripThru)</td></tr>
 <tr><td>fleets[n].partner_name</td><td>string</td><td>Partner name</td></tr>
 <tr><td>fleets[n].fleet_ID</td><td>string</td><td>Fleet unique identifier</td></tr>
 <tr><td>fleets[n].fleet_name</td><td>string</td><td>Fleet name</td></tr>
`<tr><td>fleets[n].coverage_count</td><td>integer</td><td>Number of coverage areas for this fleet</td></tr>
 <tr><td>fleets[n].coverage</td><td>list</td><td>Overage objects list</td></tr>
 <tr><td>fleets[n].coverage[n]</td><td>object</td><td>Coverage objects</td></tr>
 <tr><td>fleets[n].coverage[n].lat</td><td>double</td><td>Coverage latitude</td></tr>
 <tr><td>fleets[n].coverage[n].lng</td><td>double</td><td>Coverage longitude</td></tr>
 <tr><td>fleets[n].coverage[n].radius</td><td>double</td><td>Coverage radius in km (optional)</td></tr>
`<tr><td>fleets[n].vehicle_type_count</td><td>integer</td><td>Number of vehicle types for this fleet</td></tr>
 <tr><td>fleets[n].vehicle_types</td><td>list</td><td>Vehicle type objects list</td></tr>
 <tr><td>fleets[n].vehicle_types[n]</td><td>object</td><td>vehicle_types objects</td></tr>
 <tr><td>fleets[n].vehicle_type_ID[n]</td><td>string</td><td>Vehicle type identifier</td></tr>
</table>

#### Response example

```json
{
    "fleets": [{
        "partner_ID": "abkdiekd",
        "partner_name": "T Dispatch",
        "fleet_ID": "11lk34",
        "fleet_name": "Yellow Cab",
        "coverage": [{
          "lat": 52.12588,
          "lng": 11.61150,
          "radius": 200.0 }],
        "vehicle_types": ["compact", "sedan"]
    }, {
        "partner_ID": "azzdflkd",
        "partner_name": "Mobile Knowledge",
        "fleet_ID": "11lk34",
        "fleet_name": "Luxor Cab",
        "coverage": [{
          "lat": 22.12588,
          "lng": 11.61150,
          "radius": 100.0 }],
        "vehicle_types": ["compact", "sedan"]
    }],
    "result_code": 200,
    "result": "OK"
}
```