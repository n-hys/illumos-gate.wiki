# The OpenSolaris Porting Project

A goal of this project is to port OpenSolaris in some architectures.  
Most of source code is from [illumos Project](https://wiki.illumos.org/).

<!-- toc -->

* [Supported Hardware](#supported-hardware)
* [How to build](#how-to-build)
* [How to install](#how-to-install)

<!-- tocstop -->

## Supported Hardware

Currently supported hardware is:

* 64bit ARM (ARMv8-A, aarch64)
  * [[ODROID-C2]]
  * [[Raspberry Pi 4 Model B]]
  * [[QEMU AArch64]]

* 64bit RISC-V
  * [[HiFive Unleashed]]
  * [[Allwinner D1 Nezha]]
  * [[Dongshan Nezha STU|Allwinner D1 Nezha]]
  * [[QEMU RV64]]

End of Support:

* DEC Alpha
  * [[AlphaPC 164LX]]

## How to build

### Build environment

GNU make and GCC are used for building on Linux.  
__Building is not supported on OpenSolaris__ because of incompatible changes.

Following packages are required on openSUSE Leap 15.4.

```text
zypper install git-core gcc gcc-c++ make bison flex perl-XML-Parser libopenssl-devel  \
    liblz4-devel bzip2 patch zlib-devel ncurses-devel ksh ed mkisofs dtc \
    autoconf u-boot-tools libtirpc-devel libbsd-devel tar gzip xz
```

Otherwise you can build with a docker container.  
See <https://github.com/n-hys/illumos-build>

### Getting the source

```text
git clone --recursive -b osport/v2021.07 https://github.com/n-hys/illumos-gate.git
```

### Setting the environment

You need to edit the following configuration files.

#### usr/src/mk/config.mk

|variable|default value|description|
|:-|:-|:-|
|ROOT|/data/proto/root_$(MACH)|build output directory. This directory is used as root directory when booting from NFS.|
|PIC_BASE|/tmp/solaris/$(MACH)/pic|output directory for temporary files|

### Building

Run make in the usr/src directory.  
It takes 13 minutes on my Threadripper 1950X machine.

#### debug build

for aarch64

```text
make -C usr/src tools MACH=aarch64
make -C usr/src -j MACH=aarch64
```

#### release build

for RISC-V

```text
make -C usr/src tools MACH=riscv64
make -C usr/src -j MACH=riscv64 RELEASE_BUILD=""
```

#### rebuild

```text
sudo rm -rf /data/proto/root_aarch64/* /tmp/solaris/
make -C usr/src -j clobber MACH=aarch64
make -C usr/src -j MACH=aarch64
```

## How to install

### Overview

There is no installer. You can install to a storage device by following the steps below.

1. Boot from the network (DHCP/BOOTP + TFTP + NFSv3)
1. Partition a disk. (if required)
1. Initialize a file system (zfs).
1. Extract a tar ball.
1. (poweroff)
1. Boot from the disk.

### Preparing network boot environment

See [[Network boot]].

### Booting from network

See [Hardware pages](#supported-hardware).

### Installing

You can work with shell when booting from the network.  
You need to initialize the file system and extract a tar ball.  
The following example installs to /dev/dsk/c1t0d0s0.

```text
devfsadm
zpool create -f -o altroot=/mnt   rpool /dev/dsk/c1t0d0s0
zfs create rpool/ROOT
zfs create rpool/ROOT/illumos
gtar -o -xf /var/illumos.tar.gz -C /mnt/rpool/ROOT/illumos --warning=no-timestamp
chown -R dladm:netadm  /mnt/rpool/ROOT/illumos/etc/dladm
chown -R netadm:netadm /mnt/rpool/ROOT/illumos/etc/ipadm
chown -R netadm:netadm /mnt/rpool/ROOT/illumos/etc/nwam
mkdir -p /mnt/rpool/ROOT/illumos/etc/zfs
zfs unmount -a
zpool export rpool
zpool import -o cachefile=/tmp/zpool.cache -o altroot=/mnt rpool
cp /tmp/zpool.cache /mnt/rpool/ROOT/illumos/etc/zfs/
zfs unmount -a
zpool set bootfs=rpool/ROOT/illumos rpool
zpool set cachefile="" rpool
zfs set mountpoint=none   rpool
zfs set mountpoint=legacy rpool/ROOT
zfs set mountpoint=/           rpool/ROOT/illumos
zpool export rpool
```

### Booting from disk

See [Hardware pages](#supported-hardware).
