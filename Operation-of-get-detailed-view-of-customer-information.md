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

> **Endpoint request example:**

```
curl --header "Accept: application/json" --request GET http://localhost:8080/customers/51/read-only-detailed-view
```

> **Endpoint response example:**

```
{"name":"Ethan hunt","nationalId":"99996999580000","dateOfBirth":"1980-03-01","mobile":"07700955503","email":"ethan.hunt.work@gmail.com","mailingAddress":"Westminster, London SW1A 1AA","iban":"GB29NWBK60161357209461","balance":5000.0,"joinedOn":"2019-06-01","last5IssuedBankCards":[{"id":1,"dateOfIssuance":"2020-01-01","type":"Debit card"},{"id":2,"dateOfIssuance":"2022-10-01","type":"Credit card"},{"id":3,"dateOfIssuance":"2023-05-01","type":"Prepaid card"},{"id":4,"dateOfIssuance":"2025-07-15","type":"Virtual card"}],"last5BorrowedLoans":[{"id":1,"amount":5000.0,"borrowingDate":"2021-04-05","type":"Mortgage"},{"id":2,"amount":10000.0,"borrowingDate":"2022-07-08","type":"Student"},{"id":3,"amount":15000.0,"borrowingDate":"2023-05-14","type":"Personal"},{"id":4,"amount":8000.0,"borrowingDate":"2024-10-03","type":"Payday"},{"id":5,"amount":7000.0,"borrowingDate":"2025-12-25","type":"Payday"}],"last5Transactions":[{"id":4,"amount":10000.0,"occurredOn":"2020-10-15","type":"Deposit"},{"id":5,"amount":1000.0,"occurredOn":"2020-12-05","type":"Withdrawal"},{"id":6,"amount":1000.0,"occurredOn":"2021-01-02","type":"Transfer"},{"id":7,"amount":1000.0,"occurredOn":"2022-02-04","type":"Deposit"},{"id":8,"amount":1000.0,"occurredOn":"2023-04-08","type":"Withdrawal"}]}
```