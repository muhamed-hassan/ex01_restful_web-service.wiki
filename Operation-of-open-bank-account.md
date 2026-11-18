![536651019-329b493a-e6b3-4c88-bcd3-4c298f638b04](https://github.com/user-attachments/assets/b817e12b-feac-4b79-bc80-5b52299b9e59)

***

- **Controller:** `CustomerController`
- **POST**  `/customers`
- **Request:**
  - Body: `{name: text, nationalId: text, dateOfBirth: text, mobile: text, email: text, mailingAddress: text, balance: float, joinedOn: text}`
    - Constraints `CustomerValidator::validateCustomerCreateModel(customerCreateModel: CustomerCreateModel)`
      - `name` 
        - is required
        - is invalid => Pattern `[a-zA-Z\\ ]{5,250}`
      - `nationalId` 
        - is required
        - is invalid => Pattern `[0-9]{14}`
      - `dateOfBirth` 
        - is required 
        - is invalid => Pattern `yyyy-MM-dd`
      - `mobile` 
        - is required
        - is invalid => Pattern `(07)[0-9]{9}`
      - `email` 
        - is required
        - is invalid => Pattern `[a-zA-Z0-9_\\.]+(\\@)[a-zA-Z0-9]+(\\.)[a-zA-Z]+`
      - `mailingAddress` 
        - is required
        - is invalid => Pattern `[a-zA-Z0-9-,\\ ]{15,250}`
      - `balance` 
        - is required 
        - is invalid when it does not equal to 1000
        - **Note:** balance will be entered manually as a value of 1,000 £.
      - `joinedOn` 
        - is required 
        - is invalid => Pattern `yyyy-MM-dd`
        - **Note:** joinedOn will be entered from the frontend side using the code not a human.
  - Headers:
    - Content-Type: `application/json`
- **Transformer**
  - CustomerTransformer
- **Response:**
  - HttpStatus: 201 
- **Data storage WRITE:**
  - Open bank account

> **Endpoint request example:** ✅

```
curl --data "{ \"name\": \"Ethan hunt\", \"nationalId\": \"99996999580000\", \"mobile\": \"07700955503\", \"email\": \"ethan.hunt.2020@gmail.com\", \"mailingAddress\": \"55a High Street, Hedge End, SOUTHAMPTON, SO55 4NG\", \"dateOfBirth\": \"1980-03-01\", \"balance\": \"1000\", \"joinedOn\": \"2019-06-01\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers
```

> **Endpoint response example:** ✅

```
Http status CREATED 201
```

***

# Sample of triggering validation: ❌

```
curl --data "{ \"name\": \"Ethan hunt55\", \"nationalId\": \"9996999580000\", \"mobile\": \"xx700955503\", \"email\": \"ethan.hunt.2020**gmail.com\", \"mailingAddress\": \"*55a High Street, Hedge End, SOUTHAMPTON, SO55 4NG\", \"dateOfBirth\": \"200p-03-01\", \"balance\": \"500\", \"joinedOn\": \"20*k-06-01\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers


{"name":"Name contains invalid characters which shall contain letters with minimum of 5 characters and maximum of 250 characters.","nationalId":"National ID contains invalid characters which shall contain 14 digits only.","mobile":"Mobile contains invalid characters which shall be in the form of 07123456789.","email":"Email format is invalid.","mailingAddress":"Mailing address contains invalid characters which shall contain alphanumeric characters with minimum of 15 characters and maximum of 500 characters.","dateOfBirth":"Date of birth contains invalid characters which shall be in the form of yyyy-MM-dd.","balance":"Initial balance should be 1,000.0 £","joinedOn":"Date of joining-on contains invalid characters which shall be in the form of yyyy-MM-dd."}
```