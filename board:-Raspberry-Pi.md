4.9 kernel with tinydrm support
-------------------------------

I've built a kernel for the Raspberry Pi with backported tinydrm for those who want to test drive the mi0283qt driver ([details](https://github.com/notro/rpi-firmware/blob/tinydrm49/README.md)).

Install with:
```
sudo REPO_URI=https://github.com/notro/rpi-firmware BRANCH=tinydrm49 rpi-update
```

I've change two overlays so they use the new driver:

/boot/config.txt
```
# Disable loading HAT Device Tree overlay from eeprom
# this has to be before any other dtoverlay= or dtparam= directive
dtoverlay=

# Load one of the overlays that use the mi0283qt driver
dtoverlay=rpi-display,rotation=180,speed=48000000,swapxy
dtoverlay=pitft28-resistive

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
