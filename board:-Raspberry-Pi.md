4.9 kernel with tinydrm support
-------------------------------

The official Raspberry Pi kernel has support for tinydrm now: [PR2119](https://github.com/raspberrypi/linux/pull/2119)

Device Tree overlays for rpi-display and pitft28 using the mi0283qt driver can be found here: https://github.com/notro/tinydrm/tree/master/rpi-overlays

Here's compiled versions from my previous 4.9 build: https://github.com/notro/rpi-firmware/tree/tinydrm49/overlays


Development
-----------

Here's a receipe for building the out-of-tree drivers on the Raspberry Pi itself.

Install [experimental rpi-4.14 kernel](https://www.raspberrypi.org/forums/viewtopic.php?f=29&t=197689) to match this repo:
```
$ sudo BRANCH=next rpi-update
$ sudo reboot

```
(skip ```BRANCH=next``` when the official kernel release has moved from 4.9 to 4.14)

We use [rpi-source](https://github.com/notro/rpi-source/wiki) to get the kernel headers for an rpi-update installed kernel:
```
$ sudo wget https://raw.githubusercontent.com/notro/rpi-source/master/rpi-source -O /usr/bin/rpi-source && sudo chmod +x /usr/bin/rpi-source && /usr/bin/rpi-source -q --tag-update
$ rpi-source --skip-gcc

```


Clone [tinydrm repo](https://github.com/notro/tinydrm):

```
$ git clone https://github.com/notro/tinydrm
$ cd tinydrm/
$ make
$ sudo make install

# even though depmod is run by the previous command, for some reason this is necessary
$ sudo depmod

# Verify that the driver is in place
$ modinfo <drivername>

```

Example showing how to build and install one of the overlays:

```
$ sudo dtc -@ -I dts -O dtb -o /boot/overlays/mz61581.dtbo rpi-overlays/mz61581-overlay.dts

```

A driver consists of a ```driver.c``` and an entry in [Kbuild](https://github.com/notro/tinydrm/blob/master/Kbuild): ```obj-m	+= driver.o```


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
