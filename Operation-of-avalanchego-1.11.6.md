After compiling (as described at <https://github.com/vtamara/avalanchego/wiki/Porting-avalanchego-1.11.6-to-OpenBSD-adJ-7.5>), by running it some messages that it presents are:

```
% ./build/avalanchego
    _____               .__                       .__                                                                                                              /  _  \___  _______  |  | _____    ____   ____ |  |__   ____    ,_ o                                                                                        
   /  /_\  \  \/ /\__  \ |  | \__  \  /    \_/ ___\|  |  \_/ __ \   / //\,                                                                                        /    |    \   /  / __ \|  |__/ __ \|   |  \  \___|   Y  \  ___/    \>> |                                                                                      
  \____|__  /\_/  (____  /____(____  /___|  /\___  >___|  /\___  >    \\                                                                                        
          \/           \/          \/     \/     \/     \/     \/                                                                                               
[06-05|09:50:52.308] INFO node/node.go:129 initializing node {"version": "avalanchego/1.11.6", "nodeID": "NodeID-BHs9MRxk1MKbFifPrwTVTKSRz4Q4e3dNr", "stakingKey
Type": "RSA", "nodePOP": {"publicKey":"0x97...
...
[06-05|09:50:52.309] INFO node/node.go:885 initializing NAT                                                                                                     
[06-05|09:50:54.325] WARN node/node.go:890 UPnP and NAT-PMP router attach failed, you may not be listening publicly. Please confirm the settings in your router 
[06-05|09:50:54.325] INFO node/node.go:903 initializing API server                                                                                              
[06-05|09:50:54.325] INFO server/server.go:150 API created {"allowedOrigins": ["*"]}                                                                            
[06-05|09:50:54.325] INFO node/node.go:1243 initializing metrics API                                                                                            
[06-05|09:50:54.325] INFO server/server.go:236 adding route {"url": "/ext/metrics", "endpoint": ""}                                                             
[06-05|09:50:54.325] INFO leveldb/db.go:205 creating leveldb {"config": {"blockCacheCapacity":12582912,"blockSize":0,"compactionExpandLimitFactor":0,"compactionGPOverlapsFactor":0,"compactionL0Trigger":0,"compactionSourceLimitFactor":0,"compactionTableSize":0,"compactionTableSizeMultiplier":0,"compactionTableSizeMultiplierPerLevel":null,"compactionTotalSize":0,"compactionTotalSizeMultiplier":0,"disableSeeksCompaction":true,"openFilesCacheCapacity":1024,"writeBuffer":6291456,"filterBitsPerKey":10,"maxManifestFileSize":9223372036854775807,"metricUpdateFrequency":10000000000}}
[06-05|09:50:54.375] INFO node/node.go:787 initializing database {"genesisHash": "UUvXi6j7QhVvgpbKM89MP5HdrxKm9CaJeHc187TsDNf8nZdLk"}
[06-05|09:50:54.375] INFO node/node.go:1205 initializing keystore
[06-05|09:50:54.375] INFO node/node.go:1212 skipping keystore API initialization because it has been disabled
[06-05|09:50:54.375] INFO node/node.go:1197 initializing SharedMemory
[06-05|09:50:54.375] WARN node/node.go:459 P2P IP is private, you will not be publicly discoverable {"ip": "192.168.177.47:9651"}
[06-05|09:50:54.375] INFO node/node.go:474 initializing networking {"ip": "192.168.177.47:9651"}
[06-05|09:50:54.376] INFO node/node.go:1367 initializing Health API
[06-05|09:50:54.376] INFO health/worker.go:109 registered new check and initialized its state to failing {"namespace": "health", "name": "network", "tags": ["application"]}
[06-05|09:50:54.376] INFO health/worker.go:109 registered new check and initialized its state to failing {"namespace": "health", "name": "router", "tags": ["application"]}
[06-05|09:50:54.376] INFO health/worker.go:109 registered new check and initialized its state to failing {"namespace": "health", "name": "database", "tags": ["application"]}                                                                                                                                                   
[06-05|09:50:54.376] INFO health/worker.go:109 registered new check and initialized its state to failing {"namespace": "health", "name": "diskspace", "tags": ["application"]}                                                                                                                                                  
[06-05|09:50:54.376] INFO server/server.go:236 adding route {"url": "/ext/health", "endpoint": ""}                                                              
[06-05|09:50:54.376] INFO server/server.go:236 adding route {"url": "/ext/health", "endpoint": "/readiness"}                                                    
[06-05|09:50:54.376] INFO server/server.go:236 adding route {"url": "/ext/health", "endpoint": "/health"}                                                       
[06-05|09:50:54.377] INFO server/server.go:236 adding route {"url": "/ext/health", "endpoint": "/liveness"}                                                     
[06-05|09:50:54.377] INFO node/node.go:989 adding the default VM aliases                                                                                        
[06-05|09:50:54.539] INFO node/node.go:1114 initializing VMs                                                                                                    
[06-05|09:50:54.539] INFO node/node.go:1259 skipping admin API initialization because it has been disabled
[06-05|09:50:54.539] INFO node/node.go:1316 initializing info API                                                                                               
[06-05|09:50:54.540] INFO server/server.go:236 adding route {"url": "/ext/info", "endpoint": ""}
[06-05|09:50:54.540] INFO node/node.go:1452 initializing chain aliases                                                                                          
[06-05|09:50:54.614] INFO node/node.go:1479 initializing API aliases 
[06-05|09:50:54.691] INFO node/node.go:1289 skipping profiler initialization because it has been disabled                        
[06-05|09:50:54.691] INFO node/node.go:865 initializing chains                                                                                                  
[06-05|09:50:54.692] INFO chains/manager.go:304 creating chain {"subnetID": "11111111111111111111111111111111LpoYY", "chainID": "11111111111111111111111111111111LpoYY", "vmID": "rWhpuQPF1kb72esV2momhMuTYGkEb1oL29pt2EBXWmSy4kxnT"}                                                                                           
[06-05|09:50:54.691] INFO health/worker.go:255 check started passing {"namespace": "health", "name": "diskspace", "tags": ["application"]}
[06-05|09:50:54.692] INFO health/worker.go:255 check started passing {"namespace": "health", "name": "router", "tags": ["application"]}                         
[06-05|09:50:54.692] INFO health/worker.go:255 check started passing {"namespace": "health", "name": "database", "tags": ["application"]}
[06-05|09:50:54.692] INFO chains/manager.go:1045 creating proposervm wrapper {"activationTime": "[09-22|21:00:00.000]", "minPChainHeight": 793005, "minBlockDelay": "1s", "numHistoricalBlocks": 0}                                                                                                                             
[06-05|09:50:54.692] INFO <P Chain> platformvm/vm.go:114 using VM execution config {"config": {"network":{"max-validator-set-staleness":60000000000,"target-gossip-size":20480,"push-gossip-percent-stake":0.9,"push-gossip-num-validators":100,"push-gossip-num-peers":0,"push-regossip-num-validators":10,"push-regossip-num-peers":0,"push-gossip-discarded-cache-size":16384,"push-gossip-max-regossip-frequency":30000000000,"push-gossip-frequency":500000000,"pull-gossip-poll-size":1,"pull-gossip-frequency":1500000000,"pull-gossip-throttling-period":10000000000,"pull-gossip-throttling-limit":2,"expected-bloom-filter-elements":8192,"expected-bloom-filter-false-positive-probability":0.01,"max-bloom-filter-false-positive-probability":0.05},"block-cache-size":67108864,"tx-cache-size":134217728,"transformed-subnet-tx-cache-size":4194304,"reward-utxos-cache-size":2048,"chain-cache-size":2048,"chain-db-cache-size":2048,"block-id-cache-size":8192,"fx-owner-cache-size":4194304,"checksums-enabled":false,"mempool-prune-frequency":1800000000000}}                                                                                 
[06-05|09:50:54.732] INFO <P Chain> platformvm/vm.go:224 initializing last accepted {"blkID": "2FUFPVPxbTpKNn39moGSzsmGroYES4NZRdw3mJgNvMkMiMHJ9e"}             
[06-05|09:50:54.732] INFO <P Chain> proposervm/vm.go:222 initialized proposervm {"state": "before fork"}  
[06-05|09:50:54.732] INFO <P Chain> state/state.go:2323 blocks already reindexed                                                                                
[06-05|09:50:54.732] INFO <P Chain> snowman/transitive.go:97 initializing consensus engine      
[06-05|09:50:54.733] INFO health/worker.go:109 registered new check and initialized its state to failing {"namespace": "health", "name": "P", "tags": ["11111111111111111111111111111111LpoYY"]}                                                
[06-05|09:50:54.733] INFO server/server.go:211 adding route {"url": "/ext/bc/11111111111111111111111111111111LpoYY", "endpoint": ""}
[06-05|09:50:54.733] INFO health/worker.go:109 registered new check and initialized its state to failing {"namespace": "readiness", "name": "bootstrapped", "tags": ["application"]}                                                                                                                                            
[06-05|09:50:54.733] INFO health/worker.go:109 registered new check and initialized its state to failing {"namespace": "health", "name": "bootstrapped", "tags": ["application"]}                                                                                                                                               
[06-05|09:50:54.733] INFO <P Chain> bootstrap/bootstrapper.go:167 starting bootstrapper {"lastAcceptedID": "2FUFPVPxbTpKNn39moGSzsmGroYES4NZRdw3mJgNvMkMiMHJ9e", "lastAcceptedHeight": 0} 
[06-05|09:50:54.756] INFO chains/manager.go:1324 starting chain creator
[06-05|09:50:54.757] INFO node/node.go:630 writing process context {"path": "/home/vtamara/.avalanchego/process.json"}
[06-05|09:50:54.759] INFO node/node.go:657 API server listening {"uri": "http://127.0.0.1:9650"}
[06-05|09:50:56.342] INFO network/ip_tracker.go:346 reset validator tracker bloom filter {"currentCount": 184}
[06-05|09:51:01.533] INFO <P Chain> bootstrap/bootstrapper.go:372 starting to fetch blocks {"numKnownBlocks": 99, "numAcceptedBlocks": 1, "numMissingBlocks": 200}                                                                                                                                                              
[06-05|09:51:02.229] INFO <P Chain> bootstrap/bootstrapper.go:600 fetching blocks {"numFetchedBlocks": 10080054, "numTotalBlocks": 12337430, "eta": "15m11s"}   
[06-05|09:51:03.666] INFO <P Chain> bootstrap/bootstrapper.go:600 fetching blocks {"numFetchedBlocks": 10085001, "numTotalBlocks": 12591810, "eta": "13m21s"}   
[06-05|09:51:04.662] INFO <P Chain> bootstrap/bootstrapper.go:600 fetching blocks {"numFetchedBlocks": 10090004, "numTotalBlocks": 14027185, "eta": "17m35s"}   
[06-05|09:51:05.517] INFO <P Chain> bootstrap/bootstrapper.go:600 fetching blocks {"numFetchedBlocks": 10095006, "numTotalBlocks": 14027185, "eta": "15m39s"}   
[06-05|09:51:06.415] INFO <P Chain> bootstrap/bootstrapper.go:600 fetching blocks {"numFetchedBlocks": 10100061, "numTotalBlocks": 14027185, "eta": "14m42s"}
[06-05|09:51:07.271] INFO <P Chain> bootstrap/bootstrapper.go:600 fetching blocks {"numFetchedBlocks": 10105035, "numTotalBlocks": 14027185, "eta": "14m3s"}    
[06-05|09:51:08.037] INFO <P Chain> bootstrap/bootstrapper.go:600 fetching blocks {"numFetchedBlocks": 10110138, "numTotalBlocks": 14027185, "eta": "13m21s"}
...

```

It uses 1557 connections seen with:
```sh
% fstat | grep avalanchego
```

| Action | Socket |
|---|---|
| Local listening | 127.0.0.1:9650 |
| Listening in all interfaces | *:9651 | 
| 1481 connections to 1372 servers using 110 different port numbers | e.g  44.202.132.13:9651, 54.159.184.19:31082 |

Out of the 1372 servers the 5 that receive most connections are:

| Conexiones | IP | Ubicación |
|---|---|---|
| 45 | 54.159.184.19 | USA, Virginia, Amazon |
| 30 | 35.71.137.143 | USA, Amazon |
| 18 | 15.204.208.204 | USA, Virginia, OVH SAS |
|  9 | 15.204.141.59 | USA, Virginia, |OVH SAS |
| 4 | 93.115.25.165 | Lithuania, UAB Cherry Servers |

The 5 most used ports on these servers are:

| Connections | Port |
|---|---|
| 1333 | 9651 |
| 12 | 9652 |
| 7 | 9851 |
| 6 | 29851 |
| 5 | 19851 |

We conclude that Avalanche is a network mainly run in USA and tipically it uses the port 9651.

It will respond to http requests, when started with a private ora public IP, starting with:

```sh
./build/avalanchego --http-host 90.72.133.112
```

It will answer requests like:
```
% curl http://90.72.133.112:9650/ext/health
{"checks":{"P":{"message":{"engine":{"consensus":{},"vm":null},"networking":{"percentConnected":0.9014867670516913}},"timestamp":"2024-07-26T11:23:25.62042855-05:00","duration":17075005984},"bootstrapped":{"message":["11111111111111111111111111111111LpoYY"],"error":"subnets not bootstrapped","timestamp":"2024-07-26T11:23:38.545383522-05:00","duration":3106,"contiguousFailures":11,"timeOfFirstFailure":"2024-07-26T11:17:08.528117401-05:00"},"database":{"timestamp":"2024-07-26T11:23:38.545373603-05:00","duration":8847},"diskspace":{"message":{"availableDiskBytes":47905460224},"timestamp":"2024-07-26T11:23:38.545371619-05:00","duration":6643},"network":{"message":{"connectedPeers":1346,"sendFailRate":0,"timeSinceLastMsgReceived":"545.387991ms","timeSinceLastMsgSent":"545.387991ms"},"timestamp":"2024-07-26T11:23:38.545390977-05:00","duration":5912},"router":{"message":{"longestRunningRequest":"0s","outstandingRequests":0},"timestamp":"2024-07-26T11:23:38.545391007-05:00","duration":2475}},"healthy":false}
```

Since it exposes an API, we can use postman (https://web.postman.co/) to test it.   
We used the configuration for postman available at https://github.com/ava-labs/avalanche-postman-collection?tab=readme-ov-file

![image](https://github.com/vtamara/avalanchego/assets/701221/926badc1-ca50-4fce-9fea-604d0b3d19d0)


We will copy here the descriptions given there and link the documentation (although the configuration we found for postman is for a version of Avax before Cortina version, and the official documentation is current):

* Admin: This API can be used for measuring node health and debugging. [Doc](https://docs.avax.network/reference/avalanchego/admin-api). alias, aliasChain, getChainAliases, getLoggerLevel, loadVMs, lockProfile, memoryProfile, setLoggerLevel, startCPUProfiler, stopCPUProfiler
* Auth: Authentication. Not documented. newToken, revokeToken, changePassword
* AVM: The X-Chain, Avalanche’s native platform for creating and trading assets, is an instance of the Avalanche Virtual Machine (AVM). This API allows clients to create and trade assets on the X-Chain and other instances of the AVM. [Doc](https://docs.avax.network/reference/avalanchego/x-chain/api). buildGenesis, createAddress - DEPRECATED, createFixedCapAsset - DEPRECATED,createNFTAsset - DEPRECATED, createVariableCapAsset - DEPRECATED, export - DEPRECATED, exportKey - DEPRECATED, getAddressTxs - DEPRECATED, getAllBalances - DEPRECATED, getAssetDescription, getBalance - DEPRECATED, getBlock, getBlockByHeight, getHeight, getTx, getTxStatus - DEPRECATED, getUTXOs, import - DEPRECATED, importKey - DEPRECATED, issueTx, listAddresses - DEPRECATED, mint - DEPRECATED, mintNFT - DEPRECATED, send - DEPRECATED, sendMultiple - DEPRECATED, sendNFT - DEPRECATED, wallet_issueTx, wallet_send, wallet_sendMultiple
* EVM: his document describes the API of the C-Chain, which is an instance of the Ethereum Virtual Machine (EVM.)
Note: Ethereum has its own notion of networkID and chainID. The C-Chain uses 1 and 43110 for these values, obtained using the net_version and eth_chainId methods shown below. These have no relationship to AVA’s view of networkID and chainID, and are purely internal to the C-Chain. eth_baseFee, eth_blockNumber, eth_call, eth_chainId, eth_getAssetBalance, eth_getBalance, eth_getChainConfig, eth_maxPriorityFeePerGas, eth_signTransaction, eth_getTransactionCount, eth_sendRawTransaction, eth_getBlockByHash, eth_getBlockByNumber, eth_getTransactionByHash, eth_getTransactionReceipt, export, exportAVAX, exportKey, getAtomicTx, getAtomicTxStatus, getUTXOs, import, importAVAX, importKey, issueTx, net_version, personal_newAccount, personal_importRawKey, personal_listAccounts, personal_unlockAccount, txpool_status, web3_clientVersion, web3_sha3, admin_setLogLevel, admin_startCPUProfiler, admin_stopCPUProfiler, admin_memoryProfile, admin_lockProfile,
* Health: This API can be used for measuring node health. [Doc](https://docs.avax.network/reference/avalanchego/health-api). health
* Index. This API can be used to query data from AvalancheGo's database. The Index API is only available when node is run with --index-enabled option.  X-Chain Transactions, [Doc](https://docs.avax.network/reference/avalanchego/index-api#x-chain-transactions). X-Chain Vertices (Blocks), [Doc](https://docs.avax.network/reference/avalanchego/index-api#x-chain-blocks). P-Chain Blocks, [Doc](https://docs.avax.network/reference/avalanchego/index-api#p-chain-blocks). C-Chain Blocks, [Doc](https://docs.avax.network/reference/avalanchego/index-api#c-chain-blocks).  Each one has the same methods:
index.getContainerByID, index.getContainerByIndex. index.getContainerRange, index.getIndex, index.getLastAccepted, index.isAccepted
* Info. This API can be used to access basic information about the node. [Doc](https://docs.avax.network/reference/avalanchego/info-api). 
 acps, isBootstrapped, getBlockchainID, getNetworkID, getNetworkName, getNodeID, getNodeIP, getNodeVersion, getTxFee, getVMs, peers, uptime
* IPC. The IPC API allows users to create a UNIX domain socket for a blockchain to publish to. When the blockchain accepts a vertex/block it will publish the vertex to the socket.  A node will only expose this API if it is started with command-line argument `api-ipcs-enabled=true`. publishBlockchain - DEPRECATED, unpublishBlockchain - DEPRECATED
* Metrics. The API allows clients to get statistics about a node’s health and performance. [Doc](https://docs.avax.network/reference/avalanchego/metrics-api). metrics
* PlatformVM. This API allows clients to interact with the P-Chain (Platform Chain), which maintains Avalanche’s validator set and handles blockchain creation. [Doc](https://docs.avax.network/reference/avalanchego/api/admin). Deprecated.
* 




This API can be accessed easily with node.js using AvalancheJS:
https://docs.avax.network/tooling/avalanchejs-overview


```
% curl --location --request POST 'http://90.72.132.112:9650/ext/info' \--header 'Content-Type: application/json' \--data-raw '{"jsonrpc":"2.0","id" :1,"method" :"info.getNodeVersion"}'                   
{"jsonrpc":"2.0","result":{"version":"avalanchego/1.11.6","databaseVersion":"v1.4.5","rpcProtocolVersion":"35","gitCommit":"507d952e8f4797a61116d59e6a47b33e4ba96644","vmVersions":{"avm":"v1.11.6","evm":"v0.13.4","platform":"v1.11.6"}},"id":1}


% curl --location --request POST 'https://api.avax.network:443/ext/info' \--header 'Content-Type: application/json' \--data-raw '{"jsonrpc":"2.0","id" :1,"method" :"info.getNodeVersion"}'      
{"jsonrpc":"2.0","result":{"version":"avalanchego/1.11.10","databaseVersion":"v1.4.5","rpcProtocolVersion":"36","gitCommit":"532a1a7fd27eb284c29259b48bfa11e3770640d7","vmVersions":{"avm":"v1.11.10","evm":"v0.13.7","platform":"v1.11.10"}},"id":1}
```

This API allows clients to interact with the P-Chain (Platform Chain), which maintains Avalanche’s validator set and handles blockchain creation.


