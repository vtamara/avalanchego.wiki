
```sh
% git checkout bdb33fd6b0f24ffd7a5b # version 0.6.8-rc.2
% git tag -a v0.6.8-rc.2 -m "Version 0.6.8-rc.2" # add tag to our fork
% git push origin v0.6.8-rc.2
% git checkout -b v0.6.8rc.2adJ

% git cherry-pick b44a8037c829f9 # updates blst to 0.3.12 see https://github.com/ava-labs/coreth/issues/614
% go mod edit --replace "github.com/ava-labs/avalanchego@v1.11.10"="github.com/vtamara/avalanchego@v1.11.10adJ"
% go mod tidy
% go mod edit --replace "github.com/ava-labs/coreth@v0.13.7"="github.com/vtamara/coreth@v0.13.7adJ"
% go mod tidy
% ./scripts/build.sh 
Using branch: v0.6.8-rc.2
Building Subnet EVM @ GitCommit: bdb33fd6b0f24ffd7a5b1522f62c7580fdd189e2 at /home/vtamara/comp/go/subnet-evm/build/subnet-evm
Symlinking /home/vtamara/comp/go/subnet-evm/build/subnet-evm to /home/vtamara/.avalanchego/plugins/srEXiWaHuhNyGwPUi444Tu47ZEDwxTWrbQiuD7FmgSAQ6X7Dy
% ./scripts/build_test.sh
%  ~/.avalanchego/plugins/srEXiWaHuhNyGwPUi444Tu47ZEDwxTWrbQiuD7FmgSAQ6X7Dy --version
Subnet-EVM/v0.6.8@468ca45b26547e91d7db2c4c986bc2e50d359b31 [AvalancheGo=v1.11.10, rpcchainvm=36]
```
We tested along with avalanche-network-runner as described at https://github.com/vtamara/avalanchego/wiki/Porting-avalanche%E2%80%90network%E2%80%90runner-1.8.2-to-OpenBSD-adJ-7.5

We should follow <https://docs.avax.network/build/subnet/deploy/custom-vm-subnet>

