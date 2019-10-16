# CA Service - API

# 유의 사항
- 현재 회원가입 단계 및 통신은 익명계정 가입 기능 지원을 위해 현 3단계(인증요청, 인증확인, 회원가입)를 1단계로 단순화 하는 작업이 반영될 예정입니다.
- 회원가입 단계가 단순화 된 이후에는 별도의 인증을 위한 통신이 추가됩니다.
- CA에 등록된 정보를 수정하기 위해서는 상호인증을 진행해야 합니다.
- CA URL
    https://ca.symverse.com
# 회원가입
## 인증번호 요청
    POST https://{CA_URL}/ca/v1/verification/sms/{Phone_Number}

**Path**

- 인증을 요청할 휴대폰 번호

**Parameters**

- 없음

**Request**

- 없음

**Response**
**Payload**

| Key               | Type    | Value     |
| ----------------- | ------- | --------- |
| httpStatus        | String  | OK        |
| message           | String  | success   |
| result            | Object  |           |
| : id              | Integer | 인증 식별용 ID |
| : verificationNum | String  | 인증 확인 코드  |

    {
        "httpStatus": "OK",
        "message": "success",
        "result": {
            "id": 2762,
            "verificationNum": "63461"
        }
    }
## 인증번호 확인
    POST https://{CA_URL}/ca/v1/confirmVerificationNum

**Path**

- 없음

**Parameters**

- 없음

**Request**
**Payload**

| Key             | Type   | Value     |
| --------------- | ------ | --------- |
| id              | String | 인증 식별용 ID |
| verificationNum | String | 인증 확인 코드  |

    {
        "id": "2762",
        "verificationNum": "63461"
    }

**Response**
**Payload**

| Key        | Type   | Value   |
| ---------- | ------ | ------- |
| httpStatus | String | OK      |
| message    | String | success |
| result     | String | 서버 메시지  |

    {
        "httpStatus": "OK",
        "message": "success",
        "result": "인증번호 확인"
    }
## 회원가입
    POST https://{CA_URL}/ca/v1/citizenInfo

**Path**

- 없음

**Parameters**

- 없음

**Request**
**Payload**

| Key              | Type   | Value                                                                              |
| ---------------- | ------ | ---------------------------------------------------------------------------------- |
| id               | String | 인증 식별용 ID                                                                          |
| mobileNum        | String | 인증 요청한 휴대전화 번호                                                                     |
| publicKeyHash    | String | 개인키를 생성한 후 만들어진 PublicKey Hash (PublicKey → SHA-3 256 → Latest 20Bytes) |
| userNm           | String | 사용자 이름(닉네임)                                                                        |
| verificationType | String | 인증 식별 요청을 진행한 타입 (CELL_PHONE or EMAIL)                                            |

    {
        "id": "2762",
        "mobileNum": "821569477584737",
        "publicKeyHash": "91c66ab568501d9ea99bdad2e77b6ba78741c90d",
        "userNm": "테스터",
        "verificationType": "CELL_PHONE"
    }

**Response**
**Payload**

| Key                 | Type          | Value                                                                                            |
| ------------------- | ------------- | ------------------------------------------------------------------------------------------------ |
| httpStatus          | String        | OK                                                                                               |
| message             | String        | success                                                                                          |
| : symId             | String        | SymID                                                                                            |
| : citizenBlockList  | Array[Object] | CA에서 관리하는 SymID의 정보 레코드 전체, <br>GSym(Blockchain-Node) JSON RPC API 중 [citizen_getCitizenBySymId](https://github.com/symverse-lab/Document/wiki/JSON-RPC-API#citizen_getcitizenbysymid)을 이용해서 블록체인에서 동일한 정보를 얻을 수 있다. |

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
# 사용자 인증
 - 단방향 인증<br>
  *Step 1. Nonce 요청*<br>
  *Step 2. 계정 서명 전송*

 - 상호인증<br>
  *Step 1. Nonce 요청*<br>
  *Step 2. 서버 서명 확인*<br>
  *Step 3. 계정 서명 전송*<br>


# 회원정보 변경
 - 회원 기본 정보 변경<br>
  *Step 1. 상호인증*<br>
  *Step 2. 회원 정보 전송*

 - 계정 잠금 요청<br>
  *Step 1. 상호인증*<br>
  *Step 2. 계정 잠금 요청*

 - 계정 잠금 해제<br>
  *Step 1. 상호인증*<br>
  *Step 2. 계정 잠금 해제 요청* (요청만 수행하며 해제 처리는 CA에서 별도의 확인 절차를 통해 진행)

