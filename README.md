# Prerequisites

## Ubuntu26.04 / Ubuntu24.04

For Buildroot::
	sudo apt-get install git make gcc g++ bzip2 cpio unzip libncurses-dev

For QEMU::
	sudo apt-get install python3-pip python3-venv python3-sphinx python3-tomli libglib2.0-dev ninja-build libpixman-1-dev libslirp-dev

For ARM-FastModel::
	sudo apt-get install xterm
	Fix the lmutil: sudo ln -s /lib64/ld-linux-x86-64.so.2 /lib64/ld-lsb-x86-64.so.3

For Terminal::
	sudo apt-get install gnome-terminal (Default is gnome-shell since ubuntu26)

## Ubuntu22.04

For Buildroot::
	sudo apt-get install git make gcc g++ bzip2 cpio unzip libncurses-dev

For QEMU::
	sudo apt-get install python3-pip python3-venv python3-sphinx python3-tomli libglib2.0-dev ninja-build libpixman-1-dev libslirp-dev

For ARM-FastModel::
	sudo apt-get install xterm
	Fix the lmutil: sudo ln -s /lib64/ld-linux-x86-64.so.2 /lib64/ld-lsb-x86-64.so.3

For Terminal::
	sudo apt-get install gnome-terminal

## Ubuntu20.04

For Buildroot::
	sudo apt-get install git make gcc g++ bzip2 cpio unzip libncurses-dev

For QEMU:: (ubuntu20 must use the **stable-9.0** or older version)
	sudo apt-get install python3-pip python3-venv python3-sphinx libglib2.0-dev ninja-build libpixman-1-dev libslirp-dev

For ARM-FastModel::
	sudo apt-get install xterm
	Fix the lmutil: sudo ln -s /lib64/ld-linux-x86-64.so.2 /lib64/ld-lsb-x86-64.so.3

For Terminal::
	sudo apt-get install gnome-terminal

<div STYLE="page-break-after: always;"></div>

# Quickest & Easiest Way

```
git clone https://github.com/mbedtee/mbedtee-build.git
cd mbedtee-build && ./build.sh aarch64 run
```

> [!NOTE]
>
> build.sh is just an example reference for the quick-build/run, **please refer to the following chapters for the detailed build/run commands**.

- **./build.sh aarch64** - build for the QEMU virt aarch64 platform (**build only**)

- **./build.sh aarch64 run** - build and run the QEMU virt aarch64 platform

- **./build.sh aarch32 run** - build and run the QEMU virt aarch32(arm) platform

- **./build.sh riscv64 run** - build and run the QEMU virt riscv64 platform

- **./build.sh riscv32 run** - build and run the QEMU virt riscv32 platform

- **./build.sh mips32 run** - build and run the QEMU malta mips32 platform

<u>**Take the QEMU virt AArch64 as example:**</u>

- launches 2 gnome-terminal windows, one is for Linux@REE, another one is for the MbedTEE

  <img src="media-quickstart/sshot-example.png" style="zoom:100%"/>

- Following example command is for **run only**, xterm is also an alternative terminal and can be launched with similar options.

- If your system does not have gnome-terminal and xterm, please directly run the qemu-system-xxx command and telnet to the corresponding port to use the REE/TEE terminal.

```
gnome-terminal -e "telnet 127.0.0.1 5555" --tab -t "LinuxREE"& gnome-terminal -e "telnet 127.0.0.1 5556" --tab -t "MbedTEE"& qemu/build/qemu-system-aarch64 -M virt -M secure=on,gic-version=3,virtualization=on -cpu cortex-a710 -smp 4 -m 4096 -device loader,file=buildroot/output/images/mbedtee.bin,addr=0x80000000,force-raw=on -device loader,file=buildroot/output/images/linux.dtb,addr=0x85F00000,force-raw=on -device loader,file=buildroot/output/images/Image,addr=0x86000000,force-raw=on -device loader,addr=0x80000000,cpu-num=0 -device loader,addr=0x80000000,cpu-num=1 -device loader,addr=0x80000000,cpu-num=2 -device loader,addr=0x80000000,cpu-num=3 -serial telnet::5555,server,nowait -serial telnet::5556,server,nowait
```

<div STYLE="page-break-after: always;"></div>

# MbedTEE

## Repositories

https://github.com/mbedtee/mbedtee-build.git                    -> entry of building the mbedtee

https://github.com/mbedtee/mbedtee-docs.git                     -> documentation of mbedtee

https://github.com/mbedtee/mbedtee-os.git                       -> kernel of mbedtee

https://github.com/mbedtee/mbedtee-client-api.git               -> GlobalPlatform style client API @ Linux REE

https://github.com/mbedtee/mbedtee-supp.git                     -> REEFS Supplicant System @ Linux UserSpace

https://github.com/mbedtee/mbedtee-crypto.git                   -> Cryptographic algorithms for TA encryption and signing

https://github.com/mbedtee/mbedtee-linux-dts.git                -> DTS for Linux REE

https://github.com/mbedtee/mbedtee-globalplatform-client.git    -> GlobalPlatform TestSuite client application @ Linux REE

https://github.com/mbedtee/mbedtee-globalplatform-ta.git        -> GlobalPlatform TestSuite TTAs @ MbedTEE

https://github.com/mbedtee/mbedtee-helloworld-client.git        -> HelloWorld client application @ Linux REE

https://github.com/mbedtee/mbedtee-helloworld-ta.git            -> HelloWorld TA @ MbedTEE

## Menuconfig

MbedTEE provides the menuconfig for the feature configuration.

Enter the **buildroot** folder (**mbedtee-build/buildroot**), and issue the command **`make mbedtee-os-menuconfig`**

<img src="media-quickstart/sshot-menuconfig.png" style="zoom:60%"/>

<div STYLE="page-break-after: always;"></div>

# Build and Run @ QEMU

## Prepare the buildroot

```
git clone https://github.com/mbedtee/mbedtee-build.git
cd mbedtee-build && ./buildroot.sh
```

## Configure and Build

Enter the **buildroot** folder,  @ **mbedtee-build/buildroot**.

Select one of the following configs, issue the command (e.g. for qemu_virt_aarch64):

```
cd buildroot && make mbedtee_qemu_virt_aarch64_defconfig && make
```

**Configs to be selected for QEMU platforms:**

```
kapa@ubuntu24:~/mbedtee-build/buildroot$ tree configs/ | grep mbedtee_qemu
|-- mbedtee_qemu_ast2600_defconfig
|-- mbedtee_qemu_ast2700_defconfig
|-- mbedtee_qemu_andes_ae350_riscv32_defconfig
|-- mbedtee_qemu_andes_ae350_riscv32_imsic_defconfig
|-- mbedtee_qemu_andes_ae350_riscv32_imsic_linux_defconfig
|-- mbedtee_qemu_andes_ae350_riscv64_defconfig
|-- mbedtee_qemu_andes_ae350_riscv64_imsic_defconfig
|-- mbedtee_qemu_andes_ae350_riscv64_imsic_linux_defconfig
|-- mbedtee_qemu_imx7d_defconfig
|-- mbedtee_qemu_malta_mips32r2_defconfig
|-- mbedtee_qemu_microblaze_v_riscv32_defconfig
|-- mbedtee_qemu_microblaze_v_riscv64_defconfig
|-- mbedtee_qemu_raspi4b_defconfig
|-- mbedtee_qemu_sifive_u_riscv32_defconfig
|-- mbedtee_qemu_sifive_u_riscv64_defconfig
|-- mbedtee_qemu_virt_aarch64_defconfig
|-- mbedtee_qemu_virt_aarch64_emmc_defconfig
|-- mbedtee_qemu_virt_arm_defconfig
|-- mbedtee_qemu_virt_arm_emmc_defconfig
|-- mbedtee_qemu_virt_riscv32_defconfig
|-- mbedtee_qemu_virt_riscv32_imsic_linux_defconfig
|-- mbedtee_qemu_virt_riscv64_defconfig
|-- mbedtee_qemu_virt_riscv64_aplic_defconfig
|-- mbedtee_qemu_virt_riscv64_imsic_linux_defconfig
|-- mbedtee_qemu_virt_riscv64_thead_c906_defconfig
|-- mbedtee_qemu_xiangshan_kmh_linux_defconfig
|-- mbedtee_qemu_xlnx_versal_virt_defconfig
`-- mbedtee_qemu_xlnx_zcu102_defconfig
```

## Prepare the QEMU

Enter the **mbedtee-build** folder, clone the QEMU repository to '**mbedtee-build/qemu**'.

```
git clone https://gitlab.com/qemu-project/qemu.git && cd qemu
if [ ! -z `cat /etc/os-release | grep VERSION_ID | grep 20` ]; then git checkout stable-9.0; else git checkout stable-11.0; fi
./configure --prefix=$(pwd)/build --enable-slirp --target-list=mipsel-softmmu,aarch64-softmmu,arm-softmmu,riscv32-softmmu,riscv64-softmmu
make -j8 && make install
```

> [!WARNING]
>
> ubuntu20 must use the **stable-9.0** or older version, ubuntu22/24/26 can use the **stable-11.0** or newer version.

For **Andes AE350** platforms, clone the Andes QEMU fork to '**mbedtee-build/andes-qemu**':

```
git clone https://github.com/andestech/qemu.git andes-qemu && cd andes-qemu
git checkout ast-v5_4_1-release
./configure --prefix=$(pwd)/build --target-list=riscv32-softmmu,riscv64-softmmu
make -j8 && make install
```

## Run the targets @ QEMU

> [!NOTE]
>
> The following configs build/run the targets with MMU/UserSpace enabled, developer can disable MMU/UserSpace to run only the kernel-mode through the [menuconfig](#Menuconfig) (or disable the RISCV Supervisor-Mode/MMU/UserSpace, run only the RISCV Machine-Mode).

> [!IMPORTANT]
>
> Switch to the <u>**buildroot**</u> directory (**mbedtee-build/buildroot**) to do the config and make.
>
> "make clean" is required before switching to another target.

### AArch64 (REE+TEE)

Config/Make: make clean && make mbedtee_qemu_virt_aarch64_defconfig && make

QEMU virt AArch64 targets: -M virt -cpu cortex-a35/cortex-a53/cortex-a55/cortex-a57/cortex-a72/cortex-a76/cortex-a710/neoverse-n1/neoverse-v1/neoverse-n2

```
gnome-terminal -e "telnet 127.0.0.1 5555" --tab -t "LinuxREE"& gnome-terminal -e "telnet 127.0.0.1 5556" --tab -t "MbedTEE"& ../qemu/build/qemu-system-aarch64 -M virt -M secure=on,gic-version=3,virtualization=on -cpu cortex-a710 -smp 4 -m 4096 -device loader,file=output/images/mbedtee.bin,addr=0x80000000,force-raw=on -device loader,file=output/images/linux.dtb,addr=0x85F00000,force-raw=on -device loader,file=output/images/Image,addr=0x86000000,force-raw=on -device loader,addr=0x80000000,cpu-num=0 -device loader,addr=0x80000000,cpu-num=1 -device loader,addr=0x80000000,cpu-num=2 -device loader,addr=0x80000000,cpu-num=3 -serial telnet::5555,server,nowait -serial telnet::5556,server,nowait

