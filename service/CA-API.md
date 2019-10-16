

# Notice
- Current membership registration process and call will streamline the current three phases (authentication request, certification verification, membership registration) into one step to support the anonymous account registration function.
- After the registration step is streamlined, additional call for authentication will be added later.
- Mutual Authentication is required to modify the information registered with the CA..
- CA URL
    https://ca.symverse.com
# Membership Registration
## Request verification number
    POST https://{CA_URL}/ca/v1/verification/sms/{Phone_Number}

**Path**

- Mobile number to request verification

**Parameters**

- null

**Request**

- null

**Response**
**Payload**

| Key               | Type    | Value                                 |
| ----------------- | ------- | ------------------------------------- |
| httpStatus        | String  | OK                                    |
| message           | String  | success                               |
| result            | Object  |                                       |
| : id              | Integer | Verification ID for identification    |
| : verificationNum | String  | Confirmation verification code        |
```json
    {
        "httpStatus": "OK",
        "message": "success",
        "result": {
            "id": 2762,
            "verificationNum": "63461"
        }
    }
```    
## Confirmation verification
    POST https://{CA_URL}/ca/v1/confirmVerificationNum

**Path**

- null

**Parameters**

- null

**Request**
**Payload**

| Key             | Type   | Value                              |
| --------------- | ------ | ---------------------------------- |
| id              | String | Verification ID for identification |
| verificationNum | String | Confirmation verification code     |
```json
    {
        "id": "2762",
        "verificationNum": "63461"
    }
```
**Response**
**Payload**

| Key        | Type   | Value           |
| ---------- | ------ | --------------- |
| httpStatus | String | OK              |
| message    | String | Success         |
| result     | String | Server message  |
```json
    {
        "httpStatus": "OK",
        "message": "Success",
        "result": "Confirm verification code"
    }
```    
## Member Registration
    POST https://{CA_URL}/ca/v1/citizenInfo

**Path**

- null

**Parameters**

- null

**Request**
**Payload**

| Key              | Type   | Value                                                                                             |
| ---------------- | ------ | ------------------------------------------------------------------------------------------------- |
| id               | String | Verification ID for identification                                                                |
| mobileNum        | String | Mobile number requested for verification                                                          |
| publicKeyHash    | String | Generated PublicKey Hash after creating private key (PublicKey → SHA-3 256 → Latest 20Bytes)      |
| userNm           | String | user name (nickname)                                                                              |
| verificationType | String | Type of request proceeded for id verification (CELL_PHONE or EMAIL)                               |
```json
    {
        "id": "2762",
        "mobileNum": "821569477584737",
        "publicKeyHash": "91c66ab568501d9ea99bdad2e77b6ba78741c90d",
        "userNm": "Tester",
        "verificationType": "CELL_PHONE"
    }
```
**Response**
**Payload**

| Key                 | Type          | Value                                                                                            |
| ------------------- | ------------- | ------------------------------------------------------------------------------------------------ |
| httpStatus          | String        | OK                                                                                               |
| message             | String        | Success                                                                                          |
| : symId             | String        | SymID                                                                                            |
| : citizenBlockList  | Array[Object] | Full record of SymID managed by CA, <br>It can retreive information that are later added to the blockchain via [citizen_getCitizenBySymId](https://github.com/symverse-lab/Document/wiki/JSON-RPC-API#citizen_getcitizenbysymid) in GSym(Blockchain Node)  JSON RPC API. |
```json
    {
        "httpStatus": "OK",
        "message": "success",
        "result": {
            "symId": "00025ba7bc8d9c870002",
            "citizenBlockList": [
                {
                    "id": 2346,
                    "citizenId": "00025ba7bc8d9c87",
                    "seqNum": "0002",
                    "publicKeyHash": "91c66ab568501d9ea99bdad2e77b6ba78741c90d",
                    "role": "General",
                    "verificationFlag": "CELL_PHONE",
                    "state": "ACTIVE",
                    "credit": "00",
                    "country": "KOREA_REPUBLIC_OF",
                    "refCode": "01000002",
                    "notBefore": "20190926",
                    "notAfter": "20200926",
                    "delYn": "N",
                    "creId": "CA",
                    "creDtt": "2019-09-26T05:59:49.873",
                    "updId": null,
                    "updDtt": "2019-09-26T05:59:49.873"
                }
            ]
        }
    }
```    
# User Verification
 - One-way verification<br>
  *Step 1. Request nonce*<br>
  *Step 2. Send account signature*

 - Mutual Authentication<br>
  *Step 1. Request nonce*<br>
  *Step 2. Confirm server signature*<br>
  *Step 3. Send account signature*<br>


# Modify membership information
 - Change basic information of a member account<br>
  *Step 1. Mutual Authentication*<br>
  *Step 2. Send memer information*

 - Request account lockout<br>
  *Step 1. Mutual Authentication*<br>
  *Step 2. Request account lockout*

 - Request for unlock<br>
  *Step 1. Mutual Authentication*<br>
  *Step 2. Request to dimiss lock account* (Perform only upon request and unlock process is conducted by a separate verification process from the CA.)

