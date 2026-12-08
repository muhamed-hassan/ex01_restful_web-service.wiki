![548886721-d79c3aff-b7c2-4f08-8551-eac16df863ef](https://github.com/user-attachments/assets/99a8862c-15e8-4f08-bdf6-309b706489da)

***

- **Controller:** `BankTransactionController`
- **GET**  `/bank-transactions`
- **Request:**
  - Headers:
    - Accept-Type: `application/json`
- **Transformer:**
  - `BankTransactionTransformer`
- **Response:**
  - Body: `[{id: int, type: string}, ...]`
  - Headers:
    - Content-Type: `application/json`
  - HttpStatus: 200
- **Data storage READ:**
  - Get available bank transaction types

***
***

# Test case:

> Get available bank transaction types ✅

```
curl --verbose --header "Accept: application/json" --request GET http://localhost:8080/bank-transactions

Note: Unnecessary use of -X or --request, GET is already inferred.
* Host localhost:8080 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8080...
* Connected to localhost (::1) port 8080
* using HTTP/1.x
> GET /bank-transactions HTTP/1.1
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
< Date: Tue, 08 Dec 2026 10:18:11 GMT
<
[{"id":1,"type":"Deposit"},{"id":2,"type":"Withdrawal"},{"id":3,"type":"Transfer"}]* Connection #0 to host localhost left intact
```