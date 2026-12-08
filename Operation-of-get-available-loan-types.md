![549432489-08a8f9f4-2ce2-4ade-8675-3b1887eaf187](https://github.com/user-attachments/assets/8fff70a0-fa3d-47d3-9910-5fc8b879ff33)

***

- **Controller:** `LoanController`
- **GET**  `/loans`
- **Request:**
  - Headers:
    - Accept-Type: `application/json`
- **Transformer:**
  - `LoanTransformer`
- **Response:**
  - Body: `[{id: int, type: string}, ...]`
  - Headers:
    - Content-Type: `application/json`
  - HttpStatus: 200
- **Data storage READ:**
  - Get available loan types

***
***

# Test case:

> Get available loan types ✅

```
curl --verbose --header "Accept: application/json" --request GET http://localhost:8080/loans

Note: Unnecessary use of -X or --request, GET is already inferred.
* Host localhost:8080 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8080...
* Connected to localhost (::1) port 8080
* using HTTP/1.x
> GET /loans HTTP/1.1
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
< Date: Tue, 08 Dec 2026 10:19:53 GMT
<
[{"id":1,"type":"Personal"},{"id":2,"type":"Mortgage"},{"id":3,"type":"Student"},{"id":4,"type":"Payday"},{"id":5,"type":"Car"}]* Connection #0 to host localhost left intact
```