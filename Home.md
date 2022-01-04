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
### Download the Android source
Please refer to [Installing Repo](https://source.android.com/setup/develop#installing-repo) to install the Repo Launcher and [Downloading the Source](https://source.android.com/setup/build/downloading) to understand how to download the Android source.
#### Initiale a Repo client 
Run repo init to get the latest version of Repo with its most recent bug fixes. You must specify a URL for the manifest, which specifies where the various repositories included in the Android source are placed within your working directory. For different projects, you must also specify the manifest branch or revision with option "-b REVISION".

    repo init -u https://github.com/TinkerBoard-Android/manifest.git -b REVISION

Optionally, you can also specify the initial manifest file with the option "-m NAME.xml" for the specific release for that project.

    repo init -u https://github.com/TinkerBoard-Android/manifest.git -b REVISION -m NAME.xml

Android N for Tinker Board (S) and Tinker Board (S) R2.0:

    repo init -u https://github.com/TinkerBoard-Android/manifest.git -b n-mr1-rk3288-tb

or

    repo init -u https://github.com/TinkerBoard-Android/manifest.git -b n-mr1-rk3288-tb -m 14.4.0.23.xml

or

    repo init -u https://github.com/TinkerBoard-Android/manifest.git -b n-mr1-rk3288-tb -m 14.4.0.22.xml

or

    repo init -u https://github.com/TinkerBoard-Android/manifest.git -b n-mr1-rk3288-tb -m 14.4.0.18.xml

or

    repo init -u https://github.com/TinkerBoard-Android/manifest.git -b n-mr1-rk3288-tb -m 14.4.0.14.xml

or

    repo init -u https://github.com/TinkerBoard-Android/manifest.git -b n-mr1-rk3288-tb -m 14.4.0.5.xml

Android 10 for Tinker Board 2/2S:

    repo init -u https://github.com/TinkerBoard-Android/manifest.git -b android10-rk3399

or

    repo init -u https://github.com/TinkerBoard-Android/manifest.git -b android10-rk3399 -m tinker_board_2-android10-0.0.3.xml

or

    repo init -u https://github.com/TinkerBoard-Android/manifest.git -b android10-rk3399 -m tinker_board_2-android10-1.0.0.xml

Android 11 for Tinker Board (S) R2.0 and Tinker Board 2/2S:

    repo init -u https://github.com/TinkerBoard-Android/manifest.git -b android11-rockchip

or

    repo init -u https://github.com/TinkerBoard-Android/manifest.git -b android11-rockchip -m tinker_board-android11-1.0.0.xml

or

    repo init -u https://github.com/TinkerBoard-Android/manifest.git -b android11-rockchip -m tinker_board_2-android11-2.0.1.xml

or

    repo init -u https://github.com/TinkerBoard-Android/manifest.git -b android11-rockchip -m tinker_board_2-android11-2.0.3.xml
#### Download the Android source tree 
To download the Android source tree to your working directory from the repositories as specified in the default manifest, run:

    repo sync
#### Build Android
Go to to the directory where you have downloaded the Android source and execute the script as the following. This will take a while to install the necessary packages on the host, build the Docker image, and start the container:

    ./docker_builder/docker-builder-run.sh
Once it is done. You are in the shell of this newly started Docker container and you are ready to build Android.

Android N for Tinker Board (S) and Tinker Board (S) R2.0:

    ./build.sh

The image will be stored as the following in the directory where you have downloaded the source.

./IMAGE/Tinker_Board-AndroidN-eng-YYYYMMDD.HHMM/IMAGES/update.img

Please download the [SpiImageTools](https://github.com/rockchip-linux/tools/blob/master/windows/SpiImageTools_v1.44.zip) for Windows.

Execute the file SpiImageTools.exe and click on the top-left button to load the file update.img. Then, click on the bottom-left button to generate the image which is able to be flashed to the board via UMS mode. The image is stored as data.in along with the file SpiImageTools.exe.

Android 10 for Tinker Board 2/2S:

    source build/envsetup.sh
    lunch WW_Tinker_Board_2-userdebug
    ./build.sh -UKAu
The image which is able to be flashed to the board via UMS mode will be stored as the following in the directory where you have downloaded the source.

./rockdev/Image-WW_Tinker_Board_2/WW_Tinker_Board_2-raw.img

Android 11 for Tinker Board (S) R2.0 and Tinker Board 2/2S:

    source build/envsetup.sh
    lunch WW_Tinker_Board-userdebug
    ./build.sh -UCKAu
The image which is able to be flashed to the board via UMS mode will be stored as the following in the directory where you have downloaded the source.

./rockdev/Image-WW_Tinker_Board/WW_Tinker_Board-raw.img

Android 11 Tinker Board 2/2S:

    source build/envsetup.sh
    lunch WW_Tinker_Board_2-userdebug
    ./build.sh -UCKAu
The image which is able to be flashed to the board via UMS mode will be stored as the following in the directory where you have downloaded the source.

./rockdev/Image-WW_Tinker_Board_2/WW_Tinker_Board_2-raw.img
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