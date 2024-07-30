This tool will manage several avalanche nodes and their subnetworks.

For that reason it will require avalanchego, coreth and to run it will also need subnet-evm.

```sh
% git checkout 194a7b59bc1b9e79cd98f0247007287d37681ddd # version 1.8.2
% git tag -a v1.8.2 -m "Version 1.8.2" # add tag to our fork
% git push origin v1.8.2
% git checkout -b v1.8.2adJ
```

I updated avalanchego and coreth (see <https://github.com/ava-labs/avalanche-network-runner/issues/726> )

I removed the line toolchain go1.22.3 --that was generating an error about syscall during build.sh possibly because on OpenBSD the go toolchain is patched-- and since we are running go 1.22.0

```
% git cherry-pick 768bbcc71 # updates blst to 0.3.12 see https://github.com/ava-labs/coreth/issues/614
% go mod edit --replace "github.com/ava-labs/avalanchego@v1.11.10-prerelease"="github.com/vtamara/avalanchego@v1.11.10adJ"
% go mod edit --replace "github.com/ava-labs/coreth@v0.13.7"="github.com/vtamara/coreth@v0.13.7adJ"
% go mod tidy
% ./scripts/build.sh
% go test ./...
% ./bin/avalanche-network-runner --version
avalanche-network-runner version 1.8.2
```

Running `scripts/e2e.sh` I noticed it tried to test with avalanchego 1.11.5 and subnet-evm 0.6.4 with a notice "this avago and subnet-evm versions must have compatibility at rpc protocol level" so I ported subnet-evm 0.


# Testing a local net

Clone and compile the ported avalanchego at `${HOME}/go/src/github.com/ava-labs/avalanchego/build/avalanchego` following the instructions of https://github.com/vtamara/avalanchego/wiki/Run-an-Avalanche-Node-Manually-on-OpenBSD-adJ

Clone and compile the ported subnet-evm at `~/comp/go/subnet/evm`

Clone and compile the ported avalanche-network-runner at `~/comp/go/subnet/avalanche-network-runner`

Ensure paths and binaries with:


```
export AVALANCHEGO_EXEC_PATH="${HOME}/go/src/github.com/ava-labs/avalanchego/build/avalanchego"
export AVALANCHEGO_PLUGIN_PATH="${HOME}/go/src/github.com/ava-labs/avalanchego/build/plugins"
ln -sf $HOME/comp/go/subnet-evm/build/subnet-evm ~/go/src/github.com/ava-labs/avalanchego/build/plugins/srEXiWaHuhNyGwPUi444Tu47ZEDwxTWrbQiuD7FmgSAQ6X7Dy
```

Then from the subnet-evm directory run:

```
cd ~/comp/go/subnet-evm
../avalanche-network-runner/bin/avalanche-network-runner server \
  --log-level debug \
  --port=":8080" \
  --grpc-gateway-port=":8081"
```

This should present something like:

```
[07-30|09:13:08.592] INFO server/server.go:180 dialing gRPC server for gRPC gateway {"port": ":8080"}
[07-30|09:13:08.592] INFO server/server.go:170 serving gRPC server {"port": ":8080"}
[07-30|09:13:08.593] INFO server/server.go:204 serving gRPC gateway {"port": ":8081"}
```

From a different terminal and from the same directory it is possible to start a new subnet using a genesis block located for example at 
`./.devcontainer/genesis-example.json` with:

```
../avalanche-network-runner/bin/avalanche-network-runner control start \
  --log-level debug \
  --endpoint="0.0.0.0:8080" \
  --number-of-nodes=5 \
  --blockchain-specs '[{"vm_name": "subnetevm", "genesis": "./custom-genesis.json"}]'
```

And to check the RPC ports with:
```
avalanche-network-runner control list-rpcs
```

