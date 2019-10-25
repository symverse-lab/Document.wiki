
**SymID Infrastructure**
================

SymID, one of the core technologies of SymVerse blockchain is a self-sovereign,
digital ID-based technology that relies on authentication, verification,
transactions, records, and credentials.

**Summary**
===========

 By issuing personal information via SymID, the data gets automatically recorded
on the blockchain. This allows for the ID users and issuers to be securely
exchanged due to a provable security of cryptographic proofs, ensures high
reliability and transparency compared to the existing ID management system,
avoid single point failure problem, and provide a convenient and private
identity verification without revealing users’ personal data. Moreover, storage
capacity can be greatly reduced because the public key is not stored as an
account like the existing blockchains.

 By allowing the service providers have options to provide anonymity and/or
real-name system (KYC, AML), it both contains the characteristics of the
permissioned and permissionless block-chain.

 Symid also supports verification of ownership in case of loss or theft of
private keys, by verifying the records in the transaction history with the
corresponding SymID. (Not available in the current version)

 It is designed for any ID-based IT enterprises to easily implement
blockchain functions to their service systems and evolve into Fractal
Network in the coming future.

**SymID Characteristics**
=========================

 SymID covers various subjects such as DID, SSI (self-sovereign),
Zero-Knowledge Proof, and has the following characteristics.

-   Existence: Prove user’s identity.

-   Decentralization: Addresses the single point of failure problem by
    decentralized identifier (DID) identity management.

-   Self-Sovereignty: Allows users to take control and ‘own’ f their personal
    information.

-   Privacy: Provides access to services without revealing personal information
    and/or only selective and relevant information when needed.

-   Security: Provide a provable security to owners, issuers and verifiers based
    on cryptographic proofs.

-   Interoperability: Provides a solid foundation for ID-based systems
    on-ramping onto the blockchain network and allows for interoperability among
    different participants in the Symverse Blockchain.

-   Portability: It can be used in any system that supports SymID using
    SymWallet.

-   With just 10 Bytes, you can manage user information on various account
    information, verification and transaction history

-   Extensibility: Fractal Network, one of the core technologies of Symverse
    Blockchain, enables communication with other network participants.

-   Protection: Protect each other's rights when there are contentions between
    participants using SymID.

-   Persistence: It can be used permanently.

-   Trusted Network: Supports PKI-based trusted network configuration between
    SymID users.

-   KYC, AML: To prevent fraudulent transactions by securing user credibility.

-   Anonymity: Anonymity: Participants (service providers and users) can ensure
    anonymity.

-   Credential: Deals with the identification and credentials of the user and
    provides information for the service provider to determine the user's
    credentials (adult certification, driver's license, graduation certificate,
    etc.)

-   Stamp: Removes personal data from credentials and determine only for
    eligibility.

**SymID Format**
================

Each user gets one Citizen ID and it can issue numerous Accounts.

Therefore, `User : Citizen ID : SymID = 1 : 1 : N`

 SymID contains the user's Account information, so it can be used as an
account number when performing transactions. In general, users do not have
to worry about details and only need to manage SymID.

 SymID is issued with an Account, and SymID and Account are composed of the
items in the following table.

## SymID (DID)
| Field           | sub-field |  Size    |       Explanation          |
|-----------------|-----------|---------:|----------------------------|
| Version         |           | 2 bits   | Version number             |
| Citizen ID      | CA ID     | 14 bits  | Issuer identification code |
|                 | Random    | 6 Bytes  | User identification code   |
| SeqNum          |           | 2 Bytes  | Account sequential number  |

## Account (Document)
| Field                       | Size     |       Explanation          |
|-----------------------------|---------:|----------------------------|
| PubKeyHash                  | 20 Bytes | Public-Key hash            |
| Role                        | 2 Bytes  | Role and purpose of SymID  |
| Verification Flag           | 2 Bytes  | Issuer verification strength       |
| State                       | 1 Byte   | SymID Status                       |     
| Credit                      | 1 Byte   | Block-Chain external credit rating |     
| Country                     | 1 Byte   | Country code                       |     
| Ref. code                   | 4 Bytes  | Issuer reference code              |     
| Issued                      | 7 Bytes  | Date issued                        |       

