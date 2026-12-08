![502558702](https://github.com/user-attachments/assets/80e71594-e5da-4474-88b6-2590f8375577)

***

- **Controller:** `CustomerController`
- **PUT**  `/customers/{customerId}`
  - customerId => int32
    - customerId is given from the stored information of the logged-in customer that resides in the frontend side.
- **Request:**
  - Body: `{mobile: text, email: text, mailingAddress: text}`
    - Constraints `CustomerValidator::validateCustomerUpdateModel‎(customerUpdateModel: CustomerUpdateModel)`
      - `mobile` 
        - is required
        - is invalid => Pattern `(07)[0-9]{9}`
      - `email` 
        - is required
        - is invalid => Pattern `[a-zA-Z0-9_\\.]+(\\@)[a-zA-Z0-9]+(\\.)[a-zA-Z]+`
      - `mailingAddress` 
        - is required
        - is invalid => Pattern `[a-zA-Z0-9-,\\ ]{15,250}`
  - Headers:
    - Content-Type: `application/json`
- **Response:**
  - HttpStatus: 204 
- **Data storage WRITE:**
  - Update customer information

***
***

# Test cases:

> Update customer information ✅

```
curl --verbose --data "{ \"mobile\": \"07700955503\", \"email\": \"ethan.hunt.work@gmail.com\", \"mailingAddress\": \"Westminster, London SW1A 1AA\" }" --header "Content-Type: application/json" --request PUT http://localhost:8080/customers/28

* Host localhost:8080 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8080...
* Connected to localhost (::1) port 8080
* using HTTP/1.x
> PUT /customers/28 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.13.0
> Accept: */*
> Content-Type: application/json
> Content-Length: 115
>
* upload completely sent off: 115 bytes
< HTTP/1.1 204 No Content
< Server: Apache-Coyote/1.1
< Access-Control-Allow-Origin: *
< Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
< Access-Control-Allow-Headers: *
< Date: Tue, 08 Dec 2026 11:21:28 GMT
<
* Connection #0 to host localhost left intact
```

***

> Update customer information with invalid inputs to trigger validation messages in an accumulated manner ✅

```
curl --verbose --data "{ \"mobile\": \"07*-*955503\", \"email\": \"3than.hunt.w0rk@gmail.c0m\", \"mailingAddress\": \"#-#Westminster, London SW1A 1AA\" }" --header "Content-Type: application/json" --request PUT http://localhost:8080/customers/28

* Host localhost:8080 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8080...
* Connected to localhost (::1) port 8080
* using HTTP/1.x
> PUT /customers/28 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.13.0
> Accept: */*
> Content-Type: application/json
> Content-Length: 118
>
* upload completely sent off: 118 bytes
< HTTP/1.1 400 Bad Request
< Server: Apache-Coyote/1.1
< Access-Control-Allow-Origin: *
< Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
< Access-Control-Allow-Headers: *
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Tue, 08 Dec 2026 11:22:43 GMT
< Connection: close
<
{"mailingAddress":"Mailing address contains invalid characters which shall contain alphanumeric characters with minimum of 15 characters and maximum of 500 characters.","mobile":"Mobile contains invalid characters which shall be in the form of 07123456789.","email":"Email format is invalid."}* shutting down connection #0
```