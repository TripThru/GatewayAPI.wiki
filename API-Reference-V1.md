# API version 1

**Temporary Note:** this is the official documentation about the Gateway API version 1 and it is still under writing mode.

Root URL for this API is /gateway/v1/ (version can be changed later, but now it's v1)

## Getting access

This API follows OAuth2.0 to give controlled access for partnered dispatch systems on behalf of TripThru. Read [Authentication](Authentication V1) for details.

**Important!** To obtain an Authorization Code from the API do HTTP request with the following parameters:

Do request of GET method if you want login form to be returned; do POST request otherwise (to be used with response_format="json" or grant_type="anonymous")

<table>
  <tr><th>Parameter</th><th>Value/type</th></tr>
  <tr><td>key</td><td>Gateway API key</td></tr>
  <tr><td>response_type</td><td>"code"</td></tr>
  <tr><td>client_id</td><td>the Client ID given by TripThru support</td></tr>
  <tr><td>redirect_uri</td><td>Optional URL for redirection</td></tr>
  <tr><td>scope</td><td>Empty</td></tr>
  <tr><td>response_format</td><td>Use "json" if you want to retrieve auth code as JSON and skip "Allow - Deny" screen. Omit otherwise</td></tr>
  <tr><td>grant_type</td><td>Use "anonymous" if you want to do anonymous call. Can be omitted. Default value is "user"</td></tr>
</table>

## Methods

* [Register WebHook callback](Register WebHook Callback V1)
* [Get API Info](Get API Info V1)
* [Get partners](Get Partners V1)
* [Get trip quotes](Get Trip Quotes V1)
* [Dispatch trip](Dispatch trip V1)
* [Get trip status](Get Trip Status V1)
* [Update trip status](Update Trip Status V1)
* [Rate trip](Rate Trip V1)
* [Send trip SMS](Send Trip SMS V1)
* [Send trip receipt](Send Trip Receipt V1)
* [Verify access token](Verify Access Token V1)


## General definitions

### Timestamps

Timestamps follow ISO RFC 3339 [1] standard DST "Z" (UTC time) to format date/time values, like below:

    2012-11-08T15:56:46Z

In case the "Z" is missing, it will consider also UTC time.
    2012-11-08T15:56:46Z

## References

1. ISO RFC 3339 Timestamp specification
 * http://tools.ietf.org/html/rfc3339
2. ISO RFC 3339 Timestamp specification for timezones
 * http://tools.ietf.org/html/rfc3339#section-4.2