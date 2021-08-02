<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


  - [General API Information](#general-api-information)
  - [HTTP Return Codes](#http-return-codes)
  - [Error Codes](#error-codes)
  - [General API Information](#general-api-information)
- [Wallet management API](#wallet-management-api)
  - [Account management requests](#/api/auth)
    - [`POST` New user registration](#/auth)
    - [`POST` Password change](#/auth/change)
    - [`GET` Request for security agreements](#/auth/documents)
    - [`DELETE` Delete account](#/auth/delete)
    - [`POST` Generate private key](#/auth/privateKey)
    - [`POST` Update token](#/auth/token)
  - [Order requests](#/api/order)
    - [`GET` Request for transaction orde generation](#/order)
    - [`POST` Order for cruptocurrency buy](#/order/purchase)
    - [`POST` Order for cruptocurrency sell](#/order/sell)
  - [Enable/Disable external wallets](#/api/otherCrypto)
    - [`POST` Enable external wallet](#/otherCrypto-post)
    - [`DELETE` Disableexternal wallet](#/otherCrypto-delete)
  - [Request for rate information](#/api/rate)
    - [`GET` Get top50 cryptocurrencies' information](#/rate)
    - [`GET` Selected cryptocurrency to dollar rate](#/rate/dollar)
    - [`GET` Selected cryptocurrency to zam rate](#/rate/zam)
  - [Amount information](#/api/amount)
    - [`GET` Balanca check on all connected wallets](#/amount)
  - [History](#/api/history)
    - [`GET` Transaction history for selected wallet](#/history)
  - [Notifications management](#/api/notifications)
    - [`GET` Update notifications](#/notifications)
  - [Calculation requests](#/api/calculation)
    - [`GET` Transaction information request](#/calculation)


# ZAM.IO API
The Zam.io API that serves for creating and managing Your wallet:
* Registration and account management
* Cryptocurrency buy/sell orders
* Working with external wallets
* Ability to update rate information
# Wallet management API
The endpoint stands for wallet management as account management, ordering transactions, adding/deleting external wallets and etc..
## Account management requests
### New User registration

New user registration request. Request fields:

* phone(string): User’s phone number. Should contain at least 10 characters.
* fullName(string): User’s full name(Surname, Name, Patronymic/Middle Name).
* refCode(string): The referral code that user received if was invited.
* codeRequest(object): Subrequest for number verification. Contains “phone” field that was mentioned above.

Request example:

    {
      "phone": "0647744360",
      "fullName": "tempor laboris ipsum esse",
      "refCode": "ullamco",
      "codeRequest": 
      {
       "phone": "62038729829242"
      }
    }
    


Response example:


    {
     "meta": 
     {
      "status": "OK",
      "message": "Success"
     },
     "data": 
     {
      "passportMessage": "adipisicing in",
      "agreement": 
      {
       "id": "173e4567-e89b-12d3-a456-426624174000",
       "name": "Security agreement",
       "url": "/api/auth/documents/173e4567-e89b-12d3-a456-426614174000"
      }
     }
    }

### Password change
Simple password change request.

Request example:
```json
    {
     "oldPassword": "ut proident",
     "newPassword": "sit laborum proident nisi do"
    }
```
Response example:

    {
     "meta": 
     {
      "status": "OK",
      "message": "Success"
     }
    }
### Request for security agreement
Security agreement for user to accept.

Request example:

```
 GET https://zam.io/api/auth/documents/:documentId
```
Response example:
```
{
response need to change
}
```
### Delete account
Request to delete authorized account.

Request example:
```
DELETE https://zam.io/api/auth/delete
```
Response example:

```json
{
 "meta": {
  "status": "OK",
  "message": "Success"
 },
 "data": {}
}
```
### Generate private key
Request for Zam wallet's private key generation

Requeste example:
```json
{}
```
Response example:
```json
{
 "meta": {
  "status": "OK",
  "message": "Success"
 },
 "data": {
  "privateKey": "sint ut mollit occaecat dolore"
 }
}
```
### Update token
Request for authorization token. Contains 4 fields (all are string type):
* token: Last expired token
* deviceId: Device’s UUID
* login: User’s login
* password: Hash of user’s password
Requeste example:
```json
{
    "token": "irure ut eiusmod in",
    "deviceId": "amet d",
    "login": "velit consectetur ut irure",
    "password": "in ut et"
}
```
Response example:
```json
{
 "meta": {
  "status": "OK",
  "message": "Success"
 },
 "data": {
  "token": "esse ullamco amet nostrud",
  "agreement": {
   "id": "173e4567-e89b-12d3-a456-426624174000",
   "name": "Security agreement",
   "url": "/api/auth/documents/173e4567-e89b-12d3-a456-426614174000"
  }
 }
}
```

## Order requests
### Request for transaction order generation

Request for transaction order to buy/sell cryptocurrency. Headers of request are described below
Here should be table
Request example:
```
GET https://zam.io/api/order?priority=MEDIUM&blockchainFrom=doadipisicing&blockchainTo=doadipisicing&addressContractFrom=doadipisicing&addressContractTo=doadipisicing&adressFrom=doadipisicing&addressTo=doadipisicing&amount=doadipisicing&paymentRestrictionTransaction=doadipisicing
```
Response example:
```json
{
 "meta": {
  "status": "OK",
  "message": "Success"
 },
 "data": {
  "blockchainFrom": "non consequat",
  "blockchainTo": "laboris aute velit",
  "addressTo": "veniam magna sunt",
  "amount": "veniam qui enim Excepteur",
  "dateCreate": "deserunt aliquip",
  "addressContractFrom": "est laboris aliqua ut do",
  "addressContractTo": "ex velit",
  "adressFrom": "ad",
  "currency": "officia ut deserunt ullamco"
 }
}
```
