# Retired: hi3536dv100 is built in OpenIPC/u-boot

This repository is archived. U-Boot for Hi3536DV100 is now built from the same tree as
every other HiSilicon and Goke SoC OpenIPC supports: the `openipc-hisilicon`
branch of [OpenIPC/u-boot](https://github.com/OpenIPC/u-boot/tree/openipc-hisilicon),
with its CI on the `openipc` branch. That build is published as
`u-boot-hi3536dv100-nor.bin` in the
[OpenIPC/firmware `latest`](https://github.com/OpenIPC/firmware/releases/tag/latest)
release; it finds the flash layout at boot, fixed slots or the split NOR image
(OpenIPC/u-boot#62).

The U-Boot 2010.06 image this repository built, `u-boot-hi3536dv100-universal.bin`,
stays on `latest` as it is: qemu-bench CI and defib still use it, and devices
in the field run it. It is no longer rebuilt. The Hi3536E DDR settings added
here in #1 are in that image only: `u-boot-hi3536dv100-nor.bin` does not
carry them.

The upstream U-Boot documentation is in `README`; the history here stays
readable for reference.
