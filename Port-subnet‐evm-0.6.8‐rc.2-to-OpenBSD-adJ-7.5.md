
```sh
% git checkout bdb33fd6b0f24ffd7a5b # version 0.6.8-rc.2
% git tag -a v0.6.8-rc.2 -m "Version 0.6.8-rc.2" # add tag to our fork
% git push origin v0.6.8-rc.2
% git checkout -b v0.6.8rc.2adJ
```

I updated avalanchego and coreth (see )

Eliminé la línea toolchain go1.22.3 --that was generating an error during build.sh-- and since we are running go 1.22.0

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

