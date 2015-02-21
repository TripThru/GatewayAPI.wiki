## Resource Types

<table>
 <tr><th>Method</th><th>Resource path</th><th>Description</th></tr>
 <tr><td>put</td><td>PUT /quote/{quoteId}</td><td>Response to an asynchronous POST /quote request.</td></tr>
</table>

## Details

### PUT /quote/{quoteId}

After receiving a POST /quote, a PUT /quote must follow once the quote information is ready.

#### Parameters

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>token</td><td>string</td><td>Required access token</td></tr>
</table>

#### Request body

<table>
 <tr><th>Property name</th><th>Value</th><th>Description</th></tr>
 <tr><td>count</td><td>integer</td><td>The number of quotes in the list</td></tr>
 <tr><td>quotes</td><td>list</td><td>Quote objects list</td></tr>
 <tr><td>quotes[n]</td><td>object</td><td>Quote objects</td></tr>
 <tr><td>quotes[n].quoteId</td><td>string</td><td>Quote unique identifier</td></tr>
 <tr><td>quotes[n].network</td><td>object</td><td>Network</td></tr>
 <tr><td>quotes[n].network.id</td><td>string</td><td>Network unique identifier</td></tr>
 <tr><td>quotes[n].network.name</td><td>string</td><td>Network name</td></tr>
 <tr><td>quotes[n].network</td><td>object</td><td>Fleet</td></tr>
 <tr><td>quotes[n].fleet.id</td><td>string</td><td>Fleet unique identifier</td></tr>
 <tr><td>quotes[n].fleet.name</td><td>string</td><td>Fleet name</td></tr>
 <tr><td>quotes[n].eta</td><td>timestamp</td><td>ETA</td></tr>
 <tr><td>quotes[n].fare</td><td>float</td><td>Fare amount</td></tr>
 <tr><td>vehicleType</td><td>string</td><td>Vehicle type identifier</td></tr>
</table>

#### Request body example

```json
{
    "quotes": [
        {
            "network": {
                "id": "gettaxi@tripthru.com",
                "name": "GetTaxi"
            },
            "fleet": {
                "id": "GetTaxiJerusalem",
                "name": "GetTaxi Jerusalem"
            },
            "vehicleType": "sedan",
            "eta": "2015-01-26T14:36:03.337Z",
            "fare": "5.56"
        }
    ]
}
```

#### Response

If successful, this method returns a response body with the following structure.  Note that all fields may not be returned.

<table>
 <tr><th>Property name</th><th>Value</th><th>Description</th></tr>
 <tr><td>result</td><td>"OK"</td><td></td></tr>
 <tr><td>resultCode</td><td>100</td><td></td></tr>
</table>