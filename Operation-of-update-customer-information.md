![502558702](https://github.com/user-attachments/assets/80e71594-e5da-4474-88b6-2590f8375577)

***

- **Controller:** `CustomerController`
- **PUT**  `/customers/{customerId}`
  - customerId => int32
    - customerId is given from the stored information of the logged-in customer that resides in the frontend side.
- **Request:**
  - Body: `{mobile: text, email: text, mailingAddress: text}`
    - Constraints `CustomerValidator::validateCustomerUpdateModel‎(customerUpdateModel: CustomerUpdateModel)`
      - `mobile` 
        - is required
        - is invalid => Pattern `(07)[0-9]{9}`
      - `email` 
        - is required
        - is invalid => Pattern `[a-zA-Z0-9_\\.]+(\\@)[a-zA-Z0-9]+(\\.)[a-zA-Z]+`
      - `mailingAddress` 
        - is required
        - is invalid => Pattern `[a-zA-Z0-9-,\\ ]{15,250}`
  - Headers:
    - Content-Type: `application/json`
- **Response:**
  - HttpStatus: 204 
- **Data storage WRITE:**
  - Update customer information

> **Endpoint request example:** ✅

```
curl --data "{ \"mobile\": \"07700955503\", \"email\": \"ethan.hunt.work@gmail.com\", \"mailingAddress\": \"Westminster, London SW1A 1AA\" }" --header "Content-Type: application/json" --request PUT http://localhost:8080/customers/51
```

> **Endpoint response example:** ✅

```
Http status NO-CONTENT 204
```

***

# Sample of triggering validation: ❌

```
curl --data "{ \"mobile\": \"07*-*955503\", \"email\": \"ethan.hunt.work^_^gmail.com\", \"mailingAddress\": \"#-#Westminster, London SW1A 1AA\" }" --header "Content-Type: application/json" --request PUT http://localhost:8080/customers/27

{"mobile":"Mobile contains invalid characters which shall be in the form of 07123456789.","email":"Email format is invalid.","mailingAddress":"Mailing address contains invalid characters which shall contain alphanumeric characters with minimum of 15 characters and maximum of 500 characters."}
```