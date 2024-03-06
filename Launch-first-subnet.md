Following https://academy.avax.network/path-player?courseid=subnet-architecture&unit=65148628f6186c95df0c866eUnit

```
$ uname -a
Linux pcl3322939 6.5.0-21-generic #21~22.04.1-Ubuntu SMP PREEMPT_DYNAMIC Fri Feb  9 13:32:52 UTC 2 x86_64 x86_64 x86_64 GNU/Linux
$ lsb_release -a
No LSB modules are available.
Distributor ID:	Ubuntu
Description:	Ubuntu 22.04.4 LTS
Release:	22.04
Codename:	jammy
```

Steps:


        curl -sSfL https://raw.githubusercontent.com/ava-labs/avalanche-cli/main/scripts/install.sh | sh -s
        cd ~/bin
        ./avalanche subnet create vta


Doing

        ./avalanche network start

and after

        ./avalanche subnet deploy vtamarasSubnet

didn´t work for differences in rpc:

        ✔ Local Network
        Deploying [vtamarasSubnet] to Local Network
        Error: the current avalanchego deployment uses rpc version 30 but your subnet has version 33 and is not compatible

What finally worked because downloaded the right version of avalanchego was:

        ./avalanche subnet deploy vta
        ✔ Local Network
        Deploying [vta] to Local Network
        Installing subnet-evm-v0.6.1...
        subnet-evm-v0.6.1 installation successful
        Backend controller started, pid: 5142, output at: /home/vtamara/.avalanche-cli/runs/server_20240301_085208/avalanche-cli-backend.log
        Installing avalanchego-v1.11.0...
        avalanchego-v1.11.0 installation successful

        Booting Network. Wait until healthy...
        Node logs directory: /home/vtamara/.avalanche-cli/runs/network_20240301_085213/node<i>/logs
        Network ready to use.

        Deploying Blockchain. Wait until network acknowledges...

        Blockchain ready to use. Local network node endpoints:
        +-------+-----+------------------------------------------------------------------------------------+--------------------------------       ------+
        | NODE  | VM  |                                        URL                                         |              ALIAS URL                      |
        +-------+-----+------------------------------------------------------------------------------------+--------------------------------------+
        | node1 | vta | http://127.0.0.1:9650/ext/bc/6ZDgHGzJ4SBmYJNBVpGm68zJgAfGpxDCtLXKsChKXAxch6VpC/rpc | http://127.0.0.1:9650/ext/bc/vta/rpc |
        +-------+-----+------------------------------------------------------------------------------------+--------------------------------------+
        | node2 | vta | http://127.0.0.1:9652/ext/bc/6ZDgHGzJ4SBmYJNBVpGm68zJgAfGpxDCtLXKsChKXAxch6VpC/rpc | http://127.0.0.1:9652/ext/bc/vta/rpc |
        +-------+-----+------------------------------------------------------------------------------------+--------------------------------------+
        | node3 | vta | http://127.0.0.1:9654/ext/bc/6ZDgHGzJ4SBmYJNBVpGm68zJgAfGpxDCtLXKsChKXAxch6VpC/rpc | http://127.0.0.1:9654/ext/bc/vta/rpc |
        +-------+-----+------------------------------------------------------------------------------------+--------------------------------------+
        | node4 | vta | http://127.0.0.1:9656/ext/bc/6ZDgHGzJ4SBmYJNBVpGm68zJgAfGpxDCtLXKsChKXAxch6VpC/rpc | http://127.0.0.1:9656/ext/bc/vta/rpc |
        +-------+-----+------------------------------------------------------------------------------------+--------------------------------------+
        | node5 | vta | http://127.0.0.1:9658/ext/bc/6ZDgHGzJ4SBmYJNBVpGm68zJgAfGpxDCtLXKsChKXAxch6VpC/rpc | http://127.0.0.1:9658/ext/bc/vta/rpc |
        +-------+-----+------------------------------------------------------------------------------------+--------------------------------------+

        Browser Extension connection details (any node URL from above works):
        RPC URL:          http://127.0.0.1:9650/ext/bc/6ZDgHGzJ4SBmYJNBVpGm68zJgAfGpxDCtLXKsChKXAxch6VpC/rpc
        Funded address:   0x8db97C7cEcE249c2b98bDC0226Cc4C2A57BF52FC with 1000000 (10^18) - private key:    56289e99c94b6912bfc12adc093c9b51124f0dc54ac7a766b2bc5ccf558d8027
        Network name:     vta
        Chain ID:         9999
        Currency Symbol:  vta


To deploy the contract the version of the EVM in remix must be adjusted (the default shangai will not work), I used paris succesfully:

![image](https://github.com/vtamara/avalanche-cli/assets/701221/6b55c682-65ed-4f28-8320-9d3541f4b13b)

The deployed contract is a new token MKT it will have some functions inherited from ERC20 and Ownable and the new function mint.

Remix allows to call the functions of the deployed contract,  for example the owner can run mint to send to any address any amount, including to itself.

After the owner sends to itsefl 1000MKT the function balanceOf will present 1000.


![image](https://github.com/vtamara/avalanche-cli/assets/701221/b3f24887-5f15-44ab-9c5d-60bd94cddd15)



We were able to deploy and interact with the contract in:

| Browser | Wallet | Result |
|---|---|---|
| Brave | Core | It worked |
| Brave | Metamask |  It didn't work maybe because first we deployed with Core and after seems associating always to Core |
| Brave | Brave Wallet | It worked (even after Core) |
| Chrome | Metamask | It worked |

