# OAuth2.0 Authorization

The OAuth2.0 implementation in TDispatch APIs is based on Google implementation, which documentation can be seen in [1], so, this document follows the same structure in that page and further details can be collected there as well.

For an **example**, take a look at the bottom of this document.

This documentation uses the TDispatch Passenger API version 1 (passenger/v1) as example. For implementation of other versions, you just follow the same standard replacing the version node “v1” for the version.

## Basic Steps

**Temporary information:** at tests stage, we are using **api.tdispatch.org.uk** instead but in production it will be **api.tdispatch.com**.

### 1. Register Application

An application must be manually registered in our system by our support team. For that, they will register the application Name and official E-mail and supply its Client ID and Client Secret keys.

**Note:** Client ID is always something like “LLNgW9FfJP@tdispatch.com” (10 characters + @tdispatch.com)

### 2. Obtain an Authorization Code from the API

The flow follows OAuth2.0 standard implementation for Web and Installed Applications (this last is the ideal one for mobile and desktop applications), from the Auth URI: http://api.tdispatch.org.uk/passenger/oauth2/auth

The way it works is sending a HTTP request by method GET with the following parameters:

<table>
  <tr><th>Parameter</th><th>Value/type</th></tr>
  <tr><td>key</td><td>API Key supplied by the Fleet</td></tr>
  <tr><td>response_type</td><td>"code"</td></tr>
  <tr><td>client_id</td><td>the Client ID given by TDispatch support</td></tr>
  <tr><td>redirect_uri</td><td>Optional URL for redirection</td></tr>
  <tr><td>scope</td><td>Empty</td></tr>
</table>

For mobile/desktop/background applications, redirect_uri is not necessary, if that is informed, that URL will be requested after the user finish the authorization flow and hat URL will be requested with the GET parameter “code” with the authorization code.

The authorization code is not necessary to be stored. It is just a transitional state code for a next step for requesting the access and refresh tokens.

This will flow in the following sequence:

1. The application shows (or redirects to) that URL in a browser window
1. The user logs in with username and password
1. After logged in, an explanation message is shown with two buttons: “Allow” and “Deny” for the user to choose between one and other
1. If redirect_uri was given, the browser will redirect to it, for both cases: Allow and Deny, in the first case with parameter “code” receiving the authorization code, in the second case with “code” receiving “denied”
1. If redirect_uri wasn’t given, a new page is show with an input with the authorization code or just a simple denying message for respective buttons.
1. For mobile applications, the application must collect that code from the input and close the browser widget

### 3. Obtain tokens

In OAuth2.0, two tokens are important after the user allowed the application to access the API in behalf ot them: access token and refresh token.

The access token is given for each session, which expires after 15 days it was given

The refresh token expires only when the user revokes access to the application, which means the system will never expire it after some time. That token is used by the application to request new access tokens every time the current one was expired, with no need to request a new user’s authorization.

To request the tokens for the first time, send a POST request http://api.tdispatch.org.uk/passenger/oauth2/token with the following parameters:

<table>
  <tr><th>Parameter</th><th>Value/type</th></tr>
  <tr><td>code</td><td>Authorization code</td></tr>
  <tr><td>client_id</td><td>the Client ID given by TDispatch support</td></tr>
  <tr><td>client_secret</td><td>the Client Secret given by TDispatch support</td></tr>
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
 "status": "OK", 
 "status_code": 200
}
```

Both “refresh_token” and “access_token” must be stored. Access Token will be used for any API method call, while Refresh Token will be used only to request a new Access Token.

The **token_type** "Bearer" defines this is a simply way for checking access_token by just informing it as a request parameter. The parameter **expires_in** counts how many seconds to expire that access_token.

To request a new Access Token, send a POST request http://api.tdispatch.org.uk/passenger/oauth2/token (same as above) with the following parameters:

<table>
  <tr><th>Parameter</th><th>Value/type</th></tr>
  <tr><td>refresh_token</td><td>the given Refresh Token</td></tr>
  <tr><td>client_id</td><td>the Client ID given by TDispatch support</td></tr>
  <tr><td>client_secret</td><td>the Client Secret given by TDispatch support</td></tr>
  <tr><td>grant_type</td><td>"refresh_token"</td></tr>
</table>

A JSON data will be returned like below:

```json
{
 "access_token": "50dd7398b6c121557a000007",
 "token_type": "Bearer",
 "expires_in": 1246724,
 "status": "OK", 
 "status_code": 200
}
```

**Note:** if case of requesting a new Access Token before it expires, the current one will be returned. THe API supports more than one active authorization at once, each with different tokens and sessions.

### 4. Send API method calls

Any of the API methods must be called always with a GET parameter like “...?access_token=ACCESS_TOKEN_HERE”

Every method sent via POST or PUT must send its parameters (if having) as a JSON object in the body, instead of the standard POST parameters.

### 5. Revoke access

You can revoke current **access token** (without losing the whole authorization) by calling a POST request to http://api.tdispatch.org.uk/passenger/oauth2/revoke with the following parameters:

<table>
  <tr><th>Parameter</th><th>Value/type</th></tr>
  <tr><td>client_id</td><td>the Client ID given by TDispatch support</td></tr>
  <tr><td>client_secret</td><td>the Client Secret given by TDispatch support</td></tr>
  <tr><td>grant_type</td><td>"access_token"</td></tr>
  <tr><td>refresh_token</td><td>Refresh token for checking</td></tr>
  <tr><td>access_token</td><td>Access token to revoke</td></tr>
</table>

A JSON data will be returned like below:

```json
{"status": "OK", "status_code": 200}
```

To revoke the whole authorization, you can call a POST request to http://api.tdispatch.org.uk/passenger/oauth2/revoke with the following parameters:

<table>
  <tr><th>Parameter</th><th>Value/type</th></tr>
  <tr><td>client_id</td><td>the Client ID given by TDispatch support</td></tr>
  <tr><td>client_secret</td><td>the Client Secret given by TDispatch support</td></tr>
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