or use the xterm terminal: (If your system does not have gnome-terminal and xterm, please directly run the qemu-system-xxx command and telnet to the corresponding port to use the REE/TEE terminal.)

xterm -geometry 128x32 -e "telnet localhost 5556" & xterm -geometry 128x32 -e "telnet localhost 5555" &  ../qemu/build/qemu-system-aarch64 -M virt -M secure=on,gic-version=3,virtualization=on -cpu cortex-a710 -smp 4 -m 4096 -device loader,file=output/images/mbedtee.bin,addr=0x80000000,force-raw=on -device loader,file=output/images/linux.dtb,addr=0x85F00000,force-raw=on  -device loader,file=output/images/Image,addr=0x86000000,force-raw=on -device loader,addr=0x80000000,cpu-num=0 -device loader,addr=0x80000000,cpu-num=1 -device loader,addr=0x80000000,cpu-num=2 -device loader,addr=0x80000000,cpu-num=3 -serial telnet::5555,server,nowait -serial telnet::5556,server,nowait
```

### AArch32 (REE+TEE)

This section covers two common QEMU platforms for ARM AArch32: "-M virt" and "-M vexpress-a15". Additional AArch32 platforms (AST2600, imx7d, etc.) are documented in later sections.

**QEMU virt AArch32 targets**: -M virt -cpu cortex-a15 or cortex-a7

Config/Make: make clean && make mbedtee_qemu_virt_arm_defconfig && make

```
gnome-terminal -e "telnet 127.0.0.1 5555" --tab -t "LinuxREE"& gnome-terminal -e "telnet 127.0.0.1 5556" --tab -t "MbedTEE"& ../qemu/build/qemu-system-arm -M virt -M secure=on -cpu cortex-a15 -smp 4 -m 2048 -device loader,file=output/images/mbedtee.bin,addr=0x80000000,force-raw=on -device loader,file=output/images/linux.dtb,addr=0x85F00000,force-raw=on -device loader,file=output/images/Image,addr=0x86008000,force-raw=on  -device loader,addr=0x80000000,cpu-num=0 -device loader,addr=0x80000000,cpu-num=1 -device loader,addr=0x80000000,cpu-num=2 -device loader,addr=0x80000000,cpu-num=3 -serial telnet::5555,server,nowait -serial telnet::5556,server,nowait
```

**QEMU vexpress AArch32 target**: -M vexpress-a15 -cpu cortex-a15

Config/Make: make clean && make mbedtee_vexpress_ca15_defconfig && make

```
xterm -geometry 128x32 -e "telnet 127.0.0.1 5555" & xterm -geometry 128x32 -e "telnet 127.0.0.1 5556" &  xterm -geometry 128x32 -e "telnet 127.0.0.1 5557" & ../qemu/build/qemu-system-arm -M vexpress-a15 -cpu cortex-a15 -smp 4 -m 2G -device loader,file=output/images/mbedtee.bin,addr=0x80000000,force-raw=on -device loader,file=output/images/linux.dtb,addr=0x85F00000,force-raw=on -device loader,file=output/images/Image,addr=0x86008000,force-raw=on -device loader,addr=0x80000000,cpu-num=0 -device loader,addr=0x80000000,cpu-num=1 -device loader,addr=0x80000000,cpu-num=2 -device loader,addr=0x80000000,cpu-num=3 -serial telnet::5555,server,nowait -serial telnet::5556,server,nowait -serial telnet::5557,server,nowait
```

### AArch64 (REE+TEE with eMMC/RPMB)

Config/Make: make clean && make mbedtee_qemu_virt_aarch64_emmc_defconfig && make

QEMU virt AArch64 targets: -M virt -cpu cortex-a35/cortex-a53/cortex-a55/cortex-a57/cortex-a72/cortex-a76/cortex-a710/neoverse-n1/neoverse-v1/neoverse-n2

Run with eMMC enabled @ REE side, RPMB enabled @ TEE side.

The defconfig runs two post-image scripts: `tee/linux/post-image-emmc.sh` builds
`output/images/emmc.img` from the rootfs, and `tee/post-image-blk.sh` builds
`output/images/data.img`, a 16 MB volume that QEMU attaches as a virtio-blk
disk and the TEE formats and mounts at `/cblk0`. A build with
`CONFIG_BLK_CRYPTO` only takes a device that holds nothing at all -- the
host has no key -- so the TEE writes the file system itself on the first
boot: FAT16 at the default size, FAT32 once the volume is larger than
512 MB (`DATA_SIZE_KB=614400 make`). The mount point is the name of the
device the TEE sees: `/cblk0` is the encrypted device built on `blk0`,
without `CONFIG_BLK_CRYPTO` the same volume is mounted at `/blk0`, and every
disk behind it takes the next index (`/cblk1`, `/cblk2`, ...).

> [!NOTE]
>
> RPMB needs QEMU 10.2 or newer: that release makes `-device emmc` usable from the command line and adds `rpmb-partition-size` (9.0 has no `emmc` at all, 9.1-10.1 keep it non-creatable). Current QEMU does not support RPMB batch write, so please "make mbedtee-os-menuconfig" to set the batch-write-number to 1.

```
xterm -geometry 128x32 -e "telnet localhost 5556" & xterm -geometry 128x32 -e "telnet localhost 5555"& ../qemu/build/qemu-system-aarch64 -M virt -M secure=on,gic-version=3,virtualization=on -cpu cortex-a710 -smp 4 -m 4096 -device loader,file=output/images/mbedtee.bin,addr=0x80000000,force-raw=on -device loader,file=output/images/linux.dtb,addr=0x85F00000,force-raw=on  -device loader,file=output/images/Image,addr=0x86000000,force-raw=on  -device loader,addr=0x80000000,cpu-num=0 -device loader,addr=0x80000000,cpu-num=1 -device loader,addr=0x80000000,cpu-num=2 -device loader,addr=0x80000000,cpu-num=3 -drive file=output/images/emmc.img,if=none,format=raw,id=emmc-img -device sdhci-pci -device emmc,boot-partition-size=1048576,rpmb-partition-size=1048576,drive=emmc-img -drive file=output/images/data.img,if=none,format=raw,id=vblk0 -device virtio-blk-device,bus=virtio-mmio-bus.31,drive=vblk0 -device virtio-rng-device,bus=virtio-mmio-bus.30 -serial telnet::5555,server,nowait -serial telnet::5556,server,nowait
```

### AArch32 (REE+TEE with eMMC/RPMB)

Config/Make: make clean && make mbedtee_qemu_virt_arm_emmc_defconfig && make

QEMU virt AArch32 targets: -M virt -cpu cortex-a15 or cortex-a7

Run with eMMC enabled @ REE side, RPMB enabled @ TEE side.

The defconfig runs two post-image scripts: `tee/linux/post-image-emmc.sh` builds
`output/images/emmc.img` from the rootfs, and `tee/post-image-blk.sh` builds
`output/images/data.img`, a 16 MB volume that QEMU attaches as a virtio-blk
disk and the TEE formats and mounts at `/cblk0`. A build with
`CONFIG_BLK_CRYPTO` only takes a device that holds nothing at all -- the
host has no key -- so the TEE writes the file system itself on the first
boot: FAT16 at the default size, FAT32 once the volume is larger than
512 MB (`DATA_SIZE_KB=614400 make`). The mount point is the name of the
device the TEE sees: `/cblk0` is the encrypted device built on `blk0`,
without `CONFIG_BLK_CRYPTO` the same volume is mounted at `/blk0`, and every
disk behind it takes the next index (`/cblk1`, `/cblk2`, ...).

> [!NOTE]
>
> Current QEMU does not support RPMB batch write, so please "make mbedtee-os-menuconfig" to set the batch-write-number to 1.

```
xterm -geometry 128x32 -e "telnet localhost 5555" & xterm -geometry 128x32 -e "telnet localhost 5556"&  ../qemu/build/qemu-system-arm -M virt -M secure=on -cpu cortex-a15 -smp 4 -m 2048 -M highmem=on -device loader,file=output/images/mbedtee.bin,addr=0x80000000,force-raw=on -device loader,file=output/images/linux.dtb,addr=0x85F00000,force-raw=on  -device loader,file=output/images/Image,addr=0x86008000,force-raw=on  -device loader,addr=0x80000000,cpu-num=0 -device loader,addr=0x80000000,cpu-num=1 -device loader,addr=0x80000000,cpu-num=2 -device loader,addr=0x80000000,cpu-num=3 -drive file=output/images/emmc.img,if=none,format=raw,id=emmc-img -device sdhci-pci -device emmc,boot-partition-size=1048576,rpmb-partition-size=1048576,drive=emmc-img -drive file=output/images/data.img,if=none,format=raw,id=vblk0 -device virtio-blk-device,bus=virtio-mmio-bus.31,drive=vblk0 -device virtio-rng-device,bus=virtio-mmio-bus.30 -serial telnet::5555,server,nowait -serial telnet::5556,server,nowait
```

### RISCV64 (TEE only)

Config/Make: make clean && make mbedtee_qemu_virt_riscv64_defconfig && make

```
../qemu/build/qemu-system-riscv64 -M virt -smp 4 -m 8G -bios none -device loader,file=output/images/mbedtee.bin,addr=0x80000000,force-raw=on -device loader,addr=0x80000000,cpu-num=0 -device loader,addr=0x80000000,cpu-num=1 -device loader,addr=0x80000000,cpu-num=2 -device loader,addr=0x80000000,cpu-num=3 -M aclint=on -drive file=output/images/data.img,if=none,format=raw,id=vblk0 -device virtio-blk-device,bus=virtio-mmio-bus.0,drive=vblk0 -device virtio-rng-device,bus=virtio-mmio-bus.1 -serial stdio
```

> `-bios none` can prevent the re-loading of the OpenSBI firmware when the machine resets.

### RISCV64-APLIC (TEE only)

Run with APLIC direct mode interrupt controller.

Config/Make: make clean && make mbedtee_qemu_virt_riscv64_aplic_defconfig && make

```
../qemu/build/qemu-system-riscv64 -M virt,aia=aplic,aclint=on -smp 4 -m 4G -bios none -device loader,file=output/images/mbedtee.bin,addr=0x80000000,force-raw=on -device loader,addr=0x80000000,cpu-num=0 -device loader,addr=0x80000000,cpu-num=1 -device loader,addr=0x80000000,cpu-num=2 -device loader,addr=0x80000000,cpu-num=3 -serial stdio
```

### RISCV64 T-Head C906 (TEE only)

Run with T-Head XuanTie C906 single-core CPU (RV64GCV, xtheadcmo cache ops, PLIC).

Config/Make: make clean && make mbedtee_qemu_virt_riscv64_thead_c906_defconfig && make

```
../qemu/build/qemu-system-riscv64 -M virt -cpu thead-c906 -smp 1 -m 4G -bios none -device loader,file=output/images/mbedtee.bin,addr=0x80000000,force-raw=on -device loader,addr=0x80000000,cpu-num=0 -M aclint=on -serial stdio
```

### RISCV32 (TEE only)

Config/Make: make clean && make mbedtee_qemu_virt_riscv32_defconfig && make

```
../qemu/build/qemu-system-riscv32 -M virt,aclint=on -smp 4 -m 2G -bios none -device loader,file=output/images/mbedtee.bin,addr=0x80000000,force-raw=on -device loader,addr=0x80000000,cpu-num=0 -device loader,addr=0x80000000,cpu-num=1 -device loader,addr=0x80000000,cpu-num=2 -device loader,addr=0x80000000,cpu-num=3 -drive file=output/images/data.img,if=none,format=raw,id=vblk0 -device virtio-blk-device,bus=virtio-mmio-bus.0,drive=vblk0 -device virtio-rng-device,bus=virtio-mmio-bus.1 -serial stdio
```

### SifiveUnleashed RISCV32 (TEE only)

Config/Make: make clean && make mbedtee_qemu_sifive_u_riscv32_defconfig && make

The board carries a SPI-NOR flash on its QSPI controller, and its device tree
gives the partitions: `boot` is read only, `data` and `tstore` are the TEE's
own volumes. `tee/post-image-nor.sh` makes `output/images/flash0.img`, erased
(0xFF everywhere) and sized for the chip the machine has; QEMU hands it to the
device, and the TEE formats the partitions it owns on the first boot.

```
../qemu/build/qemu-system-riscv32 -M sifive_u -smp 5 -m 2G -bios none -device loader,file=output/images/mbedtee.bin,addr=0x80000000,force-raw=on -device loader,addr=0x80000000,cpu-num=0 -device loader,addr=0x80000000,cpu-num=1 -device loader,addr=0x80000000,cpu-num=2 -device loader,addr=0x80000000,cpu-num=3 -device loader,addr=0x80000000,cpu-num=4 -drive if=mtd,format=raw,file=output/images/flash0.img -serial stdio
```

### SifiveUnleashed RISCV64  (TEE only)

Config/Make: make clean && make mbedtee_qemu_sifive_u_riscv64_defconfig && make

The board carries a SPI-NOR flash on its QSPI controller, and its device tree
gives the partitions: `boot` is read only, `data` and `tstore` are the TEE's
own volumes. `tee/post-image-nor.sh` makes `output/images/flash0.img`, erased
(0xFF everywhere) and sized for the chip the machine has; QEMU hands it to the
device, and the TEE formats the partitions it owns on the first boot.

```
../qemu/build/qemu-system-riscv64 -M sifive_u -smp 5 -m 4G -bios none -device loader,file=output/images/mbedtee.bin,addr=0x80000000,force-raw=on -device loader,addr=0x80000000,cpu-num=0 -device loader,addr=0x80000000,cpu-num=1 -device loader,addr=0x80000000,cpu-num=2 -device loader,addr=0x80000000,cpu-num=3 -device loader,addr=0x80000000,cpu-num=4 -drive if=mtd,format=raw,file=output/images/flash0.img -serial stdio
```

### Andes AE350 RISCV32 (TEE only)

Supported CPUs: andes-a25, andes-a27, andes-a45, andes-a46mp, andes-a46mpv

Config/Make: make clean && make mbedtee_qemu_andes_ae350_riscv32_defconfig && make

```
../andes-qemu/build/qemu-system-riscv32 -M andes_ae350 -cpu andes-a45 -smp 4 -m 2G -bios none -device loader,file=output/images/mbedtee.bin,addr=0x0,force-raw=on -serial null -serial stdio
```

### Andes AE350 RISCV32-IMSIC (TEE only)

Run with APLIC-IMSIC interrupt controller.

Config/Make: make clean && make mbedtee_qemu_andes_ae350_riscv32_imsic_defconfig && make

```
../andes-qemu/build/qemu-system-riscv32 -M andes_ae350,aia=aplic-imsic -cpu andes-a45 -smp 4 -m 2G -bios none -device loader,file=output/images/mbedtee.bin,addr=0x0,force-raw=on -serial null -serial stdio
```

### Andes AE350 RISCV64 (TEE only)

Supported CPUs: andes-ax25, andes-ax27, andes-ax45, andes-ax45mpv, andes-ax46mp, andes-ax46mpv, andes-ax65, andes-ax66

Config/Make: make clean && make mbedtee_qemu_andes_ae350_riscv64_defconfig && make

```
../andes-qemu/build/qemu-system-riscv64 -M andes_ae350 -cpu andes-ax45 -smp 4 -m 2G -bios none -device loader,file=output/images/mbedtee.bin,addr=0x0,force-raw=on -serial null -serial stdio
```

### Andes AE350 RISCV64-IMSIC (TEE only)

Run with APLIC-IMSIC interrupt controller.

Config/Make: make clean && make mbedtee_qemu_andes_ae350_riscv64_imsic_defconfig && make

```
../andes-qemu/build/qemu-system-riscv64 -M andes_ae350,aia=aplic-imsic -cpu andes-ax45 -smp 4 -m 2G -bios none -device loader,file=output/images/mbedtee.bin,addr=0x0,force-raw=on -serial null -serial stdio
```

### Andes AE350 RISCV32-IMSIC (REE+TEE)

Run with '-smp 4', 2 cores for LinuxREE, 2 cores for MbedTEE. APLIC MSI mode.

Config/Make: make clean && make mbedtee_qemu_andes_ae350_riscv32_imsic_linux_defconfig && make

```
../andes-qemu/build/qemu-system-riscv32 -M andes_ae350,aia=aplic-imsic -cpu andes-a45 -smp 4 -m 2G -bios none -device loader,file=output/images/fw_jump.bin,addr=0x6000000,force-raw=on -device loader,file=output/images/Image,addr=0x6400000,force-raw=on -device loader,file=output/images/mbedtee.bin,addr=0x400000,force-raw=on -device loader,addr=0x400000,cpu-num=0 -device loader,addr=0x400000,cpu-num=1 -device loader,addr=0x6000000,cpu-num=2 -device loader,addr=0x6000000,cpu-num=3 -serial null -serial stdio
```

### Andes AE350 RISCV64-IMSIC (REE+TEE)

Run with '-smp 8', 4 cores for LinuxREE, 4 cores for MbedTEE. APLIC MSI mode.

Config/Make: make clean && make mbedtee_qemu_andes_ae350_riscv64_imsic_linux_defconfig && make

```
../andes-qemu/build/qemu-system-riscv64 -M andes_ae350,aia=aplic-imsic -cpu andes-ax45 -smp 8 -m 2G -bios none -device loader,file=output/images/fw_jump.bin,addr=0x6000000,force-raw=on -device loader,file=output/images/Image,addr=0x6200000,force-raw=on -device loader,file=output/images/mbedtee.bin,addr=0x200000,force-raw=on -device loader,addr=0x200000,cpu-num=0 -device loader,addr=0x200000,cpu-num=1 -device loader,addr=0x200000,cpu-num=2 -device loader,addr=0x200000,cpu-num=3 -device loader,addr=0x6000000,cpu-num=4 -device loader,addr=0x6000000,cpu-num=5 -device loader,addr=0x6000000,cpu-num=6 -device loader,addr=0x6000000,cpu-num=7 -serial null -serial stdio
```

### Malta MIPS32 (TEE only)

QEMU malta mips32r2 targets:  -cpu 24Kf 24Kc 34Kf 74Kf M14Kc P5600

Config/Make: make clean && make mbedtee_qemu_malta_mips32r2_defconfig && make

```
../qemu/build/qemu-system-mipsel -M malta -m 256 -cpu 74Kf -kernel output/images/mbedtee.elf -serial stdio
```

### ASpeed AST2600 (REE+TEE)

Config/Make: make clean && make mbedtee_qemu_ast2600_defconfig && make

The board carries two SPI-NOR flashes, one on the FMC and one on SPI1, and
the device tree gives each of them partitions: `boot` is read only, `data` and
`tstore` are the TEE's own volumes on the first chip, `data2` and `data3` on
the second. `tee/post-image-nor.sh` makes one erased (0xFF) image per chip,
`output/images/flash0.img` and `flash1.img`, and QEMU hands each to the
controller that has it; the TEE formats the partitions it owns on the first
boot.

The TEE console is UART1 and the REE keeps UART5, so the first `-serial` is
the REE's line and the second is the TEE's: the TEE shell can be driven
without the REE's console in the way.

```
gnome-terminal -e "telnet 127.0.0.1 5555" --tab -t "LinuxREE"& gnome-terminal -e "telnet 127.0.0.1 5556" --tab -t "MbedTEE"& ../qemu/build/qemu-system-arm -M ast2600-evb -smp 2 -m 2G -device loader,file=output/images/mbedtee.bin,addr=0x80000000,force-raw=on -device loader,file=output/images/linux.dtb,addr=0x85F00000,force-raw=on -device loader,file=output/images/Image,addr=0x86008000,force-raw=on -device loader,addr=0x80000000,cpu-num=0 -device loader,addr=0x80000000,cpu-num=1 -drive if=mtd,index=0,format=raw,file=output/images/flash0.img -drive if=mtd,index=1,format=raw,file=output/images/flash1.img -serial telnet::5555,server,nowait -serial telnet::5556,server,nowait
```

> [!NOTE]
>
> QEMU 9.0 models this board with a `mx66u51235f` flash instead of the `w25q512jv`, so add `-M ast2600-evb,fmc-model=w25q512jv,spi-model=w25q512jv` there.

### ASpeed AST2700 (REE+TEE)

Config/Make: make clean && make mbedtee_qemu_ast2700_defconfig && make CONFIG_ARCH_ASPEED=y

> [!WARNING]
>
> **`CONFIG_ARCH_ASPEED=y` MUST be passed on the `make` command line -- not just in `.config`.**
> Forgetting it will produce a build that does NOT support the AST2700 SoC specifics (e.g. GIC, UART, memory map).
> The correct full sequence is:
>
> ```bash
> make clean && make mbedtee_qemu_ast2700_defconfig && make CONFIG_ARCH_ASPEED=y
> ```

> [!NOTE]
>
> Add the following GIC patch to the QEMU aspeed_ast27x0.c aspeed_soc_ast2700_gic_realize() function and rebuild the QEMU.
>
> ```
> qdev_prop_set_bit(gicdev, "has-security-extensions", true); /* line 559 */
> ```

```
../qemu/build/qemu-system-aarch64 -M ast2700-evb -smp 4 -m 2G -device loader,file=output/images/mbedtee.bin,addr=0x400000000,force-raw=on -device loader,file=output/images/linux.dtb,addr=0x415F00000,force-raw=on -device loader,file=output/images/Image,addr=0x420000000,force-raw=on -device loader,addr=0x400000000,cpu-num=0 -device loader,addr=0x400000000,cpu-num=1 -device loader,addr=0x400000000,cpu-num=2 -device loader,addr=0x400000000,cpu-num=3 -serial stdio
```

### Raspberry raspi4b (REE+TEE)

Config/Make: make clean && make mbedtee_qemu_raspi4b_defconfig && make

> [!NOTE]
>
> Security extension is necessary when the processor runs both the REE and TEE mode firmwares, so please add the following GIC patch to the QEMU hw/arm/bcm2838.c bcm2838_realize() function and rebuild the QEMU, otherwise the REE will not be launched.
>
> ```
> object_property_set_bool(OBJECT(&s->gic), "has-security-extensions", true, errp); /* line 127 */
> ```

```
gnome-terminal -e "telnet 127.0.0.1 5555" --tab -t "LinuxREE"& gnome-terminal -e "telnet 127.0.0.1 5556" --tab -t "MbedTEE"& ../qemu/build/qemu-system-aarch64 -M raspi4b -smp 4 -m 2G -device loader,file=output/images/mbedtee.bin,addr=0x00200000,force-raw=on -device loader,file=output/images/linux.dtb,addr=0x05F00000,force-raw=on -device loader,file=output/images/Image,addr=0x06000000,force-raw=on -device loader,addr=0x00200000,cpu-num=0 -device loader,addr=0x00200000,cpu-num=1 -device loader,addr=0x00200000,cpu-num=2 -device loader,addr=0x00200000,cpu-num=3 -serial telnet::5555,server,nowait -serial telnet::5556,server,nowait
```

### Xilinx xlnx-versal-virt (REE+TEE)

Config/Make: make clean && make mbedtee_qemu_xlnx_versal_virt_defconfig && make

```
gnome-terminal -e "telnet 127.0.0.1 5555" --tab -t "LinuxREE"& gnome-terminal -e "telnet 127.0.0.1 5556" --tab -t "MbedTEE"& ../qemu/build/qemu-system-aarch64 -M xlnx-versal-virt -m 2G -device loader,file=output/images/mbedtee.bin,addr=0x00200000,force-raw=on -device loader,file=output/images/linux.dtb,addr=0x05F00000,force-raw=on -device loader,file=output/images/Image,addr=0x06000000,force-raw=on -device loader,addr=0x00200000,cpu-num=0 -device loader,addr=0x00200000,cpu-num=1 -serial telnet::5555,server,nowait -serial telnet::5556,server,nowait
```

### Xilinx xlnx-zcu102 (REE+TEE)

Config/Make: make clean && make mbedtee_qemu_xlnx_zcu102_defconfig && make

The board carries a 64 MB SPI-NOR flash on its QSPI controller, and the device
tree gives the partitions: `boot` is read only, `data` and `tstore` are the
TEE's own volumes. `tee/post-image-nor.sh` makes `output/images/flash0.img`,
erased (0xFF) and sized for the chip; the machine exposes that chip as the
third MTD slot, after the two small SPI flashes of the board, so the drive
that carries it is `index=2`. The TEE formats the partitions it owns on the
first boot.

```
gnome-terminal -e "telnet 127.0.0.1 5555" --tab -t "LinuxREE"& gnome-terminal -e "telnet 127.0.0.1 5556" --tab -t "MbedTEE"& ../qemu/build/qemu-system-aarch64 -M xlnx-zcu102 -M secure=on,virtualization=on -m 2G -device loader,file=output/images/mbedtee.bin,addr=0x00200000,force-raw=on -device loader,file=output/images/linux.dtb,addr=0x05F00000,force-raw=on -device loader,file=output/images/Image,addr=0x06000000,force-raw=on -device loader,addr=0x00200000,cpu-num=0 -device loader,addr=0x00200000,cpu-num=1 -device loader,addr=0x00200000,cpu-num=2 -device loader,addr=0x00200000,cpu-num=3 -drive if=mtd,index=2,format=raw,file=output/images/flash0.img -serial telnet::5555,server,nowait -serial telnet::5556,server,nowait
```

### NXP imx7d (REE+TEE)

Config/Make: make clean && make mbedtee_qemu_imx7d_defconfig && make

```
gnome-terminal -e "telnet 127.0.0.1 5555" --tab -t "LinuxREE"& gnome-terminal -e "telnet 127.0.0.1 5556" --tab -t "MbedTEE"& ../qemu/build/qemu-system-arm -M mcimx7d-sabre -smp 2 -m 2G -device loader,file=output/images/mbedtee.bin,addr=0x80000000,force-raw=on -device loader,file=output/images/linux.dtb,addr=0x85F00000,force-raw=on  -device loader,file=output/images/Image,addr=0x86008000,force-raw=on  -device loader,addr=0x80000000,cpu-num=0 -device loader,addr=0x80000000,cpu-num=1 -serial telnet::5555,server,nowait -serial telnet::5556,server,nowait
```

### RISCV64-IMSIC (REE+TEE)

Run with '-smp 8', 4 cores for LinuxREE, 4 cores for MbedTEE. APLIC MSI mode.

Config/Make: make clean && make mbedtee_qemu_virt_riscv64_imsic_linux_defconfig && make

```
../qemu/build/qemu-system-riscv64 -M virt -smp 8 -m 8G -device loader,file=output/images/fw_jump.bin,addr=0x86000000,force-raw=on -device loader,file=output/images/Image,addr=0x86200000,force-raw=on -device loader,file=output/images/mbedtee.bin,addr=0x80000000,force-raw=on -device loader,addr=0x80000000,cpu-num=0 -device loader,addr=0x80000000,cpu-num=1 -device loader,addr=0x80000000,cpu-num=2 -device loader,addr=0x80000000,cpu-num=3 -device loader,addr=0x86000000,cpu-num=4 -device loader,addr=0x86000000,cpu-num=5 -device loader,addr=0x86000000,cpu-num=6 -device loader,addr=0x86000000,cpu-num=7 -M aia=aplic-imsic -serial stdio
```

### RISCV32-IMSIC (REE+TEE)

Run with '-smp 4', 2 cores for LinuxREE, 2 cores for MbedTEE. APLIC MSI mode.

Config/Make: make clean && make mbedtee_qemu_virt_riscv32_imsic_linux_defconfig && make

```
../qemu/build/qemu-system-riscv32 -M virt -smp 4 -m 2G -device loader,file=output/images/fw_jump.bin,addr=0x86000000,force-raw=on -device loader,file=output/images/Image,addr=0x86400000,force-raw=on -device loader,file=output/images/mbedtee.bin,addr=0x80000000,force-raw=on -device loader,addr=0x80000000,cpu-num=0 -device loader,addr=0x80000000,cpu-num=1 -device loader,addr=0x86000000,cpu-num=2 -device loader,addr=0x86000000,cpu-num=3 -M aia=aplic-imsic -nographic
```

### Xiangshan-KMH (REE+TEE)

Run with '-smp 16' RISCV64, 12 cores for LinuxREE, 4 cores for MbedTEE. APLIC MSI mode.

Config/Make: make clean && make mbedtee_qemu_xiangshan_kmh_linux_defconfig && make

```
../qemu/build/qemu-system-riscv64 -M xiangshan-kunminghu -smp 16 -m 8G -device loader,file=output/images/fw_jump.bin,addr=0x86000000,force-raw=on -device loader,file=output/images/Image,addr=0x86200000,force-raw=on -device loader,file=output/images/mbedtee.bin,addr=0x80000000,force-raw=on -device loader,addr=0x80000000,cpu-num=0 -device loader,addr=0x80000000,cpu-num=1 -device loader,addr=0x80000000,cpu-num=2 -device loader,addr=0x80000000,cpu-num=3 -device loader,addr=0x86000000,cpu-num=4 -device loader,addr=0x86000000,cpu-num=5 -device loader,addr=0x86000000,cpu-num=6 -device loader,addr=0x86000000,cpu-num=7 -device loader,addr=0x86000000,cpu-num=8 -device loader,addr=0x86000000,cpu-num=9 -device loader,addr=0x86000000,cpu-num=10 -device loader,addr=0x86000000,cpu-num=11 -device loader,addr=0x86000000,cpu-num=12 -device loader,addr=0x86000000,cpu-num=13 -device loader,addr=0x86000000,cpu-num=14 -device loader,addr=0x86000000,cpu-num=15 -serial stdio
```

### Microblaze-V (TEE only)

Run with one RISCV64 or RISCV32 imfac core.

RISCV64: make clean && make mbedtee_qemu_microblaze_v_riscv64_defconfig && make

```
../qemu/build/qemu-system-riscv64 -M amd-microblaze-v-generic -device loader,file=output/images/mbedtee.bin,addr=0x80000000,force-raw=on -device loader,addr=0x80000000,cpu-num=0 -serial none -serial stdio
```

RISCV32: make clean && make mbedtee_qemu_microblaze_v_riscv32_defconfig && make

```
../qemu/build/qemu-system-riscv32 -M amd-microblaze-v-generic -device loader,file=output/images/mbedtee.bin,addr=0x80000000,force-raw=on -device loader,addr=0x80000000,cpu-num=0 -serial none -serial stdio
```

> [!NOTE]
>
> If the user needs to run the microblaze-v with MMU (Supervisor/User modes), please select the following mbedtee-os defconfig:
>
> qemu_microblaze_v_riscv64_S_defconfig or qemu_microblaze_v_riscv32_S_defconfig
>
> ```makefile
> Modify the microblaze-v-generic.c line-88 in QEMU source tree and rebuild the QEMU. Because the Supervisor EIE is 9 instead of 11.
> 
> sysbus_connect_irq(SYS_BUS_DEVICE(dev), 0, qdev_get_gpio_in(DEVICE(cpu), /* 11 */ 9));
> ```

<div STYLE="page-break-after: always;"></div>

# Build and Run @ FastModel

## Prepare the buildroot

```
git clone https://github.com/mbedtee/mbedtee-build.git
cd mbedtee-build && ./buildroot.sh
```

## Configure and Build

Enter the **buildroot** folder,  @ **mbedtee-build/buildroot**.

Select one of the following configs, issue the command (e.g. for Cortex-A78x4):

```
cd buildroot && make clean && make mbedtee_vexpress_ca78_defconfig && make
```

**Configs to be selected for ARM FastModels:**

```
kapa@ubuntu24:~/mbedtee-build/buildroot$ tree configs/ | grep mbedtee_vexpress
|-- mbedtee_vexpress_ca15_defconfig
|-- mbedtee_vexpress_ca17x4_ca7x4_defconfig
|-- mbedtee_vexpress_ca510x4_ca710x4_defconfig
|-- mbedtee_vexpress_ca53_defconfig
|-- mbedtee_vexpress_ca5_defconfig
|-- mbedtee_vexpress_ca65_defconfig
|-- mbedtee_vexpress_ca73x4_ca53x4_defconfig
`-- mbedtee_vexpress_ca78_defconfig
```

