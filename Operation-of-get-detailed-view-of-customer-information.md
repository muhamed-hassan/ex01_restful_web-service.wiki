![sky-island](https://github.com/user-attachments/assets/26acc097-1095-4e77-ab85-0eb482c7c39b)

***

- **Controller:** `CustomerController`
- **GET**  `/customers/{customerId}/read-only-detailed-view`
  - customerId => int32
    - customerId is given from the stored information of the logged-in customer that resides in the frontend side.
- **Request:**
  - Headers:
    - Accept-Type: `application/json`
- **Transformer:**
  - `CustomerTransformer`
- **Response:**
  - Body: `{name: text, nationalId: text, dateOfBirth: text, mobile: text, email: text, mailingAddress: text, iban: text, balance: float, joinedOn: text, last5IssuedBankCards: [{id: int32, dateOfIssuance: text, type: text}, ...], last5BorrowedLoans: [{id: int32, amount: float, borrowingDate: text, type: text}, ...], last5Transactions: [{id: int32, amount: float, occurredOn: text, type: text}, ...]}`
  - Headers:
    - Content-Type: `application/json`
  - HttpStatus: 200
- **Data storage READ:**
  - Get detailed view of customer information

***
***

# Test case:

> Get detailed view of customer information ✅

```
curl --verbose --header "Accept: application/json" --request GET http://localhost:8080/customers/28/read-only-detailed-view

Note: Unnecessary use of -X or --request, GET is already inferred.
* Host localhost:8080 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8080...
* Connected to localhost (::1) port 8080
* using HTTP/1.x
> GET /customers/28/read-only-detailed-view HTTP/1.1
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
< Date: Tue, 08 Dec 2026 11:14:32 GMT
<
{"name":"Ethan hunt","nationalId":"99996999580000","dateOfBirth":"1980-03-01","mobile":"07700955503","email":"ethan.hunt.2020@gmail.com","mailingAddress":"55a High Street, Hedge End, SOUTHAMPTON, SO55 4NG","iban":"GB29NWBK60161388629000","balance":5000.0,"joinedOn":"2019-06-01","last5IssuedBankCards":[{"id":1,"dateOfIssuance":"2020-01-01","type":"Debit card"},{"id":2,"dateOfIssuance":"2020-01-01","type":"Debit card"},{"id":3,"dateOfIssuance":"2022-10-01","type":"Credit card"},{"id":4,"dateOfIssuance":"2023-05-01","type":"Prepaid card"},{"id":5,"dateOfIssuance":"2025-07-15","type":"Virtual card"}],"last5BorrowedLoans":[{"id":1,"amount":5000.0,"borrowingDate":"2021-04-05","type":"Mortgage"},{"id":2,"amount":5000.0,"borrowingDate":"2021-04-05","type":"Mortgage"},{"id":3,"amount":10000.0,"borrowingDate":"2022-07-08","type":"Student"},{"id":4,"amount":15000.0,"borrowingDate":"2023-05-14","type":"Personal"},{"id":5,"amount":8000.0,"borrowingDate":"2024-10-03","type":"Payday"}],"last5Transactions":[{"id":1,"amount":10000.0,"occurredOn":"2020-10-15","type":"Deposit"},{"id":2,"amount":10000.0,"occurredOn":"2020-10-15","type":"Deposit"},{"id":3,"amount":1000.0,"occurredOn":"2020-12-05","type":"Withdrawal"},{"id":4,"amount":10000.0,"occurredOn":"2020-10-15","type":"Deposit"},{"id":5,"amount":1000.0,"occurredOn":"2020-12-05","type":"Withdrawal"}]}* Connection #0 to host localhost left intact
```