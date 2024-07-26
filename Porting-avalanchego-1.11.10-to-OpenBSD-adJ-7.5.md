
# 1. Platform 1


* AMD Ryzen 7 5700G
* 64 GB en RAM.
* 1.5T en disco

```sh
% 
% uname -a
OpenBSD mi.servidor.org 7.5 APRENDIENDODEJESUS.MP#2 amd64
% doas pkg_add go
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

## 1.1 Compilation and regression tests 

On my fork of avalanchego (with `master` branch synchronized):

```sh
git checkout  944d3db88a # v1.11.6
git checkout -b v1.11.6adJ
git cherry-pick b8cc851325c7225c  # Update blst 
git cherry-pick 07de44d09402c091 # Add storage support for OpenBSD
```

We don´t need our forked `pebble` anymore bacause `avalanchego` updated to a more recent version (of 28.Sep.2023) that supports OpenBSD/adJ: (se file `vfs/disk_usage_openbsd.go` at <https://github.com/ava-labs/avalanchego/commit/944d3db88aabe132f0c2040e0214c8305c477e28>

It worked:

```sh
./scripts/build.sh
% ./build/avalanchego --version
avalanchego/1.11.6 [database=v1.4.5, rpcchainvm=35, commit=cc1a7ae3492d06382a06123c6a02ca79d85a5424, go=1.22.0]
```

Initially all the tests passed except 9:
```sh
% ./scripts/build_test.sh
...
github.com/ava-labs/avalanchego/snow/snowtest           coverage: 0.0% of statements                                                                    
# github.com/ava-labs/avalanchego/tests/fixture/tmpnet                                                                                                          
tests/fixture/tmpnet/node_process.go:118:2: undefined: configureDetachedProcess                                                                                 
FAIL    github.com/ava-labs/avalanchego/tests/antithesis [build failed]                                                                                         
FAIL    github.com/ava-labs/avalanchego/tests/antithesis/avalanchego/gencomposeconfig [build failed]                                                            
FAIL    github.com/ava-labs/avalanchego/tests/antithesis/avalanchego [build failed]                                                                             
        github.com/ava-labs/avalanchego/tests           coverage: 0.0% of statements                                                                            
FAIL    github.com/ava-labs/avalanchego/tests/antithesis/xsvm [build failed]                                                                                    
FAIL    github.com/ava-labs/avalanchego/tests/antithesis/xsvm/gencomposeconfig [build failed]                                                                   
FAIL    github.com/ava-labs/avalanchego/tests/fixture/e2e [build failed]                                                                                        
FAIL    github.com/ava-labs/avalanchego/tests/fixture/tmpnet [build failed]                                                                                     
FAIL    github.com/ava-labs/avalanchego/tests/fixture/tmpnet/cmd [build failed]                                                                                 
FAIL    github.com/ava-labs/avalanchego/tests/fixture/subnet [build failed]
...
```

We found the problem and fixed as described at https://github.com/ava-labs/avalanchego/issues/2782#issuecomment-2147961801 after that:

```
%  git cherry-pick 795d35cb9f7  // Fixes tests/fixture/tmpnet/detached_process_default.go
```

And then all the tests pass

## 1.2 Example of usage from https://github.com/ava-labs/avalanchego/blob/master/README.md


Connect to mainnet with the following (and stop with Ctrl-C):
```
% ./build/avalanchego
```
Connect to testnet (fuji) with:
```
./build/avalanchego --network-id=fuji
```

Using protobuf codegen will not work because `buf-cli` doesn't support OpenBSD/adJ as we reported at https://github.com/bufbuild/buf/issues/3047

But the mock codegen works:

```sh
% scripts/mock.gen.sh
...
Generating vms/platformvm/block/executor/mock_manager.go...
Generating vms/platformvm/txs/mock_staker_tx.go...
Generating vms/platformvm/txs/mock_unsigned_tx.go...
Generating x/merkledb/mock_db.go...
SUCCESS
```

## 1.3. Usage from https://github.com/ava-labs/avalanchego/blob/master/CONTRIBUTING.md

After chaging `grep` with `ggrep` it worked:
```
./scripts/lint.sh
```


# 2. Platform 2

* AMD Ryzen 5 4600G
* 16G en RAM
* 2T en disco
* adJ 7.4
* go 1.22.0

It compiles and the regression test pass.
Initially it didn´t operate for memory. Changes required before running:

```sh
% ulimit -n 32768
% ulimit -d 7716864
% ulimit -m 64355676
% ulimit -a                                     
-t: cpu time (seconds)              unlimited
-f: file size (blocks)              unlimited
-d: data seg size (kbytes)          7716864
-s: stack size (kbytes)             4096
-c: core file size (blocks)         unlimited
-m: resident set size (kbytes)      14045680
-l: locked-in-memory size (kbytes)  87381
-u: processes                       256
-n: file descriptors                32768
```



# 2. Platform 3

* Intel Core i5-8265U CPU @ 1.60GHz
* 16G en RAM
* 1T en disco
* adJ 7.5
* go 1.22.0

It compiles and the all the regression test passed with one exception:
```
-test.shuffle 1720170454330531226                                                                                                                               
--- FAIL: TestLookup (0.19s)                                                                                                                                    
    --- FAIL: TestLookup/localhost (0.19s)                                                                                                                      
        lookup_test.go:41:                                                                                                                                      
                Error Trace:    /home/vtamara/comp/go/avalanchego/utils/ips/lookup_test.go:41                                                                   
                Error:          Not equal:                                                                                                                      
                                expected: net.IP{0x7f, 0x0, 0x0, 0x1}                                                                                           
                                actual  : net.IP{0xbe, 0x47, 0x8a, 0x76}                                                                                        
                                                                                                                                                                
                                Diff:                                                                                                                           
                                --- Expected                                                                                                                    
                                +++ Actual                                                                                                                      
                                @@ -1,3 +1,3 @@                                                                                                                 
                                 (net.IP) (len=4) {                                                                                                             
                                - 00000000  7f 00 00 01                                       |....|                                                            
                                + 00000000  be 47 8a 76                                       |.G.v|                                                            
                                 }                                                                                                                              
                Test:           TestLookup/localhost                            
FAIL                                    
coverage: 25.6% of statements
```
