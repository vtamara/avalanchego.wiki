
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


mkdir ~/go
git clone -bv1.10.11adJ74 https://github.com/ava-labs/avalanchego.git $GOPATH/src/github.com/ava-labs/avalanchego
cd $GOPATH/src/github.com/ava-labs/avalanchego
./scripts/build.sh
./build/avalanchego --help
