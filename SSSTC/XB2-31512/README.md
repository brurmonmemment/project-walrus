# XB2-31512

source: brurmonemt

Basic info:
- Model: SSSTC XB2-31512
- Type: PCIe 4.0x2 NVMe SSD
- Capacity: 512 GB (exposed capacity: 450.9 GB/420 GiB)
- NAND: SK hynix H25T2TC88C-X687 428A (SK hynix 4D NAND v7)
- Firmware ver: 11.02.00
- Controller: Phison PS5019-E19-35 CE2424E TG5X28 001CC

## Photos
Reference photo, will be used throughout the readme

![Reference photo for the rest of the README](photos/front-topdown.jpg)

Additional photos

![Front, topdown, with flash ON](photos/front-topdown-flash.jpg)

![Front, angled 1, with flash ON](photos/front-angle1-flash.jpg)

![Front, angled 2, with flash ON](photos/front-angle2-flash.jpg)

![Back, topdown](photos/back-topdown.jpg)

![Back, 90° left, topdown](photos/back-left90-topdown.jpg)

![Back, 90° right, topdown](photos/back-right90-topdown.jpg)

## J4
J4 is a 2-pin through-hole header on the top left edge, right next to the NAND.

When shorted, instead of booting into the retail firmware, it enters ROM mode. It will only boot into ROM mode if J4 is shorted.

When opened again, the SSD will boot into its normal firmware.