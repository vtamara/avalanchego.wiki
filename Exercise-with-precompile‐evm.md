
https://academy.avax.network/path-player?courseid=customize-evm&unit=64ad5f8933de00ecdf09ecf2Unit

```
% node -v
v18.18.0
% npm -v
9.8.1
% npm install

npm WARN deprecated uuid@3.4.0: Please upgrade  to version 7 or higher.  Older versions may use Math.random() in certain circumstances, which is known to be problematic.  See https://v8.dev/blog/math-random for details.
npm WARN deprecated @ensdomains/ens@0.4.5: Please use @ensdomains/ens-contracts
npm ERR! code ERR_INVALID_ARG_TYPE
npm ERR! The "from" argument must be of type string. Received undefined

npm ERR! A complete log of this run can be found in: /home/vtamara/.npm/_logs/2024-03-06T03_09_35_009Z-debug-0.log
```

However `yarn install` worked fine.


```
 % bin/avalanche-network-runner server --log-level debug --port=":8080" --grpc-gateway-port=":8081"
[03-06|08:40:12.186] INFO server/server.go:175 dialing gRPC server for gRPC gateway {"port": ":8080"}
[03-06|08:40:12.186] INFO server/server.go:165 serving gRPC server {"port": ":8080"}
[03-06|08:40:12.258] INFO server/server.go:199 serving gRPC gateway {"port": ":8081"}
```