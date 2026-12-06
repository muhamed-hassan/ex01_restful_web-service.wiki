![wallpaper2you_244652](https://github.com/user-attachments/assets/8910815d-09c7-46c2-8b1a-8bcd7e780772)

***

- **Controller:** `CustomerController`
- **GET**  `/customers/{customerId}/read-only-update-view`
  - customerId => int32
    - customerId is given from the stored information of the logged-in customer that resides in the frontend side.
- **Request:**
  - Headers:
    - Accept-Type: `application/json`
- **Transformer:**
  - `CustomerTransformer`
- **Response:**
  - Body: `{mobile: text, email: text, mailingAddress: text}`
  - Headers:
    - Content-Type: `application/json`
  - HttpStatus: 200
- **Data storage READ:**
  - Get update view of customer information

> **Endpoint request example:**

```
curl --header "Accept: application/json" --request GET http://localhost:8080/customers/51/read-only-update-view
```

> **Endpoint response example:**

```
{"mobile":"07700955503","email":"ethan.hunt.work@gmail.com","mailingAddress":"Westminster, London SW1A 1AA"}
```