

```sh
% git checkout 7b875dc21772c1bb9e9de5bc2b31e88c53055e26 # version 0.13.7
% git tag -a v0.13.7 -m "Version 0.13.7" # add tag to our fork
% git checkout -b v0.13.7adJ
% go cherry-pick 22e58cf9f4853a0bd758778f6fd5992b75133835 # updates blst to 0.3.12 see https://github.com/ava-labs/coreth/issues/614
% go mod edit --replace "github.com/ava-labs/avalanchego@v1.11.10-prerelease"="github.com/vtamara/avalanchego@v1.11.10adJ"
% ./scripts/build.sh
```

After I updated avalanchego 1.11.10adJ to use my fork of coreth at v0.13.7adJ

To test I removed `-race` from `scripts/build_test.sh` and run it.
