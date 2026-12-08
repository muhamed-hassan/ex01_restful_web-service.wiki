![pexels-photo-210186](https://github.com/user-attachments/assets/b0845f4f-50b4-4666-b522-0103b09a4368)

***

- **Controller:** `CustomerController`
- **POST**  `/customers/{initiatorId}/new-transactions/{bankTransactionTypeId}`
  - initiatorId => int32
    - initiatorId is given from the stored information of the logged-in customer that resides in the frontend side.
  - bankTransactionTypeId => int32
    -  the customer has to select the desired bank transaction type to get its id later using the frontend.
- **Request:**
  - Body: `{amount: float, occurredOn: text, beneficiaryAccountNumber: text, notes: text}`
    - Constraints `CustomerValidator::validateNewTransactionCreateModel(newTransactionCreateModel: NewTransactionCreateModel)`
      - `amount`
        - Amount should be a positive value.
      - `occurredOn` 
        - is required
        - is invalid => Pattern `yyyy-MM-dd`
        - **Note:** occurredOn will be entered from the frontend side using the code not a human.
      - `beneficiaryAccountNumber`
        - is required
        - is invalid => Pattern `[1-9]{1}[0-9]{7}` - a text consisting of 8 digits that does not start with zero
      - `notes`
        - is required
        - is invalid => Pattern `[a-zA-Z0-9-,\\ ]{50,1000}`
  - Headers:
    - Content-Type: `application/json`
- **Transformer**
  -  InitiatedTransactionTransformer
- **Response:**
  - HttpStatus: 201 
- **Data storage WRITE:**
  - Initiate transaction

***
***

# Test cases:

> Initiate transaction ✅

```
curl --verbose --data "{ \"amount\": 10000, \"occurredOn\": \"2020-10-15\", \"beneficiaryAccountNumber\": \"57571631\", \"notes\": \"DEPOSIT - 1 some information about the transaction\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers/28/new-transactions/1

Note: Unnecessary use of -X or --request, POST is already inferred.
* Host localhost:8080 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8080...
* Connected to localhost (::1) port 8080
* using HTTP/1.x
> POST /customers/28/new-transactions/1 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.13.0
> Accept: */*
> Content-Type: application/json
> Content-Length: 150
>
* upload completely sent off: 150 bytes
< HTTP/1.1 201 Created
< Server: Apache-Coyote/1.1
< Access-Control-Allow-Origin: *
< Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
< Access-Control-Allow-Headers: *
< Content-Length: 0
< Date: Tue, 08 Dec 2026 10:58:02 GMT
<
* Connection #0 to host localhost left intact
```

***

> Initiate transaction with invalid inputs to trigger validation messages in an accumulated manner ✅

```
curl --verbose --data "{ \"amount\": -10000, \"occurredOn\": \"20xx-10-15\", \"beneficiaryAccountNumber\": \"575v_v631\", \"notes\": \"DEPOSIT - 1 ^x^ information about the transaction\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers/28/new-transactions/1

Note: Unnecessary use of -X or --request, POST is already inferred.
* Host localhost:8080 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8080...
* Connected to localhost (::1) port 8080
* using HTTP/1.x
> POST /customers/28/new-transactions/1 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.13.0
> Accept: */*
> Content-Type: application/json
> Content-Length: 149
>
* upload completely sent off: 149 bytes
< HTTP/1.1 400 Bad Request
< Server: Apache-Coyote/1.1
< Access-Control-Allow-Origin: *
< Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
< Access-Control-Allow-Headers: *
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Tue, 08 Dec 2026 10:59:56 GMT
< Connection: close
<
{"beneficiaryAccountNumber":"Beneficiary account number contains invalid characters which shall consist of 8 digits.","amount":"Amount should be a positive value.","notes":"Notes contains invalid characters which shall contain alphanumeric characters with minimum of 50 characters and maximum of 1000 characters.","occurredOn":"Date of occurred-on contains invalid characters which shall be in the form of yyyy-MM-dd."}* shutting down connection #0
```