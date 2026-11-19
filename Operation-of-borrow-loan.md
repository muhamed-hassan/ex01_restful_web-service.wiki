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

> **Endpoint request example:** ✅

```
curl --data "{ \"amount\": 5000, \"borrowingDate\": \"2021-04-05\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers/51/new-loans/2
```

> **Endpoint response example:** ✅

```
Http status CREATED 201
```

***

# Sample of triggering validation: ❌

```
curl --data "{ \"amount\": -5000, \"borrowingDate\": \"20xx-04-05\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers/27/new-loans/2

{"amount":"Amount should be a positive value.","borrowingDate":"Borrowing date contains invalid characters which shall be in the form of yyyy-MM-dd."}
```