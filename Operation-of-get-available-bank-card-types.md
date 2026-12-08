![502558444-598c03ee-fda1-4105-a848-ca1eb03b985d](https://github.com/user-attachments/assets/a85d8717-dba8-4f54-9a46-23fe17cc31b9)

***

- **Controller:** `BankCardController`
- **GET**  `/bank-cards`
- **Request:**
  - Headers:
    - Accept-Type: `application/json`
- **Transformer:**
  - `BankCardTransformer`
- **Response:**
  - Body: `[{id: int, type: string}, ...]`
  - Headers:
    - Content-Type: `application/json`
  - HttpStatus: 200
- **Data storage READ:**
  - Get available bank card types

***
***

# Test case:

> Get available bank card types ✅

```
curl --verbose --header "Accept: application/json" --request GET http://localhost:8080/bank-cards

Note: Unnecessary use of -X or --request, GET is already inferred.
* Host localhost:8080 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8080...
* Connected to localhost (::1) port 8080
* using HTTP/1.x
> GET /bank-cards HTTP/1.1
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
< Date: Tue, 08 Dec 2026 10:15:53 GMT
<
[{"id":1,"type":"Debit card"},{"id":2,"type":"Credit card"},{"id":3,"type":"Prepaid card"},{"id":4,"type":"Virtual card"}]* Connection #0 to host localhost left intact
```