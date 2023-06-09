# 1. Build Image
   Build OS, Kernel & Uboot instruction

## 1.1 Android build instruction

   **1. Establish a build environment**
   
   Please refer to [Install Docker Engine](https://docs.docker.com/engine/install/) to install Docker engine.
   
   **2. Download the Android source**
   
   Please refer to [Installing Repo](https://source.android.com/setup/develop#installing-repo) to install the Repo Launcher and 
[Downloading the Source](https://source.android.com/setup/build/downloading) to understand how to download the Android source.  
   
   **3. Initiale a Repo client**  
   Run repo init to get the latest version of Repo with its most recent bug fixes. You must specify a URL for the manifest, which specifies where the 
   various repositories included in the Android source are placed within your working directory. For different projects, you must also specify the 
   manifest branch or revision with option "-b REVISION".
   
   ````
   repo init -u https://github.com/TinkerBoard-Android/manifest.git -b REVISION
   ````
   Optionally, you can also specify the initial manifest file with the option "-m NAME.xml" for the specific release for that project.

   ````
   repo init -u https://github.com/TinkerBoard-Android/manifest.git -b REVISION -m NAME.xml
   ````

   * **Android 7:**  
   ````
   repo init -u https://github.com/TinkerBoard-Android/manifest.git -b n-mr1-rk3288-tb
   ````
   or
   ````
   repo init -u https://github.com/TinkerBoard-Android/manifest.git -b n-mr1-rk3288-tb -m 14.4.0.23.xml
   ````
   or
   ````
   repo init -u https://github.com/TinkerBoard-Android/manifest.git -b n-mr1-rk3288-tb -m 14.4.0.22.xml
   ````
   or
   ````
   repo init -u https://github.com/TinkerBoard-Android/manifest.git -b n-mr1-rk3288-tb -m 14.4.0.18.xml
   ````
   or
   ````
   repo init -u https://github.com/TinkerBoard-Android/manifest.git -b n-mr1-rk3288-tb -m 14.4.0.14.xml
   ````
   or
   ````
   repo init -u https://github.com/TinkerBoard-Android/manifest.git -b n-mr1-rk3288-tb -m 14.4.0.5.xml
   ````

   * **Android 11:**  
   ````
   repo init -u https://github.com/TinkerBoard-Android/manifest.git -b android11-rockchip
   ````
   or
   ````
   repo init -u https://github.com/TinkerBoard-Android/manifest.git -b android11-rockchip -m tinker_board-android11-1.0.0.xml
   ````
   or
   ````
   repo init -u https://github.com/TinkerBoard-Android/manifest.git -b android11-rockchip -m tinker_board_2-android11-2.0.1.xml
   ````
   or
   ````
   repo init -u https://github.com/TinkerBoard-Android/manifest.git -b android11-rockchip -m tinker_board_2-android11-2.0.3.xml
   ````
   or
   ````
   repo init -u https://github.com/TinkerBoard-Android/rockchip-android-manifest.git -b android11-rockchip -m tinker_board_2-android11-2.0.8.xml
   ````

   **4. Download the Android source tree** 

   To download the Android source tree to your working directory from the repositories as specified in the default manifest, run:
   ````
   repo sync
   ````

   **5. Build Android**   

   Go to to the directory where you have downloaded the Android source and execute the script as the following. This will take a while to install the necessary packages on the host, build the Docker image, and start the container:

    ./docker_builder/docker-builder-run.sh
Once it is done. You are in the shell of this newly started Docker container and you are ready to build Android.

   * **Android 7:**  
    
   ````
   ./build.sh
   ````
   The image will be stored as the following in the directory where you have downloaded the source.

   ./IMAGE/Tinker_Board-AndroidN-eng-YYYYMMDD.HHMM/IMAGES/update.img

   Please download the [SpiImageTools](https://gitlab.com/rockchip-group/RKTools/-/blob/rk3399/mid/develop9.0/windows/SpiImageTools_v1.41.zip) for Windows.  
   
   Execute the file SpiImageTools.exe and click on the top-left button to load the file update.img. Then, click on the bottom-left button to generate the image which is able to be flashed to the board via UMS mode. The image is stored as data.in along with the file SpiImageTools.exe.  

   * **Android 11:**  
   
   ````
   source build/envsetup.sh
   lunch WW_Tinker_Board-userdebug
   ./build.sh -UCKAu
   ````
   
   The image which is able to be flashed to the board via UMS mode will be stored as the following in the directory where you have downloaded the source.

   ./rockdev/Image-WW_Tinker_Board/WW_Tinker_Board-raw.img  

&nbsp;

# 2. Flash Image

## 2.1 Boot modes

   **UMS mode**
   
   The USB mass storage class is a USB function which can be used to export and share the storage. When the board is booted into the UMS mode, it shares the internal storage (eMMC) to the connected PC just like a hard drive connected to the PC. Then, the users can use the software such as [balenaEtcher](https://www.balena.io/etcher/) to flash the image into the internal storage (eMMC).

   The UMS function is implemented in u-boot. During the u-boot boot-up stage, it will check whether the board is connected to a PC or not. If connected to a PC, the board will enter UMS mode automatically. If not, the board will follow the boot priority to continue the boot process.

   **1. Boot the board into the UMS mode from the internal storage (eMMC)**
   
   If the u-boot in the internal storage (eMMC) is still workable with the UMS function, the follow the below steps.
   
   1. Make sure there is no SD card installed on the board.
   2. Connect the board with a PC via USB and then power on the board.
   3. Then, the board will boot into the UMS mode automatically.

   **2. Boot the device into the UMS from a SD card**
   
   If there is no workable u-boot in the internal storage (eMMC), in this case the board can not boot into the UMS mode from the internal storage (eMMC), you can boot the board into the UMS mode from a SD card.

   1. Flash the image (with u-boot including UMS function) into a SD card.
   2. Install the SD card to the board.
   3. Connect the board with a PC via USB and then power on the board.
   4. Then, the board will boot into the UMS mode automatically. (You may need to enable the MASKROM jumper to force the device to boot from SD, jump out the eMMC.)

   **3. Without UMS mode**
   
   Recovery from SD’s image system & without the PC mode 

   1. Plug the Jumper on the Maskrom mode. (force to boot from SD, jump out the eMMC)
   2. Flash the Image (any can bootable) to SD card.
   3. Plug the SD card to the board.
   4. Booting the board. It would boot up to the RootFS.
   5. use either command dd or methods to flash new image file to eMMC(mmcblk1).

&nbsp;

## 2.2 Flash image

You can use the software such as balenaEthcher to flash the images into the SD cards or the internal storage (eMMC) on the board when the board is booted into the UMS mode.

1. Download the software from [balena.io](https://www.balena.io/etcher/).
2. Run balenaEtcher and select the image file.
3. Select the target.
4. Click on Flash to start flashing.

Alternatively, you can also use the command dd. Run the following command, replacing /dev/sdx with your drive, e.g. /dev/sdc. (Do not append a partition number, so do not use something like /dev/sdc1. You can use the command lsblk to find out the target. Make sure that it is not mounted.)

    dd bs=4M if=/path/to/image of=/dev/sdx status=progress && sync

   **1. Booting from external Micro SD card**

   Requirement:

   • 1 x Micro SD card with at least 8GB capacity

   • 1 x Power supply

   • 1 x Monitor

   • 1 x Keyboard and Mouse set

   Setting Up:

   1. Insert the micro SD card into a Windows® PC.

   2. Download the TinkerOS image from the Tinker Board website (https://tinker-board.asus.com/download.html) and burn it into the micro SD card using a third-party ISO software, such as Etcher.

   3. Insert the bootable micro SD card into your Tinker Board, then connect the power supply, keyboard, mouse, and monitor to boot up.

   
   **2. Booting  from  onboard  eMMC**

   > NOTE: Booting from the onboard eMMC is only available for models with eMMC.

   Requirement:

   • 1 x USB cable with data transfer function (Micro USB or Type-C®, by SKU)

   • 1 x Power supply

   • 1 x Monitor

   • 1 x Keyboard and Mouse set

   Setting Up:

   1. Connect the Tinker Board to a PC using a USB cable.

   2. Connect the power adapter to the Tinker Board.

   3. Download the TinkerOS image from the Tinker Board website (https://tinker-board.asus.com/download. html) and burn it into the Tinker Board using a third-party ISO software, such as [balenaEtcher](https://www.balena.io/etcher/).

   4. After the TinkerOS image is successfully burned, disconnect all cables from the Tinker Board.

   5. Connect the power supply, keyboard, mouse, and monitor to your Tinker Board to boot up.

&nbsp;

# 3. Hardware Guide

## 3.1 GPIO

> ## 3.1.1 GPIO Config table

> ## 3.1.2 GPIO Sample Code

&nbsp;