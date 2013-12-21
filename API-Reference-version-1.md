# API version 1

**Temporary Note:** this is the official documentation about the Gateway API version 1 and it is still under writing mode.

Root URL for this API is /gateway/v1/ (version can be changed later, but now it's v1)

## Getting access

This API follows OAuth2.0 to give controlled access for partnered dispatch systems on behalf of TripThru. Read [Authentication](Oauth2.0-authentication) for details.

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

* [Get fare quote](v1-ref-api-GetFareQuote)
* [Get vehicle types](v1-ref-GetVehicleTypes)
* [Get available fleets](V1-ref-GetAvailableFleets)
* [Dispatch booking](V1-ref-DispatchBooking)
* [Complete booking](V1-ref-CompleteBooking)
* [Reject booking](V1-ref-RejectBooking)
* [Cancel booking](V1-ref-CancelBooking)
* [Update booking status](V1-ref-UpdateBookingStatus)
* [Send booking SMS](V1-ref-SendBookingSMS)
* [Send booking receipt](V1-ref-SendBookingReceipt)
* [Verify access token](v1-ref-VerifyAccessToken)


## General definitions

### Timestamps

Timestamps follow ISO RFC 3339 [1] standard to format date/time values, informing the timezone's DST according to section 4.2 [2], like below:

    2012-11-08T15:56:46-02:00

Where **-02:00** means the DST (time difference) to UTC time. Usually the DST follows Cab Office timezone definition.

On posted data, the API also supports DST "Z" as meaning UTC time, like below:

    2012-11-08T15:56:46Z

In case the "Z" is missing, it will consider also UTC time.

## References

1. ISO RFC 3339 Timestamp specification
 * http://tools.ietf.org/html/rfc3339
2. ISO RFC 3339 Timestamp specification for timezones
 * http://tools.ietf.org/html/rfc3339#section-4.2