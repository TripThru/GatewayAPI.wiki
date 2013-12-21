## Resource Types

<table>
 <tr><th>Method</th><th>Resource path</th><th>Description</th></tr>
 <tr><td>list</td><td>GET /vehicletypes</td><td>Returns list of available office's vehicle types. Can be called anonymously</td></tr>
</table>

## Details

### GET /vehicletypes

Returns list of available office's vehicle types. Can be called anonymously

#### Parameters

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>access_token</td><td>string</td><td>Required OAuth2.0 access token</td></tr>
 <tr><td>location</td><td>object</td><td>Location object</td></tr>
 <tr><td>location.lat</td><td>double</td><td>Location latitude</td></tr>
 <tr><td>location.lng</td><td>double</td><td>Location longitude</td></tr>
</table>

#### Request body

Do not supply a request body with this method.

#### Response

If successful, this method returns a response body with the following structure:

<table>
 <tr><th>Property name</th><th>Value</th><th>Description</th></tr>
 <tr><td>status</td><td>"OK"</td><td></td></tr>
 <tr><td>status_code</td><td>200</td><td></td></tr>
 <tr><td>vehicle_types</td><td>list</td><td>Vehicle type objects list</td></tr>
 <tr><td>vehicle_types[n]</td><td>object</td><td>Vehicle type object</td></tr>
 <tr><td>vehicle_types[n].pk</td><td>string</td><td>Vehicle type unique ID</td>
 <tr><td>vehicle_types[n].name</td><td>string</td><td>Name of vehicle type</td></tr>
 <tr><td>vehicle_types[n].maximum_passengers</td><td>integer</td><td>Maximum amount of passengers supported</td></tr>
 <tr><td>vehicle_types[n].maximum_luggage</td><td>integer</td><td>Maximum amount of luggage supported</td></tr>
</table>

#### Response example

```json
{
    "status": "OK",
    "status_code": 200,
    "vehicle_types": [
        {
            "pk": "5086b3086e77c3590400e935",
            "name": "Coach",
            "maximum_passengers": 40,
            "maximum_luggage": 100
        },
        {
            "pk": "5087c88e6e77c3323f0008db",
            "name": "Compact",
            "maximum_passengers": 4,
            "maximum_luggage": 2
        },
        {
            "pk": "509bf6b56e77c352e10003f7",
            "name": "Convertible",
            "maximum_passengers": 4,
            "maximum_luggage": 4
        },
        {
            "pk": "5093aff36e77c305510003a5",
            "name": "Coupe",
            "maximum_passengers": 2,
            "maximum_luggage": 2
        }
    ]
}