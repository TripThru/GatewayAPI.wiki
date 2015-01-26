# API version 1

**Temporary Note:** this is the official documentation about the Gateway API version 1 and it is still under writing mode.

## Getting access

Once we register with us we will provide you with an access token that follows OAuth2.0 to give controlled access for partnered dispatch systems on behalf of TripThru. Read [Authentication](Authentication V1) for details.

## Methods

* [Set network information](Set network information V1)
* [Get API info](Get API Info V1)
* [Get partner info](Get Partner Info V1)
* [Quote trip](Quote Trip V1)
* [Get quote](Get Quote v1)
* [Update quote](Update Quote v1)
* [Dispatch trip](Dispatch trip V1)
* [Dispatch trip](Get trip V1)
* [Get trip status](Get Trip Status V1)
* [Update trip status](Update Trip Status V1)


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