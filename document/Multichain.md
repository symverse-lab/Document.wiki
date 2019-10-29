Introduction
=============

SymVerse’s multichain structure consist largely of two parts: first is the Main
Block that stores confirmed transaction details and second is Sub Blocks, which
deal with various blockchain operations. This allows for the simplification of
the data structure and lends itself to transforming complex business logic into
streamlined systematic databases.

**Contents**

- [Multichain Types](#multichain-types)
- [Interweaving of Chains](#interweaving-of-chains)
- [Block Validation](#block-validation)
- [Block Structure](#block-structure)
    - [Main Block Structure](#main-block-structure)
    - [Warrant Block Structure](#warrant-block-structure)
    - [Citizen Block Structure](#citizen-block-structure)
    - [Oracle Block Structure](#oracle-block-structure)

Multichain Types
==================
-   Main block chain: stores current transactions as well as records of
contribution-based rewards

-   Citizen block chain: stores ID information

-   Warrant block chain: stores Warrant Node selection information

-   Oracle block chain: stores exchange rate between tokens, governance

-   Future block chain: stores predetermined, future transactions

Interweaving of Chains
======================
In order to enhance the security of the blockchain, the Main Block is created
periodically, regardless of transaction activity, whereas Sub Blocks are created
on an ad hoc basis alongside with the Main Block when data needs to be recorded.

Sub Blocks, compared to the Main Block, are more likely susceptible to
manipulation due to the smaller sized data set. To mitigate the issue, we
enabled all Sub Blocks to be intricately interwoven together with the Main
Block. Thus, when Sub Block is created, the information (Number) of the Main
Block gets recorded onto the Sub Block and conversely, the corresponding Sub
Block information (number, hash) gets recorded on the Main Block. It is designed
in such a way so that the sub blocks cannot be arbitrarily manipulated. (See
CBHash, WBHash, OBHash, CBNum, WBNum, OBNum of Main Block and RelatedMBNum of
each Sub Block.)

![multichain1](https://github.com/symverse-lab/Document/wiki/document/image/multichain1.png)

Several blocks are connected by series of internal chains and are made
irreversible as blocks expand by way of directed acyclic graph (DAG) structure.
Therefore, in order to manipulate a specific block of a specific Sub chain, it
must forge all digital signatures of an unspecified number of Warrant Nodes that
change periodically from the genesis block of the main block chain.

![multichain2](https://github.com/symverse-lab/Document/wiki/document/image/multichain2.png)

In addition, by recording the valid Sub Block information (Number) onto the
newly created Main Block, it can identify active Sub Blocks at the time of the
Main Block generation.

Sub Blocks may carry different timestamps for creating and implementation of
blocks.

As you can see in the figure below, when creating the Main Block at M2, the
final Citizen Block is at C1. In other words, the recorded information of C1 is
reflected at the Main Block M2.

Moreover, we can see that Warrant Nodes, which have been active since Main Block
M3, are recorded as W1 at M3. Warrant Blocks are created several blocks before
the actual implementation. (For example, Warrant Block for the Main Block Number
100 to 200 is created at the Main Block Number 90.) To manage this, Warrant
Block includes the implementation period for each Warrant Block as well as
Warrant Node term.

Reference

>   Main Block's ActiveCBNum, ActiveWBNum, ActiveOBNum

![multichain3](https://github.com/symverse-lab/Document/wiki/document/image/multichain3.png)

Block Validation
================

Block validation is done by verifying a signature contained within each block.
The signature in the block uses a joint signature scheme, created by combining
all the signatures from the Warrant nodes in the consensus.

![multichain4](https://github.com/symverse-lab/Document/wiki/document/image/multichain4.png)

To validate such aggregated signature as seen above, it must identity all the
Warrant nodes in the block consensus. This method of validation will allow it to
be extremely time-consuming and nearly impossible to manipulate any blocks in
the network, since every digital signature on the list must be forged.

![multichain5](https://github.com/symverse-lab/Document/wiki/document/image/multichain5.png)


Block Structure
===============

-  Data size

| **Type**          | **Size(Bytes)** |
|-------------------|----------------:|
| uint64            | 8               |
| common.Address    | 10              |
| Common.Hash       | 32              |
| common.PubKeyHash | 20              |
| \*big.Int         | variable        |
| BKeyPub           | 65              |
| BKeyPubSigned     | 128             |
| Sign              | 64              |
| Bloom             | 256             |
| Extra             | 256             |
| Payload           | 32000           |
<br>

## Main Block Structure

| **Name**       | **Type**      | **Description**                             |
|----------------|---------------|---------------------------------------------|
| header         | \*Header      | Header                                      |
| transactions   | Transactions  | List of transactions in the block           |
| rewards        | Rewards       | List of rewards in the block                |
| validatorInfos | ValidatorInfo | Warrant Node history of the block consensus |
| signInfo       | \*SignInfo    | Signature information for block validation  |

-   Header Structure in Main Block

| **Name**    | **Type**       | **Json Name**    | **Description**                                                          |
|-------------|----------------|------------------|--------------------------------------------------------------------------|
| ParentHash  | Common.Hash    | parentHash       | The hash value of the parent block header                                |
| Primary     | Common.Address | primary          | SymID of the block proposer                                              |
| Root        | Common.Hash    | stateRoot        | Hash value of state tree root                                            |
| SctRoot     | Common.Hash    | sctStateRoot     | Hash value of the SCT tree root                                          |
| TxHash      | Common.Hash    | transactionsRoot | Hash value of the transaction tree root                                  |
| RewardHash  | Common.Hash    | rewardRoot       | Hash value of the reward tree root                                       |
| ReceiptHash | Common.Hash    | receiptsRoot     | Hash value of the receipt tree root                                      |
| CBHash      | Common.Hash    | cbHash           | Hash value of the Citizen Block connected to the Main Block              |
| WBHash      | Common.Hash    | wbHash           | Hash value of the Warrant Block connected to the Main Block              |
| OBHash      | Common.Hash    | obHash           | Hash value of the Oracle Block connected to the Main Block               |
| Number      | \*big.Int      | number           | Block height                                                             |
| CBNum       | \*big.Int      | cbNum            | Height of Citizen Block connected to the Main Block                      |
| WBNum       | \*big.Int      | wbNum            | Height of Warrant Block connected to the Main Block                      |
| OBNum       | \*big.Int      | obNum            | Height of Oracle Block connected to the Main Block                       |
| ActiveCBNum | \*big.Int      | activeCbNum      | Height number of the latest created Citizen Block                        |
| ActiveWBNum | \*big.Int      | activeWbNum      | Warrant Block height for block validation                                |
| ActiveOBNum | \*big.Int      | activeObNum      | Height of Oracle Block currently in effect                               |
| Bloom       | Bloom          | logsBloom        | Represent logs of transactions in bloom filter                           |
| TickStamp   | \*big.Int      | tickStamp        | The value that counts for every block generation interval (BlockGenTick) |
| Time        | \*big.Int      | timeStamp        | Timestamp epoch value (UTC)                                              |
| GasLimit    | uint64         | gasLimit         | Sum of the total gas currently payable per block                         |
| GasUsed     | uint64         | gasUsed          | Sum of total gas used from transactions within the Main Block            |
| Extra       | []byte         | extraData        | Additional information (optional)                                        |

-   Transactions in Main Block

| **Name**     | **Type**         | **Json Name** | **Description**                                                               |
|--------------|------------------|---------------|-------------------------------------------------------------------------------|
| Publisher    | common.Address   | from          | Sender address                                                                |
| AccountNonce | uint64           | nonce         | Transaction serial number                                                     |
| Price        | \*big.Int        | gasPrice      | Gas fee paid by the sender to process transactions                            |
| GasLimit     | uint64           | gas           | Maximum gas amount allowed to process a transaction                           |
| Recipient    | common.Address   | to            | Receiver address (account or contract address)                                |
| Amount       | \*big.Int        | value         | Number of tokens sending to a receiver                                        |
| Payload      | []byte           | input         | Random message or smart contract function call or code to generate a contract |
| Type         | uint64           | type          | Transaction type ( 0: original, 1:sct, 2:deposit)                             |
| WorkNode     | []common.Address | workNodes     | Work node SymID that mediates transactions                                    |
| Extra        | []byte           | extraData     | Additional information (optional)                                             |
| V            | \*big.Int        | v             | ECDSA signature component                                                     |
| R            | \*big.Int        | r             | ECDSA signature component                                                     |
| S            | \*big.Int        | s             | ECDSA signature component                                                     |

-   Rewards in Main Block

| **Name** | **Type**       | **Json Name** | **Description**                   |
|----------|----------------|---------------|-----------------------------------|
| SymId    | Common.Address | symId         | Account of SymID for rewards      |
| Value    | \*big.Int      | value         | Reward amount                     |
| Type     | uint           | type          | Reward type (Reserved)            |
| Extra    | []byte         | extraData     | Additional information (optional) |

-   ValidatorInfos in Main Block

| **Name** | **Type**       | **Json Name** | **Description**                                |
|----------|----------------|---------------|------------------------------------------------|
| SymId    | Common.Address | symId         | SymID node that is in favor of block consensus |
| Extra    | []byte         | extraData     | Additional information (optional)              |

-   SignInfos in Main Block

| **Name** | **Type**  | **Json Name** | **Description**                                                                                                     |
|----------|-----------|---------------|---------------------------------------------------------------------------------------------------------------------|
| MBNum    | \*big.Int | mbNum         | The Main Block height associated with signature information (Used for synchronizing blocks)                         |
| Sign     | []byte    | sign          | Aggregated signature value (Signature created by the block validator + the value of the combined primary signature) |
| Extra    | []byte    | extraData     | Additional information (optional)                                                                                   |

    - Validator signature range (Header, Transactions, Rewards)
    - Primary signature range (Header, Transactions, Rewards, ValidatorInfos)

## Warrant Block Structure

| **Name** | **Type**        | **Description**                                   |
|----------|-----------------|---------------------------------------------------|
| header   | \*WarrantHeader | Header                                            |
| warrants | []\*Warrant     | List of Warrant node information within the block |

-   Header in Warrant Block

| **Name**     | **Type**    | **Json Name** | **Description**                                                                              |
|--------------|-------------|---------------|----------------------------------------------------------------------------------------------|
| ParentHash   | Common.Hash | parentHash    | Hash value of the parent block header                                                        |
| RelatedMBNum | \*big.Int   | relatedMbNum  | Main block height associated with the block                                                  |
| WarrantHash  | Common.Hash | warrantsRoot  | The hash value for the Warrant node information tree root                                    |
| Number       | \*big.Int   | number        | Current block height                                                                         |
| BeginMBNum   | \*big.Int   | beginMbNum    | Main Block starting number that can be validated using Warrant node information in the block |
| EndMBNum     | \*big.Int   | endMbNum      | Main Block ending number that can be validated using Warrant node information in the block   |
| Extra        | []byte      | extraData     | Additional information (optional)                                                            |

-   Warrant Data in Warrant Block

| **Name**      | **Type**         | **Json Name** | **Description**                                                     |
|---------------|------------------|---------------|---------------------------------------------------------------------|
| SymId         | \*Common.Address | symId         | Sym ID node acting as Warrant node                                  |
| BKeyPub       | []byte           | bKeyPub       | Public key value for block validation                               |
| BKeyPubSigned | []byte           | bKeyPubSigned | Value of the signed public key via account key for block validation |
| Group         | \*uint64         | group         | Warrant node group (A or B)                                         |
| Elected       | \*big.Int        | elected       | Main Block starting number that acts as a Warrant node              |
| Finished      | \*big.Int        | finished      | Main Block ending number that acts as a Warrant node                |
| Extra         | []byte           | extraData     | Additional information (optional)                                   |

## Citizen Block Structure

| **Name**     | **Type**            | **Description**                    |
|--------------|---------------------|------------------------------------|
| **header**   | **\*CitizenHeader** | Header                             |
| **citizens** | **[]\*Citizen**     | Citizen data list within the block |

-   Header in Citizen Block

| **Name**     | **Type**    | **Json Name** | **Description**                               |
|--------------|-------------|---------------|-----------------------------------------------|
| ParentHash   | Common.Hash | parentHash    | Hash value of parent block header             |
| Root         | Common.Hash | stateRoot     | Hash value of Citizen state tree root         |
| RelatedMBNum | \*big.Int   | relatedMbNum  | Main block height number related to the block |
| CitizenHash  | Common.Hash | citizensRoot  | Hash value of Citizen information tree root   |
| Number       | \*big.Int   | number        | Block height                                  |
| Extra        | []byte      | extraData     | Additional information (optional)             |

-   Citizen Data in Citizen Block

| **Name**     | **Type**          | **Json Name** | **Description**                                                                      |
|--------------|-------------------|---------------|--------------------------------------------------------------------------------------|
| Publisher    | common.Address    | from          | CA’s SymID that issued Citizen information                                           |
| Recipient    | \*common.Address  | to            | Reserved                                                                             |
| AccountNonce | uint64            | nonce         | Citizen serial number                                                                |
| SymId        | common.Address    | symId         | New registration or to be updated Citizen’s SymID                                    |
| AKeyPubH     | common.PubKeyHash | aKeyPubH      | 20bytes, Account publickey hash (20bytes cut)                                        |
| VFlag        | \*uint64          | vFlag         | Verification level                                                                   |
| Country      | \*uint64          | country       | Country code                                                                         |
| Status       | \*uint64          | status        | Status code ( 0x01: Active, 0x02 :Revoked, 0x03 : Locked, 0x04 : Marked              |
| Credit       | \*uint64          | credit        | Credit                                                                               |
| Role         | \*uint64          | role          | Role ( 0xf0f0 : Master CA, 0xf0f1 : CA, 0xf0f2 : Oracle, 0x1 : general, 0x02 : Dapp) |
| RefCode      | \*uint64          | refCode       | Issuer reference code                                                                |
| WriteTime    | \*big.Int         | writeTime     | New registration or update request time                                              |
| Extra        | []byte            | extraData     | Additional information (optional)                                                    |
| V            | \*big.Int         | v             | ECDSA signature component                                                            |
| R            | \*big.Int         | r             | ECDSA signature component                                                            |
| S            | \*big.Int         | s             | ECDSA signature component                                                            |

## Oracle Block Structure

| **Name** | **Type**       | **Description**                   |
|----------|----------------|-----------------------------------|
| header   | \*OracleHeader | Header                            |
| citizens | []\*Oracle     | Oracle data list within the block |

-   Header in Oracle Block

| **Name**     | **Type**    | **Json Name** | **Description**                                     |
|--------------|-------------|---------------|-----------------------------------------------------|
| ParentHash   | Common.Hash | parentHash    | Hash value of parent block header                   |
| Root         | Common.Hash | stateRoot     | Hash value of state Oracle tree root                |
| RelatedMBNum | \*big.Int   | relatedMbNum  | The Main block height number connected to the block |
| OracleHash   | Common.Hash | citizensRoot  | Hash value of Oracle information tree root          |
| Number       | \*big.Int   | number        | Block height                                        |
| Extra        | []byte      | extraData     | Additional information (optional)                   |

-   Oracle Data in Oracle Block

| **Name**     | **Type**         | **Json Name** | **Description**                   |
|--------------|------------------|---------------|-----------------------------------|
| Publisher    | common.Address   | from          | Symid of Oracleizer               |
| Recipient    | \*common.Address | to            | Reserved                          |
| AccountNonce | uint64           | nonce         | Oracle serial number              |
| Payload      | []byte           | payload       | Oracle parameter information      |
| Extra        | []byte           | extraData     | Additional information (optional) |
| V            | \*big.Int        | v             | ECDSA signature component         |
| R            | \*big.Int        | r             | ECDSA signature component         |
| S            | \*big.Int        | s             | ECDSA signature component         |