## Prepare the FastModel

1. Before setting up the LicenseManager and FastModel SystemCanvas, please get a Fast Model Library license from support@arm.com, then generate your **license.dat** from below website.

   https://developer.arm.com/support/licensing/generate

2. Download the License Management tool - BX002-PT-00007-r11p17-02rel0.tar.gz.

   https://developer.arm.com/Tools%20and%20Software/License%20Management#Downloads

3. Download "Fast Models 11.23 for Linux x86" from the below ARM website:

   https://developer.arm.com/downloads/view/FM000A?sortBy=availableBy&revision=r11p23-09rel0

4. Setup and stop/start the license manager (assume your license.dat is in **~/** folder):

   ```
   tar xvf BX002-PT-00007-r11p17-02rel0.tar.gz
   ./BX002-PT-00007-r11p17-02rel0/lmutil lmdown -c ~/license.dat
   ./BX002-PT-00007-r11p17-02rel0/lmgrd -c ~/license.dat -l
   ```

   Make sure the Ubuntu MAC and the name of the account currently logged on are consistent with the MAC/Name used for generating license.dat.

   When successful, you will see the log: **(armlmd) DPLT: waiting for logger to connect**

5. Setup the "Fast Models 11.23 for Linux x86"

   ```
   tar xvf FastModels_11-23-009_Linux64.tgz
   ./FastModels_11-23-009_Linux64/setup.bin
   ```

   Specify the installation directory and the location of the license.dat, then click Next until finished.

   <img src="media-quickstart/sshot-fastmodel.png" style="zoom:80%"/>

6. Run the FastModel SystemCanvas (Setting the environment path and run the **sgcanvas**)

   ```
   . /home/kapa/ARM/FastModelsTools_11.23/source_all.sh
   sgcanvas
   ```

7. Build the FastModel targets (e.g. for AArch64 Cortex-A78)

   - Load project: Click the System Canvas "**File**" -> "**Load Project**" -> Select the **ARM/FastModelsPortfolio_11.23/examples/LISA/FVP_Base/Build_Cortex-A78/FVP_Base_Cortex-A78.sgproj**

   - Select Active Project Configuration -> **Linux-Release-GCC-10.3**

   - Click the **Build**, waiting for 3 ~ 5 minutes for building the target model libraries, check the Log window for success or failure information,

     "Model Build process completed successfully." means for a successful building.

     ![sshot-activeprj](media-quickstart/sshot-activeprj.png)

   - Other targets can be built in the similar way.

## Run the targets @ FastModel

> [!IMPORTANT]
>
> Switch to the <u>**buildroot**</u> directory (**mbedtee-build/buildroot**) to do the config and make.
>
> "make clean" is required before switching to another target.

### AArch64 (CA78 Series)

- Config/Make: make clean && make mbedtee_vexpress_ca78_defconfig && make

  Support targets:

  ```
  FVP_Base_Cortex_A55x4, FVP_Base_Cortex_A75x4, FVP_Base_Cortex_A76x4, FVP_Base_Cortex_A77x4
  FVP_Base_Cortex_A78x4, FVP_Base_Cortex_X1x4, FVP_Base_Cortex_A510x4, FVP_Base_Cortex_A710x4
  FVP_Base_Cortex_X2x4, FVP_Base_Neoverse_N1x4, FVP_Base_Neoverse_V1x4, FVP_Base_Neoverse_N2x4
  ```

- System Canvas - Load project: Click the "**File**" -> "**Load Project**" -> Select the **ARM/FastModelsPortfolio_11.23/examples/LISA/FVP_Base/Build_Cortex-A78/FVP_Base_Cortex-A78.sgproj**

- System Canvas - Select Active Project Configuration -> **Linux-Release-GCC-10.3** and then click the **Build** button

- System Canvas - Click the **Run** button -> Select the **ISIM system** -> Input below command to run the target -> Click **OK**

  ```
  "%ISIM%" --data /home/kapa/mbedtee-build/buildroot/output/images/mbedtee.bin@0x80000000 --data /home/kapa/mbedtee-build/buildroot/output/images/linux.dtb@0x85f00000 --data /home/kapa/mbedtee-build/buildroot/output/images/Image@0x86000000 --start FVP_Base_Cortex_A78.cluster0.cpu0=0x80000000 --start FVP_Base_Cortex_A78.cluster0.cpu1=0x80000000 --start FVP_Base_Cortex_A78.cluster0.cpu2=0x80000000 --start FVP_Base_Cortex_A78.cluster0.cpu3=0x80000000 --param bp.secure_memory=false -C bp.virtio_rng.enabled=1 -C bp.virtioblockdevice.image_path=/home/kapa/mbedtee-build/buildroot/output/images/data.img -S --run -C pctl.startup=0.0.*.0 -C bp.vis.rate_limit-enable=false
  ```

- Command window of Run:

  ![](media-quickstart/sshot-isim.png)

- xterm will be launched for LinuxREE (FVP terminal_0) and MbedTEE (FVP terminal_1) :

  ![](media-quickstart/sshot-fvpxterm.png)

### AArch64 (CA53 Series)

- Config/Make: make clean && make mbedtee_vexpress_ca53_defconfig && make

  Support targets:

  ```
  FVP_Base_Cortex_A53x4, FVP_Base_Cortex_A35x4, FVP_Base_Cortex_A57x4, FVP_Base_Cortex_A72x4, FVP_Base_Cortex_A73x4
  ```

- System Canvas - Load project: Click the "**File**" -> "**Load Project**" -> Select the

  **ARM/FastModelsPortfolio_11.23/examples/LISA/FVP_Base/Build_Cortex-A53x4/FVP_Base_Cortex-A53x4.sgproj**

- System Canvas - Select Active Project Configuration -> **Linux-Release-GCC-10.3** and then click the **Build** button

- System Canvas - Click the **Run** button -> Select the **ISIM system** -> Input below command to run the target -> Click **OK**

  ```
  "%ISIM%" --data /home/kapa/mbedtee-build/buildroot/output/images/mbedtee.bin@0x80000000 --data /home/kapa/mbedtee-build/buildroot/output/images/linux.dtb@0x85f00000 --data /home/kapa/mbedtee-build/buildroot/output/images/Image@0x86000000 --start FVP_Base_Cortex_A53x4.cluster0.cpu0=0x80000000 --start FVP_Base_Cortex_A53x4.cluster0.cpu1=0x80000000 --start FVP_Base_Cortex_A53x4.cluster0.cpu2=0x80000000 --start FVP_Base_Cortex_A53x4.cluster0.cpu3=0x80000000 --param bp.secure_memory=false -S --run -C pctl.startup=0.0.0.* -C bp.vis.rate_limit-enable=false
  ```

### AArch64 (big.LITTLE)

- Config/Make: make clean && make mbedtee_vexpress_ca73x4_ca53x4_defconfig && make

  Support targets:

  ```
  FVP_Base_Cortex_A73x4_A53x4, FVP_Base_Cortex_A72x4_A53x4, FVP_Base_Cortex_A57x4_A53x4
  FVP_Base_Cortex_A72x4_A35x4, FVP_Base_Cortex_A57x4_A35x4
  ```

- System Canvas - Load project: Click the "**File**" -> "**Load Project**" -> Select the

  **ARM/FastModelsPortfolio_11.23/examples/LISA/FVP_Base/Build_Cortex-A73x4-A53x4/FVP_Base_Cortex-A73x4-A53x4.sgproj**

- System Canvas - Select Active Project Configuration -> **Linux-Release-GCC-10.3** and then click the **Build** button

- System Canvas - Click the **Run** button -> Select the **ISIM system** -> Input below command to run the target -> Click **OK**

  ```
  "%ISIM%" --data /home/kapa/mbedtee-build/buildroot/output/images/mbedtee.bin@0x80000000 --data /home/kapa/mbedtee-build/buildroot/output/images/linux.dtb@0x85f00000 --data /home/kapa/mbedtee-build/buildroot/output/images/Image@0x86000000 --start FVP_Base_Cortex_A73x4_A53x4.cluster0.cpu0=0x80000000 --start FVP_Base_Cortex_A73x4_A53x4.cluster0.cpu1=0x80000000 --start FVP_Base_Cortex_A73x4_A53x4.cluster0.cpu2=0x80000000 --start FVP_Base_Cortex_A73x4_A53x4.cluster0.cpu3=0x80000000 --start FVP_Base_Cortex_A73x4_A53x4.cluster1.cpu0=0x80000000 --start FVP_Base_Cortex_A73x4_A53x4.cluster1.cpu1=0x80000000 --start FVP_Base_Cortex_A73x4_A53x4.cluster1.cpu2=0x80000000 --start FVP_Base_Cortex_A73x4_A53x4.cluster1.cpu3=0x80000000 --param bp.secure_memory=false -S --run -C pctl.startup=0.0.*.* -C bp.vis.rate_limit-enable=false
  ```

### AArch64 (big.LITTLE with DynamIQ)

- Config/Make: make clean && make mbedtee_vexpress_ca510x4_ca710x4_defconfig && make

  Support targets:

  ```
  FVP_Base_Cortex_A510x4_A710x4, FVP_Base_Cortex_A55x4_A75x4, FVP_Base_Cortex_A55x4_A78x4
  ```

- System Canvas - Load project: Click the "**File**" -> "**Load Project**" -> Select the

  **ARM/FastModelsPortfolio_11.23/examples/LISA/FVP_Base/Build_Cortex-A510x4+Cortex-A710x4/FVP_Base_Cortex-A510x4+Cortex-A710x4.sgproj**

- System Canvas - Select Active Project Configuration -> **Linux-Release-GCC-10.3** and then click the **Build** button

- System Canvas - Click the **Run** button -> Select the **ISIM system** -> Input below command to run the target -> Click **OK**

  ```
  "%ISIM%" --data /home/kapa/mbedtee-build/buildroot/output/images/mbedtee.bin@0x80000000 --data /home/kapa/mbedtee-build/buildroot/output/images/linux.dtb@0x85f00000 --data /home/kapa/mbedtee-build/buildroot/output/images/Image@0x86000000 -C pctl.startup=0.0.*.* --start FVP_Base_Cortex_A510x4_Cortex_A710x4.cluster0.subcluster0.cpu0=0x80000000 --start FVP_Base_Cortex_A510x4_Cortex_A710x4.cluster0.subcluster0.cpu1=0x80000000 --start FVP_Base_Cortex_A510x4_Cortex_A710x4.cluster0.subcluster0.cpu2=0x80000000 --start FVP_Base_Cortex_A510x4_Cortex_A710x4.cluster0.subcluster0.cpu3=0x80000000 --start FVP_Base_Cortex_A510x4_Cortex_A710x4.cluster0.subcluster1.cpu0=0x80000000 --start FVP_Base_Cortex_A510x4_Cortex_A710x4.cluster0.subcluster1.cpu1=0x80000000 --start FVP_Base_Cortex_A510x4_Cortex_A710x4.cluster0.subcluster1.cpu2=0x80000000 --start FVP_Base_Cortex_A510x4_Cortex_A710x4.cluster0.subcluster1.cpu3=0x80000000 --param bp.secure_memory=false -S --run -C bp.vis.rate_limit-enable=false
  ```

### AArch64 (SMT)

- Config/Make: make clean && make mbedtee_vexpress_ca65_defconfig && make

  Support targets:  (**Simultaneous Multithreading**: Each core has 2 threads, configured to 8 cores, total 8x2=16 threads)

  ```
  FVP_Base_Cortex_A65, FVP_Base_Cortex_A65AE, FVP_Base_Neoverse_E1
  ```

- System Canvas - Load project: Click the "**File**" -> "**Load Project**" -> Select the

  **ARM/FastModelsPortfolio_11.23/examples/LISA/FVP_Base/Build_Cortex-A65/FVP_Base_Cortex-A65.sgproj**

- System Canvas - Select Active Project Configuration -> **Linux-Release-GCC-10.3** and then click the **Build** button

- System Canvas - Click the **Run** button -> Select the **ISIM system** -> Input below command to run the target -> Click **OK**

  ```
  "%ISIM%" --data /home/kapa/mbedtee-build/buildroot/output/images/mbedtee.bin@0x80200000 --data /home/kapa/mbedtee-build/buildroot/output/images/linux.dtb@0x85f00000 --data /home/kapa/mbedtee-build/buildroot/output/images/Image@0x86000000 --start FVP_Base_Cortex_A65.cluster0.cpu0.thread0=0x80200000 --start FVP_Base_Cortex_A65.cluster0.cpu0.thread1=0x80200000 --start FVP_Base_Cortex_A65.cluster0.cpu1.thread0=0x80200000 --start FVP_Base_Cortex_A65.cluster0.cpu1.thread1=0x80200000 --start FVP_Base_Cortex_A65.cluster0.cpu2.thread0=0x80200000 --start FVP_Base_Cortex_A65.cluster0.cpu2.thread1=0x80200000 --start FVP_Base_Cortex_A65.cluster0.cpu3.thread0=0x80200000 --start FVP_Base_Cortex_A65.cluster0.cpu3.thread1=0x80200000 --start FVP_Base_Cortex_A65.cluster0.cpu4.thread0=0x80200000 --start FVP_Base_Cortex_A65.cluster0.cpu4.thread1=0x80200000 --start FVP_Base_Cortex_A65.cluster0.cpu5.thread0=0x80200000 --start FVP_Base_Cortex_A65.cluster0.cpu5.thread1=0x80200000 --start FVP_Base_Cortex_A65.cluster0.cpu6.thread0=0x80200000 --start FVP_Base_Cortex_A65.cluster0.cpu6.thread1=0x80200000 --start FVP_Base_Cortex_A65.cluster0.cpu7.thread0=0x80200000 --start FVP_Base_Cortex_A65.cluster0.cpu7.thread1=0x80200000 --param bp.secure_memory=false -S --run -C pctl.startup=0.0.*.* -C bp.vis.rate_limit-enable=false
  ```

### AArch32 (CA15 Series)

- Config/Make: make clean && make mbedtee_vexpress_ca15_defconfig && make

  Support targets:

  ```
  FVP_VE_Cortex_A15x4, FVP_VE_Cortex_A7x4, FVP_VE_Cortex_A17x4
  ```

- System Canvas - Load project: Click the "**File**" -> "**Load Project**" -> Select the

  **ARM/FastModelsPortfolio_11.23/examples/LISA/FVP_VE/Build_Cortex-A15x4/FVP_VE_Cortex-A15x4.sgproj**

- System Canvas - Select Active Project Configuration -> **Linux-Release-GCC-10.3** and then click the **Build** button

- System Canvas - Click the **Run** button -> Select the **ISIM system** -> Input below command to run the target -> Click **OK**

  ```
  "%ISIM%" --data /home/kapa/mbedtee-build/buildroot/output/images/mbedtee.bin@0x80100000 --data /home/kapa/mbedtee-build/buildroot/output/images/linux.dtb@0x85F00000 --data /home/kapa/mbedtee-build/buildroot/output/images/Image@0x86008000 --start FVP_VE_Cortex_A15x4.cluster.cpu0=0x80100000 --start FVP_VE_Cortex_A15x4.cluster.cpu1=0x80100000 --start FVP_VE_Cortex_A15x4.cluster.cpu2=0x80100000 --start FVP_VE_Cortex_A15x4.cluster.cpu3=0x80100000 -C motherboard.virtioblockdevice.image_path=/home/kapa/mbedtee-build/buildroot/output/images/data.img --param motherboard.vis.rate_limit-enable=false
  ```

### AArch32 (CA9 Series)

- Config/Make: make clean && make mbedtee_vexpress_ca5_defconfig && make

  Support targets:

  ```
  FVP_VE_Cortex_A5x4, FVP_VE_Cortex_A9x4
  ```

- System Canvas - Load project: Click the "**File**" -> "**Load Project**" -> Select the

  **ARM/FastModelsPortfolio_11.23/examples/LISA/FVP_VE/Build_Cortex-A9x4/FVP_VE_Cortex-A9x4.sgproj**

- System Canvas - Select Active Project Configuration -> **Linux-Release-GCC-10.3** and then click the **Build** button

- System Canvas - Click the **Run** button -> Select the **ISIM system** -> Input below command to run the target -> Click **OK**

  ```
  "%ISIM%" --data /home/kapa/mbedtee-build/buildroot/output/images/mbedtee.bin@0x80000000 --data /home/kapa/mbedtee-build/buildroot/output/images/linux.dtb@0x85F00000 --data /home/kapa/mbedtee-build/buildroot/output/images/Image@0x86008000 --start FVP_VE_Cortex_A9x4.cluster.cpu0=0x80000000 --start FVP_VE_Cortex_A9x4.cluster.cpu1=0x80000000 --start FVP_VE_Cortex_A9x4.cluster.cpu2=0x80000000 --start FVP_VE_Cortex_A9x4.cluster.cpu3=0x80000000 --param motherboard.vis.rate_limit-enable=false
  ```

### AArch32 (big.LITTLE)

- Config/Make: make clean && make mbedtee_vexpress_ca17x4_ca7x4_defconfig && make

  Support targets:

  ```
  FVP_VE_Cortex_A17x4_A7x4, FVP_VE_Cortex_A15x4_A7x4
  ```

- System Canvas - Load project: Click the "**File**" -> "**Load Project**" -> Select the

  **ARM/FastModelsPortfolio_11.23/examples/LISA/FVP_VE/Build_Cortex-A17x4-A7x4/FVP_VE_Cortex-A17x4-A7x4.sgproj**

- System Canvas - Select Active Project Configuration -> **Linux-Release-GCC-10.3** and then click the **Build** button

- System Canvas - Click the **Run** button -> Select the **ISIM system** -> Input below command to run the target -> Click **OK**

  ```
  "%ISIM%" --data /home/kapa/mbedtee-build/buildroot/output/images/mbedtee.bin@0x80000000 --data /home/kapa/mbedtee-build/buildroot/output/images/linux.dtb@0x85f00000 --data /home/kapa/mbedtee-build/buildroot/output/images/Image@0x86008000 -C FVP_VE_Cortex_A17x4_A7x4.coretile.dualclustersystemconfigurationblock.CFG_ACTIVECLUSTER=3 --param motherboard.vis.rate_limit-enable=false --start FVP_VE_Cortex_A17x4_A7x4.coretile.cluster0.cpu0=0x80000000 --start FVP_VE_Cortex_A17x4_A7x4.coretile.cluster0.cpu1=0x80000000 --start FVP_VE_Cortex_A17x4_A7x4.coretile.cluster0.cpu2=0x80000000 --start FVP_VE_Cortex_A17x4_A7x4.coretile.cluster0.cpu3=0x80000000 --start FVP_VE_Cortex_A17x4_A7x4.coretile.cluster1.cpu0=0x80000000 --start FVP_VE_Cortex_A17x4_A7x4.coretile.cluster1.cpu1=0x80000000 --start FVP_VE_Cortex_A17x4_A7x4.coretile.cluster1.cpu2=0x80000000 --start FVP_VE_Cortex_A17x4_A7x4.coretile.cluster1.cpu3=0x80000000 -S --run
  ```

<div STYLE="page-break-after: always;"></div>

# Post-Build Validation

After launching MbedTEE on any platform, the following tests **must** all pass before the build can be considered correct. Never declare a build successful based solely on the presence of the boot log -- always close the loop with the tests below.

## Step 1 -- MbedTEE Crypto Self-Tests (all platforms)

Run from the **MbedTEE console** (telnet port 5556 / 6556 / 7556, or stdio for TEE-only platforms):

```
mbedtest -c
```

`mbedtest -c` needs `CONFIG_MBEDTEST_CRYPTO=y`; the default defconfigs
leave it off to keep `mbedtest.elf` small. Enable it before building
the image used for the crypto self-tests.

**Pass criterion**: Output ends with `Results: N passed, 0 failed`. Any failure indicates a crypto library or build issue and must be resolved before proceeding.

## Step 2 -- MbedTEE Full Kernel Tests (all platforms)

Run from the **MbedTEE console**:

```
mbedtest --test &
```

**Pass criterion**: No `oops` message and no `TEST FAIL` line anywhere in the output. Wait for the command to finish before declaring pass. For stress testing, multiple instances can be launched concurrently:

```
mbedtest --test &
mbedtest --test &
```

## Step 3 -- GlobalPlatform Compliance Test (REE+TEE platforms only)

Applicable to platforms that run Linux (REE) alongside MbedTEE -- e.g. AArch32, AArch64, and RISCV REE+TEE configurations. Run from the **LinuxREE console** (telnet port 5555 / 6555, or the REE serial):

```
mbedtee-gp-client -r 1
```

`-r 1` runs only one complete round of all GlobalPlatform test cases. **Pass criterion**: All cases complete with no failure message and no crash.

> [!NOTE]
>
> Steps 1 and 2 are **mandatory for every platform** without exception. Step 3 is mandatory for any platform that includes a Linux REE component. A platform is only considered validated when all applicable steps pass.

<div STYLE="page-break-after: always;"></div>

# GlobalPlatform

MbedTEE GlobalPlatform TestSuite is ported from **TEE_Initial_Configuration-Test_Suite_v2_0_0_2-2017_06_09.7z**, and it is placed in two git repositories, one is for REE client, another one is for TEE TTAs:

```
https://github.com/mbedtee/mbedtee-globalplatform-client.git
https://github.com/mbedtee/mbedtee-globalplatform-ta.git
```

If you are a member of GlobalPlatform or you have purchased the TEE_Initial_Configuration-Test_Suite, you can email the author to request access to these two git repositories.

The GlobalPlatform TestSuite can be enabled through buildroot menuconfig, buildroot clones them from the above repositories and then builds them:

**make menuconfig** -> Enter the "**TEE**" menu -> Select the "**mbedtee GlobalPlatform client**" and "**mbedtee GlobalPlatform TA**" -> **make all**

![](media-quickstart/sshot-enable-gptest.png)

After successfully building the GlobalPlatform TestSuite, you can run the test via **mbedtee-gp-client** application at LinuxREE terminal:

```
# mbedtee-gp-client -h
VERSION: 1.0
mbedtee-gp-client [-h|-s case|-r n] -e

h: help.
e: errexit on any test case failure
r: repeat times of test rounds, default -1.
s: specified the test case
   if no specified case, all[2354] cases will be tested

   d3-26-21  d3-fe-f9  d3-de-ad  d3-28-c9  d3-87-46  29-ff-45  29-85-65  29-a6-7a
   29-7a-e2  29-8e-75  29-ab-17  29-13-74  29-4c-5c  29-0c-d9  29-d1-8f  29-60-85
   ......
```

![](media-quickstart/sshot-gptest.png)

<div STYLE="page-break-after: always;"></div>

# Adding TA

In general, you can add your own trusted applications by referencing the **mbedtee-helloworld-ta** and **mbedtee-helloworld-client**.

- Top level Makefile @ buildroot - mbedtee-helloworld-ta.mk:

  - specifies the cross-toolchain and architecture-specific compile options

  - encrypts and signs the compiled TA ELF object

    ```
    kapa@ubuntu24:~/mbedtee-build/buildroot$ tree tee/mbedtee/mbedtee-ta/mbedtee-helloworld-ta/
    tee/mbedtee/mbedtee-ta/mbedtee-helloworld-ta/
    |-- Config.in
    `-- mbedtee-helloworld-ta.mk
    ```

- Lower level source code @ TA source tree:

  - provide the TA source and configuration

  - compile the TA ELF object

  - Protocol V2: the TA ELF is encrypted and signed using the **mbedtee-crypto** tool with selectable algorithms:

    - **Signature algorithms** (RSA-PSS, ECDSA, Ed25519, ML-DSA):

      - `rsa2048-pss-sha256`, `rsa3072-pss-sha256`, `rsa3072-pss-sha384`,
        `rsa4096-pss-sha256`, `rsa4096-pss-sha384`, `rsa4096-pss-sha512`
      - `ecdsa-p256-sha256`, `ecdsa-p384-sha384`, `ecdsa-p521-sha512`
      - `ecdsa-bp256-sha256`, `ecdsa-bp384-sha384`, `ecdsa-bp512-sha512` (Brainpool curves)
      - `ed25519`
      - `mldsa44`, `mldsa65`, `mldsa87` (ML-DSA, FIPS 204)

    - **Encryption algorithms** (AEAD):

      - `aes-256-gcm`, `sm4-gcm`, `chacha20-poly1305`

    - **Key agreement** (certificate body key wrapping):

      - ECDH P-256 + ML-KEM-1024 mixed through HKDF-SHA256

  - The signing/encryption flow (`auth_ta` uses **verify-then-decrypt**):

    1. Verify the TA object's signature using the public key embedded in the certificate
    2. AEAD decrypt the TA body (authenticated decryption with integrity check via GCM/Poly1305 tag)
    3. Install the decrypted TA ELF and set its configuration

  - Two output files are generated by `mbedtee-crypto`:

    - `.certi` - certificate containing public key, encrypted symmetric key, TA config, and its own signature
    - `.o` - TA object: `ta_obj_header` + AEAD-encrypted ELF body + signature over (header || encrypted body)

    ```
    kapa@ubuntu24:~/mbedtee-build/buildroot$ tree dl/mbedtee-helloworld-ta/git
    dl/mbedtee-helloworld-ta/git
    |-- LICENSE
    |-- Makefile
    |-- mbedtee-helloworld-ta.c
    |-- mbedtee-helloworld-ta.config
    `-- README.md
    
    `-- signed
      |-- mbedtee-helloworld-ta.certi
      `-- mbedtee-helloworld-ta.o
    ```

- TA configuration @ mbedtee-helloworld-ta.config:

  - provide the basic TA information, e.g. Name/UUID/ELF-Path etc.

    ```
    name = "mbedtee-helloworld-ta";
    uuid = "6d809454-ccb2-4ed9-b7cf-92447354b367";
    path = "/user/mbedtee-helloworld-ta.o";
    version = "1.0.0";
    stack_size = "8192";
    mem_quota = "1048576";
    single_instance = "1";
    multi_session = "1";
    dev_access = "/dev/uart0, /dev/uart1, /dev/urandom, /dev/globalplatform";
    description = "Hello World";
    ```

  > [!IMPORTANT]
  >
  > The MbedTEE ELF loader needs the **.symtab and .strtab** sections to locate the GlobalPlatform specified TA entries, such as (*TA_CreateEntryPoint/TA_DestroyEntryPoint/TA_OpenSessionEntryPoint/TA_CloseSessionEntryPoint/TA_InvokeCommandEntryPoint*), so please DO NOT strip these two sections in the compiled TA ELF object, usually you can refer to the method in Makefile@mbedtee-helloworld-ta:
  >
  > **${STRIP} -d -R .comment ${APP}**  ## this strip option removes the unnecessary sections and keeps the **.symtab and .strtab** sections.

<div STYLE="page-break-after: always;"></div>

# Debugging

## Backtrace

- Enable the user space and kernel space backtrace through **`make mbedtee-os-menuconfig`**

- Example of a fault from user space:

  ```
  [INF 0081|0058@CPU02]backtrace                      (0138):
  #1        <00000049f8f23f38>                        (shm_open + 0xbc)
  #2        <00000049f8d40890>                        (shmfs_mmap1.isra.0 + 0x84)
  #3        <00000049f8d4250c>                        (fs_test_entry + 0x68)
  #4        <00000049f8d42a9c>                        (t2_routine + 0xc4)
  #5        <00000049f8f24f2c>                        (pthread_entry + 0x2c)
  ```

- Example of a fault from kernel space:

  ```
  auth_ta@0053|0027 backtrace - kernel
  #0        <ffffffc000024520>                        (fat_rename + 0x150)
  #1        <ffffffc000021744>                        (sys_rename + 0x7c)
  #2        <ffffffc000006964>                        (do_syscall_rename + 0x50)
  #3        <ffffffc00004b764>                        (syscall_handler + 0x94)
  #4        <ffffffc00003441c>                        (synchronous_el0 + 0x1c)
  [INF 0053|0027@CPU02]backtrace - user               (0138):
  #1        <00000044150b18dc>                        (__syscall + 0x8)
  #2        <00000044150afb5c>                        (_rename_r + 0x1c)
  #3        <0000004414ecbae8>                        (fstest + 0x6c8)
  #4        <0000004414ecf508>                        (fs_test_entry + 0x64)
  #5        <0000004414ecfa9c>                        (t2_routine + 0xc4)
  #6        <00000044150b1f24>                        (pthread_entry + 0x2c)
  ```

## Oops

Kernel exception handler is able to provide the exception information and dump the registers:

```
[ERR-0053|0027@CPU02]__oops                         (0169): address: 0xffffffffffffffff
[ERR-0053|0027@CPU02]__oops                         (0170): sp 0xffffffbfc024f930
[ERR-0053|0027@CPU02]__oops                         (0171): spsr 0x60000304
[ERR-0053|0027@CPU02]__oops                         (0172): exception class: 0x25
[ERR-0053|0027@CPU02]__oops                         (0173): exception iss: 0x45
[ERR-0053|0027@CPU02]__oops                         (0174): encoding: DABT (current EL)
[ERR-0053|0027@CPU02]__oops                         (0178): oops@auth_ta@0053|0027 asid 3 usp(0x2000@0x4414e8f000)
[ERR-0053|0027@CPU02]__oops                         (0187): pc 0xffffffc000024520 (fat_rename + 150)
[ERR-0053|0027@CPU02]__oops                         (0190): lr 0xffffffc00002451c (fat_rename + 14c)

x[00~03] ffffffffffffffff 0000000000000000 0000000000000001 0000000000000000
x[04~07] ffffffbfc024fbc8 0000000000000004 4f481f40533d2c3b 7f7f7f7f7f7f7f7f
x[08~11] 0101010101010101 000000000000002f 000000000000002f 0000000000000000
x[12~15] 00030000401b7000 0000004414e90a88 0000000000000300 ffffffbfc024e000
x[16~19] 0000004415164620 00000044150b18d4 0000000000000000 00000000fffffff0
x[20~23] ffffffbfc0094a08 ffffffc000276215 ffffffbfc0094970 ffffffc0000243d0
x[24~27] ffffffc0000523ba 0000004414e90bc8 0000004414e90dc8 0000000000001092
x[28~29] 000000000000000a ffffffbfc024fbd0
```

## Shell

MbedTEE provides a simple shell which can provide some basic commands to query the system information:

- ps/ls/mem/rm/kill/irq/date/mount etc.

  ![sshot-ps](media-quickstart/sshot-ps.png)

  ```
  # mem
  Buddy  Pools: 000009, Free 0x00001480 SingleAllocMax: 0x400
  Bitmap Pools: 000008, Free 0x00003c60 SingleAllocMax: 0xfc0
  
  page pool 0 info: size 0x10000000
  page phys: 0x40000000, va: 0xffffffbfc0000000
  page cnt: 65050/65536 (singleAllocMax: 32768)
  
  page pool 1 info: size 0x5572000
  page phys: 0x8028e000, va: 0xffffffc00028e000
  page cnt: 21836/21874 (singleAllocMax: 16384)
  
  kvma info: size 2000000000, va: 0xffffff9f80000000
  l 0 Start 0xffffff9f80000000 Size 80000, Free 3d000, MaxOrder 17
  l 1 Start 0xffffff9f80000000 Size 4000000, Free 3c80000, MaxOrder 25
  l 2 Start 0xffffff9f80000000 Size 200000000, Free 1fc000000, MaxOrder 32
  l 3 Start 0xffffff9f80000000 Size 2000000000, Free 1e00000000, MaxOrder 36
  ```

  ```
  # irq
  irq     hwirq   parent  childs  enabled affinity  total-cnt   percpu-cnt         controller
  1       9       root    1       1       f         1513316     CPU00: 476313      riscv,aclint
                                                                CPU01: 340541
                                                                CPU02: 351905
                                                                CPU03: 344557
  
  2       5       root    0       1       f         321849      CPU00: 77923       riscv,aclint
                                                                CPU01: 82682
                                                                CPU02: 78224
                                                                CPU03: 83020
  
  3       1       root    0       1       f         1696388     CPU00: 494845      riscv,imsic
                                                                CPU01: 401427
                                                                CPU02: 404184
                                                                CPU03: 395932
  
  6       12      7       0       1       3         0           CPU00: 0           riscv,aplic
                                                                CPU01: 0
                                                                CPU02: 0
                                                                CPU03: 0
  
  7       29      1       1       1       3         204         CPU00: 128         riscv,imsic
                                                                CPU01: 60
                                                                CPU02: 12
                                                                CPU03: 4
  
  IPI:   1759276     RPC_CALLEE: 279686      RPC_CALLER: 356419
  CPU00: 247037      CPU00:      269297      CPU00:      285497
  CPU01: 502732      CPU01:      3452        CPU01:      24715
  CPU02: 506899      CPU02:      3721        CPU02:      23772
  CPU03: 502608      CPU03:      3216        CPU03:      22435
  ```

- Storages: `mount` and `umount` for the volumes, `sync` to flush every
  mounted file system and raw storage window, `mtd`, `dd` and `flash_erase`
  for the flash under them. These are bring-up tools:
  `/dev/<name>` is the medium as it stands, written behind the file system's
  back.

  ```
  # mount
  fat12     /       rw  001f8e00 00070600 0xffffffc000072000
  devfs     /dev    rw  -        -        -
  dbgfs     /debug  rw  -        -        -
  shm       /shm    rw  -        -        -
  fat16     /cblk0  rw  00f38800 00f2e800 -
  
  # umount /cblk0                    the virtio-blk disk (blk0 without
  # mount fatfs /dev/cblk0 /cblk0    the encrypted wrapper) by hand
  ```

  A mount makes the point when it is missing and removes it again on
  `umount`; a directory made by hand is left where it is.

  A flash gets a node per chip and per partition:

  ```
  # mtd
  Name               Size  Erase Write Mode Fstype   Device
  spi-nor0      65536 KiB   4096     1 rw   -        -
  boot           8192 KiB   4096     1 ro   -        spi-nor0@0x0
  data           8192 KiB   4096     1 rw   littlefs spi-nor0@0x800000
  tstore         8192 KiB   4096     1 rw   littlefs spi-nor0@0x1000000
  
  # dd if=/dev/tstore of=/dump bs=4096 count=1
  # flash_erase /dev/data
  # flash_erase /dev/spi-nor0   the whole chip, every partition with it
  ```

  `flash_erase <dev> [<offset> [<length>]]` counts bytes, and both numbers have
  to sit on an erase block (the node answers its block size, so a wrong one is
  refused with the number to use). Writing a region that was not erased first
  only clears bits: a NOR cell goes from 1 to 0, never back. A partition marked
  `read-only` answers `is read only`: an erase asks for a node opened for
  writing, and that open is refused. The chip node is not stopped by a
  partition's `read-only` flag: the flag belongs to the partition, and erasing
  the whole chip is an explicit act.

## Misc

- ASLR is enabled by default; it is better to disable it through **[menuconfig](#menuconfig)** if you are debugging issues related to memory faults.
- The default trace level of kernel is TRACE_LEVEL_INFO, you can change the CONFIG_TRACE_LEVEL through **[menuconfig](#menuconfig)**.
- The default trace level of user is TRACE_LEVEL_ERROR, you can change it in **utrace.h**.
- The default layout of address spaces is defined in the architecture-specific **map.h** (e.g. `arch/arm/aarch64/include/map.h`), you can check and change them if needed.