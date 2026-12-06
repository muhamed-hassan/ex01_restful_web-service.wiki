![548887102-e46f6f08-3780-4e07-ad47-18740a831ea0](https://github.com/user-attachments/assets/aae81bbc-fba4-4496-aaba-b9776aac5df9)

***

# [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) operations example using a [REST](https://en.wikipedia.org/wiki/Representational_state_transfer)ful [Web Service](https://en.wikipedia.org/wiki/Web_service).

An implementation of this [example](https://github.com/muhamed-hassan/relational_dbms_foundation/wiki/Full-example).

This example system will be used inside a bank via a customer.

You have to execute this [batch script](https://github.com/muhamed-hassan/ex01_restful_web-service/blob/master/batch%20scripts/init-data.bat) on your machine to simulate real data.

***

# Example on testing the web service by some real data:

### open bank account as a customer, then use the generated id of the customer in the next test cases: ✅

```
curl --data "{ \"name\": \"Ethan hunt\", \"nationalId\": \"99996999580000\", \"mobile\": \"07700955503\", \"email\": \"ethan.hunt.2020@gmail.com\", \"mailingAddress\": \"55a High Street, Hedge End, SOUTHAMPTON, SO55 4NG\", \"dateOfBirth\": \"1980-03-01\", \"balance\": \"1000\", \"joinedOn\": \"2019-06-01\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers
```

### issue a bank card as a registered customer ✅

```
curl --data "{ \"dateOfIssuance\": \"2020-01-01\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers/51/new-bank-cards/1

curl --data "{ \"dateOfIssuance\": \"2022-10-01\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers/51/new-bank-cards/2

curl --data "{ \"dateOfIssuance\": \"2023-05-01\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers/51/new-bank-cards/3

curl --data "{ \"dateOfIssuance\": \"2025-07-15\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers/51/new-bank-cards/4
```

### borrow as a loan as a registered customer ✅

```
curl --data "{ \"amount\": 5000, \"borrowingDate\": \"2021-04-05\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers/51/new-loans/2

curl --data "{ \"amount\": 10000, \"borrowingDate\": \"2022-07-08\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers/51/new-loans/3

curl --data "{ \"amount\": 15000, \"borrowingDate\": \"2023-05-14\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers/51/new-loans/1

curl --data "{ \"amount\": 8000, \"borrowingDate\": \"2024-10-03\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers/51/new-loans/4

curl --data "{ \"amount\": 7000, \"borrowingDate\": \"2025-12-25\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers/51/new-loans/4

curl --data "{ \"amount\": 12000, \"borrowingDate\": \"2026-08-09\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers/51/new-loans/5
```

### do a banking transaction as a registered customer ✅

```

curl --data "{ \"amount\": 10000, \"occurredOn\": \"2020-10-15\", \"beneficiaryAccountNumber\": \"57209461\", \"notes\": \"DEPOSIT - 1 some information about the transaction\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers/51/new-transactions/1

curl --data "{ \"amount\": 1000, \"occurredOn\": \"2020-12-05\", \"beneficiaryAccountNumber\": \"57209461\", \"notes\": \"WITHDRAWAL - 2 some information about the transaction\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers/51/new-transactions/2

curl --data "{ \"amount\": 1000, \"occurredOn\": \"2021-01-02\", \"beneficiaryAccountNumber\": \"86354275\", \"notes\": \"TRANSFER - 3 some information about the transaction\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers/51/new-transactions/3

curl --data "{ \"amount\": 1000, \"occurredOn\": \"2022-02-04\", \"beneficiaryAccountNumber\": \"15457788\", \"notes\": \"DEPOSIT - 4 some information about the transaction\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers/51/new-transactions/1

curl --data "{ \"amount\": 1000, \"occurredOn\": \"2023-04-08\", \"beneficiaryAccountNumber\": \"57209461\", \"notes\": \"WITHDRAWAL - 5 some information about the transaction\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers/51/new-transactions/2

curl --data "{ \"amount\": 1000, \"occurredOn\": \"2024-05-09\", \"beneficiaryAccountNumber\": \"70986175\", \"notes\": \"TRANSFER - 6 some information about the transaction\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers/51/new-transactions/3

curl --data "{ \"amount\": 1000, \"occurredOn\": \"2025-07-13\", \"beneficiaryAccountNumber\": \"77241634\", \"notes\": \"TRANSFER - 7 some information about the transaction\" }" --header "Content-Type: application/json" --request POST http://localhost:8080/customers/51/new-transactions/3
```

### get customer information

* read only detailed view ✅
  - `curl --header "Accept: application/json" --request GET http://localhost:8080/customers/51/read-only-detailed-view`

* read only update view ✅
  - `curl --header "Accept: application/json" --request GET http://localhost:8080/customers/51/read-only-update-view`

### update customer information ✅

```
curl --data "{ \"mobile\": \"07700955503\", \"email\": \"ethan.hunt.work@gmail.com\", \"mailingAddress\": \"Westminster, London SW1A 1AA\" }" --header "Content-Type: application/json" --request PUT http://localhost:8080/customers/51
```

***
***

# Future possible work in frontend as a practice: ⏳

Building web-frontend 🖥️ and mobile-frontend 📱 (tablet).

***

![spider-man-superhero](https://github.com/user-attachments/assets/81046992-0a69-4de1-baf1-f21e33efb79b)