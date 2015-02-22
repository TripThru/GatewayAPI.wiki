We use HTTP status codes to indicate the result of a request.

<table>
 <tr><th>Result code</th><th>Details</th></tr>
 <tr><td>200</td><td>OK. Everything worked as expected</td></tr>
 <tr><td>201</td><td>Created. We will return a 201 after a successful POST where a resource was created</td></tr>
 <tr><td>400</td><td>Malformed request</td></tr>
 <tr><td>401</td><td>Unauthorized the request requires user authentication</td></tr>
 <tr><td>404</td><td>Not found</td></tr>
 <tr><td>422</td><td>The request body is parse-able however with invalid content</td></tr>
 <tr><td>430</td><td>Rejected</td></tr>
 <tr><td>500</td><td>Internal Server Error</td></tr>
</table>