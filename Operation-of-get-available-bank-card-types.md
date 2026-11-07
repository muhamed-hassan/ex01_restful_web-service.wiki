- **Controller:** `BankCardController`
- **GET**  `/bank-cards`
- **Request:**
  - Headers:
    - Accept-Type: `application/json`
- **Transformer:**
  - `BankCardTransformer`
- **Response:**
  - Body: `[{id: int, type: string}, ...]`
  - Headers:
    - Content-Type: `application/json`
  - HttpStatus: 200
- **Data storage READ:**
  - Get available bank card types

> **Endpoint request example:**

```
curl --header "Accept: application/json" --request GET http://localhost:8080/bank-cards
```

> **Endpoint response example:**

```
[{"id":1,"type":"Debit card"},{"id":2,"type":"Credit card"},{"id":3,"type":"Prepaid card"},{"id":4,"type":"Virtual card"}]
```