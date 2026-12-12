# OnePlus 6 (enchilada) builds

Download builds from [Releases](https://github.com/eightscrow/enchilada-releases/releases).

I might pick this up again in early 2027. If I do, new builds will be published here.

## Installation

The first installation requires an unlocked bootloader and
[OxygenOS 11.1.2.2 firmware](https://wiki.lineageos.org/devices/enchilada/fw_update/).

### Clean install

1. Flash the images from the release:

   ```sh
   fastboot flash dtbo dtbo.img
   fastboot reboot bootloader
   fastboot flash boot boot.img
   ```

2. Boot into recovery and format data.
3. Select **Apply update → Apply from ADB**, then run `adb sideload <zip>`.
4. Reboot.

### Update

In recovery, select **Apply update → Apply from ADB**, then run
`adb sideload <zip>`. No wipe required.

## Source

- Kernel: [android_kernel_oneplus_sdm845](https://github.com/eightscrow/android_kernel_oneplus_sdm845) (`voltage-17`)

## Discord

*An invite may be added here later.*

