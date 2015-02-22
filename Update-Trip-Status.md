## Resource Types

<table>
 <tr><th>Method</th><th>Resource path</th><th>Description</th></tr>
 <tr><td>put</td><td>PUT /tripstatus/{tripId}</td><td>Updates the trip status information.</td></tr>
</table>

## Details

### PUT /tripstatus/{tripId}

Updates the trip status information, including driver's tracking information.

#### Parameters

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>token</td><td>string</td><td>Required access token</td></tr>
</table>

#### Request body

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>status</td><td>string</td><td>
<ul>
 <li>new</li>
 <li>accepted</li>
 <li>en_route</li>
 <li>picked_up</li>
 <li>dropped_off</li>
 <li>no_show</li>
 <li>completed</li>
 <li>cancelled</li>
 <li>rejected</li>
</ul>
</td>
<tr><td>eta</td><td>timestamp</td><td>ETA of driver to pickup</td>
<tr><td>product</td><td>object</td><td>Optional.</td></tr>
<tr><td>product.id</td><td>string</td><td>Product unique identifier</td></tr>
<tr><td>product.name</td><td>string</td><td>Product display name</td></tr>
<tr><td>product.image_url</td><td>string</td><td>Optional. Product image URL</td></tr>
<tr><td>driver</td><td>object</td><td>Driver object (if available)</td>
<tr><td>driver.id</td><td>object</td><td>Optional.  Driver unique identifier (for driver and customer experience optimization)</td>
<tr><td>driver.name</td><td>string</td><td>First name (recommended)</td>
<tr><td>driver.local_id</td><td>string</td><td>Locale of driver</td>
<tr><td>driver.native_language_id</td><td>string</td><td>Optional.  Native language of driver</td>
<tr><td>driver.location</td><td>object</td><td>Driver current location</td>
<tr><td>driver.location.lat</td><td>object</td><td>Driver current location's latitude</td>
<tr><td>driver.location.lng</td><td>object</td><td>Driver current location's longitude</td>
<tr><td>driver.location.description</td><td>object</td><td>Optional.  Textualization or description of current location</td>
</table>

#### Request body example

```json
{
 "status": "enroute",
 "eta": "2015-01-26T14:07:41.363Z",
 "driver": {
        "id": "45399",
        "name": "Johnny",
        "local_id": "en_US",
        "location": {
            "lat": 37.979,
            "lng": 23.73153
        }
 }
}
```

#### Response

If successful, this method returns a response body with the following structure:

<table>
 <tr><th>Property name</th><th>Value</th><th>Description</th></tr>
 <tr><td>result</td><td>"OK"</td><td></td></tr>
 <tr><td>resultCode</td><td>200</td><td></td></tr>
</table>

#### Response example

```json
{
 "result": "OK", 
 "resultCode": 200
}
```