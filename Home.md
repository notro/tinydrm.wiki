(anyone with a github account can edit these pages, please contribute)

[tinydrm](https://github.com/torvalds/linux/tree/master/drivers/gpu/drm/tinydrm) is a DRM helper library for tiny displays.

It provides a foundation for converting the [fbtft](https://github.com/notro/fbtft/wiki) drivers in [drivers/staging/fbtft](http://lxr.free-electrons.com/source/drivers/staging/fbtft/) to DRM.

tinydrm is also backported to 4.9: https://github.com/notro/linux/tree/tinydrm-49 (I dropped suspend/resume since that won't be used on the Pi)

This github [repo](https://github.com/notro/tinydrm) will contain [out-of-tree](https://www.kernel.org/doc/Documentation/kbuild/modules.txt) drivers.

Announcements are made in [Issue #2](https://github.com/notro/tinydrm/issues/2)

fbtft vs. tinydrm
-----------------

- tinydrm updates the display when userspace asks for it - fbtft does it at fixed intervals when video memory is written to (fps parameter)

- fbtft can only update full width areas of the display - tinydrm doesn't have this restriction.

- fbtft turns on the display when probed - tinydrm turns on the display when first used.

- fbtft _rotate_ property changed name to _rotation_

- tinydrm supports double-buffering/page-flips

- tinydrm supports rendering on a GPU and scanout on the display (PRIME)

tinydrm has fbdev emulation support (for fbcon)
