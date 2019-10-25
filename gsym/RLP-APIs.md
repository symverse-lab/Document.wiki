# RLP Encoding / Decoding APIs



## List of RLP-APIs

| [debug](#debug)                                     |
| --------------------------------------------------- |
| [getTransactionRlp](#debug_getTransactionRlp)       |
| [decodeTransactionRlp](#debug_decodeTransactionRlp) |
| [getCitizenRlp](#debug_getCitizenRlp)               |
| [decodeCitizenRlp](#debug_decodeCitizenRlp)         |
| [getOracleRlp](#debug_getOracleRlp)                 |
| [decodeOracleRlp](#debug_decodeOracleRlp)           |



## Debug

The `debug` API gives you access to several non-standard RPC methods, which will allow you to encode or decode with Transaction, Citizen and Oracle data format using 

[RLP]: https://github.com/ethereum/wiki/wiki/RLP	"ethereum/wiki/RLP"

 libraray.

### debug_getTransactionRlp

`getTransactionRlp` encodes the given input data with following Transaction parameters.

##### Parameters

1. `Object` - The transaction object

- `from`: `Hex(Byte[10])` - the address the transaction is send from.
- `to`: `Hex(Byte[10])` - the address the transaction is directed to.
- `gas`: `Hex(Uint64) ` - integer of the gas provided for the transaction execution. It will return unused gas.
- `gasPrice`: `Hex(Int)`- integer of the gasPrice used for each paid gas.
- `value`: `Hex(Int)`  - integer of the value sent with this transaction.
- `nonce`: `Hex(Uint64)`- integer of a nonce. This allows to overwrite your own pending transactions that use the same nonce.
- `type`:`Hex(Uint)`  - type of the transaction(0: original, 1: sct, 2: deposit)
- `workNodes`: `Array(Address)` - selected work node's SymID to send this transaction. (min: 1, max: 3)
- `data`: `Hex(Byte)` - the compiled code of a contract OR the hash of the invoked method signature and encoded Parameters.
- `extraData`: `Hex(Byte)` - the "extra data" field of this block.
- `v`: `big.Int` - ECDSA recovery id
- `r`: `big.Int` - ECDSA signature r
- `s`: `big.Int` - ECDSA signature s

```js
"params": [{
    "from": "0x00020000000000020002",
    "to": "0x00020000000000030002",
    "gas": "0x76c0", 
    "gasPrice": "0x9184e72a000", 
    "nonce": "0x0",
    "type": "0x1",
    "value": "0x9184e72a",
    "workNodes": ["0x00020000000000090002"],
    "data": "",
    "extraData": "",
    "v": 0,
    "r": 1,
    "s": 0
}]

```

##### Returns

`DATA` - RLP encoded Hex string about Transaction data.

##### Example

```js
// JSON Request
curl -X POST --data '{"jsonrpc":"2.0","method":"debug_getTransactionRlp","params":[{see above}],"id":1}'

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": "0xf8388a00020000000000020002808609184e72a0008276c08a00020000000000030002849184e72a8001cb8a0002000000000009000280800180"
}
```

```js
// Console command
$ debug.getTransactionRlp({"from": "0x00020000000000020002", "to": "0x00020000000000030002", "gas": "0x76c0", "gasPrice": "0x9184e72a000", "nonce": "0x0", "type": "0x1", "value": "0x9184e72a", "workNodes": ["0x00020000000000090002"], "data": "", "extraData": "", "v": 0, "r": 1, "s": 0})

// Result
"0xf8388a00020000000000020002808609184e72a0008276c08a00020000000000030002849184e72a8001cb8a0002000000000009000280800180" 
```

---

### debug_decodeTransactionRlp

`decodeTransactionRlp` decodes the given input data into Transaction data format.

##### Parameters

1. `DATA` - RLP encoded Hex string about Transaction data.

```js
params:["0xf8388a00020000000000020002808609184e72a0008276c08a00020000000000030002849184e72a8001cb8a0002000000000009000280800180"]

```

##### Returns

1. `Object` - see [getTransactionRlp](#debug_getTransactionRlp) Parameters.

##### Example

```js
// JSON Request
curl -X POST --data '{"jsonrpc":"2.0","method":"debug_decodeTransactionRlp","params":[{see above}],"id":1}'

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "from": "0x00020000000000020002",
        "nonce": 0,
        "gasPrice": 10000000000000,
        "gas": 30400,
        "to": "0x00020000000000030002",
        "value": 2441406250,
        "input": "0x",
        "type": 1,
        "workNodes": [
            "0x00020000000000090002"
        ],
        "extraData": "0x",
        "v": 0,
        "r": 1,
        "s": 0
    }
}
```

```js
// Console command
$ debug.decodeTransactionRlp("0xf8388a00020000000000020002808609184e72a0008276c08a00020000000000030002849184e72a8001cb8a0002000000000009000280800180")     

// Result
{ 
  extraData: "0x",
  from: "0x00020000000000020002",
  gas: 30400,
  gasPrice: 10000000000000,
  input: "0x",
  nonce: 0,
  r: 1,
  s: 0,
  to: "0x00020000000000030002",
  type: 1,
  v: 0, 
  value: 2441406250,
  workNodes: ["0x00020000000000090002"]
}
```

---

### debug_getCitizenRlp

`getCitizenRlp` encodes the given input data with following Citizen parameters.

##### Parameters

1. `Object` - the Symverse identifier & account properties.

- `from` : `Hex(Byte[10])` - the address of the CA server that creates SymID. 

- `to` : `Hex(Byte[10])` - the address creation transaction is directed to. 

- `nonce` : `Hex(Uint64)` - integer of a nonce. 

- `vFlag` : `Hex(Uint64)` - veriﬁcation strength of an account represented by bits. 

- `symId` : `Hex(Byte[10])` - hexadecimal SymID identifying an account.

- `aKeyPubH` : `Hex(Byte[20])` , 20 Bytes - lower bytes of hashed public key. 

- `country` : `Hex(Uint64)` - country code.

- `status` : `Hex(Uint64)` - account status of an account. (0x1: Active, 0x2: Locked, 0x3: Marked, 0x4: Revoked)

- `credit` : `Hex(Uint64)` - credit rating of an account (0~15) 

- `role` : `Hex(Uint64)` - account role (0x1: general, 0xf0f0: Master CA, 0xf0f1: CA, 0xf0f2: Oracle) 

- `refCode` : `Hex(Uint64)` - issuer's reference code.

- `writeTime` : `big.Int` - the unix timestamp for the citizen requested time.

- `extraData`: `Hex(Byte)` - the "extra data" field of this block.

- `v`: `big.Int` - ECDSA recovery id

- `r`: `big.Int` - ECDSA signature r

- `s`: `big.Int` - ECDSA signature s

  **Note : See  Symverse identifier & account properties in detail.** 

```json
params:[{
	    "from": "0x00000000000000000901",
	    "to": "0x00000000000000000000",
	    "nonce": "0x0",
	    "VFlag":"0x12",
	    "symId":"0x00010000000000010003",
	    "aKeyPubH":"0x484E0b5D12913CeC0B4e942828F6168E9F464A09",
	    "country": "0x0",
	    "status": "0x1",
	    "credit": "0xf",
	    "role": "0x1",
	    "refcode": "0x0",
	    "writeTime": 89472,
	    "extraData": "",
	    "v": 0,
	    "r": 1,
	    "s": 0
}]
```

##### Returns

`DATA` - RLP encoded Hex string about Citizen data.

##### Example

```js
// JSON Request
curl -X POST -H "Content-Type: application/json; charset=utf-8" --data '{"jsonrpc":"2.0","method":"debug_getCitizenRlp","params":[{see above}],"id":1}' http://127.0.0.1:8545

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": "0xf8458a000000000000000009018a00000000000000000000808a0001000000000001000394484e0b5d12913cec0b4e942828f6168e9f464a091280010f018083015d8080800180"
}
```

##### Example

```js
// Console command
$ debug.getCitizenRlp({"from": "0x00000000000000000901", "to": "0x00000000000000000000", "nonce": "0x0", "VFlag":"0x12", "symId":"0x00010000000000010003", "aKeyPubH":"0x484E0b5D12913CeC0B4e942828F6168E9F464A09", "country": "0x0", "status": "0x1", "credit": "0xf", "role": "0x1", "refcode": "0x0", "writeTime": 89472, "extraData": "", "v": 0, "r": 1, "s": 0})

// Result
"0xf8458a000000000000000009018a00000000000000000000808a0001000000000001000394484e0b5d12913cec0b4e942828f6168e9f464a091280010f018083015d8080800180"
```

------

### debug_decodeCitizenRlp

`decodeCitizenRlp` decodes the given input data into Citizen data format.

##### Parameters

1. `DATA` - RLP encoded Hex string about Citizen data.

```js
params: ["0xf8458a000000000000000009018a00000000000000000000808a0001000000000001000394484e0b5d12913cec0b4e942828f6168e9f464a091280010f018083015d8080800180"]

```

##### Returns

1. `Object` - see [getCitizenRlp](#debug_getCitizenRlp) Parameters.

##### Example

```js
// JSON Request
curl -X POST --data '{"jsonrpc":"2.0","method":"sym_sendTransaction","params":[{see above}],"id":100}'

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "from": "0x00000000000000000901",
        "to": "0x00000000000000000000",
        "nonce": 0,
        "symId": "0x00010000000000010003",
        "aKeyPubH": "0x484e0b5d12913cec0b4e942828f6168e9f464a09",
        "vFlag": 18,
        "country": 0,
        "status": 1,
        "credit": 15,
        "role": 1,
        "refCode": 0,
        "writeTime": 89472,
        "extraData": "0x",
        "v": 0,
        "r": 1,
        "s": 0
    }
}

```

##### Example

```js
// Console command
$ debug.decodeCitizenRlp("0xf8458a000000000000000009018a00000000000000000000808a0001000000000001000394484e0b5d12913cec0b4e942828f6168e9f464a091280010f018083015d8080800180")

// Result
{ 
  aKeyPubH: "0x484e0b5d12913cec0b4e942828f6168e9f464a09",
  country: 0,
  credit: 15,
  extraData: "0x",
  from: "0x00000000000000000901",
  nonce: 0,
  r: 1,
  refCode: 0,
  role: 1,
  s: 0,
  status: 1,
  symId: "0x00010000000000010003", 
  to: "0x00000000000000000000",
  v: 0,
  vFlag: 18,
  writeTime: 89472
}
```

------

### debug_getOracleRlp

`getOracleRlp` encodes the given input data with following Oracle parameters.

##### Parameters

1. `Object` - the oracle.

- `from` : `Hex(Byte[10])` - the address of the CA server that creates SymID. 
- `nonce` : `Hex(Uint64)` - integer of a nonce. 
- `data` : `Hex(Byte)` - JSON encoded Oracle parameters, see the [Oracle Parameters](#oracle-parameters)
- `extraData`: `Hex(Byte)` - the "extra data" field of this block.
- `v`: `big.Int` - ECDSA recovery id
- `r`: `big.Int` - ECDSA signature r
- `s`: `big.Int` - ECDSA signature s

```json
params:[{
		"from": "0x00000000000000000901",
	    "nonce": "0x1",
	    "data": "0x7b227072696365223a302e312c22636f73744e6f646541223a313030302c22636f73744e6f646542223a302c22636f73744e6f64654341223a302c22636f73744e6f64654f7261223a302c226e756d4e6f646541223a302c226e756d4e6f646542223a302c226e756d4e6f64654341223a302c226e756d4e6f64654f7261223a302c227175616c44617070476173223a3130302c227175616c4e6f646541223a6e756c6c2c227175616c4e6f646542223a6e756c6c2c227175616c4e6f64654341223a6e756c6c2c227175616c4f7261636c697a6572223a6e756c6c2c227175616c526577617264476173223a6e756c6c2c226e756d526577617264476173223a302c22746f74616c537570706c79223a302c226465677265654f6646726565646f6d223a302c226d696e5478436f6e747269627574696f6e223a302c226d6178476173446973636f756e7452617465223a302c22626173655072696365223a307d",
	    "extraData": "0x123123",
	    "v": 0,
        "r": 1,
        "s": 0
}]
```

##### Returns

`DATA` - RLP encoded Hex string about Oracle data.

##### Example

```js
// JSON Request
curl -X POST -H "Content-Type: application/json; charset=utf-8" --data '{"jsonrpc":"2.0","method":"oracle_sendOracle","params":[{see above}],"id":100}' http://127.0.0.1:8545

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": "0xf901838a000000000000000009018a0000000000000000000001b901627b227072696365223a302e312c22636f73744e6f646541223a313030302c22636f73744e6f646542223a302c22636f73744e6f64654341223a302c22636f73744e6f64654f7261223a302c226e756d4e6f646541223a302c226e756d4e6f646542223a302c226e756d4e6f64654341223a302c226e756d4e6f64654f7261223a302c227175616c44617070476173223a3130302c227175616c4e6f646541223a6e756c6c2c227175616c4e6f646542223a6e756c6c2c227175616c4e6f64654341223a6e756c6c2c227175616c4f7261636c697a6572223a6e756c6c2c227175616c526577617264476173223a6e756c6c2c226e756d526577617264476173223a302c22746f74616c537570706c79223a302c226465677265654f6646726565646f6d223a302c226d696e5478436f6e747269627574696f6e223a302c226d6178476173446973636f756e7452617465223a302c22626173655072696365223a307d83123123800180"
}
```

##### Example

```js
// Console command
$ debug.getOracleRlp({"from": "0x00000000000000000901", "nonce": "0x1", "data": "0x7b227072696365223a302e312c22636f73744e6f646541223a313030302c22636f73744e6f646542223a302c22636f73744e6f64654341223a302c22636f73744e6f64654f7261223a302c226e756d4e6f646541223a302c226e756d4e6f646542223a302c226e756d4e6f64654341223a302c226e756d4e6f64654f7261223a302c227175616c44617070476173223a3130302c227175616c4e6f646541223a6e756c6c2c227175616c4e6f646542223a6e756c6c2c227175616c4e6f64654341223a6e756c6c2c227175616c4f7261636c697a6572223a6e756c6c2c227175616c526577617264476173223a6e756c6c2c226e756d526577617264476173223a302c22746f74616c537570706c79223a302c226465677265654f6646726565646f6d223a302c226d696e5478436f6e747269627574696f6e223a302c226d6178476173446973636f756e7452617465223a302c22626173655072696365223a307d", "extraData": "0x123123", "v": 0, "r": 1, "s": 0})

// Result
"0xf901838a000000000000000009018a0000000000000000000001b901627b227072696365223a302e312c22636f73744e6f646541223a313030302c22636f73744e6f646542223a302c22636f73744e6f64654341223a302c22636f73744e6f64654f7261223a302c226e756d4e6f646541223a302c226e756d4e6f646542223a302c226e756d4e6f64654341223a302c226e756d4e6f64654f7261223a302c227175616c44617070476173223a3130302c227175616c4e6f646541223a6e756c6c2c227175616c4e6f646542223a6e756c6c2c227175616c4e6f64654341223a6e756c6c2c227175616c4f7261636c697a6572223a6e756c6c2c227175616c526577617264476173223a6e756c6c2c226e756d526577617264476173223a302c22746f74616c537570706c79223a302c226465677265654f6646726565646f6d223a302c226d696e5478436f6e747269627574696f6e223a302c226d6178476173446973636f756e7452617465223a302c22626173655072696365223a307d83123123800180"
```

------

### debug_decodeOracleRlp

`decodeOracleRlp` decodes the given input data into Oracle data format.

##### Parameters

1. `DATA` - RLP encoded Hex string about Oracle data.

```js
params: ["0xf901838a000000000000000009018a0000000000000000000001b901627b227072696365223a302e312c22636f73744e6f646541223a313030302c22636f73744e6f646542223a302c22636f73744e6f64654341223a302c22636f73744e6f64654f7261223a302c226e756d4e6f646541223a302c226e756d4e6f646542223a302c226e756d4e6f64654341223a302c226e756d4e6f64654f7261223a302c227175616c44617070476173223a3130302c227175616c4e6f646541223a6e756c6c2c227175616c4e6f646542223a6e756c6c2c227175616c4e6f64654341223a6e756c6c2c227175616c4f7261636c697a6572223a6e756c6c2c227175616c526577617264476173223a6e756c6c2c226e756d526577617264476173223a302c22746f74616c537570706c79223a302c226465677265654f6646726565646f6d223a302c226d696e5478436f6e747269627574696f6e223a302c226d6178476173446973636f756e7452617465223a302c22626173655072696365223a307d83123123030280"]

```

##### Returns

1. `Object` - see [getOracleRlp](#debug_getOracleRlp) Parameters.

##### Example

```js
// JSON Request
curl -X POST --data '{"jsonrpc":"2.0","method":"sym_sendTransaction","params":[{see above}],"id":100}'

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "from": "0x00000000000000000901",
        "to": "0x00000000000000000000",
        "nonce": 1,
        "payload": "0x7b227072696365223a302e312c22636f73744e6f646541223a313030302c22636f73744e6f646542223a302c22636f73744e6f64654341223a302c22636f73744e6f64654f7261223a302c226e756d4e6f646541223a302c226e756d4e6f646542223a302c226e756d4e6f64654341223a302c226e756d4e6f64654f7261223a302c227175616c44617070476173223a3130302c227175616c4e6f646541223a6e756c6c2c227175616c4e6f646542223a6e756c6c2c227175616c4e6f64654341223a6e756c6c2c227175616c4f7261636c697a6572223a6e756c6c2c227175616c526577617264476173223a6e756c6c2c226e756d526577617264476173223a302c22746f74616c537570706c79223a302c226465677265654f6646726565646f6d223a302c226d696e5478436f6e747269627574696f6e223a302c226d6178476173446973636f756e7452617465223a302c22626173655072696365223a307d",
        "extraData": "0x123123",
        "v": 0,
        "r": 1,
        "s": 0
    }
}

```

##### Example

```js
// Console Command
$ debug.decodeOracleRlp("0xf901838a000000000000000009018a0000000000000000000001b901627b227072696365223a302e312c22636f73744e6f646541223a313030302c22636f73744e6f646542223a302c22636f73744e6f64654341223a302c22636f73744e6f64654f7261223a302c226e756d4e6f646541223a302c226e756d4e6f646542223a302c226e756d4e6f64654341223a302c226e756d4e6f64654f7261223a302c227175616c44617070476173223a3130302c227175616c4e6f646541223a6e756c6c2c227175616c4e6f646542223a6e756c6c2c227175616c4e6f64654341223a6e756c6c2c227175616c4f7261636c697a6572223a6e756c6c2c227175616c526577617264476173223a6e756c6c2c226e756d526577617264476173223a302c22746f74616c537570706c79223a302c226465677265654f6646726565646f6d223a302c226d696e5478436f6e747269627574696f6e223a302c226d6178476173446973636f756e7452617465223a302c22626173655072696365223a307d83123123800180")

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "from": "0x00000000000000000901",
        "to": "0x00000000000000000000",
        "nonce": 1,
        "payload": "0x7b227072696365223a302e312c22636f73744e6f646541223a313030302c22636f73744e6f646542223a302c22636f73744e6f64654341223a302c22636f73744e6f64654f7261223a302c226e756d4e6f646541223a302c226e756d4e6f646542223a302c226e756d4e6f64654341223a302c226e756d4e6f64654f7261223a302c227175616c44617070476173223a3130302c227175616c4e6f646541223a6e756c6c2c227175616c4e6f646542223a6e756c6c2c227175616c4e6f64654341223a6e756c6c2c227175616c4f7261636c697a6572223a6e756c6c2c227175616c526577617264476173223a6e756c6c2c226e756d526577617264476173223a302c22746f74616c537570706c79223a302c226465677265654f6646726565646f6d223a302c226d696e5478436f6e747269627574696f6e223a302c226d6178476173446973636f756e7452617465223a302c22626173655072696365223a307d",
        "extraData": "0x123123",
        "v": 0,
        "r": 1,
        "s": 0
    }
}

```

------

#### 