## Resource Types

<table>
 <tr><th>Method</th><th>Resource path</th><th>Description</th></tr>
 <tr><td>get</td><td>POST /fleets</td><td>Gets a list of all fleets and their coverage area</td></tr>
</table>

## Details

### POST /fleets

Gets a list of all fleets.

### Visibility

Can be called anonymously.

#### Parameters  

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>access_token</td><td>string</td><td>Required OAuth2.0 access token</td></tr>
</table>

#### Response

If successful, this method returns a response body with the following structure:

<table>
 <tr><th>Property name</th><th>Value</th><th>Description</th></tr>
`<tr><td>count</td><td>integer</td><td>The number of fleets in the list</td></tr>
 <tr><td>fleets</td><td>list</td><td>Quote objects list</td></tr>
 <tr><td>fleets[n]</td><td>object</td><td>Quote objects</td></tr>
 <tr><td>fleets[n].fleet_ID</td><td>string</td><td>Fleet unique identifier</td></tr>
 <tr><td>fleets[n].fleet_name</td><td>string</td><td>Fleet name</td></tr>
 <tr><td>fleets[n].vehicle_type_ID</td><td>string</td><td>Vehicle type identifier</td></tr>
</table>

#### Response example

```json
{
    "quotes": [{
        "fleet_ID": "11lk34",
        "fleet_name": "Yellow Cab",
        "vehicle_type_ID": "3lkgrigkl",
        "duration": 6959,
        "distance": 158.588,
        "price": "£ 160.65",
        "ETA": 600
    }]
    "status_code": 200,
    "status": "OK"
}
```