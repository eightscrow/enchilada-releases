# enchilada-releases

Builds for the OnePlus 6 (enchilada).

## Installation

The first installation requires an unlocked bootloader and OxygenOS
11.1.2.2 firmware (https://wiki.lineageos.org/devices/enchilada/fw_update/).

Clean install:

1. Flash the images from the release:

       fastboot flash dtbo dtbo.img
       fastboot reboot bootloader
       fastboot flash boot boot.img

2. Boot into recovery and format data.
3. Apply update > Apply from ADB, then `adb sideload <zip>`.
4. Reboot.

Update: in recovery, Apply update > Apply from ADB, then
`adb sideload <zip>`. No wipe.

## Support

XDA: [eightscrow](https://xdaforums.com/m/eightscrow.12966257/)

## Sources

- Kernel: https://github.com/eightscrow/android_kernel_oneplus_sdm845
- Device tree: https://github.com/eightscrow/device_oneplus_enchilada
- Common device tree: https://github.com/eightscrow/device_oneplus_sdm845-common
