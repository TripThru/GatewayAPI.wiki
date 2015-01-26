### POST /tripstatus/{tripID}

Updates the trip status information, including driver's tracking information.

#### Parameters

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>token</td><td>string</td><td>Required access token</td></tr>
</table>

#### Request body

<table>
 <tr><th>Parameter name</th><th>Value</th><th>Description</th></tr>
 <tr><td>status</td><td>string</td><td>
<ul>
 <li>queued</li>
 <li>completed</li>
 <li>rejected</li>
 <li>enroute</li>
 <li>pickedup</li>
 <li>droppedoff</li>
 <li>cancelled</li>
</ul>
<tr><td>ETA</td><td>string</td><td>
</table>

#### Request body example

```json
{"status": "enroute"}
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