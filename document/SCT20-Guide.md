# SCT20 Guide



## Synchronize with network

It is needed to synchronize with specific network such as main-network, test-network.
[Quick Guide](https://github.com/symverse-lab/Document/wiki/QuickGuide) 

---

![sct-rawtransaction](https://github.com/symverse-lab/Document/wiki/document/image/sct-rawtransaction.png)

---

#### 1. **Prepare KeyPair**

 Transaction을 전송하기 위해서는 ECDSA secp256k1 Key 가 필요. SymID 발급 절차를 참조해서 SymID와 Key Store를 준비한다.

---

#### 2. **Retrieve Transaction Nonce**

* [Get Transaction Count](<https://github.com/symverse-lab/Document/wiki/JSON-RPC-API#sym_gettransactioncount>)

 동일한 SymID로 발행하는 Transaction은 매번 Transaction Nonce가 달라야 한다. 따라서 Blockchain Node에서 최종 Transaction Nonce를 조회하고 여기에 1을 더 하여 다음 Transaction Nonce로 사용한다.

 요청 시 header값은 content-type: application/json으로 설정한다.

```json
// request
{
	"method": "sym_getTransactionCount",
	"id": "2",
	"jsonrpc": "2.0",
	"params":["0x00020000000000070002", "latest"]
}
// return
{
    "jsonrpc": "2.0",
    "id": "2",
	"result": "0x16" // Transaction Nonce
}
```

---

#### 3. **Prepare Raw Transaction Data**

##### a. Calculate Nonce

```
 The Next Nonce = 0x16 + 1 = 0x17
```

##### b. Prepare SCT-Data

* Parameters:
  * `Name`: `STRING` - Contract(Token) Name. (≤ 10 bytes)
  * `Symbol` : Contract(Token) Symbol (≤ 3 bytes)
  * `Amount` : Total Supply (1 token = 1 * 10^18 hug)
  * `Owner` : address of the contract owner.

```js
sct_data = [
    "0x14", // SCT20
    "0x0",  // SCT20_CREATE
    [
        "TEST",  // Name
        "TST",   // Symbol  
        "0x0A000000000000000000000000000000000000" // Amount  
        "0x00020000000000070002" // Owner’s SymID
    ]
]
```

##### c. RLP encode (SCT-Data)

* [SCT RLP Encoding](<https://github.com/symverse-lab/Document/wiki/JSON-RPC-SCT-API#sct20>)

```json
// Result: RLP encoded SCT data
"eb1400e8845445535483545354930a0000000000000000000000000000000000008a00020000000000070002"
```

##### d. Prepare Transaction-Data

* [Transaction data](<https://github.com/symverse-lab/Document/wiki/Transaction#transaction-data>)

* Parameters:
  * `from`: `Hex(Byte[10])` - the address the transaction is send from.
  * `to`: `Hex(Byte[10])` - the address the transaction is directed to.
  * `gas`: `Hex(Uint64) `- integer of the gas provided for the transaction execution. It will return unused gas.
  * `gasPrice`: `Hex(Int)`- integer of the gasPrice used for each paid gas.
  * `value`: `Hex(Int)` - integer of the value sent with this transaction.
  * `nonce`: `Hex(Uint64)`- integer of a nonce. This allows to overwrite your own pending transactions that use the same nonce.
  * `type`:`Hex(Uint)` - type of the transaction(0: original, 1: sct, 2: deposit)
  * `workNodes`: `Array(Address)` - selected work node's SymID to send this transaction. (min: 1, max: 3)
  * `data`: `Hex(Byte)` - the compiled code of a contract OR the hash of the invoked method signature and encoded Parameters.
  * `extraData`: `Hex(Byte)` - the "extra data" field of this block.
  * `v`: `Hex(Int)` - ECDSA recovery id
  * `r`: `Hex(Int)` - ECDSA signature r
  * `s`: `Hex(Int)` - ECDSA signature s

```js
> var txdata =
{
    "from": "0x00020000000000070002",
    "gas": "0x76c0", 
    "gasPrice": "0x9184e72a000", 
    "nonce": "0x17",
    "type": "0x1",
    "value": "0x9182a",
    "workNodes": ["0x00020000000000030002"],
    "data": "eb1400e8845445535483545354930a0000000000000000000000000000000000008a00020000000000070002", //RLP encoded SCT data
    "extraData": ""
}
```

##### e. Make signature

* [Signing Process](<https://github.com/symverse-lab/Document/wiki/Transaction#signing-process>)

- After getting a hash from the encoded_Tx, the signing process signs for that hash, and makes signed transaction with the sign. The algorithm is SHA3-256 for hash, and ECDSA Sign Algorithm for signing.
- The signature value V, R, S are returned from sign function after signing. The V value is used as recovery identifier, it should be 0 or 1. The R value indicates lower 32bytes of Sign, and the S value indicates upper 32bytes of Sign. These sign values should be attached to the transaction before sending it to blockchain.

##### f. Add signature

* tx data:

```js
> var txdata = 
{
    "from": "0x00020000000000070002",
    "gas": "0x76c0", 
    "gasPrice": "0x9184e72a000", 
    "nonce": "0x17",
    "type": "0x1",
    "value": "0x9182a",
    "workNodes": ["0x00020000000000030002"],
    "data": "eb1400e8845445535483545354930a0000000000000000000000000000000000008a00020000000000070002",
    "extraData": "",
    "v": "0x0",
    "r": "0x3562361c8ceb5f4b62d4ae13c25ad9a1931125e965d231316cc57e5b031c4af1",
    "s": "0x47176498f75088f239348d0c76277db1796cf07c5db81d0683d187c1ec61bb72"
}
```

##### g. RLP Encode (Transaction data)

* [Get Transaction RLP Encoding](<https://github.com/symverse-lab/Document/wiki/Management-API#debug_gettransactionrlp>)
* encoded tx data:

```js
> debug.getTransactionRlp(txdata, "passphrase")
{
    "result": {
        "encodedResult": "0xf89d8a00020000000000070002038609184e72a0008276c08a000000000000000000008309182aa6e51480e28853796d546f6b656e8353544b89056bc75e2d631000008a0002000000000007000280cb8a000200000000000300028080a03562361c8ceb5f4b62d4ae13c25ad9a1931125e965d231316cc57e5b031c4af1a047176498f75088f239348d0c76277db1796cf07c5db81d0683d187c1ec61bb72"
    }
}
```

---

#### 4. Send Raw Transaction

* [Send Raw Transaction](<https://github.com/symverse-lab/Document/wiki/JSON-RPC-API#sym_sendrawtransaction>)
* Parameters:
  * `DATA`: RLP encoded transaction data with signature

```js
> var encodedTX = {"0xf89d8a00020000000000070002038609184e72a0008276c08a000000000000000000008309182aa6e51480e28853796d546f6b656e8353544b89056bc75e2d631000008a0002000000000007000280cb8a000200000000000300028080a03562361c8ceb5f4b62d4ae13c25ad9a1931125e965d231316cc57e5b031c4af1a047176498f75088f239348d0c76277db1796cf07c5db81d0683d187c1ec61bb72"}

> sym.sendRawTransaction(encodedTX)
0x6ec660ed4848fab13441cc9012532299465c1596e49187e1d44abfe8e50cd55a
```



---

#### 5. Retrieve Transaction Receipt

* [Get Transaction Receipt](<https://github.com/symverse-lab/Document/wiki/JSON-RPC-API#sym_gettransactionreceipt>)
* Parameters:
  * `DATA`: Transaction hash

```js
> var tx = {"0x6ec660ed4848fab13441cc9012532299465c1596e49187e1d44abfe8e50cd55a"}

> sym.getTransactionReceipt(tx)
"result": {
    "blockHash": "0xf1333ee87332883e4a7e79489e5db9ef6b25d418211a2ff4cac1cff20c6fb379",
    "blockNumber": "0x541e",
    "contractAddress": "0x34111b879e15e016eeb4",
    "cumulativeGasUsed": "0x19648",
    "from": "0x00020000000000020002",
    "gasUsed": "0x19648",
    "logs": [],
    "logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
    "status": "0x1",
    "to": null,
    "transactionHash": "0x6ec660ed4848fab13441cc9012532299465c1596e49187e1d44abfe8e50cd55a",
    "transactionIndex": "0x0"
}
```

---

#### 6. Retrieve SCT Information

* [getContract]()
* Parameters:
  * `DATA`: Contract address

```js
> var sct = {"0x34111b879e15e016eeb4"}
undefined
> sct.getContract(sct)
"result": {
    "creator": "0x00020000000000020002",
    "name": "SymToken",
    "owner": "0x00020000000000070002",
    "state": "active",
    "stateCode": "0x0",
    "symbol": "STK",
    "total": "0x56bc75e2d63100000",
    "type": "sct20"
}
```

---

#### 7. SCT20 Methods

##### 1. Transfer

* [SCT20_TRANSFER](<https://github.com/symverse-lab/Document/wiki/JSON-RPC-SCT-API#sct20_transfer>)

##### 2. Transfer from

* [SCT20_TRANSFER_FROM](<https://github.com/symverse-lab/Document/wiki/JSON-RPC-SCT-API#sct20_transfer_from>)

##### 3. Approve

* [SCT20_APPROVE](<https://github.com/symverse-lab/Document/wiki/JSON-RPC-SCT-API#sct20_approve>)

##### 4. Decrease approve

* [SCT20_DECREASE_APPROVE](<https://github.com/symverse-lab/Document/wiki/JSON-RPC-SCT-API#sct20_decrease_approve>)

##### 5. Mint

* [SCT20_MINT](<https://github.com/symverse-lab/Document/wiki/JSON-RPC-SCT-API#sct20_mint>)

##### 6. Burn

* [SCT20_BURN](<https://github.com/symverse-lab/Document/wiki/JSON-RPC-SCT-API#sct20_burn>)

##### 7. Pause

* [SCT20_PAUSE](<https://github.com/symverse-lab/Document/wiki/JSON-RPC-SCT-API#sct20_pause>)

##### 8. Unpause

* [SCT20_UNPAUSE](<https://github.com/symverse-lab/Document/wiki/JSON-RPC-SCT-API#sct20_unpause>)

##### 9. Transfer owner

* [SCT20_TRANSFER_OWNER](<https://github.com/symverse-lab/Document/wiki/JSON-RPC-SCT-API#sct20_transfer_owner>)