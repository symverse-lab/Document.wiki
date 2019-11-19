

#  How to create new SymID?

SymID is required to use SymVerse Blockchain. 
-   SymID can be issued using SymWallet(an app for Mobile).
-   Alternatively, you can directly link with the CA to issue SymID.

Once completed normally, you can check the registered information by  
[citizen_getCitizenBySymID](https://github.com/symverse-lab/Document/wiki/JSON-RPC-API#citizen_getcitizenbysymid) method.

# How to run Gsym

```sh
USAGE:
   gsym [options] command [command options] [arguments...]

command:
   console           Start an interactive JavaScript environment
   version           Print version numbers
   help, h           Shows a list of commands or help for one command

options:
  --datadir "/home/symverse"  Data directory for the databases and keystore
  --networkid value      Network identifier (1=SymNet, 2=TestNet) (default: 1)
  --testnet              symverse Testnet
  --port                 Network listening p2p port (default: 30303)
  --rpc                  Enable the HTTP-RPC server
  --rpcaddr value        HTTP-RPC server listening interface (default: "localhost")
  --rpcport value        HTTP-RPC server listening port (default: 8545)
  --rpcapi value         API's offered over the HTTP-RPC interface
  --verbosity value      Logging verbosity (default:3 - info)
```

-   Execution Example
```sh
    > gsym // main-net
    > gsym –testnet // test-net 
```

```sh
    > gsym --testnet --rpc --rpcaddr "0.0.0.0" --syncmode "full"
    --rpcport 8545 --rpcapi "admin,sym,debug,net,personal,web3,pon,citizen,sct" --verbosity 3
```

-   Reference

    https://github.com/symverse-lab/Document/wiki/Command-Line-Options

# Attach to Gsym
 To manage your node, it is needed to attach to node.
 
```sh
    // gsym attach rpc:http://$IP:$RPC_PORT
    > gsym attach rpc:http://localhost:8545
    Welcome to the Gsym JavaScript console!
    instance             : Gsym/v1.0.11-unstable-4bb9beb1/linux-amd64/go1.10.4
    modules              : debug:1.0 personal:1.0 rpc:1.0 sct:1.0 web3:1.0
    >
```

-   Reference

    https://github.com/symverse-lab/Document/wiki/Management-API<br>
    https://github.com/symverse-lab/Document/wiki/JSON-RPC-API


## Unlock Account

* parameters:
  * `Account`:`byte` - 10 byte wallet address to unlock. (SymID)
  * `Passphrase`:`string` - password for the wallet account.
  * `Duration`:`int64` - Duration time to unlock account.

```sh
> var ACCOUNT_ADDRESS="0x00023668656e64670002" 
> personal.unlockAccount(ACCOUNT_ADDRESS,"passphrase", 1)
true
```
