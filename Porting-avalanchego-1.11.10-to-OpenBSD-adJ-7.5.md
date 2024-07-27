Today 26.Jul.2024 we found the version of the mainnet of AVAX with:

```
% curl --location --request POST 'https://api.avax.network:443/ext/info' \--header 'Content-Type: application/json' \--data-raw '{"jsonrpc":"2.0","id" :1,"method" :"info.getNodeVersion"}'                         
{"jsonrpc":"2.0","result":{"version":"avalanchego/1.11.10","databaseVersion":"v1.4.5","rpcProtocolVersion":"36","gitCommit":"532a1a7fd27eb284c29259b48bfa11e3770640d7","vmVersions":{"avm":"v1.11.10","evm":"v0.13.7","platform":"v1.11.10"}},"id":1}%
```

The version v1.11 is code-named Durango and since we had a port of 1.11.6 we decided to upgrade to 1.11.10 that is running in mainnet.


# 1. Platform 1


* AMD Ryzen 7 5700G
* 64 GB en RAM.
* 1.5T en disco

```sh 
% uname -a
OpenBSD mi.servidor.org 7.5 APRENDIENDODEJESUS.MP#2 amd64
% doas pkg_add go
% go version  
go version go1.22.0 openbsd/amd64
% node --version
v20.15.0
% clang --version
OpenBSD clang version 16.0.6
Target: amd64-unknown-openbsd7.5
Thread model: posix
InstalledDir: /usr/bin
```

## 1.1 Compilation and regression tests 

On my fork of avalanchego (with `master` branch synchronized):

```sh
git checkout 536005c8f17cef3b4c00aa6f1200aad3496907ce # v1.11.10
git checkout -b v1.11.10adJ
git cherry-pick b8cc851325c7225c # Update blst 
git cherry-pick 07de44d09402c091 # Adds storage support for OpenBSD
git cherry-pick 795d35cb9f78 # Improves test
git cherry-pick ff5e8587d0c3143d4dc99d7bcfde66a9bb2e95da # Removes -race in tests (not supported in OpenBSD)
git cherry-pick 507d952e8f4797a61116d59e6a47b33e4ba96644 # Changes grep for ggrep in scripts
```

