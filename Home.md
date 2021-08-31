# Welcome to the TinkerBoard wiki!

## Getting Started
### Installing images
You can use the software such as balenaEthcher to flash the images to the SD cards or the internal storage (eMMC) on the board when the board is booted into the UMS mode.

1. Download the software from balena.io and install it
2. Run balenaEtcher and select the image file
3. Select the target
4. Click on Flash to start flashing

Alternatively, you can also use the command dd. Run the following command, replacing /dev/sdx with your drive, e.g. /dev/sdc. (Do not append a partition number, so do not use something like /dev/sdc1. You can use the command lsblk to find out the target. Make sure that it is not mounted.)

dd bs=4M if=/path/to/image of=/dev/sdx status=progress && sync

## Boot modes
### UMS mode
The USB mass storage class is a USB function which can be used to export and share the storage. When the device is booted into the UMS mode, it shared the internal storage (eMMC) to the connected PC just like a hard drive connected to the PC. Then, the users can use the software such as balenaEtcher to flash the image into eMMC.

#### How to boot the device into the UMS mode
The UMS function is implemented in u-boot. During the u-boot boot-up stage, it will check whether the device is connected to PC or not. If connected to PC, the device will enter UMS mode automatically; if not, the device will follow the boot priority to continue the boot process.

##### Boot the device into the UMS mode from eMMC
If the u-boot in eMMC is still workable and had built-in the UMS function.
1. Connect the device with PC via USB.
2. The board will boot into the UMS mode automatically. (Please remove other extend device on board)

##### Boot the device into the UMS from SD card
If there is no correct u-boot in eMMC or u-boot is corrupt, in this case you can not boot the device into the UMS mode from eMMC, you can boot the device into the UMS mode from SD.
1. Flash the Image (with UMS’s u-boot) into a SD card.
2. Install the SD card to the device.
3. Connect the device with PC via USB and the device will boot into the UMS mode automatically. (You may need to enable the MASKROM jumper to force the device to boot from SD, jump out the eMMC.)