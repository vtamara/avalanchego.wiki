The course `Customizing the EVM` available in March 2024 in Avalanche Academy at <https://academy.avax.network/course/customize-evm>  has one section entitled `Local Development Environment Setup` with instructions for Mac and Linux (see https://academy.avax.network/path-player?courseid=customize-evm&unit=64acc28c58ec49ae3f0c40f0Unit ).  We were able to port to OpenBSD/adJ 7.4 the tools required for that course and to adapt the instructions.

In this article we list the tools ported and their requirements, present instructions to setup a local environment in OpenBSD/adJ 7.4 and add some notes about using the tools required in that course.

## 1. Porting tools to OpenBSD/adJ 7.4

The main idea for the porting was summarized in this [Pull Request](https://github.com/ava-labs/avalanchego/pull/2809). Besides that we just replicated versions, improved shebangs of some bash scripts and replaced modules with the ported ones in the file `go.mod`. 

Due to an issue with the dependency `supranational/blst` we have been able to run fully all the Avalanche tools only in computers with processors AMD Ryzen 5, see details at <https://github.com/supranational/blst/issues/206>

The ported tools necessary for this course were:

| Repository | Tagged version in original repository | Branch in forked repository (vtamara) | Notes |  PRs |
|---|---|---|---|---|
| supranational/blst | [master](https://github.com/supranational/blst) |  | In some computers it produces segmentation faults see [the issue we opened](https://github.com/supranational/blst/issues/206) | |
| cockroachdb/pebble | [829675f94811](https://github.com/cockroachdb/pebble/tree/829675f94811) | [ava1.11.0.adJ74](https://github.com/vtamara/pebble/tree/ava1.11.0.adJ74/) | Backported OpenBSD support from v1.1.0 | |
| ava-labs/avalanchego | [master](https://github.com/ava-labs/avalanchego) | [adJ74fpebble](https://github.com/vtamara/avalanchego/tree/adJ74fpebble) | In some CPUs the dependency `blst` produces segmentation faults |   [2809](https://github.com/ava-labs/avalanchego/pull/2809) |
| ava-labs/avalanchego  | [v1.11.0](https://github.com/ava-labs/avalanchego/releases/tag/v1.11.0) | [v1.11.0adJ74](https://github.com/vtamara/avalanchego/tree/v1.11.0adJ74) | Same as master branch | |
| ava-labs/avalanchego  | [v1.10.11](https://github.com/ava-labs/avalanchego/releases/tag/v1.10.11) | [v1.10.11adJ74](https://github.com/vtamara/avalanchego/tree/v1.10.11adJ74) | Same as master branch | |
| ava-labs/avalanche-network-runner  | [v1.7.6](https://github.com/ava-labs/avalanche-network-runner/releases/tag/v1.7.6) | [v1.7.6adJ74](https://github.com/vtamara/avalanche-network-runner/tree/v1.7.6adJ74) | In some CPUs the dependency `blst` produces segmentation faults | [707](https://github.com/ava-labs/avalanche-network-runner/pull/707)|
| ava-labs/coreth | [v0.13.0-rc.0](https://github.com/ava-labs/coreth/releases/tag/v0.13.0-rc.0) | [v0.13.0rc.0adJ74](https://github.com/vtamara/coreth/tree/v0.13.0rc.0adJ74) | | [510](https://github.com/ava-labs/coreth/pull/510) |
| ava-labs/precompile-evm | [avalanche-academy-start](https://github.com/ava-labs/precompile-evm/tree/avalanche-academy-start) | [avalancheacademystartadJ74](https://github.com/vtamara/subnet-evm/tree/avalancheacademystartadJ74) | | |
| ava-labs/subnet-evm | [v0.5.6](https://github.com/ava-labs/subnt-evm/releases/tag/v0.5.6) | [v0.5.6adJ74](https://github.com/vtamara/subnet-evm/tree/v0.5.6adJ74) | | [1119](https://github.com/ava-labs/subnet-evm/pull/1119) |


## 2. Instructions to setup a local environment on OpenBSD/adJ 7.4

adJ 7.4 already comes with the following tools:

* node 18.18.0
* vim 9.0.1897 instead of VSCode

We will follow the same order of presentation of the mentioned course but skipping the sections about node and VScode.


### 2.1 Install `go`

OpenBSD/adJ 7.4 by default has go v.1.21 but for avalanche it was better 1.22, we prepared a package (not signed) installable with:

        doas pkg_add -D unsigned http://adJ.pasosdeJesus.org/pub/AprendiendoDeJesus/7.4-extra/go-1.22.0p0.tgz

### 2.2 Add `go` to `PATH` and set environment variables

Since we recommend `zsh` with some configuration scripts (see <https://gitlab.com/pasosdeJesus/adJ/-/tree/main/arboldd/usr/local/share/adJ/archconf?ref_type=heads>), we added the following lines to `~/.zshrc`:

        export GOPATH=$(go env GOPATH)
        export PATH="${PATH}:${HOME}/bin:${GOPATH}/bin"

        export AVALANCHEGO_EXEC_PATH="${GOPATH}/src/github.com/ava-labs/avalanchego/build/avalanchego"
        export AVALANCHEGO_PLUGIN_PATH="${GOPATH}/src/github.com/ava-labs/avalanchego/build/plugins"

### 2.3 Install Avalanche Network Runner

Since there are not binaries for OpenBSD/adJ, we have to build them with the following procedure:

        mkdir -p ~/comp/go
        cd ~/comp/go
        git clone -b v1.7.6adJ74 git@github.com:vtamara/avalanche-network-runner
        cd avalanche-network-runner
        ./scripts/build.sh

This will produce `./bin/avalanche-network-runner` that you can test and install in `~/bin` with:

        ./bin/avalanche-network-runner --help
        mkdir -p ~/bin/
        cp bin/avalanche-network-runner ~/bin


### 2.4 Install avalanchego

        mkdir ~/go
        git clone -bv1.10.11adJ74 https://github.com/ava-labs/avalanchego.git $GOPATH/src/github.com/ava-labs/avalanchego
        cd $GOPATH/src/github.com/ava-labs/avalanchego
        ./scripts/build.sh
        ./build/avalanchego --help


### 2.5 Cloning you evm-precompile repository

Install yarn with

        doas npm install -g yarn

Fork the repository <https://github.com/ava-labs/precompile-evm>

        git clone <Link_to_your_fork> $GOPATH/src/github.com/ava-labs/precompile-evm
        cd $GOPATH/src/github.com/ava-labs/precompile-evm
        git checkout avalancheacademystartadJ74
        cd contracts
        yarn install
        cd ..
        ./scripts/build.sh

Check the file produced with:

        ls $GOPATH/src/github.com/ava-labs/avalanchego/build/plugins/

You can try the binary with the option -v, something like:

        % $GOPATH/src/github.com/ava-labs/avalanchego/build/plugins/srEXiWaHuhNyGwPUi444Tu47ZEDwxTXrbQiuD7FmgSAQ6X7Dy --version
        Precompile-EVM/v0.1.4 Subnet-EVM/v0.5.6 [AvalancheGo=v1.10.11, rpcchainvm=28]


## Notes about using the tools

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