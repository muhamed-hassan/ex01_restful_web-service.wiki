![549432489-08a8f9f4-2ce2-4ade-8675-3b1887eaf187](https://github.com/user-attachments/assets/8fff70a0-fa3d-47d3-9910-5fc8b879ff33)

***

- **Controller:** `LoanController`
- **GET**  `/loans`
- **Request:**
  - Headers:
    - Accept-Type: `application/json`
- **Transformer:**
  - `LoanTransformer`
- **Response:**
  - Body: `[{id: int, type: string}, ...]`
  - Headers:
    - Content-Type: `application/json`
  - HttpStatus: 200
- **Data storage READ:**
  - Get available loan types

> **Endpoint request example:**

```
curl --header "Accept: application/json" --request GET http://localhost:8080/loans
```

> **Endpoint response example:**

```
[{"id":1,"type":"Personal"},{"id":2,"type":"Mortgage"},{"id":3,"type":"Student"},{"id":4,"type":"Payday"},{"id":5,"type":"Car"}]
```