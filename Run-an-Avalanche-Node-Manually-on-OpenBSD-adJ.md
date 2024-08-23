The official documentation of the Avalanche network includes the article [Run an Avalanche Node Manually](https://docs.avax.network/nodes/run/node-manually).  As part of our [porting and auditing effort to OpenBSD/adJ](), 
in this article we will follow it but on OpenBSD/adJ using the port we have been developing for that plataform.


# 1. Installation of adJ on a Virtual Machine on a Linux host

As host operating system we are using Ubuntu 24.04 running on a Laptop with a processor Intel Core i5-8265U with 16GM in RAM and a SSD disk of 1T, where we installed VirtualBox 7.

As guest we configured a virtual machine with 3 processors, 4G of RAM, EFI enabled and 30G of hard disk. We also configured the flash image we downloaded of adJ 7.5 from https://adj.pasosdejesus.org/pub/AprendiendoDeJesus/AprendiendoDeJesus-7.5-amd64.usb  --we had some issues with the controller of the CD and for that reason we didn't use the ISO image.

The installation of the base system is straightforward.  After the first boot X-Window will start although the screen resolution will always be 2530x768 that was bigger than the one of our host system, so we had to use Right-Ctrl-C to switch between autoscale and an usable display.


# 2. Preparing the guest system

* On adJ 7.5 just install the official `go` package
       ```
       export PKG_PATH=https://cdn.openbsd.org/pub/OpenBSD/7.5/packages/amd64/
       pkg_add go
       ```
* Increase the file descriptors limit:
  1. Edit `/etc/sysctl.conf` to increase hard limit of file descriptors:

        kern.maxfiles=32768
  2. After that restart or run `doas sysctl -w kern.maxfiles=32768`
  3. Then edit `/etc/login.conf` and increase in the class `staff` (or in the one you use) the limit of files descriptors:

        :openfiles-max=32768:\
  4. Then run 

        doas cap_mkdb /etc/login.conf
  5. Finally restart your session (ssh if it is remote or window manager if it is local) and run:

       ulimit -n 32768
* In the shell session where you will run avalanchego increase limits:
  
      ```
        % ulimit -n 32768
        % ulimit -d 15000000
        % ulimit -m 64355676
      ```

# 2. Install and test avalanchego ported to OpenBSD/adJ

```sh
git clone https://github.com/vtamara/avalanchego
cd avalanchego
git checkout v1.11.10adJ
./scripts/build.sh
./build/avalanchego --version
./scripts/build_test.sh
```

# 3. Run a node locally

From the directory with sources of avalanchego just run:

```sh
./build/avalanchego   
```

This will start a node connected to mainnet, it would require one week to sync.
