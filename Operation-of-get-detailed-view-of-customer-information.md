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
TODO
```