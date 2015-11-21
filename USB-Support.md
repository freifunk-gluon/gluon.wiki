For basic USB support you need to add these packages in
```
GLUON_SITE_PACKAGES := \
    ...
    kmod-usb-core \
    kmod-usb2 \
```
If you want to be able to mount Fat32-USB-devices, you need these additional packages:
```
    block-mount \
    kmod-fs-ext4 \
    kmod-fs-vfat \
    kmod-usb-storage  \
    kmod-usb-storage-extras  \
    blkid  \
    swap-utils  \
    kmod-nls-cp1250  \
    kmod-nls-cp1251  \
    kmod-nls-cp437  \
    kmod-nls-cp775  \
    kmod-nls-cp850  \
    kmod-nls-cp852  \
    kmod-nls-cp866  \
    kmod-nls-iso8859-1  \
    kmod-nls-iso8859-13  \
    kmod-nls-iso8859-15  \
    kmod-nls-iso8859-2  \
    kmod-nls-koi8r  \
    kmod-nls-utf8
```
#Example by Model
To enable simple USB support for only the **TL-WR1043ND** add this line in your `site.mk`:

    GLUON_TLWR1043_SITE_PACKAGES := mod-usb-core kmod-usb2

Use `GLUON_$(PROFILE)_SITE_PACKAGES` for each model, where `$(PROFILE)` is the type you get from [`profiles.mk`](https://github.com/freifunk-gluon/gluon/blob/v2015.1.x/targets/ar71xx-generic/profiles.mk)

#Example by Target:
```
ifeq ($(GLUON_TARGET),x86-generic)
# support the usb stack on x86 devices
# and add a few common USB NICs
GLUON_SITE_PACKAGES += \
	kmod-usb-core \
	kmod-usb2 \
	kmod-usb-hid \
	kmod-usb-net \
	kmod-usb-net-asix \
	kmod-usb-net-dm9601-ether
endif
```