-   Citizen ID: Can be used to reflect a person’s identity, like an existing ID card.
    -   8 Bytes
    -   It consists of 'CA ID' and 'Random'.

-   CA ID : It is a code assigned by each issuer (CA) and assigned by the Master CA.
    -   0x0001: Master CA (SymVerse Foundation)
    -   0x0001 : Master CA (SymVerse Foundation)
    -   0x0002 \~ 0x0400 : Trusted CA
    -   0x0401 \~ 0x0800 : Public CA
    -   0x0801 \~ 0x1400 : Anonymous CA
    -   0x1401 \~ 0xFFFF : Reserved

-   Random : number assigned by CA to each user.

    -   0x00...01 : CA
    -   0x00...02 or above : Normal user

-   SeqNum : Issued serial number of the Account.
    -   1 : Reserved
    -   2 \~ 9999 : Account
    -   above 10000 : Reserved

-   PubKeyHash : Lower 20 bytes of the user's Public-Key hash value. It is used
    for signature verification during mutual authentication or remittance.

-   Role : Refers to the role of SymID. This code is used for identifying its
    characteristics, such as industrial functions and tax related burdens.
    -   0x0001 : General (default)
    -   …      : reserved
    -   0xF0F0 : Master CA
    -   0xF0F1 : CA

-   Verification Flag : Provides information about how strong SymID has been
    registered and verified with the identity. Each bit contains a meaning.
    -   lsb+5 \~ msb : reserved
    -   lsb+4 : deposit
    -   lsb+3 : Checks face-to-face
    -   lsb+2 : Checks whether national ID card is confirmed
    -   lsb+1 : Checks phone number
    -   lsb+0 : Checks e-mail

-   State : Provides information about the current state of the SymID. Status
    type is Active (default), Revoked, Locked, Holding, Marked. The meaning of
    each state is as follows.
    -   0x01 : Active (default)
    -   0x02 : Revoked, discarded by the user.
    -   0x03 : Locked, suspend transaction by the user
    -   0x04 : Holding, (Not currently used.)
    -   0x05 : Marked, Set up by the foundation to keep watch of cautionary accounts.

