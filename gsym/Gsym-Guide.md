
# Gsym 실행 방법

```shell
    > gsym --testnet --rpc --rpcaddr "0.0.0.0" --syncmode “full”
    --rpcport 8545 --rpcapi "admin,sym,debug,net,personal,web3,pon,citizen" --verbosity 3
```

Main-net과 연결을 하기 위해서는 networkid 옵션을 주지 않고 실행
-   test-net에 접근하기 위해서는 --networkid 옵션을 2으로 주거나 --testnet 옵션을 넣어 실행
-   Options
    - datadir – gsym 데이터 저장 폴더를 의미 ( keystore, 블록체인 데이터 )
    - networkid – private network 연결시 지정 ( 1: main-net, 2: test-net )
    - port – Network listening p2p port (default: 30303)
    - rpcapi – 제공할 http-rpc interface API
    - rpcaddr - HTTP-RPC server listening interface (default: "localhost").
    - rpcport - HTTP-RPC server listening port (default: " 8545")
    - rpc - HTTP-RPC 사용
    - verbosity – Logging 레벨 0=silent, 1=error, 2=warn, 3=info, 4=debug, 5=detail (default: 3)
    - testnet - testnet 에 연결 (networkid 2와 동일)

-   실행 예제
```shell
    > gsym // Main-net 연결 실행
    > gsym –testnet // Test-net 연결 실행
```
-   참고

    https://github.com/symverse-lab/Document/wiki/Command-Line-Options

# Gsym 접속 방법
```shell
    > gsym attach http://localhost:8545
```

-   참고

    https://github.com/symverse-lab/Document/wiki/Management-API<br>
    https://github.com/symverse-lab/Document/wiki/JSON-RPC-API