4.9 kernel with tinydrm support
-------------------------------

The official Raspberry Pi kernel has support for tinydrm now: [PR2119](https://github.com/raspberrypi/linux/pull/2119)

Device Tree overlays for rpi-display and pitft28 using the mi0283qt driver can be found here: https://github.com/notro/tinydrm/tree/master/rpi-overlays

Here's compiled versions from my previous 4.9 build: https://github.com/notro/rpi-firmware/tree/tinydrm49/overlays


Development
-----------

~I've built a kernel for those who want to try the out-of-tree drivers.
This should preferrably been a 4.11 kernel, but it's rc2, so in the meantime I've patched up the rpi-4.10.y kernel.
It contains the kernel headers making it possible to build drivers out of the box.~

09.10.2017  
I'm unable to keep providing such a kernel, too much on my plate. I have rebased the repo on Linux 4.14 so this development kernel doesn't work except if you checkout the last working commit that I have tagged with [4.11](https://github.com/notro/tinydrm/tree/4.11).

Install with:
```
$ sudo REPO_URI=https://github.com/notro/rpi-firmware BRANCH=tinydrm rpi-update
$ sudo reboot

```

Clone [tinydrm repo](https://github.com/notro/tinydrm):

```
$ git clone https://github.com/notro/tinydrm
$ cd tinydrm/
$ make
$ sudo make install

# even though depmod is run by the previous command, for some reason this is necessary
$ sudo depmod

```

Example showing how to build and install one of the overlays:

```
$ sudo dtc -@ -I dts -O dtb -o /boot/overlays/mz61581.dtbo rpi-overlays/mz61581-overlay.dts

```

Build the quick and dirty converted fbtft drivers:

```
$ cd tinydrm/fbtft
$ make
$ sudo make install && sudo depmod

```

Note: If using the out-of-tree converted fbtft drivers, remember to disable or delete the staging drivers:

```
# quick and dirty disable, if you don't need the staging version for testing/comparison
$ sudo rm -r /lib/modules/$(uname -r)/kernel/drivers/staging/fbtft
$ sudo depmod

```


Plymouth
--------

I couldn't get this to work, but maybe someone else can.

This is the initramfs setup:

```
$ cat /etc/initramfs-tools/modules
spi-bcm2835
gpio_backlight
tinydrm
mipi-dbi
mi0283qt

# Create initramfs
$ sudo update-initramfs -c -k $(uname -r)
update-initramfs: Generating /boot/initrd.img-4.10.0-v7+

$ grep initramfs /boot/config.txt
initramfs initrd.img-4.10.0-v7+ followkernel

# if updating is needed
$ sudo update-initramfs -u
ln: failed to create hard link ‘/boot/initrd.img-4.10.0-v7+.dpkg-bak’ => ‘/boot/initrd.img-4.10.0-v7+’: Operation not permitted
update-initramfs: Generating /boot/initrd.img-4.10.0-v7+

```

Updating the kernel will break it: [Update intramfs after kernel update](https://github.com/raspberrypi/firmware/issues/608)

Some debugging info: https://github.com/notro/fbtft/wiki/Bootsplash#debugging
