## Resource Types

<table>
 <tr><th>Method</th><th>Resource path</th><th>Description</th></tr>
 <tr><td>post</td><td>POST /network/{id}</td><td>Set network's information.</td></tr>
</table>

## Details

### POST /network/{id}

This is how TripThru knows about a new network's information.  Since all networks support the "Get network info" API call, it is through that method that the network details are revealed.

If the chosen interface is RESTful the network needs to provide a callback url and TripThru will authenticate to this endpoint using the same access token the network uses to authenticate to TripThru.

#### Parameters

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>token</td><td>string</td><td>Required access token</td></tr>
</table>

#### Request body

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>id</td><td>string</td><td>Network id</td></tr>
 <tr><td>name</td><td>string</td><td>Network name</td></tr>
 <tr><td>callback_url</td><td>string</td><td>WebHook callback URL (only of for RESTful)</td></tr>
 <tr><td>products[n]</td><td>object</td><td>Product objects</td></tr>
 <tr><td>products[n].id</td><td>string</td><td>Product unique identifier</td></tr>
 <tr><td>products[n].name</td><td>string</td><td>Product display name</td></tr>
 <tr><td>products[n].image_url</td><td>string</td><td>URL of image</td></tr>
 <tr><td>products[n].capacity</td><td>integer</td><td>Max number of passengers that this product can handle</td></tr>
 <tr><td>products[n].accepts_prescheduled</td><td>boolean</td><td>Whether product accepts prescheduled trips</td> <tr><td>products[n].accepts_prescheduled</td><td>boolean</td><td>Whether product accepts prescheduled trips</td></tr>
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

#### Request body example

```json
{"name": "GrabTaxi", "callback_url": "http://api.grabtaxi.com/tripthru"}
```

#### Response

If successful, this method returns a response body with the following structure:

<table>
 <tr><th>Property name</th><th>Value</th><th>Description</th></tr>
 <tr><td>result</td><td>"OK"</td><td></td></tr>
 <tr><td>resultCode</td><td>100</td><td></td></tr>

</table>

#### Response example

```3json
{"result": "OK", "resultCode": 100}
```