![548886721-d79c3aff-b7c2-4f08-8551-eac16df863ef](https://github.com/user-attachments/assets/99a8862c-15e8-4f08-bdf6-309b706489da)

***

- **Controller:** `BankTransactionController`
- **GET**  `/bank-transactions`
- **Request:**
  - Headers:
    - Accept-Type: `application/json`
- **Transformer:**
  - `BankTransactionTransformer`
- **Response:**
  - Body: `[{id: int, type: string}, ...]`
  - Headers:
    - Content-Type: `application/json`
  - HttpStatus: 200
- **Data storage READ:**
  - Get available bank transaction types

> **Endpoint request example:**

```
curl --header "Accept: application/json" --request GET http://localhost:8080/bank-transactions
```

> **Endpoint response example:**

```
[{"id":1,"type":"Deposit"},{"id":2,"type":"Withdrawal"},{"id":3,"type":"Transfer"}]
```