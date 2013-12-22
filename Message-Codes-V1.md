**Important information here:** we don’t need to concern about status system messages, like "Failed" or "OK". The message codes must be for messages going to the end user, like "Office not authenticated!", "A user is already registered with this phone number.", etc.

## Overview

The messages always come like below:

```json
{"status":"Failed", "status_code":400, "message":{"code":110, "text":"Invalid device_type!"}}
```

The code is persistent and should be took as the main ID about the message. Depending on the code, the application must know what consequently to do after that. Some messages are for showing to the end user, in those cases, the application can use its own dictionary basing on the code to show the translation for the current language. The "text" is always there as an additional information. If the application needs it, it just uses it as it needs.

In some very special cases, the message can be formatted with the username, e-mail, phone number, etc. like below: 

```json
{ "status":"Failed",
  "status_code":400,
  "message":{
    "code":104,
    "text":"Driver is already registered with this e-mail address",
    "email":"leticia.maria@gmail.com"
    }
  }
```

In those cases, the message dictionary will come with more information, so the application can use it to format the message and show it for the end user.

## System

<table>
 <tr><th>Message code</th><th>Details</th></tr>
 <tr><td>0</td><td>Unexpected message - show the message as it (it will be in english)</td></tr>
 <tr><td>1</td><td>We are updating our server. Please wait a few minutes and try again.</td></tr>
</table>

## Fleet

**TODO**

<table>
 <tr><th>Message code</th><th>Details</th></tr>
</table>

## Bookings

<table>
 <tr><th>Message code</th><th>Details</th></tr>
 <tr><td>202</td><td>"step" must be an integer number</td></tr>
 <tr><td>203</td><td>"limit" must be an integer number</td></tr>
 <tr><td>204</td><td>"pickup_time" must folow ISO RFC 3339 standard</td></tr>
 <tr><td>229</td><td>Sorry, the location you have selected is not covered by our service</td></tr>
</table>

## Accounts

<table>
 <tr><th>Message code</th><th>Details</th></tr>
 <tr><td>1001</td><td>Account %(pk)s not found</td></tr>
 <tr><td>1002</td><td>Another account has the informed "origin_id". That field must be unique or null</td></tr>
 <tr><td>1003</td><td>Field "name" is required..</td></tr>
 <tr><td>1004</td><td>Field "credit_per_month" must be integer or double type.</td></tr>
 <tr><td>1005</td><td>Field "account" is required.</td></tr>
</table>

## Groups

<table>
 <tr><th>Message code</th><th>Details</th></tr>
 <tr><td>1101</td><td>Group %(pk)s not found</td></tr>
 <tr><td>1102</td><td>Another group has the informed "origin_id". That field must be unique or null</td></tr>
</table>

## Passengers

<table>
 <tr><th>Message code</th><th>Details</th></tr>
 <tr><td>401</td><td>Passenger not found</td></tr>
 <tr><td>417</td><td>Another passenger has the informed "origin_id". That field must be unique or null</td></tr>
</table>