![symid1](https://github.com/symverse-lab/Document/wiki/document/image/symid1.png)

-   Credit: Refers to an index of SymID's block-chain external credit rating.
    (Oracle technology applied)

-   Ref. code : Space allocated for CA to input additional information about
    SymID when issuing.

-   Issued : Date and time of creation of the SymID, in the order of YY YY MM DD HH MM SS.

-   Example of SymID’s structure

| SymID Example                    |                          |
|--------------------------------- |--------------------------|
| Master CA’s 1st Account          | 0x0001 000000000001 0002 |
| Master CA’s 2nd Account          | 0x0001 000000000001 0003 |
| Oracle                           | 0x0001 000000000002 0002 |
| Reward                           | 0x0001 000000000003 0002 |
| 1st CA’s 1st Account             | 0x0002 000000000001 0002 |
| 1st CA’s 2nd Account             | 0x0002 000000000001 0003 |
| 1st CA’s 1st User’s 1st Account  | 0x0002 XXXXXXXXXXXX 0002 |
| 1st CA’s 1st User’s 2nd Account  | 0x0002 XXXXXXXXXXXX 0003 |
| 1st CA’s 2nd User’s 1st Account  | 0x0002 YYYYYYYYYYYY 0002 |

**System configuration**
========================

 All participants using SymVerse Block-Chain must have SymID, and systems
using SymID is divided into issuer (CA), user, SymID ledger, and personal
information data repository, as shown below.

![symid2](https://github.com/symverse-lab/Document/wiki/document/image/symid2.png)

-   User : In order to access Block-Chain, the issuer needs to be issued a
    SymID. Users can be classified as follows according to their role.

    -   Service consumer : Users requesting access to services from service
        providers via SymID

    -   Service provider : Verifies whether to grant the service by verifying the
        SymID of the submitted information by the user and provides the service when
        verification is complete.

-   Issuer : The issuer is divided into 'Root Issuer' (Master CA) and 'General
    Issuer' (CA). The 'Root Issuer' checks the qualification of the general
    issuer and records the SymID of the general issuer in the 'SymID ledger'.
    'General Issuer' is divided into Trusted, Public, and Anonymous issuers
    depending on the strength of user's verification identity and the anonymity
    guarantee.
    -   Trusted Issuer: Issuing SymID that can be used to provide services to
        citizens of a specific country and/or to provide services that may be of
        concern to age or tax evasion.

    -   Public issuer: Issue SymID that can be used to provide services when it is
        difficult to identify an individual

    -   Anonymous issuer: Issue SymID that can be used to provide services that
        guarantee anonymity

![symid3](https://github.com/symverse-lab/Document/wiki/document/image/symid3.png)

 The above figure is a diagram in which various kinds of SymIDs are issued
depending on the identity verification strength and anonymity guarantee by
the participation of multiple issuers.

-   SymID ledger : Refers to a Citizen-Block that is added to the blockchain
    to record and verify the user's or issuer's SymID information. User
    identification of all transactions is made with SymID. On the other hand,
    Main-Block is a block that stores transaction details.

![symid4](https://github.com/symverse-lab/Document/wiki/document/image/symid4.png)

-   Privacy Repository : It is a separate repository apart from the
    distributed network that stores personal information provided by the user
    used when issuing SymID.

**Services using SymID**
========================

-   Trusted service

 In case of services when dealing with citizens of a certain country and/or
in instances where age, tax, etc., related issues can arise, such service
may be provided only to the user 100a (see above diagram), whose SymID is
issued by the trusted issuer, 200a. You can track and verify the usage
history via Block-Chain, which includes SymID. Therefore, in the event of
conflict resolutions among participants, each right can be protected more
transparently.

-   Public service

 The public issuer 200b may check only the bare minimum information that is
difficult to identify an individual, such as an e-mail and tracks and
verifies usage history via block-chain that is tied to SymID.

-   Anonymous service

 The anonymous issuer 200c issues SymID without requiring any personal
information from the user. By ensuring anonymity, participants have more
free economic activities and expressions.

**Process flow of SymID** 
==========================

-   When issuing SymID**

![symid5](https://github.com/symverse-lab/Document/wiki/document/image/symid5.png)

 The above figure is a flow chart showing the process of issuing SymID
according to the role of issuer, user, block-chain, and personal information
repository.

1. The user (100a) generates public and private key.
    -   The private key of the user 100a is encrypted and stored securely in the keystore.

2. User (100a) performs a mutual authentication and connects to the issuer
   using the issuer’s SymID obtained from Block-Chain

3. User (100a) provides public key and personal data to the issuer and requests
   issuance of SymID
    -   The issuer securely stores the personal data provided by the user in a
        personal data repository separate from the block chain.

4. The issuer records the SymID in the Block-Chain, shares it with other users
   via Block-Chain, and issues SymID to the user.

    -   The user 100a checks whether the SymID is correctly recorded in the
        block-chain.
    -   The issuer signs it with their private key when creating user’s SymID.
    -   SymID created by the issuer is used to ensure uniqueness throughout all
        blockchain networks that the issuer participates.

-   **When verifying SymID**

![symid6](https://github.com/symverse-lab/Document/wiki/document/image/symid6.png)

 The figure above is a flow chart showing the procedure of the service
provider (100b) checking the SymID of another user (100a). Verification
steps are as follows:

1.  User (100a) who wants to access the service performs a mutual authentication
    via using issuer's SymID in the Block-Chain and the SymID of the service
    provider’s (100b)
    -   Users can be searched based on the public information recorded in the
        Block-Chain before executing a call. (Currently not implemented)
    -   The user may choose to reject mutual authentication of the counterparty
        after checking the user’s public records of SymID

2.  The service provider (100b) determines whether to provide the service to
    user (100a) depending on the verification of SymID.

3.  The service provider (100b) allows user 100a to access the service.
