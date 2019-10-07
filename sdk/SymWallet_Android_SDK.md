# SymWallet Application SDK 0.4.1

# Android
- 버전 : 0.4.1
- 작성일
    - 2019년 8월 9일
    - 2019년 8월 12일
    - 2019년 8월 22일
    - 2019년 8월 26일
    - 2019년 8월 27일
    - 2019년 8월 28일
    - 2019년 9월 2일 [+SymWallet Application SDK 0.3.1](https://paper.dropbox.com/doc/SymWallet-Application-SDK-0.3.1-2XDa2Cc7ySaln502zd3px) 
    - 2019년 9월 27일 [+SymWallet Application SDK 0.4.0](https://paper.dropbox.com/doc/SymWallet-Application-SDK-0.4.0-QrM6nPWzTM9r2flNbcORj) 
    - 2019년 10월 4일
- 수정일 : 2019년 10월 4일
- 작성자 : 공지훈 책임 (와이즈엠 글로벌)
# 개요
- SymWallet의 기능을 사용하여 결제 및 송금을 처리하고, 서드파티 로그인을 할 수 있는 기능을 제공합니다.
- 모든 SDK의 기능은 **App에서 요청** -> **SymWallet에서 처리** -> **응답 전달**의 과정을 거치므로 즉각적인 응답이 불가능하기 때문에 Receiver를 통해 응답을 전달합니다.
# SDK 사용 설정
## AndroidManifest.xml
    <!--
        {appId} : 요청하는 App에 발급된 ID
        예) <meta-data android:name="SymAppID" android:value="aBs3hLh5ei0K"/>
    -->
    <meta-data android:name="SymAppID" android:value="{appId}"/>
    
    <!--
        요청에 대한 응답을 받을 리시버 구성
    -->
    <receiver android:name="com.symverse.symwallet.sdk.SymWalletResultReceiver"
        android:exported="true">
    
        <intent-filter>
            <action android:name="com.symverse.symwallet.sdk.SymWalletResultReceiver_{appId}" />
        </intent-filter>
    
    </receiver>
# 요청에 대한 응답 받기
## CustomServiceReceiver.java
    @Override
    public void onReceive(RequestId requestId, WalletAPI.API api, SendData sendData, ReceiveData receiveData) {
        if (receiveData.getStatus().equals("success")) {
            // 성공 처리
            switch(sendData.getApi()) {
                case SymSDK.WalletAPI.API.SEND : {
                    // receiveData.getResult() - TxHash(String)
                }
                break;
                case SymSDK.WalletAPI.API.PAID : {
                    // receiveData.getResult() - TxHash(String)
                }
                break;
                case SymSDK.WalletAPI.API.SIGNIN : {
                    // receiveData.getResult() - Signature(JSON String)
                }
                break;
                case SymSDK.WalletAPI.API.SIGN_DATA : {
                    // receiveData.getResult() - Signature(JSON String)
                }
                break;
                case SymSDK.WalletAPI.API.VERIFYING_SIGN : {
                    // receiveData.getResult() - VerifyResult(JSON String)
                }
                break;
                case SymSDK.WalletAPI.API.LIST_KEYSTORE : {
                    // receiveData.getResult() - KeyStoreInfo(JSON String)
                }
                break;
                case SymSDK.WalletAPI.API.EXPORT_KEY : {
                    switch (sendData.getExportMode()) {
                        case SymSDK.WalletAPI.ExportMode.PATH : {
                            // receiveData.getResult() - FilePath(String)
                        }
                        break;
                        case SymSDK.WalletAPI.ExportMode.CONTENT : {
                            // receiveData.getResult() - KeyStore(JSON String)
                        }
                        break;
                    }
                }
                break;
            }
        } else {
            // 실패 처리
        }
    }
# SymWallet API
- SymWallet을 사용할 수 있는 기능을 제공합니다.
## Send
- SymWallet을 사용하여 송금하는 기능을 제공합니다.
- 송금액은 Decimal Scale이 적용되어 있지 않으므로 Decimal Scale을 전달 값에 직접 넣어주어야 합니다. 예, SYM "1" -> "1000000000000000000"
    void send(Context, Receiver, String, String, String)

**Parameters**

| Parameter | Note                                                    |
| --------- | ------------------------------------------------------- |
| context   | 현재 실행되는 App의 Context                                    |
| receiver  | WalletServiceReceiver 인터페이스를 구현한 Callback을 처리할 Receiver |
| walletId  | SymWallet에서 사용되는 코인 및 토큰을 관리하는 단위 ID                    |
| toAddress | 선택한 WalletID와 같은 네트워크상에 존재하는 (혹은 거래 중인) 계정 주소           |
| value     | 송금할 금액. Decimal Scale을 적용하지 않은 값을 String 타입으로 입력.       |

**Code**

    SymSDK.WalletAPI.send(accplicationContext, callbackReceiver, "0x010000000002", "0x00020000000000000002", "1000000000000000000")
## Paid
- SymWallet을 사용하여 결제하는 기능을 제공합니다.
- 결제 정보를 표시하기 위하여 상점의 ID와 상점의 이름, 상품의 이름 등이 추가적으로 전달되어야 하며, 특히 실제 결제 가격은 `value * quantities - discount`으로 결정되므로 결제되는 금액의 오류가 없도록 정확한 전달이 필요합니다.
- 가격 및 할인금액은 Decimal Scale이 적용되어 있습니다. 소수점을 포함하여 입력 가능합니다.
    void paid(Context, Receiver, String, String, String, String, String, String, String, String, String)

**Parameters**

| Parameter  | Note                                                                        |
| ---------- | --------------------------------------------------------------------------- |
| context    | 현재 실행되는 App의 Context                                                        |
| receiver   | WalletServiceReceiver 인터페이스를 구현한 Callback을 처리할 Receiver                     |
| storeId    | 상점의 ID                                                                      |
| storeName  | 상점의 이름                                                                      |
| itemId     | 상품의 ID                                                                      |
| itemName   | 상품의 이름                                                                      |
| walletId   | SymWallet에서 사용되는 코인 및 토큰을 관리하는 단위 ID                                        |
| toAddress  | 선택한 WalletID와 같은 네트워크상에 존재하는 (혹은 거래 중인) 계정 주소                               |
| value      | 상품 1개의 가격. Decimal Scale이 적용된 값을 String 타입으로 입력. 예, SYM "1" -> "1" 또는 "1.0” |
| quantities | 상품의 개수. 결제 진행시 `value * quantities - discount`로 결제금액이 책정 됨                  |
| discount   | 할인 금액 (추후적용)                                                                |

**Code**

    SymSDK.WalletAPI.paid(accplicationContext, callbackReceiver, "0x010000000002", "심스토어", "item_0100012", "심카페 아메리카노", "0x010000000002", "0x00020000000000000002", "15", "2", "1")
## SignIn
- SymWallet을 사용하여 계정 연동 데이터를 생성합니다.
- 지갑에서 선택한 키스토어로 연동 데이터를 서명하여 전달합니다.
- 요청시 받은 messageHashString는 서명을 검증할 때 사용할 수 있습니다.
    - messageHash는 요청시마다 변경됩니다.
- 계정 연동시에는 전달 받는 데이터의 SymID와 PublicHash를 사용하여 서비스에 연동합니다.
- 이후 verifyingSignData 또는 심버스 블록체인을 통해 유효한 사용자인지 검증할 수 있습니다.
    - 심버스 블록체인을 통한 검증에 대한 가이드는 추후 제공될 예정입니다.
    String signIn(Context, Receiver, String, String, String)

**Parameters**

| Parameter | Note                                                    |
| --------- | ------------------------------------------------------- |
| context   | 현재 실행되는 App의 Context                                    |
| receiver  | WalletServiceReceiver 인터페이스를 구현한 Callback을 처리할 Receiver |
| appId     | 요청하는 서비스의 Application ID                                |
| user      | 요청하는 서비스에서 사용되는 `UUID` 혹은 그에 준하는 값                      |

**Code**

    String messageHashString = SymSDK.WalletAPI.signIn(applicationContext, callbackReceiver, "aBs3hLh5ei0K", "user_0")
## SignData
- SymWallet을 통해 서명을 생성합니다.
- 지갑에서 선택한 키스토어로 연동 데이터를 서명하여 전달합니다.
- 요청시 받은 messageHashString는 서명을 검증할 때 사용할 수 있습니다.
- 이후 verifyingSignData 또는 심버스 블록체인을 통해 유효한 사용자인지 검증할 수 있습니다.
    - 심버스 블록체인을 통한 검증에 대한 가이드는 추후 제공될 예정입니다.
    String signData(Context, Receiver, String)

**Parameters**

| Parameter | Note                                                    |
| --------- | ------------------------------------------------------- |
| context   | 현재 실행되는 App의 Context                                    |
| receiver  | WalletServiceReceiver 인터페이스를 구현한 Callback을 처리할 Receiver |
| data      | 서명할 데이터를 String으로 전달                                    |

**Code**

    String messageHashString = SymSDK.WalletAPI.signData(applicationContext, callbackReceiver, data)
## VerifyingSign
- SymWallet을 통해 서명을 검증합니다.
- 서비스에서 검증할 서명을 전달합니다.
- SignIn 또는 SignData를 통해 서명한 데이터를 검증할 수 있습니다.
    String verifyingSign(Context, Receiver, String)

**Parameters**

| Parameter | Note                                                    |
| --------- | ------------------------------------------------------- |
| context   | 현재 실행되는 App의 Context                                    |
| receiver  | WalletServiceReceiver 인터페이스를 구현한 Callback을 처리할 Receiver |
| sign      | SignIn 또는 SignData를 통해 서명한 데이터를 변형없이 전달(Hex String)     |

**Code**

    String messageHashString = SymSDK.WalletAPI.verifyingSign(applicationContext, callbackReceiver, sign)
## ListKeyStore
- SymWallet에서 운용 중인 SymVerse KeyStore 리스트를 전달합니다.
- SymVerse KeyStore의 SymID만 리스트로 전달하며, 서비스 가입자와 매핑되어 있는 SymID를 찾을 때 사용할 수 있습니다.
    void listKeyStore(Context, Receiver)

**Parameters**

| Parameter | Note                                                    |
| --------- | ------------------------------------------------------- |
| context   | 현재 실행되는 App의 Context                                    |
| receiver  | WalletServiceReceiver 인터페이스를 구현한 Callback을 처리할 Receiver |

**Code**

    SymSDK.WalletAPI.exportKey(applicationContext, callbackReceiver)
## ExportKey
- SymWallet에서 사용하는 KeyStore를 추출합니다.
- 추출된 KeyStore는 dApp 서비스 개발을 위한 서버용 SDK에서 사용되며, 지갑에서는 사용할 수 없습니다.
- Ethereum v3 키스토어와 포맷은 유사하지만 Hash 생성 및 저장 데이터의 차이로 호환되지 않습니다.
- SymWallet에서 dApp 서비스 개발 서버용 SDK에서 사용하는 KeyStore를 추출합니다.
    void exportKey(Context, Receiver, ExportMode)

**Parameters**

| Parameter  | Note                                                                          |
| ---------- | ----------------------------------------------------------------------------- |
| context    | 현재 실행되는 App의 Context                                                          |
| receiver   | WalletServiceReceiver 인터페이스를 구현한 Callback을 처리할 Receiver                       |
| exportMode | PATH : 파일로 저장 후 저장된 파일의 경로를 전달합니다.<br>CONTENT : 직접 KeyStore의 내용을 전달합니다.(JSON) |

**Code**

    SymSDK.WalletAPI.exportKey(applicationContext, callbackReceiver, exportMode)
## Receiver
- SymWallet API를 통해 요청에 대한 결과가 전달됩니다.
## ServiceReceiver
    onReceive(RequestId, WalletAPI, SendData, ReceiveData)
|             |                                          |
| ----------- | ---------------------------------------- |
| RequestId   | 요청이 발생했을 때 중복 요청을 제한하기 위해 임의로 부여하는 요청 ID |
| WalletAPI   | 요청한 SymWallet API의 정보                    |
| SendData    | 요청할 때 만들어진 정보                            |
| ReceiveData | 요청이 처리되어 전달된 결과                          |

# Enum
## WalletAPI.API
- `SEND`
- `PAID`
- `SIGNIN`
- `SIGN_DATA`
- `VERIFYING_SIGN`
- `LIST_KEYSTORE`
- `EXPORT_KEY`
## WalletAPI.ExportMode
- `PATH` : 파일로 저장 후 파일 경로를 알려줌
- `CONTENT` : 파일로 저장하지 않고 Result 값으로 내용을 알려줌
# Class
## RequestID
| Variable  | Type   | Note |
| --------- | ------ | ---- |
| id        | String |      |
| timestamp | long   |      |

## SendData
| Variable    | Type   | Note                                                                                                             |
| ----------- | ------ | ---------------------------------------------------------------------------------------------------------------- |
| package     | String | 요청한 App의 Package Name                                                                                            |
| callback    | String | 결과를 전달할 Receiver의 Class Path                                                                                     |
| api         | String | 요청한 API의 이름<br>SEND, PAID, SIGNIN, SIGN_DATA, VERIFYING_SIGN, LIST_KEYSTORE, EXPORT_KEY                          |
| version     | long   | 요청한 API의 버전                                                                                                      |
| storeId     | String | 상점의 ID                                                                                                           |
| storeName   | String | 상점의 이름                                                                                                           |
| itemId      | String | 상품의 ID                                                                                                           |
| itemName    | String | 상품의 이름                                                                                                           |
| walletId    | String | SymWallet에서 사용되는 코인 및 토큰을 관리하는 단위 ID                                                                             |
| toAddress   | String | 받을 주소                                                                                                            |
| value       | String | 송금액 또는 상품 1개의 가격<br>SignIn 또는 SignData 인 경우 Message Hash(Hex String)<br>VerifyingSign 인 경우 Signature(Hex String) |
| quantities  | String | 상품의 개수                                                                                                           |
| discount    | String | 할인 금액                                                                                                            |
| export_mode | String | EXPORT_KEY 에서만 사용. PATH인 경우 파일로 저장 후 PATH를 알려줌<br>CONTENT인 경우 ReceiveData의 result에 전달됨                           |
| timestamp   | long   | 요청이 만들어질 때의 타임스탬프                                                                                                |

## ReceiveData
| Variable  | Type   | Note                                                                                                                                                                                                                                                                                                          |
| --------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| version   | long   | 응답한 API의 버전                                                                                                                                                                                                                                                                                                   |
| minVer    | long   | 응답한 API가 처리할 수 있는 최소 버전                                                                                                                                                                                                                                                                                       |
| status    | String | success, cancel, fail 중 하나의 값                                                                                                                                                                                                                                                                                 |
| result    | String | - Send, Paid인 경우 Transaction Hash<br>- SignIn, SignData인 경우 Signature Data(JSON String)<br>- VerifyingSign인 경우 Verify결과(JSON String)<br>- ListKeyStore인 경우 KeyStoreInfos(JSON String)<br>- ExportKey인 경우<br>    - UUID, EXPORT_KEY인 경우 export_mode가 PATH이면 저장한 파일 경로<br>    - CONTENT이면 KeyStore(JSON String) |
| citizen   | String | GSym.citizen_getCitizenBySymID 통신의 결과                                                                                                                                                                                                                                                                         |
| error     | String | 처리중 발생한 오류가 있는 경우 오류에 대한 메시지 출력                                                                                                                                                                                                                                                                               |
| timestamp | long   | 결과가 만들어 질 때의 타임스탬프                                                                                                                                                                                                                                                                                            |

## Result Example
| API                | Payload                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Send or Paid       | 0xbb149c239723f5fc2378a6ad32b22c52881e0129a5db43c52ab05f744583717a                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| SignIn or SignData | {<br>    "**signature**": "0x00025ba7bc8d9c870002208711072c40cda9e280a13e9017dfbf0ba53c60c6192c97981ce1c9f19209a8030100200847ba5d8b4717555b981d5803b9a809193b413eaf2dde838505fe540931c84b20025695012713fb3409c084e0f51bdbbf907b06e89a09893c81a16c2003c85c73",<br>    “**sym_id**": "0x00025ba7bc8d9c870002",<br>    "**public_hash**": "0x91c66ab568501d9ea99bdad2e77b6ba78741c90d"<br>}                                                                                                                                                                          |
| VerifyingSign      | {<br>    "**result**": "success",<br>    "**message_hash**": "0x8711072c40cda9e280a13e9017dfbf0ba53c60c6192c97981ce1c9f19209a803",<br>    "**public_hash**": "0x91c66ab568501d9ea99bdad2e77b6ba78741c90d"<br>}                                                                                                                                                                                                                                                                                                                                                    |
| ListKeyStore       | {<br>    "**result**": [<br>        {<br>            “**sym_id**": "0x00025ba7bc8d9c870002",<br>            "**public_hash**": "0x91c66ab568501d9ea99bdad2e77b6ba78741c90d"<br>        },<br>        {<br>            "**sym_id**": "0x00024961a85c90da0002",<br>            "**public_hash**": "0x18a85e637bef63db9e56f5c232d5a6117c756b2f"<br>        },<br>        {<br>            "**sym_id**": "0x00026252746375740002",<br>            “**public_hash**": "0xf868d984427eaf0805947415d757654dacb8fd56"<br>        }<br>    ],<br>    "**count**": "3"<br>} |

# Exception
## MissingArgumentException
- 전달 되어야 하는 인자가 전달되지 않았거나 값이 비어있는 경우 발생합니다.
- SendData를 구축하기 전에 전달 받은 인자를 통해 데이터를 체크하면서 발생하는 오류입니다.
## NotExistReceiverException
- Callback을 받을 Receiver를 찾을 수 없는 경우 발생합니다.
- SendData를 구축하기 전에 전달 받은 인자를 통해 Receiver를 확인하면서 발생하는 오류입니다.
## NotCompatibilityVersionException
- WalletAPI를 사용한 SDK의 버전이 SymWallet이 지원하는 버전보다 낮은 경우에 발생합니다.
- SymWallet에 API를 통해 요청이 이루어진 이후에 발생하는 오류로 Receiver를 통해서 수신됩니다.

