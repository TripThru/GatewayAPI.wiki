## Resource Types

<table>
 <tr><th>Method</th><th>Resource path</th><th>Description</th></tr>
 <tr><td>list</td><td>GET /drivers</td><td>Returns list of nearby drivers of networks you are partnered with.</td></tr>
</table>

## Details

### GET /drivers

Returns list of nearby drivers of networks you are partnered with.

#### Parameters

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>access_token</td><td>string</td><td>Required access token</td></tr>
</table>

#### Request parameters

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>limit</td><td>int</td><td>Limit number of drivers</td></tr>
 <tr><td>location</td><td>object</td><td>Search location</td></tr>
 <tr><td>location.lat</td><td>float</td><td>Search location's latitude</td></tr>
 <tr><td>location.lng</td><td>float</td><td>Search location's longitude</td></tr>
 <tr><td>radius</td><td>float</td><td>Optional. Search radius in km. Default value is 0.1<default_value>
 <tr><td>product_id</td><td>string</td><td>This filters drivers on product unique identifier</td></tr>
</tr>
</table>

#### Response

If successful, this method returns a response body with the following structure:

<table>
 <tr><th>Property name</th><th>Value</th><th>Description</th></tr>
 <tr><td>result</td><td>"OK"</td><td></td></tr>
 <tr><td>result_code</td><td>100</td><td></td></tr>
 <tr><td>count</td><td>int</td><td>Number of drivers returned</td></tr>
 <tr><td>drivers</td><td>list</td><td>Driver objects list</td></tr>
 <tr><td>drivers[n].lat</td><td>float</td><td>Latitude of driver's current location</td></tr>
 <tr><td>drivers[n].lng</td><td>float</td><td>Longitude of driver's current location</td></tr>
 <tr><td>drivers[n].eta</td><td>timestamp</td><td>Estimated pickup time (UTC)</td></tr>
 <tr><td>drivers[n].product</td><td>object</td><td>Product that this driver provides</td></tr>
 <tr><td>drivers[n].product.id</td><td>string</td><td>Product unique identifier</td></tr>
 <tr><td>drivers[n].product.name</td><td>string</td><td>Product display name</td></tr>
 <tr><td>drivers[n].product.image_URL</td><td>string</td><td>Product image URL</td></tr>
</table>

#### Response example

```json
{
    "count": 4,
    "drivers": [
        {
            "lat": "52.12724",
            "lng": "11.60905",
            "eta": "2015-01-26T14:36:03.337Z",
            "product": {
                "id": "1234",
                "name": "Taxi"
            },
        },
        {
            "lat": "52.12588",
            "lng": "11.61150",
            "eta": "2015-01-26T14:36:03.337Z",
            "product": {
                "id": "1234",
                "name": "Blackcar"
            },
        },
        {
            "lat": "52.12145",
            "lng": "11.61194",
            "eta": "2015-01-26T14:36:03.337Z",
            "product": {
                "id": "1234",
                "name": "Taxi"
            },
        },
        {
            "lat": "52.12961",
            "lng": "11.60787",
            "eta": "2015-01-26T14:36:03.337Z",
            "product": {
                "id": "1234",
                "name": "Taxi"
            },
        }
    ],
    "result": "OK",
    "result_code": 100
}
```