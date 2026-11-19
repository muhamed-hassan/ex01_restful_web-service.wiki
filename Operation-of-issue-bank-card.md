![549825903-2c1b023d-b4d4-46eb-8492-602eb1336290](https://github.com/user-attachments/assets/44888920-b292-4bcd-8f81-87bd85cd4b99)

***

- **Controller:** `CustomerController`
- **POST**  `/customers/{customerId}/new-bank-cards/{bankCardTypeId}`
  - customerId => int32
    - customerId is given from the stored information of the logged-in customer that resides in the frontend side.
  - bankCardTypeId => int32
    - the customer has to select the desired bank card type to get its id later using the frontend.
- **Request:**
  - Body: `{dateOfIssuance: text}`
    - Constraints `CustomerValidator::validateNewBankCardCreateModel(newBankCardCreateModel: NewBankCardCreateModel)`
      - `joinedOn` 
        - is required
        - is invalid => Pattern `yyyy-MM-dd`
        - **Note:** dateOfIssuance will be entered from the frontend side using the code not a human.
  - Headers:
    - Content-Type: `application/json`
- **Transformer**
  - IssuedBankCardTransformer
- **Response:**
  - HttpStatus: 201 
- **Data storage WRITE:**
  - Issue bank card

> **Endpoint request example:** ✅

```
curl --data "{ \"dateOfIssuance\": \"2020-01-01\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers/51/new-bank-cards/1
```

> **Endpoint response example:** ✅

```
Http status CREATED 201
```

***

# Sample of triggering validation: ❌

```
curl --data "{ \"dateOfIssuance\": \"20xx-01-01\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers/27/new-bank-cards/1

{"dateOfIssuance":"Date of issuance contains invalid characters which shall be in the form of yyyy-MM-dd."}
```