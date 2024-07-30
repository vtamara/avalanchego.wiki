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


```
export AVALANCHEGO_EXEC_PATH="${HOME}/go/src/github.com/ava-labs/avalanchego/build/avalanchego"
export AVALANCHEGO_PLUGIN_PATH="${HOME}/go/src/github.com/ava-labs/avalanchego/build/plugins"
```

subnet-evm must be compiled. Supposing at ~/comp/go/subnet/evm:

ln -sf ${HOME}/comp/go/subnet-evm/plugins
