
https://academy.avax.network/path-player?courseid=customize-evm&unit=64ad5f8933de00ecdf09ecf2Unit

```
% node -v
v18.18.0
% npm -v
9.8.1
% npm install

npm WARN deprecated uuid@3.4.0: Please upgrade  to version 7 or higher.  Older versions may use Math.random() in certain circumstances, which is known to be problematic.  See https://v8.dev/blog/math-random for details.
npm WARN deprecated @ensdomains/ens@0.4.5: Please use @ensdomains/ens-contracts
npm ERR! code ERR_INVALID_ARG_TYPE
npm ERR! The "from" argument must be of type string. Received undefined

npm ERR! A complete log of this run can be found in: /home/vtamara/.npm/_logs/2024-03-06T03_09_35_009Z-debug-0.log
```

However `yarn install` worked fine.


```
 % bin/avalanche-network-runner server --log-level debug --port=":8080" --grpc-gateway-port=":8081"
[03-06|08:40:12.186] INFO server/server.go:175 dialing gRPC server for gRPC gateway {"port": ":8080"}
[03-06|08:40:12.186] INFO server/server.go:165 serving gRPC server {"port": ":8080"}
[03-06|08:40:12.258] INFO server/server.go:199 serving gRPC gateway {"port": ":8081"}
```

Running in a second terminal

```
avalanche-network-runner control start \
  --log-level debug \
  --endpoint="0.0.0.0:8080" \
  --number-of-nodes=5 \
  --blockchain-specs '[{"vm_name": "subnetevm", "genesis": "./.devcontainer/genesis-example.json"}]'
```

Will present in the first one errors like:

```
[03-06|10:26:02.444] DEBUG local/network.go:619 starting node {"name": "node1", "binaryPath": "/home/vtamara/go/src/github.com/ava-labs/avalanchego/build/avalan
chego", "args": ["--staking-tls-key-file=/tmp/network-runner-root-data/network_20240306_102602/node1/staking.key", "--staking-tls-cert-file=/tmp/network-runner-
root-data/network_20240306_102602/node1/staking.crt", "--log-display-level=ERROR", "--db-dir=/tmp/network-runner-root-data/network_20240306_102602/node1/db", "-
-api-admin-enabled=true", "--subnet-config-dir=/tmp/network-runner-root-data/network_20240306_102602/node1/subnetConfigs", "--plugin-dir=/home/vtamara/go/src/gi
thub.com/ava-labs/avalanchego/build/plugins", "--network-peer-list-gossip-frequency=250ms", "--api-ipcs-enabled=true", "--log-level=DEBUG", "--network-id=1337",
 "--chain-config-dir=/tmp/network-runner-root-data/network_20240306_102602/node1/chainConfigs", "--network-max-reconnect-delay=1s", "--data-dir=/tmp/network-run
ner-root-data/network_20240306_102602/node1", "--health-check-frequency=2s", "--public-ip=127.0.0.1", "--index-enabled=true", "--log-dir=/tmp/network-runner-roo
t-data/network_20240306_102602/node1/logs", "--genesis-file=/tmp/network-runner-root-data/network_20240306_102602/node1/genesis.json", "--staking-port=9651", "--staking-signer-key-file=/tmp/network-runner-root-data/network_20240306_102602/node1/signer.key", "--http-port=9650", "--bootstrap-ips=", "--bootstrap-ids="]}  
[node1] Flag --network-peer-list-gossip-frequency has been deprecated, push-based peer list gossip is deprecated                                                
[node1] couldn't configure flags: unknown flag: --api-ipcs-enabled
```


Downgrading the version of avalanchego to 1.10.11 advances more and changes the errors to:

```
[03-06|11:28:35.416] WARN server/server.go:365 start failed to complete {"error": "node \"node5\" failed to become healthy within timeout, or network stopped"} 
```
Using version 1.10.13 gives some hope and then stops with:

```
[node5] DEBUG[03-06|12:19:31.780] <C Chain> github.com/ava-labs/coreth/peer/network.go:386: forwarding AppRequestFailed to SDK router nodeID=NodeID-MFrZFVCXPv5i
Cn6M9K6XduxGTYp891xXZ requestID=639                                            
[03-06|12:19:36.459] ERROR server/server.go:374 network never became healthy {"error": "node \"node1\" failed to become healthy within timeout, or network stopp
ed"}                                                                            
[03-06|12:19:36.459] INFO server/server.go:874 removing network                
[03-06|12:19:36.459] DEBUG local/network.go:808 removing node {"name": "node5"} 
```

```