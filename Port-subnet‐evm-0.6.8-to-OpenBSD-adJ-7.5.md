
```sh
% git checkout 07d0a9cad7fec7831ebf8da303e80cab4abb0dfb # version 0.6.8-rc.2
% git tag -a v0.6.8 -m "Version 0.6.8" # add tag to our fork
% git push origin v0.6.8
% git checkout -b v0.6.8adJ

% git cherry-pick b44a8037c829f9 # updates blst to 0.3.12 see https://github.com/ava-labs/coreth/issues/614
% go cherry-pick 99246351a1265dbdf2fcb222bf57cda5d1a0cdbd # scripts/build_test.sh without -race on OpenBSD/adJ
% go mod edit --replace "github.com/ava-labs/avalanchego@v1.11.10"="github.com/vtamara/avalanchego@v1.11.10adJ"
% go mod tidy
% go mod edit --replace "github.com/ava-labs/coreth@v0.13.7"="github.com/vtamara/coreth@v0.13.7adJ"
% go mod tidy
% ./scripts/build.sh 
Using branch: v0.6.8adJ
Building Subnet EVM @ GitCommit: 90e0d58fb40939ea98375724fb54714966a4937f at /home/vtamara/.avalanchego/plugins/srEXiWaHuhNyGwPUi444Tu47ZEDwxTWrbQiuD7FmgSAQ6X7Dy
% ./scripts/build_test.sh
%  ~/.avalanchego/plugins/srEXiWaHuhNyGwPUi444Tu47ZEDwxTWrbQiuD7FmgSAQ6X7Dy --version
Subnet-EVM/v0.6.8@468ca45b26547e91d7db2c4c986bc2e50d359b31 [AvalancheGo=v1.11.10, rpcchainvm=36]
```
We tested along with avalanche-network-runner as described at https://github.com/vtamara/avalanchego/wiki/Porting-avalanche%E2%80%90network%E2%80%90runner-1.8.2-to-OpenBSD-adJ-7.5


