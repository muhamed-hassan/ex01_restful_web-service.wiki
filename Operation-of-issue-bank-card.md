![549825903-2c1b023d-b4d4-46eb-8492-602eb1336290](https://github.com/user-attachments/assets/44888920-b292-4bcd-8f81-87bd85cd4b99)

***

- **Controller:** `CustomerController`
- **POST**  `/customers/{customerId}/new-bank-cards/{bankCardTypeId}`
  - customerId => int32
    - customerId is given from the stored information of the logged-in customer that resides in the frontend side.
  - bankCardTypeId => int32
    - the customer has to select the desired bank card type to get its id later using the frontend.
- **Request:**
  - Body: `{dateOfIssuance: text}`
    - Constraints `CustomerValidator::validateNewBankCardCreateModel(newBankCardCreateModel: NewBankCardCreateModel)`
      - `joinedOn` 
        - is required
        - is invalid => Pattern `yyyy-MM-dd`
        - **Note:** dateOfIssuance will be entered from the frontend side using the code not a human.
  - Headers:
    - Content-Type: `application/json`
- **Transformer**
  - IssuedBankCardTransformer
- **Response:**
  - HttpStatus: 201 
- **Data storage WRITE:**
  - Issue bank card

***
***

# Test cases:

> Issue bank card ✅

```
curl --verbose --data "{ \"dateOfIssuance\": \"2020-01-01\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers/28/new-bank-cards/1

Note: Unnecessary use of -X or --request, POST is already inferred.
* Host localhost:8080 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8080...
* Connected to localhost (::1) port 8080
* using HTTP/1.x
> POST /customers/28/new-bank-cards/1 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.13.0
> Accept: */*
> Content-Type: application/json
> Content-Length: 34
>
* upload completely sent off: 34 bytes
< HTTP/1.1 201 Created
< Server: Apache-Coyote/1.1
< Access-Control-Allow-Origin: *
< Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
< Access-Control-Allow-Headers: *
< Content-Length: 0
< Date: Tue, 08 Dec 2026 10:47:30 GMT
<
* Connection #0 to host localhost left intact
```

***

> Issue bank card with invalid inputs to trigger validation messages in an accumulated manner ✅

```
curl --verbose --data "{ \"dateOfIssuance\": \"xx20-01-01\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers/28/new-bank-cards/1

Note: Unnecessary use of -X or --request, POST is already inferred.
* Host localhost:8080 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8080...
* Connected to localhost (::1) port 8080
* using HTTP/1.x
> POST /customers/28/new-bank-cards/1 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.13.0
> Accept: */*
> Content-Type: application/json
> Content-Length: 34
>
* upload completely sent off: 34 bytes
< HTTP/1.1 400 Bad Request
< Server: Apache-Coyote/1.1
< Access-Control-Allow-Origin: *
< Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
< Access-Control-Allow-Headers: *
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Tue, 08 Dec 2026 10:48:36 GMT
< Connection: close
<
{"dateOfIssuance":"Date of issuance contains invalid characters which shall be in the form of yyyy-MM-dd."}* shutting down connection #0
```