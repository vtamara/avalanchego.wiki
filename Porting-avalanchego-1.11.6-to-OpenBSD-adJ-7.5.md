
On this platform:
```sh
% uname -a
OpenBSD mi.servidor.org 7.5 APRENDIENDODEJESUS.MP#2 amd64
% go version  
go version go1.22.0 openbsd/amd64
% node --version
v18.19.1
% clang --version
OpenBSD clang version 16.0.6
Target: amd64-unknown-openbsd7.5
Thread model: posix
InstalledDir: /usr/bin
```

On my fork of avalanchego (with `master` branch synchronized):

```sh
git checkout  944d3db88a # v1.11.6
git checkout -b v1.11.6adJ
git cherry-pick b8cc851325c7225c  # Update blst 
git cherry-pick 07de44d09402c091 # Add storage support for OpenBSD
```

We don´t need forked pebble anymore bacause avalanchego updated to a more recent version (of 28.Sep.2023) that supports OpenBSD/adJ: (se file `vfs/disk_usage_openbsd.go` at <https://github.com/ava-labs/avalanchego/commit/944d3db88aabe132f0c2040e0214c8305c477e28>

It worked:

```sh
./scripts/build.sh
```


```
mkdir ~/go
git clone -bv1.11.6 https://github.com/ava-labs/avalanchego.git avalanchego
cd $GOPATH/src/github.com/ava-labs/avalanchego
./scripts/build.sh
./build/avalanchego --help
