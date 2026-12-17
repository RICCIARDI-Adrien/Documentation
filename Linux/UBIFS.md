## Création d'un volume

* Enable the mtdram support in the kernel (the configuration symbol is `MTD_MTDRAM`).
* Enable the mkfs.ubifs support in Buildroot (the configuration symbol is `BR2_PACKAGE_MTD_MKFSUBIFS`). You may have to remove the already existing package build from the Buildroot build directory (output/build/mtd-2.1.1) to make sure mkfs.ubifs is compiled.
* On the board, run the following commands to create an UBIFS partition :

```
# Create a virtual flash memory with big enough erase blocks to allow UBIFS to run
modprobe mtdram total_size=65536 erase_size=64 writebuf_size=4096

# Determine the device name :
root@buildroot:~# mtdinfo -a
...
mtd11
Name:                           mtdram test device
Type:                           ram
Eraseblock size:                65536 bytes, 64.0 KiB
Amount of eraseblocks:          1024 (67108864 bytes, 64.0 MiB)
Minimum input/output unit size: 1 byte
Sub-page size:                  1 byte
Character device major/minor:   90:20
Bad blocks are allowed:         false
Device is writable:             true

# Initialize the flash partition with UBI metadata
ubiformat /dev/mtd11 -y

# Tell UBI subsystem to consider the first flash partition as an UBI device (this creates the /dev/ubi0 node)
ubiattach -p /dev/mtd11

# Create an UBI volume named "stress-ng" of the maximum available size
ubimkvol /dev/ubi0 -N stress-ng --maxavsize

# Create an empty UBIFS filesystem image that fits in the virtual flash memory (use ubinfo -d 0 --all to find all needed parameters, like LEBs size and amount)
mkdir -p /tmp/test
mkfs.ubifs -r /tmp/test -m 1 -e 65408 -c 1020 -o /tmp/test.ubifs

# Burn the UBIFS image to the UBI volume
ubiupdatevol /dev/ubi0_0 /tmp/test.ubifs

# It is now possible to mount the UBIFS partition
mount -t ubifs ubi0_0 /mnt
```
