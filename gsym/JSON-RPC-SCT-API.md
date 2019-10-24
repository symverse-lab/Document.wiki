## What is a SCT?

SCT is an abbreviation of Symverse Contract Template. It is a contract that can be used through a simple API by embedding an interface that is commonly used during contract transactions as a real implementation.

## Enabling the SCT(Symverse Contract Template) APIs

SCT uses write and get methods differently. In the case of recording, a generic transaction is generated to process the SCT and the stored contract can be confirmed via the next (# JSON-RPC SCT). 

To offer these APIs over the Gsym RPC endpoints, please specify them with the `--${interface}api`
command line argument (where `${interface}` can be `rpc` for the HTTP endpoint, `ws` for the WebSocket
endpoint and `ipc` for the unix socket (Unix) or named pipe (Windows) endpoint).

For example: `gsym --ipcapi sct --rpcapi sct --wsapi sct --ws --rpc`

- Enables the official sct API over the IPC interface
- Enables the official sct API over the HTTP interface
- Enables the official sct API over the WebSoket interface

The HTTP RPC interface must be explicitly enabled using the `--rpc` flag.


## SCT APIs Format

The information of the SCT is recorded and operated in the main block and station state through the trans- action.
If `To = null`, SCT Create, when you execute SCT Method, insert` To = $ {SCT Address} `and call Transaction.

* to - When `To = null` SCT Create, when executing SCT Method ` To = $ {SCT Address} `
* type - `" 0x1 "` // means SCT processing Transcation
* input(data) - input (data) - format data for SCT Run or Create

In SCT processing, `input` fomart data has the following format. Invokes the SCT API through a set of Type, method, and Parameter.
Please check the contents of each SCT format below.

` [ ${Type}, ${Method}, ${Parameter} ]`
* **Type** - It means Type to be processed among SCT 20/30/40.
* **Method** - Method corresponding to SCT Type.
* **Parameter** - Parameter corresponding to SCT Type.

After creating the format, input `RLP encoding` value into` input`.
* [RLP](https://github.com/ethereum/wiki/wiki/RLP)

``` input = rlp.encode[ ${Type}, ${Method}, ${Parameter} ]```

#### Example
SCT 20 Create Example
```javascript
sctdata = rlp.encode(["0x14", "0x0", ["SymToken", //Name   
                  "STK",      //Symbol    
                  "0x5000000000000000", //Total Supply    
                  "0x00000000000000000001"]]) //Contract Owner"
// SCT Data rlp encode data
"0xe00280dd8c53796d7665727365436f696e8353594d0a8a00000000000000000001"

> sym.sendTransaction({
    type: "0x1"
    input: sctdata, // SCT format data 
    from: sym.account[0],
    to: null
})
// Return
0x55e5413cd051640f16b8a8c9659aef7357af5590ebcd51cdf10d3c866fd2ae3c14d9a9aa083f65e8d9a156f1dbea8e3dda72ee8736a4b810b9910c99875a03061c
```

* SCT call APIs refer to RPC APIs Docs [[RPC APIs] (https://github.com/ethereum/wiki/wiki/JSON-RPC#)]

## List of SCT(Symverse Contract Template) APIs

Contracts APIs based on SCT Type and Method.

- `SCT20`: Contract template that implements the interface of ERC20.
- `SCT21`: Contract added lock function to sct20.
- `SCT30`: Contract template that implements the interface of ERC721.
- `SCT40`: SCT30 based coupon contract template.

| [SCT20](#sct20)                                       | [SCT30](#sct30)                               | [SCT40](#sct40)          |
| :--------------------------------                     | :-------------------------------------------  | -------------------------- |
| [SCT20_CREATE](#sct20_create)                         | [SCT30_CREATE](#sct30_create)                 | [SCT40_CREATE](#sct40_create) |
| [SCT20_TRANSFER](#sct20_transfer)                     | [SCT30_CREATE_ITEM](#sct30_create_item)       | [SCT40_CREATE_COUPON](#sct40_create_coupon) |
| [SCT20_TRANSFER_FROM](#sct20_transfer_from)           | [SCT30_TRANSFER](#sct30_transfer)             | [SCT40_TRANSFER](#sct40_transfer)   |
| [SCT20_APPROVE](#sct20_approve)                       | [SCT30_TRANSFER_FROM](#sct30_transfer_from)   | [SCT40_TRANSFER_FROM](#sct40_transfer_from)   |
| [SCT20_DECREASE_APPROVE](#sct20_decrease_approve) |                                               |
| [SCT20_MINT](#sct20_mint)                             | [SCT30_APPROVE](#sct30_approve)               | [SCT40_APPROVE](#sct40_approve)   |
| [SCT20_BURN](#sct20_burn)                             | [SCT30_ITEM_PAUSE](#sct30_item_pause)         | [SCT40_COUPON_USE](#sct40_coupon_use)   |
| [SCT20_PAUSE](#sct20_pause)                           | [SCT30_ITEM_UNPAUSE](#sct30_item_unpause)     | [SCT40_COUPON_PAUSE](#sct40_coupon_pause)   |
| [SCT20_UNPAUSE](#sct20_unpause)                       |                                               | [SCT40_COUPON_UNPAUSE](#sct40_coupon_unpause)   |             
| [SCT20_TRANSFER_OWNER](#sct20_transfer_owner)         | [SCT30_TRANSFER_OWNER](#sct30_transfer_owner) | [SCT40_TRANSFER_OWNER](#sct40_transfer_owner)                                                                    

| [SCT21](#sct21)                                      
| :--------------------------------                    
| [SCT21_CREATE](#sct21_create)                        
| [SCT21_TRANSFER](#sct21_transfer)                    
| [SCT21_TRANSFER_FROM](#sct21_transfer_from)          
| [SCT21_APPROVE](#sct21_approve)                      
| [SCT21_DECREASE_APPROVE](#sct21_decrease_approve)
| [SCT21_MINT](#sct21_mint)                            
| [SCT21_BURN](#sct21_burn)                            
| [SCT21_PAUSE](#sct21_pause)                          
| [SCT21_UNPAUSE](#sct21_unpause)                      
| [SCT21_TRANSFER_OWNER](#sct21_transfer_owner)
| [SCT21_LOCK_TRANSFER](#sct21_lock_transfer)
| [SCT21_UNLOCK_AMOUNT](#sct21_unlock_amount)
| [SCT21_RESTORE_LOCK_AMOUNT](#sct21_restore_lock_amount)
| [SCT21_ADD_LOCK_AMOUNT](#sct21_add_lock_amount)
| [SCT21_SUB_LOCK_AMOUNT](#sct21_sub_lock_amount)
| [SCT21_ACCOUNT_LOCK](#sct21_account_lock)
| [SCT21_ACCOUNT_UNLOCK](#sct21_account_unlock)

## SCT20
##### SCT20 is a template that implements ERC20 Interface. You can use the same features as Total Supply, Transfer, Balance Of, Transfer From, and Approve.

### SCT20_CREATE
Create an SCT20 contract.

-  Type : 20
-  Method : 0
-  Parameters :
    1. `Name`: `STRING` - Contract(Token) Name
    2. `Symbol`: `STRING` - Contract(Token) Symbol
    3. `TotalSupply`: `QUANTITY` - TotalSupply
    4. `OwnerSymId`: `DATA`, 10 Bytes - address of the contract owner.

#### Example

```javascript
> rlp.encode([20, 0, [
    "SymToken", "STK", 10000000000, 0x00000000000000000001
]])
0xe18080de8853796d546f6b656e8353544b8502540be4008a00000000000000000001
sym.sendTransaction({
    to: null, from: sym.accounts[0], type:"0x1", input: "0xe18080de8853796d546f6b656e8353544b8502540be4008a00000000000000000001"
})
```

### SCT20_TRANSFER
Ownership token transfer capability `(Authorization: all)`

-  Type : 20
-  Method : 1
-  Parameters :
    1. `Recipient`: `DATA`, 10 Bytes - address of the receiver.
    2. `Amount`: `QUANTITY` - value transferred in sct20 token.

#### Example

```javascript
> rlp.encode([20, 1, [
    0x00000000000000000002, 500
]])
0xd18001ce8a000000000000000000028201f4
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xd18001ce8a000000000000000000028201f4"
})
```

### SCT20_TRANSFER_FROM
Send a delegated token via APPROVE `(Authorization: all)`

-  Type : 20
-  Method : 2
-  Parameters :
    1. `From`: `DATA`, 10 Bytes - address of the from.
    2. `To`: `DATA`, 10 Bytes - address of the receiver.
    3. `Amount`: `QUANTITY` - value transferred in sct20 token.

#### Example

```javascript
> rlp.encode([20, 2, [
    0x00000000000000000001, 0x00000000000000000003, 500
]])
0xdc8002d98a000000000000000000018a000000000000000000038201f4
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xdc8002d98a000000000000000000018a000000000000000000038201f4"
})
```

### SCT20_APPROVE
Delegate some tokens to other users `(Authorization: all)`

-  Type : 20
-  Method : 3
-  Parameters :
    1. `Spender`: `DATA`, 10 Bytes - address of the spender.
    2. `Amount`: `QUANTITY` - value transferred in sct20 token.

#### Example

```javascript
> rlp.encode([20, 3, [
    0x00000000000000000002, 1500
]])
0xd18003ce8a000000000000000000028205dc
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xd18003ce8a000000000000000000028205dc"
})
```

### SCT20_DECREASE_APPROVE
Decrease the amount of tokens that an owner allowed to a spender.  `(Authorization: all)`

-  Type : 20
-  Method : 4
-  Parameters :
    1. `Spender`: `DATA`, 10 Bytes - address of the spender.
    2. `Amount`: `QUANTITY` - value transferred in sct20 token.

#### Example

```javascript
> rlp.encode([20, 4, [
    0x00000000000000000002, 1500
]])
0xd18004ce8a000000000000000000028205dc
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xd18004ce8a000000000000000000028205dc"
})
```

### SCT20_MINT
Token amount mint `(Authorization: owner, creator)`

-  Type : 20
-  Method : 5
-  Parameters :
    1. `Recipient`: `DATA`, 10 Bytes - address of the receiver.
    2. `Amount`: `QUANTITY` - amount to issue in sct20 token.

#### Example

```javascript
> rlp.encode([20, 5, [
    0x00000000000000000002, 500
]])
0xd18005ce8a000000000000000000028201f4
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xd18005ce8a000000000000000000028201f4"
})
```

### SCT20_BURN
Token amount burn `(Authorization: owner, creator)`

- Type : 20
- Method : 6
- Parameters :
    1. `Recipient`: `DATA`, 10 Bytes - address of the receiver.
    2. `Amount`: `QUANTITY` - amount to issue in sct20 token.

#### Example

```javascript
> rlp.encode([20, 6, [
    0x00000000000000000002, 500
]])
0xd18006ce8a000000000000000000028201f4
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xd18006ce8a000000000000000000028201f4"
})
```

### SCT20_PAUSE
Pause the sct20 transaction `(Authorization: owner, creator)`

- Type : 20
- Method : 7
- Parameters : Null

#### Example

```javascript
> rlp.encode([20, 7, []])
0xc38007c0
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xc38007c0"
})
```

### SCT20_UNPAUSE
Unpause the sct20 transaction `(Authorization: owner, creator)`

- Type : 20
- Method : 8
- Parameters : Null

#### Example

```javascript
> rlp.encode([20, 8, []])
0xc38008c0
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xc38008c0"
})
```

### SCT20_TRANSFER_OWNER
change owner permissions `(Authorization: owner, creator)`

- Type : 20
- Method : 9
- Parameters : 
    1. `OwnerSymId`: `DATA`, 10 Bytes - address of the contract owner
    
#### Example

```javascript
> rlp.encode([20, 9, []])
0xc38009c0
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xc38009c0"
})
```

## SCT21
##### SCT21 is the addition of a lock function to SCT20. You can manage tokens in greater detail by locking accounts or locking amounts.

### SCT21_CREATE
Create an SCT21 contract.

-  Type : 21
-  Method : 0
-  Parameters :
    1. `Name`: `STRING` - Contract(Token) Name
    2. `Symbol`: `STRING` - Contract(Token) Symbol
    3. `TotalSupply`: `QUANTITY` - Total Supply
    4. `TotalLockSupply`: `QUANTITY` - Total Lock Supply
    5. `OwnerSymId`: `DATA`, 10 Bytes - address of the contract owner

#### Example

```javascript
> rlp.encode([21, 0, [
    "SymToken", "STK", 10000000000,  5555, 0x00000000000000000001
]])
0xe18080de8853796d546f6b656e8353544b8502540be4008a00000000000000000001
sym.sendTransaction({
    to: null, from: sym.accounts[0], type:"0x1", input: "0xe18080de8853796d546f6b656e8353544b8502540be4008a00000000000000000001"
})
```

### SCT21_TRANSFER
Ownership token transfer capability `(Authorization: all)`

-  Type : 21
-  Method : 1
-  Parameters :
    1. `Recipient`: `DATA`, 10 Bytes - address of the receiver.
    2. `Amount`: `QUANTITY` - value transferred in sct21 token.

#### Example

```javascript
> rlp.encode([21, 1, [
    0x00000000000000000002, 500
]])
0xd18001ce8a000000000000000000028201f4
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xd18001ce8a000000000000000000028201f4"
})
```

### SCT21_TRANSFER_FROM
Send a delegated token via APPROVE `(Authorization: all)`

-  Type : 21
-  Method : 2
-  Parameters :
    1. `From`: `DATA`, 10 Bytes - address of the from.
    2. `To`: `DATA`, 10 Bytes - address of the receiver.
    3. `Amount`: `QUANTITY` - value transferred in sct21 token.

#### Example

```javascript
> rlp.encode([20, 2, [
    0x00000000000000000001, 0x00000000000000000003, 500
]])
0xdc8002d98a000000000000000000018a000000000000000000038201f4
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xdc8002d98a000000000000000000018a000000000000000000038201f4"
})
```

### SCT21_APPROVE
Delegate some tokens to other users `(Authorization: all)`

-  Type : 21
-  Method : 3
-  Parameters :
    1. `Spender`: `DATA`, 10 Bytes - address of the spender.
    2. `Amount`: `QUANTITY` - value transferred in sct20 token.

#### Example

```javascript
> rlp.encode([21, 3, [
    0x00000000000000000002, 1500
]])
0xd18004ce8a000000000000000000028205dc
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xd18004ce8a000000000000000000028205dc"
})
```

### SCT21_DECREASE_APPROVE
Decrease the amount of tokens that an owner allowed to a spender. `(Authorization: all)`

-  Type : 21
-  Method : 4
-  Parameters :
    1. `Spender`: `DATA`, 10 Bytes - address of the spender.
    2. `Amount`: `QUANTITY` - value transferred in sct20 token.

#### Example

```javascript
> rlp.encode([21, 4, [
    0x00000000000000000002, 1500
]])
0xd18003ce8a000000000000000000028205dc
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xd18003ce8a000000000000000000028205dc"
})
```

### SCT21_MINT
Token amount mint  `(Authorization: all)`

-  Type : 21
-  Method : 5
-  Parameters :
    1. `Recipient`: `DATA`, 10 Bytes - address of the receiver.
    2. `Amount`: `QUANTITY` - amount to issue in sct20 token.

#### Example

```javascript
> rlp.encode([21, 5, [
    0x00000000000000000002, 500
]])
0xd18005ce8a000000000000000000028201f4
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xd18005ce8a000000000000000000028201f4"
})
```

### SCT21_BURN
Token amount burn `(Authorization: owner, creator)`

- Type : 21
- Method : 6
- Parameters :
    1. `Recipient`: `DATA`, 10 Bytes - address of the receiver.
    2. `Amount`: `QUANTITY` - amount to issue in sct20 token.

#### Example

```javascript
> rlp.encode([21, 6, [
    0x00000000000000000002, 500
]])
0xd18006ce8a000000000000000000028201f4
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xd18006ce8a000000000000000000028201f4"
})
```

### SCT21_PAUSE
Pause the sct21 contract `(Authorization: owner, creator)`

- Type : 21
- Method : 7
- Parameters : Null

#### Example

```javascript
> rlp.encode([21, 7, []])
0xc38007c0
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xc38007c0"
})
```

### SCT21_UNPAUSE
Unpause the sct21 contract `(Authorization: owner, creator)`

- Type : 21
- Method : 8
- Parameters : Null

#### Example

```javascript
> rlp.encode([21, 8, []])
0xc38008c0
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xc38008c0"
})
```

### SCT21_TRANSFER_OWNER
change owner permissions `(Authorization: owner, creator)`

- Type : 21
- Method : 9
- Parameters : 
    1. `OwnerSymId`: `DATA`, 10 Bytes - address of the contract owner

#### Example

```javascript
> rlp.encode([21, 9, []])
0xc38009c0
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xc38009c0"
})
```

### SCT21_LOCK_TRANSFER
Send amount of locked token `(Authorization: owner, creator)`

-  Type : 21
-  Method : 10
-  Parameters :
    1. `Recipient`: `DATA`, 10 Bytes - address of the receiver.
    2. `Amount`: `QUANTITY` - value transferred in sct21 token.
    3. `LockAmount`: `QUANTITY` - lock value transferred in sct21 token.

#### Example

```javascript
> rlp.encode([21, 10, [
    0x00000000000000000002, 1500
]])
0xd18003ce8a000000000000000000028205dc
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xd18003ce8a000000000000000000028205dc"
})
```

### SCT21_UNLOCK_AMOUNT
Unlock transmitted token `(Authorization: owner, creator)`

-  Type : 21
-  Method : 11
-  Parameters :
    1. `Spender`: `DATA`, 10 Bytes - address of the spender.
    2. `Amount`: `QUANTITY` - unlock amount

#### Example

```javascript
> rlp.encode([21, 11, [
    0x00000000000000000002, 1500
]])
0xd18003ce8a000000000000000000028205dc
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xd18003ce8a000000000000000000028205dc"
})
```

### SCT21_RESTORE_LOCK_AMOUNT
Reclaims transmitted lock token `(Authorization: owner, creator)`

-  Type : 21
-  Method : 12
-  Parameters :
    1. `Spender`: `DATA`, 10 Bytes - address of the spender.
    2. `Amount`: `QUANTITY` - amount to reclaims

#### Example

```javascript
> rlp.encode([21, 12, [
    0x00000000000000000002, 1500
]])
0xd18003ce8a000000000000000000028205dc
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xd18003ce8a000000000000000000028205dc"
})
```

### SCT21_ADD_LOCK_AMOUNT
Add amount to TotalLockSupply `(Authorization: creator)`

-  Type : 21
-  Method : 13
-  Parameters :
    1. `Spender`: `DATA`, 10 Bytes - address of the spender.
    2. `Amount`: `QUANTITY` - lock amount

#### Example

```javascript
> rlp.encode([21, 13, [
    0x00000000000000000002, 1500
]])
0xd18003ce8a000000000000000000028205dc
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xd18003ce8a000000000000000000028205dc"
})
```

### SCT21_SUB_LOCK_AMOUNT
Remove amount to TotalLockSupply  `(Authorization: creator)`

-  Type : 21
-  Method : 14
-  Parameters :
    1. `Spender`: `DATA`, 10 Bytes - address of the spender.
    2. `Amount`: `QUANTITY` - lock amount

#### Example

```javascript
> rlp.encode([21, 14, [
    0x00000000000000000002, 1500
]])
0xd18003ce8a000000000000000000028205dc
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xd18003ce8a000000000000000000028205dc"
})
```

### SCT21_ACCOUNT_LOCK
Lock account `(Authorization: owner, creator)`

-  Type : 21
-  Method : 15
-  Parameters :
    1. `Account`: `DATA`, 10 Bytes - lock account

#### Example

```javascript
> rlp.encode([21, 15, [
    0x00000000000000000002, 1500
]])
0xd18003ce8a000000000000000000028205dc
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xd18003ce8a000000000000000000028205dc"
})
```

### SCT21_ACCOUNT_UNLOCK
UnLock account `(Authorization: owner, creator)`

-  Type : 21
-  Method : 16
-  Parameters :
    1. `Account`: `DATA`, 10 Bytes - unlock account

#### Example

```javascript
> rlp.encode([21, 16, [
    0x00000000000000000002, 1500
]])
0xd18003ce8a000000000000000000028205dc
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xd18003ce8a000000000000000000028205dc"
})
```


## SCT30
SCT30 is a template that implements the ERC721 Interface. (NFT) A non-fungible token that is used when using transactions for unique items.

### SCT30_CREATE
Create an SCT30 contract.

-  Type : 30
-  Method : 0
-  Parameters :
    1. `Name`: `STRING` - Contract(Token) Name
    2. `Symbol`: `STRING` - Contract(Token) Symbol
    3. `OwnerSymId`: `DATA`, 10 Bytes - address of the contract owner.

#### Example

```javascript
> rlp.encode([30, 0, [
    "SymToken", "STK", 0x00000000000000000001
]])
0xdb0180d88853796d546f6b656e8353544b8a00000000000000000001
sym.sendTransaction({
    to: sym.accounts[0], from: null, type:"0x1", input: "0xdb0180d88853796d546f6b656e8353544b8a00000000000000000001"
})
```

### SCT30_CREATE_ITEM
Generates N items of SCT30. It is a bulk-capable function that can generate up to tx-size 32kb calls in a single call.  `(Authorization: owner, creator)`

-  Type : 30
-  Method : 1
-  Parameters :
    1. `Items`:` ARRAY`, SCT30 items
        - `Type`:` DATA`, type of item
        - `Name`:` STRING`, name of item
        - `Value`:` QUANTITY`, the unique value of item
        - `Category`:` DATA`, category of item (search index value)
        - `Property`:` DATA`, unique attribute of item
        - `Description`: Additional explanation of `DATA`, item

#### Example

```javascript
sct30itemlist = [
    [
        "1",
        "dog",
        "500",
        "animal",
        "mypet1"
    ],
    [
        "2",
        "cat",
        "500",
        "animal",
        "mypet2"
    ],   
]
> rlp.encode([30, 1, sct30itemlist])
0xf30101f0d73183646f678201f486616e696d616c866d797065743180d731836361748201f486616e696d616c866d797065743280
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xf30101f0d73183646f678201f486616e696d616c866d797065743180d731836361748201f486616e696d616c866d797065743280"
})
```

### SCT30_TRANSFER
SCT30 Item transfer `(Authorization: all)`

-  Type : 30
-  Method : 2
-  Parameters :
    1. `Recipient`: `DATA`, 10 Bytes - address of the receiver.
    2. `Index`: `QUANTITY` - index transferred in sct30 item.

#### Example

```javascript
> rlp.encode([30, 2, [
    0x00000000000000000002, 1
]])
0xcf0102cc8a0000000000000000000201
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xcf0102cc8a0000000000000000000201"
})
```

### SCT30_TRANSFER_FROM
Send a delegated item via APPROVE `(Authorization: all)`

-  Type : 30
-  Method : 3
-  Parameters :
    1. `From`: `DATA`, 10 Bytes - address of the from.
    2. `To`: `DATA`, 10 Bytes - address of the receiver.
    3. `Index`: `QUANTITY` - index transferred in sct30 item.

#### Example

```javascript
> rlp.encode([30, 3, [
    0x00000000000000000001, 0x00000000000000000003, 1
]])
0xdc8002d98a000000000000000000018a000000000000000000038201
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xdc8002d98a000000000000000000018a000000000000000000038201"
})
```

### SCT30_APPROVE
Delegate some item to other users `(Authorization: all)`

-  Type : 30
-  Method : 4
-  Parameters :
    1. `Spender`: `DATA`, 10 Bytes - address of the spender.
    2. `Index`: `QUANTITY` - index transferred in sct30 item.

#### Example

```javascript
> rlp.encode([30, 4, [
    0x00000000000000000002, 1
]])
0xd18003ce8a000000000000000000028201
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xd18003ce8a000000000000000000028201"
})
```

### SCT30_ITEM_PAUSE
SCT30 item pause `(Authorization: owner, creator)`

- Type : 30
- Method : 5
- Parameters :
    1. `Index`: `QUANTITY` - index pause in sct30 item.

#### Example

```javascript
> rlp.encode([30, 5, [1]])
0xc40105c101
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xc40105c101"
})
```

### SCT30_ITEM_UNPAUSE
SCT30 item unpause `(Authorization: owner, creator)`

- Type : 30
- Method : 6
- Parameters :
    1. `Index`: `QUANTITY` - index unpause in sct30 item.

#### Example

```javascript
> rlp.encode([30, 6, [1]])
0xc40106c101
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x7", input: "0xc40106c101"
})
```

### SCT30_TRANSFER_OWNER
change owner permissions `(Authorization: owner, creator)`

- Type : 30
- Method : 7
- Parameters : 
    1. `OwnerSymId`: `DATA`, 10 Bytes - address of the contract owner

#### Example

```javascript
> rlp.encode([30, 7, []])
0xc38007c0
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xc38009c0"
})
```

## SCT40
SCT40 is an agreement used for coupons with an improved contract through override of SCT30.

### SCT40_CREATE
Create an SCT40 contract.

-  Type : 40
-  Method : 0
-  Parameters :
    1. `Name`: `STRING` - Contract(Token) Name
    2. `Symbol`: `STRING` - Contract(Token) Symbol
    3. `CPoint` : `QUANTITY` - Coupon Point
    4. `OwnerSymId`: `DATA`, 10 Bytes - address of the contract owner.

#### Example

```javascript
> rlp.encode([40, 0, [
    "SymCoupon", "SYM", 10, 0x00000000000000000001
]])
0xdd0280da8953796d436f75706f6e8353594d0a8a00000000000000000001
sym.sendTransaction({
    to: sym.accounts[0], from: null, type:"0x1", input: "0xdd0280da8953796d436f75706f6e8353594d0a8a00000000000000000001"
})
```

### SCT40_CREATE_COUPON 
Generates N coupon items of SCT40. It is a bulk-capable function that can generate up to tx-size 32kb calls in a single call. `(Authorization: owner, creator)`

-  Type : 40
-  Method : 1
-  Parameters :
    1. `Items`: `ARRAY`, SCT40 Coupon items
       - `Type` : `DATA` type of coupon item
       - `Name`: `STRING` name of coupon item
       - `Point` :`QUANTITY` and cpoint to be deducted when creating a Coupon item 
       - `GroupNo` : `DATA` and group of couple items (search index value)
       - `CouponNo` : `DATA`, unique attribute of item
       - `Etc` : `DATA` and 'coupon item' additional explanation
#### Example

```javascript
couponitemlist = [
    [
        "1",
        "coupon1",
        "1",
        "xxx",
        "123",
        "etc",
    ],
    [
        "2",
        "coupon2",
        "1",
        "xxx",
        "456",
        "etc",
    ],   
]
> rlp.encode([40, 1, couponitemlist])
0xf10201eed63187636f75706f6e3101833132338365746383657463d63187636f75706f6e3201833435368365746383657463
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xf10101eed63187636f75706f6e3101833132338365746383657463d63187636f75706f6e3201833435368365746383657463"
})
```

### SCT40_TRANSFER
SCT40 coupon Item transfer. `(Authorization: all)`

-  Type : 40
-  Method : 2
-  Parameters :
    1. `Recipient`: `DATA`, 10 Bytes - address of the receiver.
    2. `Index`: `QUANTITY` - index transferred in sct40 item.

#### Example

```javascript
> rlp.encode([40, 2, [
    0x00000000000000000002, 1
]])
0xcf0202cc8a0000000000000000000201
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xcf0202cc8a0000000000000000000201"
})
```

### SCT40_TRANSFER_FROM
Send a delegated coupon item via APPROVE `(Authorization: all)`

-  Type : 40
-  Method : 3
-  Parameters :
    1. `From`: `DATA`, 10 Bytes - address of the from.
    2. `To`: `DATA`, 10 Bytes - address of the receiver.
    3. `Index`: `QUANTITY` - index transferred in sct40 item.

#### Example

```javascript
> rlp.encode([40, 3, [
    0x00000000000000000001, 0x00000000000000000003, 1
]])
0xdc8002038a000000000000000000018a000000000000000000038201
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xdc8002038a000000000000000000018a000000000000000000038201"
})
```

### SCT40_APPROVE
Delegate some item to other symid `(Authorization: all)`

-  Type : 40
-  Method : 4
-  Parameters :
    1. `Spender`: `DATA`, 10 Bytes - address of the spender.
    2. `Index`: `QUANTITY` - index transferred in sct40 item.

#### Example

```javascript
> rlp.encode([40, 4, [
    0x00000000000000000002, 1
]])
0xd18002048a000000000000000000028201
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xd18003ce8a000000000000000000028201"
})
```

### SCT40_COUPON_USE
SCT40 coupon item use `(Authorization: owner, creator)`

- Type : 40
- Method : 5
- Parameters :
    1. `Index`: `QUANTITY` - index pause in sct40 item.

#### Example

```javascript
> rlp.encode([40, 5, [1]])
0xc40205c101
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xc40105c101"
})
```

### SCT40_COUPON_PAUSE
SCT40 coupon item pause `(Authorization: owner, creator)`

- Type : 40
- Method : 6
- Parameters :
    1. `Index`: `QUANTITY` - index unpause in sct30 item.

#### Example

```javascript
> rlp.encode([40, 6, [1]])
0xc40206c101
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xc40106c101"
})
```

### SCT40_COUPON_UNPAUSE
SCT40 coupon item unpause `(Authorization: owner, creator)`

- Type : 40
- Method : 7
- Parameters :
    1. `Index`: `QUANTITY` - index unpause in sct30 item.

#### Example

```javascript
> rlp.encode([40, 6, [1]])
0xc40207c101
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xc40106c101"
})
```

### SCT40_TRANSFER_OWNER
change owner permissions `(Authorization: owner, creator)`

- Type : 40
- Method : 8
- Parameters : 
    1. `OwnerSymId`: `DATA`, 10 Bytes - address of the contract owner

#### Example

```javascript
> rlp.encode([40, 8, []])
0xc38007c0
sym.sendTransaction({
   to: "0x0CED1024EEd02B234df2", from: sym.accounts[0], type:"0x1", input: "0xc38009c0"
})
```