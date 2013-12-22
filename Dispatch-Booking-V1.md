
### POST /bookings/

Creates a new Booking in Draft or Incoming status.

#### Parameters

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>access_token</td><td>string</td><td>Required OAuth2.0 access token</td></tr>
</table>

#### Request body

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>passenger</td><td>string</td><td>Passenger's PK identifier</td></tr>
 <tr><td>customer_name</td><td>string</td><td>If different of passenger's name, informs the customer name. If empty, passenger's name assumes</td></tr>
 <tr><td>customer_phone</td><td>string</td><td>If different of passenger's phone, informs the customer phone. If empty, passenger's phone assumes</td></tr>
 <tr><td>customer_email</td><td>string</td><td>If different of passenger's e-mail, informs the customer e-mail. If empty, passenger's e-mail assumes</td></tr>
 <tr><td>distance</td><td>integer</td><td>Travel distance in meters</td></tr>
 <tr><td>duration</td><td>integer</td><td>Travel duration in seconds</td></tr>
 <tr><td>pickup_time</td><td>timestamp</td><td>Timestamp for pickup time</td></tr>
 <tr><td>return_time</td><td>timestamp</td><td>Optional timestamp for returning booking pickup time</td></tr>
 <tr><td>pickup_location</td><td>object</td><td>Pickup location object</td></tr>
 <tr><td>pickup_location.address</td><td>object</td><td>Pickup location address</td></tr>
 <tr><td>pickup_location.postcode</td><td>object</td><td>Pickup location postcode</td></tr>
 <tr><td>pickup_location.location</td><td>object</td><td>Pickup location coordinates object</td></tr>
 <tr><td>pickup_location.location.latitude</td><td>object</td><td>Pickup location latitude</td></tr>
 <tr><td>pickup_location.location.longitude</td><td>object</td><td>Pickup location longitude</td></tr>
 <tr><td>way_points</td><td>list</td><td>List including objects in the same format as **pickup_location**. Way points are the same as "Vias"</td></tr>
 <tr><td>dropoff_location</td><td>string</td><td>Booking's dropoff location in the same format as **pickup_location**</td></tr>
 <tr><td>extra_instructions</td><td>string</td><td>Passenger's extra instructions</td></tr>
 <tr><td>luggage</td><td>integer</td><td>Amount of luggage going to be in the car</td></tr>
 <tr><td>passengers</td><td>integer</td><td>Amount of persons going to be in the car</td></tr>
 <tr><td>payment_method</td><td>string</td><td>Payment method. Can be "cash", "account" or "credit-card"</td></tr>
 <tr><td>pre_paid</td><td>boolean</td><td>Sets the booking was pre paid via account or credit</td></tr>
 <tr><td>status</td><td>string</td><td>Booking status.<br/>For creation, only "draft" and "incoming" are accepted.</br>For update, this field is not updated, because it requires specific method for each status.</td></tr>
 <tr><td>price_rule</td><td>string</td><td>Price rule PK identifier. If empty, the default one assumes.</td></tr>
</table>

#### Request body example

```json
{"passenger": "50a738966e77c308c60048bf",
 "customer_name": "Pablo Picasso"
 "customer_phone": "+49123470416",
 "customer_email": "pablo@tdispatch.com",
 "pickup_time": "2013-05-07T10:30:00-02:00",
 "return_time": "2013-05-09T10:30:00-02:00",
 "duration": 900,
 "distance": 2500,
 "pickup_location": {"postcode": "13357", "location": {"lat": 52.552037, "lng": 13.387291}, "address": "Gr\u00fcntaler strasse 11"},
 "way_points": [{"postcode": "13355", "location": {"lat": 52.542381, "lng": 13.392463}, "address": "Voltastra\u00dfe 100"}],
 "dropoff_location": {"postcode": "10115", "location": {"lat": 52.53673, "lng": 13.379416}, "address": "W\u00f6hlertstra\u00dfe 10"},
 "luggage": 5,
 "passengers": 3,
 "extra_instructions": "The three guys in blue.",
 "payment_method": "cash",
 "pre_paid": false,
 "status": "incoming",
 }
```

#### Response

If successful, this method returns a response body with the following structure:

Same as in **GET /bookings/{bookingId}**

#### Response example

```json
{"status": "OK",
 "status_code": 200,
 "booking": {
   "payment_method": "cash",
   "payment_status": "",
   "dropoff_location": {"postcode": "10115", "location": {"lat": "52.53673", "lng": "13.379416"}, "address": "W\u00f6hlertstra\u00dfe 10 10115"},
   "cost": {"currency": "GBP", "value": 5.0},
   "duration": {"seconds": 900, "minutes": 15.0},
   "pickup_location": {"postcode": "13357", "location": {"lat": "52.552037", "lng": "13.387291"}, "address": "Gr\u00fcntaler strasse 11 13357"},
   "customer_name": "Pablo Picasso",
   "pickup_dst": 0,
   "total_cost": {"currency": "GBP", "value": 5.0},
   "flight_number": "",
   "pk": "50f957bab6c121159b000029",
   "status": "incoming",
   "customer_phone": "+49123470416",
   "prepaid": false,
   "passengers": 3,
   "pickup_time": "2013-05-07T12:30:00+00:00",
   "key": "11004d",
   "extra_instructions": "The three guys in blue.",
   "distance": {"miles": 1.6, "km": 2.5},
   "price_correction": null,
   "luggage": 5,
   "way_points": [{"postcode": "13355", "location": {"lat": "52.542381", "lng": "13.392463"}, "address": "Voltastra\u00dfe 100 13355"}]}
 }
```
