

-   SymVerse blockchain 의 기반이된 기술은 무언인가요? BTC or ETH?

    SymVerse는 독자적이 Blockchain 기술입니다.
    go-ethereum의 source code를 기반으로 코드 작성을 했지만 내부 동작 방식은 Etheredum과 많이 다릅니다.
    대표 적으로 SymVerse 는 PoW나 PoS를 사용하지 않습니다.
    P2P 프로토콜과 API기술은 Ethereum 과 거의 동일 합니다.

-   Official website

    https://www.symverse.com

-   SymVerse source code

    We don't have plans to open yet. we will gradually open the source code in the future.

-   SymVerse API documents

    https://github.com/symverse-lab/Document/wiki

-   Block-chain browser

    https://symscan.symverse.com/

-   Software/binary download address

    we will gradually release the binary(gsym) in the coming months

-   How much CPU and Ram resources will the program consume?

    we recomend 32G ram, 16 core cpu and 1T disk (we have just opened our main-net, so it doesn't require heavy resourses.)

-   Key operation API instructions

    https://github.com/symverse-lab/Document/wiki/JSON-RPC-API
 
-   How to get block height?

    https://github.com/symverse-lab/Document/wiki/JSON-RPC-API#sym_blocknumber


-   How to create new address?

    SymID is required to use SymVerse Blockchain. 
    SymID can be issued using SymWallet(an app for Mobile).
    Alternatively, you can directly link with the CA to issue SymID.

-   How to transfer?

    https://github.com/symverse-lab/Document/wiki/Transaction

-   How to get all transactions related to one wallet/account?

    We can provide you with such api at https://symscan.symverse.com/. However, when there is a heavy load, you have to develop this function in-house.


-   How to get balance for one wallet/account?

    https://github.com/symverse-lab/Document/wiki/JSON-RPC-API#sym_getbalance

-   How to export（dump/backup）wallet ?
    - Copy the keystore file in node(gsym).
    - Use export function when backing up from SymWallet.

-   How to import wallet?
    - Paste the keystore file to node(gsym).
    - Use import function when importing to SymWallet.

-   SymID란 무엇인가요?

    SymID는 블록체인의 계정 주소로 사용되고, CA에서 발급해 줍니다. SymID에 대한 계정 정보는 CA를 통해 블록체인에 등록되고, 해당 정보를 블록체인에서 조회하여 확인할 수 있습니다.
    자세한 사항은 [SymID에 대한 문서](https://github.com/symverse-lab/Document/wiki/SymID)를 참조하시기 바랍니다.

-   CA란 무엇입니까?

    CA(Citizen Aliance)는 사용자의 신원을 확인하여 SymID를 발급하고, 해당 SymID의 계정 정보를 블록체인에 등록해 주는 역할을 합니다.

-   멀티 체인이란 무엇인가요?

    SymVerse는 거래 내역을 처리하여 기록하는 Main-block과 SymId 정보를 저장하는 Citizen-block, Warrant Node 활동 내역을 저장하는 Warrant-block, Oracle 정보를 저장하는 Oracle-block로 이루어져 있습니다.
    이들은 각각의 체인으로 연결되고, 체인간에는 블록 생성시 연결 정보를 포함하여 서로간에 dependency를 갖습니다.
    이렇게 정보 별로 여러 체인을 구성하고 서로간 연결 구조를 갖는 방법을 멀티 체인이라 합니다.

-   Symverse의 보상은 어떤 방식으로 이루어지나요?

    Symverse 블록체인은 사용자 중심의 보상 서비스를 제공하고 있습니다. 보상은 약 1일간 거래 내역에 따라 사용된 gas와 새롭게 발행된 coin을 내부 메커니즘에 따라 사용자들에게 분배해 줍니다. 자세한 분배 방식은 SymEconomy 문서를 참조하시기 바랍니다.

-   심버스의 Node 종류는 어떤 것이 있습니까?

    Symverse의 Node는 Warrant Node, Work Node가 있고, 사용자 인증용 Oracle Server인 CA Node로 구성됩니다.
    Warrant Node는 Blockchain의 합의를 전담하는 Node들이고, Work Node는 transaction 중계와 검증을 수행하고, CA는 사용자를 인증하여 SymID를 생성하고 블록체인에 등록해 주는 역할을 합니다.
    그리고 사용자 인터페이로 SymWallet이 있으며 블록체인 정보 제공 서비스로 SymScan이 있습니다.

-   Symverse에서 운영하는 네트워크는 무엇이 있는가요?
    현재는 일반 사용자들이 Wallet을 통해 접속하여 거래를 할 수 있는 Main-net 과 Symverse 블록체인을 이용해 다양한 dApp을 개발이나 테스트를 수행해 볼 수 있는 Test-net이 있습니다.
    
-   Symverse에서 운영하는 네트워크에 접속하기 위해서는 어떻게 해야 하나요?
    일반적으로 사용자들은 Wallet을 실행하여 Main-net에 접속하여 여러 서비스를 사용할 수 있습니다.

-   Transaction 발행시 정상적으로 처리되었는지 확인하는 방법은 무엇입니까?
    Transaction은 정상적으로 발행되면 sym_getTransaction("<tx_hash>") 메소드로 transaction hash 값을 조회하여 발행 여부를 확인할 수 있습니다.
    그리고 거래 처리가 완료되면 블록체인에 기록되고, sym_getReceipt("<tx_hash>") 메소드를 사용하여 거래 성공 여부를 확인할 수 있습니다.
    자세한 사항은 [API 문서](https://github.com/symverse-lab/Document/wiki#gsym-blockchain-node)를 참조하시기 바랍니다.

-   Node 운영 중 bug 사항을 발견했습니다. 어디에 문의해야 하나요?
    Bug 사항에 대해 자세한 설명과 log 등을 모아 개발자 커뮤니티로 문의해 주시기 바랍니다.

-   Symverse에 추가 기능을 제안하고 싶습니다. 어디에 문의해야 하나요?
    해당 제안 내용을 자세한 설명과 함께 개발자 커뮤니티로 문의해 주시기 바랍니다.

-   스마트컨트랙트를 이용해 토큰이나 쿠폰을 생성해 보고 싶습니다. 어떻게 해야 하나요?
    SCT 사용법에 대한 내용은 [SCT 설명](https://github.com/symverse-lab/Document/wiki/SCT), [API 문서](https://github.com/symverse-lab/Document/wiki/JSON-RPC-SCT-API)를 참조하시기 바랍니다.

