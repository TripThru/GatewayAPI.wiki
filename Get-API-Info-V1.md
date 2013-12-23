## Resource Types

<table>
 <tr><th>Method</th><th>Resource path</th><th>Description</th></tr>
 <tr><td>get</td><td>GET /api-info</td><td>API basic info</td></tr>
</table>

## Details

### GET /api-info

Returns basic information about the current API session.

#### Parameters

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>access_token</td><td>string</td><td>Required OAuth2.0 access token</td></tr>
</table>


#### Request body

Do not supply a request body with this method.

#### Response

If successful, this method returns a response body with the following structure:

<table>
 <tr><th>Property name</th><th>Value</th><th>Description</th></tr>
 <tr><td>result</td><td>"OK"</td><td></td></tr>
 <tr><td>result_code</td><td>200</td><td></td></tr>
 <tr><td>api</td><td>string</td><td>API name</td></tr>
 <tr><td>application</td><td>object</td><td>Application object</td></tr>
 <tr><td>application.client_id</td><td>string</td><td>Client ID</td></tr>
 <tr><td>application.name</td><td>string</td><td>Client name</td></tr>
 <tr><td>application.email</td><td>string</td><td>Client email</td></tr>
 <tr><td>fleet</td><td>object</td><td>Fleet object</td></tr>
 <tr><td>fleet.ID</td><td>string</td><td>Current trip's fleet identifier</td></tr>
 <tr><td>fleet.name</td><td>string</td><td>Current trip's fleet name</td></tr>
 <tr><td>webhook_callback</td><td>string</td><td>URL for WebHook callback</td></tr>
</tr>
</table>

#### Response example

```json
{ "api" : "gateway",
  "application" : {
      "client_id" : "w3byMjz",
      "email" : "support@newyork_limo.com",
      "name" : "Limo Sys dispatch system"
    },
  "fleet" : {
      "ID" : "dke1234",
      "name" : "New York Limo"
    },
  "session" : {
      "access_token" : "50dfb3d2cf8500001f",
      "creation" : "2013-11-20 07:24:02",
      "expires_in" : 1189769
    },
  "webhook_callback": "http://api.tdispatch.com/tripthru"
  "result" : "OK",
  "result_code" : 200,
  "version" : "V1"
}
```