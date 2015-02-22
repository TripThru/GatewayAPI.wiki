# OAuth2.0 Authorization

The OAuth2.0 implementation is based on Google implementation, which documentation can be seen in [1], so, this document follows the same structure in that page and further details can be collected there as well.

### 1. Register Application

An application must be manually registered in our system by our support team.

### 2. Obtain the API Key

This will be supplied in your account settings at www.tripthru.com

Once the application has the unique API Key, it is able to request authorization, doing a POST HTTP request to the Auth URI: http://api.tripthru.com/oauth2/auth with the following parameters:

<table>
  <tr><th>Parameter</th><th>Value/type</th></tr>
  <tr><td>key</td><td>API Key supplied by the Fleet</td></tr>
  <tr><td>response_type</td><td>"code"</td></tr>
  <tr><td>client_id</td><td>Network id</td></tr>
  <tr><td>redirect_uri</td><td>Optional URL for redirection</td></tr>
  <tr><td>scope</td><td>Empty</td></tr>
</table>

The authorization request is stored in TripThru's database and the network is advised on its existence. The first response follows the standard below:

```json
{"status": "OK", "status_code": 200, "authorization": "Waiting"}
```

When the request was already sent and it is sent again with no change from Networks's side, the response above will be returned.

When the Network revokes the request, this is the response returned:

```json
{"status": "OK", "status_code": 200, "authorization": "Revoked"}
```

After the Network accepts the request from the settings page at www.tripthru.com, the **Authorization Code** is returned, like below:

```json
{"status": "OK", "status_code": 200, "code": "50f6c144b6c1211721000002", "authorization": "Accepted"}
```

### 3. Obtain tokens

In OAuth2.0, two tokens are important after the user allowed the application to access the API in behalf ot them: access token and refresh token.

The access token is given for each session, which expires after 15 days it was given

The refresh token expires only when the user revokes access to the application, which means the system will never expire it after some time. That token is used by the application to request new access tokens every time the current one was expired, with no need to request a new user’s authorization.

To request the tokens for the first time, send a POST request http://api.tirpthru.com/oauth2/token with the following parameters:

<table>
  <tr><th>Parameter</th><th>Value/type</th></tr>
  <tr><td>code</td><td>Authorization code</td></tr>
  <tr><td>client_id</td><td>Network id</td></tr>
  <tr><td>client_secret</td><td>the client created on registration</td></tr>
  <tr><td>redirect_uri</td><td>Optional URL for redirection</td></tr>
  <tr><td>grant_type</td><td>"authorization_code"</td></tr>
</table>

A JSON data will be returned like below:

```json
{
 "refresh_token": "PCLXSFJEsV9USwGs7xDNP5Sb5nJmkzFt",
 "access_token": "50dd7398b6c121557a000007",
 "token_type": "Bearer",
 "expires_in": 1247072,
}
```

Both “refresh_token” and “access_token” must be stored. Access Token will be used for any API method call, while Refresh Token will be used only to request a new Access Token.

The **token_type** "Bearer" defines this is a simply way for checking access_token by just informing it as a request parameter. The parameter **expires_in** counts how many seconds to expire that access_token.

To request a new Access Token, send a POST request http://api.tripthru.com/oauth2/token (same as above) with the following parameters:

<table>
  <tr><th>Parameter</th><th>Value/type</th></tr>
  <tr><td>refresh_token</td><td>the given Refresh Token</td></tr>
  <tr><td>client_id</td><td>Network id</td></tr>
  <tr><td>client_secret</td><td>the client created on registration</td></tr>
  <tr><td>grant_type</td><td>"refresh_token"</td></tr>
</table>

A JSON data will be returned like below:

```json
{
 "access_token": "50dd7398b6c121557a000007",
 "token_type": "Bearer",
 "expires_in": 1246724
}
```

**Note:** if case of requesting a new Access Token before it expires, the current one will be returned. The API supports more than one active authorization at once, each with different tokens and sessions.

### 4. Send API method calls

Any of the API methods must be called always with a GET parameter like “...?access_token=ACCESS_TOKEN_HERE”

Every method sent via POST or PUT must send its parameters (if having) as a JSON object in the body, instead of the standard POST parameters.

### 5. Revoke access

You can revoke current **access token** (without losing the whole authorization) by calling a POST request to http://api.tripthru.com/oauth2/revoke with the following parameters:

<table>
  <tr><th>Parameter</th><th>Value/type</th></tr>
  <tr><td>client_id</td><td>Network id</td></tr>
  <tr><td>client_secret</td><td>the client created on registration</td></tr>
  <tr><td>grant_type</td><td>"access_token"</td></tr>
  <tr><td>refresh_token</td><td>Refresh token for checking</td></tr>
  <tr><td>access_token</td><td>Access token to revoke</td></tr>
</table>

A JSON data will be returned like below:

```json
{"status": "OK", "status_code": 200}
```

To revoke the whole authorization, you can call a POST request to http://api.tripthru.com/oauth2/revoke with the following parameters:

<table>
  <tr><th>Parameter</th><th>Value/type</th></tr>
  <tr><td>client_id</td><td>Network id</td></tr>
  <tr><td>client_secret</td><td>the client created on registration</td></tr>
  <tr><td>grant_type</td><td>"refresh_token"</td></tr>
  <tr><td>refresh_token</td><td>Refresh token for checking</td></tr>
</table>

A JSON data will be returned like below:

```json
{"status": "OK", "status_code": 200}
```

## References

* OAuth2.0 in Google APIs
 * https://developers.google.com/accounts/docs/OAuth2
* OAuth2.0 official specification
 * http://tools.ietf.org/html/rfc6749
