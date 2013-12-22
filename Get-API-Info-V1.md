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
Response example

It always returns a JSON object like below:

```json
{ "api" : "gateway",
  "application" : {
      "client_id" : "w3bW7HyMjz",
      "email" : "support@newyork_limo.com",
      "name" : "Limo Sys dispatch system"
    },
  "fleet" : {
      "ID" : "dke1234",
      "name" : "New York Limo"
    },
  "session" : {
      "access_token" : "50dfb3d2c6c1215f8500001f",
      "creation" : "2012-12-30 03:24:02",
      "expires_in" : 1189769
    },
  "status" : "OK",
  "status_code" : 200,
  "version" : "V1"
}
```