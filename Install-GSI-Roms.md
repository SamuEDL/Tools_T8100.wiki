0. Get an up-to-date fastboot on your computer (fastboot —version should give version >= 29)
1. Get vbmeta.img from https://dl.google.com/developers/android/qt/images/gsi/vbmeta.img and get product_gsi.img from https://forum.xda-developers.com/t/tutorial-magisk-on-gsi-on-devices-with-dynamic-partition.4311045/
2. From running Android, do adb reboot bootloader
3. When you start the bootloader, enter the following commands

`fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img`

`fastboot reboot fastboot`

4. When you see the Recovery fastbootd, enter the following commands

    `fastboot delete-logical-partition product`

    `fastboot delete-logical-partition product_a`

    `fastboot delete-logical-partition product_b`

    `fastboot flash system system-xxxx.img`

    `fastboot create-logical-partition product 400000000`

    `fastboot flash product product_gsi.img`

5. Finally, move with the volume buttons to "Enter recovery". Then a "wipe data/cache" and confirms.
6. Reboot and enjoy