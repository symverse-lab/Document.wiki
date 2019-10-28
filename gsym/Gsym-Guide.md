
# How to run Gsym

```sh
USAGE:
   gsym [options] command [command options] [arguments...]

OPTIONS:
  --datadir "/home/symverse"  Data directory for the databases and keystore
  --networkid value      Network identifier (integer, 1=SymNet, 2=TestNet, 3=DevNet) (default: 1)
  --testnet              symverse Testnet
  --port                 Network listening p2p port (default: 30303)
  --rpc                  Enable the HTTP-RPC server
  --rpcaddr value        HTTP-RPC server listening interface (default: "localhost")
  --rpcport value        HTTP-RPC server listening port (default: 8545)
  --rpcapi value         API's offered over the HTTP-RPC interface
  --verbosity value      Logging verbosity: 0=silent, 1=error, 2=warn, 3=info, 4=debug, 5=detail (default: 3)
```

-   Execution Example
```sh
    > gsym // main-net
    > gsym –testnet // test-net 
```

```sh
    > gsym --testnet --rpc --rpcaddr "0.0.0.0" --syncmode “full”
    --rpcport 8545 --rpcapi "admin,sym,debug,net,personal,web3,pon,citizen" --verbosity 3
```

-   Reference

    https://github.com/symverse-lab/Document/wiki/Command-Line-Options

# How to connect the Gsym
```sh
    > gsym attach http://localhost:8545
```

-   Reference

    https://github.com/symverse-lab/Document/wiki/Management-API<br>
    https://github.com/symverse-lab/Document/wiki/JSON-RPC-API