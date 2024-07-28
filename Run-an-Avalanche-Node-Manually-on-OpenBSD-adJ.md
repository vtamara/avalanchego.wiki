The official documentation of the Avalanche network includes the article [Run an Avalanche Node Manually](https://docs.avax.network/nodes/run/node-manually).  As part of our [porting and auditing effort to OpenBSD/adJ](), 
in this article we will follow it but on OpenBSD/adJ using the port we have been developing for that plataform.


# 1. Installation of adJ on a Virtual Machine on a Linux host

As host operating system we are using Ubuntu 24.04 running on a Laptop with a processor Intel Core i5-8265U with 16GM in RAM and a SSD disk of 1T, where we installed VirtualBox 7.

As guest we configured a virtual machine with 3 processors, 4G of RAM, EFI enabled and 30G of hard disk. We also configured the flash image we downloaded of adJ 7.5 from https://adj.pasosdejesus.org/pub/AprendiendoDeJesus/AprendiendoDeJesus-7.5-amd64.usb  --we had some issues with the controller of the CD and for that reason we didn't use the ISO image.

The installation of the base system is straightforward.  After the first boot X-Window will start although the screen resolution will always be 2530x768 that was bigger than the one of our host system, so we had to use Right-Ctrl-C to switch between autoscale and an usable display.

