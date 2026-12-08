![536651019-329b493a-e6b3-4c88-bcd3-4c298f638b04](https://github.com/user-attachments/assets/b817e12b-feac-4b79-bc80-5b52299b9e59)

***

- **Controller:** `CustomerController`
- **POST**  `/customers`
- **Request:**
  - Body: `{name: text, nationalId: text, dateOfBirth: text, mobile: text, email: text, mailingAddress: text, balance: float, joinedOn: text}`
    - Constraints `CustomerValidator::validateCustomerCreateModel(customerCreateModel: CustomerCreateModel)`
      - `name` 
        - is required
        - is invalid => Pattern `[a-zA-Z\\ ]{5,250}`
      - `nationalId` 
        - is required
        - is invalid => Pattern `[0-9]{14}`
      - `dateOfBirth` 
        - is required 
        - is invalid => Pattern `yyyy-MM-dd`
      - `mobile` 
        - is required
        - is invalid => Pattern `(07)[0-9]{9}`
      - `email` 
        - is required
        - is invalid => Pattern `[a-zA-Z0-9_\\.]+(\\@)[a-zA-Z0-9]+(\\.)[a-zA-Z]+`
      - `mailingAddress` 
        - is required
        - is invalid => Pattern `[a-zA-Z0-9-,\\ ]{15,250}`
      - `balance` 
        - is required 
        - is invalid when it does not equal to 1000
        - **Note:** balance will be entered manually as a value of 1,000 £.
      - `joinedOn` 
        - is required 
        - is invalid => Pattern `yyyy-MM-dd`
        - **Note:** joinedOn will be entered from the frontend side using the code not a human.
  - Headers:
    - Content-Type: `application/json`
- **Transformer**
  - CustomerTransformer
- **Response:**
  - HttpStatus: 201 
- **Data storage WRITE:**
  - Open bank account

***
***

# Test cases:

> Open bank account ✅

```
curl --verbose --data "{ \"name\": \"Ethan hunt\", \"nationalId\": \"99996999580000\", \"mobile\": \"07700955503\", \"email\": \"ethan.hunt.2020@gmail.com\", \"mailingAddress\": \"55a High Street, Hedge End, SOUTHAMPTON, SO55 4NG\", \"dateOfBirth\": \"1980-03-01\", \"balance\": 1000, \"joinedOn\": \"2019-06-01\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers

Note: Unnecessary use of -X or --request, POST is already inferred.
* Host localhost:8080 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8080...
* Connected to localhost (::1) port 8080
* using HTTP/1.x
> POST /customers HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.13.0
> Accept: */*
> Content-Type: application/json
> Content-Length: 262
>
* upload completely sent off: 262 bytes
< HTTP/1.1 201 Created
< Server: Apache-Coyote/1.1
< Access-Control-Allow-Origin: *
< Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
< Access-Control-Allow-Headers: *
< Content-Length: 0
< Date: Tue, 08 Dec 2026 10:24:02 GMT
<
* Connection #0 to host localhost left intact
```

***

> Open bank account with invalid inputs to trigger validation messages in an accumulated manner ✅

```
curl --verbose --data "{ \"name\": \"3th@n hunt\", \"nationalId\": \"99996999580xxx\", \"mobile\": \"077oo955503\", \"email\": \"3than.hunt.v_v@gmail.com\", \"mailingAddress\": \"*** High Street, Hedge End, SOUTHAMPTON, SO55 4NG\", \"dateOfBirth\": \"19xx-03-01\", \"balance\": -1000, \"joinedOn\": \"2019-xx-01\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers

Note: Unnecessary use of -X or --request, POST is already inferred.
* Host localhost:8080 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8080...
* Connected to localhost (::1) port 8080
* using HTTP/1.x
> POST /customers HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.13.0
> Accept: */*
> Content-Type: application/json
> Content-Length: 262
>
* upload completely sent off: 262 bytes
< HTTP/1.1 400 Bad Request
< Server: Apache-Coyote/1.1
< Access-Control-Allow-Origin: *
< Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
< Access-Control-Allow-Headers: *
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Tue, 08 Dec 2026 10:25:53 GMT
< Connection: close
<
{"name":"Name contains invalid characters which shall contain letters with minimum of 5 characters and maximum of 250 characters.","balance":"Initial balance should be 1,000.0 Â£","joinedOn":"Date of joining-on contains invalid characters which shall be in the form of yyyy-MM-dd.","dateOfBirth":"Date of birth contains invalid characters which shall be in the form of yyyy-MM-dd.","nationalId":"National ID contains invalid characters which shall contain 14 digits only.","mailingAddress":"Mailing address contains invalid characters which shall contain alphanumeric characters with minimum of 15 characters and maximum of 500 characters.","mobile":"Mobile contains invalid characters which shall be in the form of 07123456789."}* shutting down connection #0
```