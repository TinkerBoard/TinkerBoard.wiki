# Welcome to the TinkerBoard wiki!

## Get started
### Install images
You can use the software such as balenaEthcher to flash the images into the SD cards or the internal storage (eMMC) on the board when the board is booted into the UMS mode.

1. Download the software from balena.io.
2. Run balenaEtcher and select the image file.
3. Select the target.
4. Click on Flash to start flashing.

Alternatively, you can also use the command dd. Run the following command, replacing /dev/sdx with your drive, e.g. /dev/sdc. (Do not append a partition number, so do not use something like /dev/sdc1. You can use the command lsblk to find out the target. Make sure that it is not mounted.)

    dd bs=4M if=/path/to/image of=/dev/sdx status=progress && sync
### Establish a build environment
Please refer to [Install Docker Engine](https://docs.docker.com/engine/install/) to install Docker engine.

Please refer to [Installing Repo](https://source.android.com/setup/develop#installing-repo) to install Repo. 

Please refer to [Downloading the Source](https://source.android.com/setup/build/downloading) to understand how to download the Android source.
## Boot modes
### UMS mode
The USB mass storage class is a USB function which can be used to export and share the storage. When the board is booted into the UMS mode, it shares the internal storage (eMMC) to the connected PC just like a hard drive connected to the PC. Then, the users can use the software such as balenaEtcher to flash the image into the internal storage (eMMC).

The UMS function is implemented in u-boot. During the u-boot boot-up stage, it will check whether the board is connected to a PC or not. If connected to a PC, the board will enter UMS mode automatically. If not, the board will follow the boot priority to continue the boot process.

#### Boot the board into the UMS mode from the internal storage (eMMC)
If the u-boot in the internal storage (eMMC) is still workable with the UMS function, the follow the below steps.
1. Make sure there is no SD card installed on the board.
2. Connect the board with a PC via USB and then power on the board.
3. Then, the board will boot into the UMS mode automatically.

#### Boot the device into the UMS from a SD card
If there is no workable u-boot in the internal storage (eMMC), in this case the board can not boot into the UMS mode from the internal storage (eMMC), you can boot the board into the UMS mode from a SD card.
1. Flash the image (with u-boot including UMS function) into a SD card.
2. Install the SD card to the board.
3. Connect the board with a PC via USB and then power on the board.
4. Then, the board will boot into the UMS mode automatically. (You may need to enable the MASKROM jumper to force the device to boot from SD, jump out the eMMC.)

#### Without UMS mode
Recovery from SD’s image system & without the PC mode 

1. Plug the Jumper on the Maskrom mode.
(force to boot from SD, jump out the eMMC)
2. Flash the Image (any can bootable) to SD card.
3. Plug the SD card to the board.
4. Booting the board.
It would boot up to the RootFS.
5. use either command dd or methods to flash new image file to eMMC(mmcblk1).