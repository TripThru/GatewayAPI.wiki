### POST /trip/{tripID}/rating

Rate the trip.  Either the passenger or originating network can rate the trip or the driver / servicing fleet / network can rate the trip.   Rating is between 1 - 5 stars and is similar to Netflix ratings.

#### Parameters

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>access_token</td><td>string</td><td>Required OAuth2.0 access token</td></tr>
</table>

#### Request body

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>rating</td><td>int</td><td>Trip rating, between 0 to 5 stars</td></tr>
</table>

#### Request body example

```json
{ "rating": 3 }
```

#### Response

If successful, this method returns a response body with the following structure:

<table>
 <tr><th>Property name</th><th>Value</th><th>Description</th></tr>
 <tr><td>result</td><td>"OK"</td><td></td></tr>
 <tr><td>result_code</td><td>200</td><td></td></tr>
</table>
#### Response example

```json
{
 "result": "OK",
 "result_code": 200
}
```
