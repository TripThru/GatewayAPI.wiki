## Resource Types

<table>
 <tr><th>Method</th><th>Resource path</th><th>Description</th></tr>
 <tr><td>get</td><td>GET /tripstatus/{tripId}</td><td>Get trip's current status.</td></tr>
</table>

## Details

### GET /tripstatus/{tripId}

Returns the current trip status, and driver status (including location tracking) of a given trip.  Note that not all networks will fully support tracking so the response fields are all optional.  They will be supplied by the network / fleet to the degree that the network / fleet supports tracking.

#### Parameters

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>token</td><td>string</td><td>Required access token</td></tr>
</table>

#### Request body

Do not supply a request body with this method.

#### Response

If successful, this method returns a response body with the following structure:

<table>
 <tr><th>Property name</th><th>Value</th><th>Description</th></tr>
 <tr><td>result</td><td>"OK"</td><td></td></tr>
 <tr><td>result_code</td><td>100</td><td></td></tr>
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

#### Response example

```json
{
	"result": "OK",
	"result_code": 200,
	"status": "en_route",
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