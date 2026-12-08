![p3HjAFU](https://github.com/user-attachments/assets/080ed187-231c-41cb-9c46-e4aa2afa38bb)

***

- **Controller:** `CustomerController`
- **POST**  `/customers/{customerId}/new-loans/{loanTypeId}`
  - customerId => int32
    - customerId is given from the stored information of the logged-in customer that resides in the frontend side.
  - loanTypeId => int32
    -  the customer has to select the desired loan type to get its id later using the frontend.
- **Request:**
  - Body: `{amount: float, borrowingDate: text}`
    - Constraints `CustomerValidator::validateNewLoanCreateModel(newLoanCreateModel: NewLoanCreateModel)`
      - `amount`
        - Amount should be a positive value.
      - `borrowingDate` 
        - is required
        - is invalid => Pattern `yyyy-MM-dd`
        - **Note:** borrowingDate will be entered from the frontend side using the code not a human.
  - Headers:
    - Content-Type: `application/json`
- **Transformer**
  - LoanTransformer
- **Response:**
  - HttpStatus: 201 
- **Data storage WRITE:**
  - Borrow loan

***
***

# Test cases:

> Borrow loan ✅

```
curl --verbose --data "{ \"amount\": 5000, \"borrowingDate\": \"2021-04-05\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers/28/new-loans/2

Note: Unnecessary use of -X or --request, POST is already inferred.
* Host localhost:8080 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8080...
* Connected to localhost (::1) port 8080
* using HTTP/1.x
> POST /customers/28/new-loans/2 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.13.0
> Accept: */*
> Content-Type: application/json
> Content-Length: 49
>
* upload completely sent off: 49 bytes
< HTTP/1.1 201 Created
< Server: Apache-Coyote/1.1
< Access-Control-Allow-Origin: *
< Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
< Access-Control-Allow-Headers: *
< Content-Length: 0
< Date: Tue, 08 Dec 2026 10:51:44 GMT
<
* Connection #0 to host localhost left intact
```

***

> Borrow loan with invalid inputs to trigger validation messages in an accumulated manner ✅

```
curl --verbose --data "{ \"amount\": -5000, \"borrowingDate\": \"2021-04-xx\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers/28/new-loans/2

Note: Unnecessary use of -X or --request, POST is already inferred.
* Host localhost:8080 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8080...
* Connected to localhost (::1) port 8080
* using HTTP/1.x
> POST /customers/28/new-loans/2 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.13.0
> Accept: */*
> Content-Type: application/json
> Content-Length: 50
>
* upload completely sent off: 50 bytes
< HTTP/1.1 400 Bad Request
< Server: Apache-Coyote/1.1
< Access-Control-Allow-Origin: *
< Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
< Access-Control-Allow-Headers: *
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Tue, 08 Dec 2026 10:52:28 GMT
< Connection: close
<
{"amount":"Amount should be a positive value.","borrowingDate":"Borrowing date contains invalid characters which shall be in the form of yyyy-MM-dd."}* shutting down connection #0
```