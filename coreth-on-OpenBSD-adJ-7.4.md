# coreth on OpenBSD/adJ 7.4

Using go 1.22.0

In some computers it is possible to compile with

```
replace github.com/cockroachdb/pebble v0.0.0-20230209160836-829675f94811 => github.com/vtamara/pebble adJ74fpebble
                                                                                 
replace github.com/ava-labs/avalanchego v1.11.2 => github.com/vtamara/avalanchego adJ74f
``` 

```
go mod tidy
./scripts/build.sh
mkdir ./bin
go build bin
```

To run it

```
doas sysctl -w kern.maxfiles=32768
```

(better to change in `/etc/sysctl.conf`).
Modify `/etc/login.conf` to increase in the login class used `:openfiles-max=32768:\` prepare with

```
cap_mkdb /etc/login.conf
```
Exit the session and enter again

Run with:

```
ulimit -n 32768
bin/keys
```

# Using other packages of ava-labs

Practically the analogous  procedure allows to compile `subnet-evm` and many others in `ava-labs`  (although the versions must be fixed and replaced by new versions that run in adJ in an iterative process --we had to prepare 3 versions of avalanchego).

Our strategy has been to create branches with the same release version but adding adJ74, but avoiding `-` in the name of the branch that resulted problematic for `go mod tidy`
