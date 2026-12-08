![wallpaper2you_244652](https://github.com/user-attachments/assets/8910815d-09c7-46c2-8b1a-8bcd7e780772)

***

- **Controller:** `CustomerController`
- **GET**  `/customers/{customerId}/read-only-update-view`
  - customerId => int32
    - customerId is given from the stored information of the logged-in customer that resides in the frontend side.
- **Request:**
  - Headers:
    - Accept-Type: `application/json`
- **Transformer:**
  - `CustomerTransformer`
- **Response:**
  - Body: `{mobile: text, email: text, mailingAddress: text}`
  - Headers:
    - Content-Type: `application/json`
  - HttpStatus: 200
- **Data storage READ:**
  - Get update view of customer information

***
***

# Test case:

> Get update view of customer information ✅

```
curl --verbose --header "Accept: application/json" --request GET http://localhost:8080/customers/28/read-only-update-view

Note: Unnecessary use of -X or --request, GET is already inferred.
* Host localhost:8080 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8080...
* Connected to localhost (::1) port 8080
* using HTTP/1.x
> GET /customers/28/read-only-update-view HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.13.0
> Accept: application/json
>
* Request completely sent off
< HTTP/1.1 200 OK
< Server: Apache-Coyote/1.1
< Access-Control-Allow-Origin: *
< Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
< Access-Control-Allow-Headers: *
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Tue, 08 Dec 2026 11:16:35 GMT
<
{"mobile":"07700955503","email":"ethan.hunt.2020@gmail.com","mailingAddress":"55a High Street, Hedge End, SOUTHAMPTON, SO55 4NG"}* Connection #0 to host localhost left intact
```