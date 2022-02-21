## Build OS, Kernel & Uboot instruction

### **Tinker Board 2/S**

### For Android 11

1. Make sure Docker is ready for the build environment.

2. Go to the directory where you have downloaded the code base and execute the script. This will take a while to install the necessary packages on the host and build the Docker image.

    `$ ./docker_builder/docker-builder-run.sh`

    Once the above is done, you are in the shell of the newly started Docker

3. Build full image

    ```
    $ source build/envsetup.sh
    $ lunch WW_Tinker_Board_2-userdebug
    $ ./build.sh -UCKAu
    ```
    It will generate a file which named WW_Tinker_Board_2-raw.img and located at [source tree]/rockdev/Image-WW_Tinker_Board_2/WW_Tinker_Board_2-raw.img

4. Compiling u-boot/Kernel separately

    a. u-boot
    ```
    $ cd [source tree]/u-boot
    $ ./make.sh tinker_board_2
    ```
    It will generate a file which named uboot.img and located at [source tree]/u-boot/uboot.img

    b. Kernel
    ```
    $ cd [source tree]/kernel
    $ ADDON_ARGS="CC=../prebuilts/clang/host/linux-x86/clang-r383902b/bin/clang LD=../prebuilts/clang/host/linux-x86/clang-r383902b/bin/ld.lld"
    $ make $ADDON_ARGS ARCH=arm64 tinker_board_2_defconfig android-11.config
    $ make $ADDON_ARGS ARCH=arm64 rk3399-tinker-board-2.img -j24
    ```
    It will generate a file which named boot.img and located at [source tree]/kernel/boot.img

### For Debian

### Build and Install Kernel

1. Installing the build tools
    ```
    $ sudo apt-get install git-core gitk git-gui gcc-arm-linux-gnueabihf device-tree-compiler gcc-aarch64-linux-gnu mtools parted libssl-dev
    ```
2. Build Kernel
    ```
    $ cd [source code]
    $ make ARCH=arm64 tinker2_defconfig
    $ make ARCH=arm64 rk3399-tinker_board_2.img CROSS_COMPILE=aarch64-linux-gnu- -j8
    ```
    You will get boot.img in the directory of kernel after build success. 
3. Install Kernel

    Copy the boot.img to Tinker Board 2.

    Use the command to install boot.img.

    a. For eMMC image
    ```
    $ sudo dd if=boot.img of=/dev/mmcblk1p4 status=progress && sync
    $ sudo reboot
    ```
    b. For SD card image
    ```
    $ sudo dd if=boot.img of=/dev/mmcblk0p4 status=progress && sync
    $ sudo reboot
    ```

## Get log file thru adb
### Android only

For Logcat:

`$ adb logcat > logcat.txt`

Logcat will save as logcat.txt

For Kernel:

`$ adb shell dmesg > kernel.txt`

Kernel log will save as kernel.txt

Reference:

https://developer.android.com/studio/command-line/adb

https://developer.android.com/studio/command-line/logcat

## Resize image/partitions for customers production
## How to run the application at startup

Applications can be automatically started in a couple of ways:

1. Via GUI

    a. Click “Default applications for LXSession” from start manu.

    Startup → Preferences → Default applications for LXSession

    ![image](https://user-images.githubusercontent.com/5523365/154647817-2d944080-c62e-4233-bb56-233bf82eab7b.png)

    b. Click “Autostart”

    ![image](https://user-images.githubusercontent.com/5523365/154648089-8c6af0db-f771-493f-b63d-254c462a8a6e.png)

    c. Add application name starts with @ in “Manual autostarted applications”.

    For example: Add LXTerminal app on startup, enter “@lxterminal” in the field.

    ![image](https://user-images.githubusercontent.com/5523365/154648140-c261ba07-a761-4ad8-a0f7-7dfb054e1cb8.png)

    d. Click “+Add” button to add application to autostart.

    ![image](https://user-images.githubusercontent.com/5523365/154648180-16f0a6cb-4901-4489-923c-53288d2f4f32.png)

2. Via config file

    a. Edit autostart file

    `$ vim ~/.config/lxsession/LXDE/autostart`

    b. Add application name starts with @.

    For example: Add LXTerminal app on startup, enter “@lxterminal” in the end of the line.

    ![image](https://user-images.githubusercontent.com/5523365/154648336-7edf36e4-42db-44af-8a22-464fc4e67ea3.png)

Reference:

https://wiki.archlinux.org/title/LXDE#Autostart
