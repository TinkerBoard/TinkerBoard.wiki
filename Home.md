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

## What is UMS mode
## Introduction
The UMS means usb mass storage, it can simulate eMMC as a hard drive under windows or as a block device under linux. Then user can use the etcher or Win32 Disk Imager tool to flash the image into eMMC.

## How to enable UMS
The UMS function is implemented under U-Boot. During the U-Boot, it will check Tinker Board S is connected to PC or not. If connected to PC, it will enter UMS mode automatically; if not, the Tinker Board S will follow the boot priority to continue the boot process.

### How to Recovery and Flash
We already default write have UMS’s U-Boot in the each Tinker Board S’ eMMC. So you can plug the USB and connect to your PC. You may can see a disk node on your PC system.

### UMS from eMMC
eMMC’s U-Boot still workable and had built-in the UMS function.

Can use the UMS mode to re-flash

The eMMC need have a workable U-Boot.
Connect Tinker Board S to PC via Micro-USB.
It would booting & create the partitions like a USB drive.
(please remove other extend device on board)
Just flash as the old way.
### UMS from SD card
eMMC’s U-Boot is broken to booting or not built-in the UMS function (e.g. 3rd party custom image).

Can trigger the UMS mode from SD card

Flash the Image (with UMS’s U-Boot) to SD card.
Install the SD card to Tinker Board S.
Plug the Jumper on the Maskrom mode.
(force to boot from SD, jump out the eMMC)
Connect Tinker Board S to PC via Micro-USB, then there will become as USB mass storage on your computer
Then you can flash the eMMC as usual, the old way. (e.g.: win32DiskImager, etcher and so on)
After finish the image flash, unplug the USB from PC and then put the jumper at the "no function" mode.
Plug in the AC adaptor to boot the device
It would boot successfully & create the partitions like a USB drive.
(please remove other extend device on board)