# Preparation Steps
## Supported platforms 
1. OSX, Linux platforms are supported.
2. ScaleChain should run on Unix platforms without any error, but did not test it yet. Unix platforms will be supported in the future.
3. Windows platform is not supported and we don't have any plan to support it.

## Install prerequisites.
ScaleChain node requires Oracle Java 8 and sbt.


# Installation Steps 
## Download source code
```
git clone https://github.com/scalechain/scalechain
```

## Edit the scalechain configuration file.
You can edit IP address of peers and also the account name, where a receiving address is generated to get the reward of mining.

scalechain-cli/src/main/resources/scalechain.conf
```
scalechain {
  general {
    regtest=1
  }
  api {
    port = 8080
    user = "user"
    password = "pleasechangethispassword123@.@"
  }
  p2p {
    port = 7643
    peers = [
      { address:"127.0.0.1", port:"7643" },
      { address:"127.0.0.1", port:"7644" },
      { address:"127.0.0.1", port:"7645" }
    ]
  }
  network {
    name = "testnet"
  }
  mining {
    account = "_FOR_TEST_ONLY"
  }
}
```

## Build ScaleChain.
```
# Go to the directory where you cloned scalechain source code.
cd scalechain 
sbt compile
```

## (Optional) Run sanity tests.
```
# Go to the directory where you cloned scalechain source code.
cd scalechain 
sbt test
```

## Start ScaleChain node.
Using the following command, start a ScaleChain node. Use -p command parameter to specify the incoming port for P2P communication. 

The command line parameter -p is the inbound port for the P2P communication, -c is the inbound port for the RPC service.
```
sbt "project scalechain-cli" "run-main io.scalechain.blockchain.cli.ScaleChainPeer -p 7643 -c 8080"
```

## List of supported RPCs

In data/scripts/jsonrpc folder, there are sample shell scripts calling RPCs.
The followings are the list of supported RPCs.
```
    GetBestBlockHash
    GetBlock
    GetBlockHash
    Help
    GetPeerInfo
    DecodeRawTransaction
    GetRawTransaction
    SendRawTransaction
    ImportAddress
    GetAccount
    GetAccountAddress
    GetNewAddress
    GetReceivedByAddress
    ListTransactions
    ListUnspent
    SignRawTransaction
```

## Bitcoin Compatibility
Peer-to-Peer protocol, block/transaction data format, RPC interfaces, script operations are compatible to Bitcoin.

## Known issues
Peer communication is under construction. For now, you can test with only one node.

## Project status
Under heavy construction. Some features are missing and not compatible to Bitcoin. Ex> Standard Transaction checking. Mining does not collect transactions based on priority and fees, but simply collect all valid transactiosn. No block size limit, but need to check the block size. Peer to peer networking is under construction. CLI commands are not ready yet.