We don´t need our previouly forked `pebble` anymore bacause `avalanchego` updated to a more recent version (of 28.Sep.2023) that supports OpenBSD/adJ: (se file `vfs/disk_usage_openbsd.go` at <https://github.com/ava-labs/avalanchego/commit/944d3db88aabe132f0c2040e0214c8305c477e28>

It worked:

```sh
% ./scripts/build.sh
% ./build/avalanchego --version
avalanchego/1.11.10 [database=v1.4.5, rpcchainvm=36, commit=c91cddbd4532537152da4661ed6abbd6d8a437dc, go=1.22.0]
```

All the tests passed
```sh
% ./scripts/build_test.sh
```

## 1.2 Minimal example of usage in localhost

Based on https://github.com/ava-labs/avalanchego/blob/master/README.md,  https://github.com/vtamara/avalanchego/wiki/Operation-of-avalanchego-1.11.6 and https://github.com/ava-labs/avalanchego/blob/master/CONTRIBUTING.md

Run a node connected to mainnet with the following:
```sh
% ./build/avalanchego
```
After some minutes check the health of the node with:
```sh 
% curl localhost:9650/ext/health
{"checks":{"C":{"message":{"engine":{"consensus":{},"vm":null},"networking":{"percentConnected":0.991640044577922}},"timestamp":"2024-07-26T13:24:17.871340173-05:00","duration":6301},"P":{"message":{"engine":{"consensus":{},"vm":null},"networking":{"percentConnected":0.991640044577922}},"timestamp":"2024-07-26T13:24:17.871323832-05:00","duration":7705},"X":{"message":{"engine":{"consensus":{},"vm":null},"networking":{"percentConnected":0.991640044577922}},"timestamp":"2024-07-26T13:24:18.456049854-05:00","duration":584720061},"bootstrapped":{"message":["11111111111111111111111111111111LpoYY"],"error":"subnets not bootstrapped","timestamp":"2024-07-26T13:24:17.871335784-05:00","duration":461,"contiguousFailures":3,"timeOfFirstFailure":"2024-07-26T13:23:17.870645679-05:00"},"database":{"timestamp":"2024-07-26T13:24:17.871332137-05:00","duration":2395},"diskspace":{"message":{"availableDiskBytes":143050616832},"timestamp":"2024-07-26T13:24:17.871327388-05:00","duration":2324},"network":{"message":{"connectedPeers":1450,"sendFailRate":0,"timeSinceLastMsgReceived":"871.339081ms","timeSinceLastMsgSent":"871.339081ms"},"timestamp":"2024-07-26T13:24:17.871342367-05:00","duration":5962},"router":{"message":{"longestRunningRequest":"639.482164ms","outstandingRequests":2},"timestamp":"2024-07-26T13:24:17.871334081-05:00","duration":3497}},"healthy":false}
```

Stop the node with Ctrl-C and connect to testnet (fuji) with:
```sh
./build/avalanchego --network-id=fuji
```

Check its version with:
```sh
%curl --location --request POST 'http://127.0.0.1:9650/ext/info' \--header 'Content-Type: application/json' \--data-raw '{"jsonrpc":"2.0","id" :1,"method" :"info.getNodeVersion"}'

{"jsonrpc":"2.0","result":{"version":"avalanchego/1.11.10","databaseVersion":"v1.4.5","rpcProtocolVersion":"36","gitCommit":"c91cddbd4532537152da4661ed6abbd6d8a437dc","vmVersions":{"avm":"v1.11.10","evm":"v0.13.7","platform":"v1.11.10"}},"id":1}
```


Using protobuf codegen will not work because `buf-cli` doesn't support OpenBSD/adJ as we reported at <https://github.com/bufbuild/buf/issues/3047>

But the mock codegen works:

```sh
% scripts/mock.gen.sh
...
Generating vms/platformvm/block/executor/mock_manager.go...
Generating vms/platformvm/txs/mock_staker_tx.go...
Generating vms/platformvm/txs/mock_unsigned_tx.go...
Generating x/merkledb/mock_db.go...
SUCCESS
```

After chaging `grep` with `ggrep` it worked:
```
./scripts/lint.sh
```


# 2. Platform 2

* AMD Ryzen 5 4600G
* 16G en RAM
* 2T en disco
* adJ 7.4
* go 1.22.0

It compiles and the regression test pass.
Initially it didn´t operate for memory. Changes required before running:

```sh
% ulimit -n 32768
% ulimit -d 7716864
% ulimit -m 14045680
% ulimit -a                                     
-t: cpu time (seconds)              unlimited
-f: file size (blocks)              unlimited
-d: data seg size (kbytes)          7716864
-s: stack size (kbytes)             4096
-c: core file size (blocks)         unlimited
-m: resident set size (kbytes)      14045680
-l: locked-in-memory size (kbytes)  87381
-u: processes                       256
-n: file descriptors                32768
```

## 2.1 Usage as node in testnet with a public IP

```sh
% ./build/avalanchego --http-host 90.72.132.112 --network-id=fuji

```
As explained at https://docs.avax.network/nodes/run/node-manually  this could take up to one day to complete bootstrap.  In our test it took 15 hourse until we saw "starting consesus" of P-Chain, C-Chain and finally X-Chain.

## 2.2 Usage as validator in testnet

As described at <https://docs.avax.network/nodes/validate/add-a-validator> we find parameters with:

```sh
curl -X POST --data '{
    "jsonrpc":"2.0",
    "id"     :1,
    "method" :"info.getNodeID"
}' -H 'content-type:application/json' 90.72.132.112:9650/ext/info
{
  "jsonrpc":"2.0",
  "result":{
    "nodeID":"NodeID-6d4VNVPxnk8g4NHfFR2ombAz1W23454pw",
    "nodePOP":{
      "publicKey":"0xaa6ddd6fc24dafda69719fd8bb453664b599183fc67476cc747b0b9a29da9fbeb606178f2568083d44e4660081e3e720",
      "proofOfPossession":"0x96bdf342ff4f7efb5fc1730c6b1473cb94c8c838a7815638c15b89b1367f66c150c04a5cbdab50760807fa35097d90ec0ceedbdca87c48a79ca3fde7be3cb9590d9526d5f2ad26b2f711b5ccca93c239a4f78a595ab910a9d6ca15b3fe990afb"
     }
   },
   "id":1
}
```

Then in test.core.app I connected the wallet core that I also set in test mode, crossed 3 avax from c-chain to p-chain.
And used 2 for validation

![image](https://github.com/user-attachments/assets/2d2445b2-5d5f-4c6b-bd39-a209d100b1a1)


![image](https://github.com/user-attachments/assets/3d7ef5a7-e9e0-4da3-9abb-348460537e9d)


# 2. Platform 3

* Intel Core i5-8265U CPU @ 1.60GHz
* 16G en RAM
* 1T en disco
* adJ 7.5
* go 1.22.0

It compiles and the all the regression test passed with one exception:
```
-test.shuffle 1722019718028951535                                                                                                                               
--- FAIL: TestLookup (0.25s)                                                                                                                                    
    --- FAIL: TestLookup/localhost (0.25s)                                                                                                                      
        lookup_test.go:41:                                                                                                                                      
                Error Trace:    /home/vtamara/comp/go/avalanchego/utils/ips/lookup_test.go:41                                                                   
                Error:          Not equal:                                                                                                                      
                                expected: netip.Addr{addr:netip.uint128{hi:0x0, lo:0xffff7f000001}, z:(*intern.Value)(0xc000118078)}
                                actual  : netip.Addr{addr:netip.uint128{hi:0x0, lo:0xffffbe478a76}, z:(*intern.Value)(0xc000118078)}
                                                                                                                                                                
                                Diff:                                                                                                                           
                                --- Expected                                                                                                                    
                                +++ Actual                                                                                                                      
                                @@ -3,3 +3,3 @@                                                                                                                 
                                   hi: (uint64) 0,                                                                                                              
                                -  lo: (uint64) 281472812449793                                                                                                 
                                +  lo: (uint64) 281473874102902                                                                                                 
                                  },                                                                                                                            
                Test:           TestLookup/localhost                                                                                                            
FAIL                                    
coverage: 13.7% of statements
```
