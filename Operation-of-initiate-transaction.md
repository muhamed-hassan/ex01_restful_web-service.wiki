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

> **Endpoint request example:** ✅

```
curl --data "{ \"amount\": 10000, \"occurredOn\": \"2020-10-15\", \"beneficiaryAccountNumber\": \"57209461\", \"notes\": \"DEPOSIT - 1 some information about the transaction\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers/51/new-transactions/1
```

> **Endpoint response example:** ✅

```
Http status CREATED 201
```

***

# Sample of triggering validation: ❌

```
curl --data "{ \"amount\": -55, \"occurredOn\": \"20xx-10-15\", \"beneficiaryAccountNumber\": \"xx57209461\", \"notes\": \"*-* DEPOSIT - 1 some information about the transaction\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers/27/new-transactions/1

{"amount":"Amount should be a positive value.","occurredOn":"Date of occurred-on contains invalid characters which shall be in the form of yyyy-MM-dd.","beneficiaryAccountNumber":"Beneficiary account number contains invalid characters which shall consist of 8 digits.","notes":"Notes contains invalid characters which shall contain alphanumeric characters with minimum of 50 characters and maximum of 1000 characters."}
```