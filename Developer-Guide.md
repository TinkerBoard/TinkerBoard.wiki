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

**Purpose:**

This section demonstrates how create a minimized image from an existing storage.
The image can be restored back to the storage (either eMMC or SD card) of the next board.

**Environment:**

Board: Tinker Board S

OS: Tinker_Board-Debian-Stretch-V2.1.11-20200310.img

microSD card: With another Debian installed 

(It could be flashed an image thru Etcher or Win32DiskImager under Windows environment or dd under Linux.)

**Instruction:**

1. Hardware setting:

 Insert microSD card to the Tinker Board S and setting the jumper as Maskrom Mode (It will disable eMMC booting priority and force boot from the microSD card.); as shown below

 ![Tinker_maskrom_mode](https://user-images.githubusercontent.com/89904531/154900689-e52d2583-cae5-400e-9286-42562eff6274.png)

 2. Power on the Tinker Board S and it would boot from microSD card

 3. Install gparted by the following command: (Ensure the Ethernet/WIFI is workable)

 **linaro@tinkerboard:~$** ``` sudo apt-get install gparted ```

 4. There’re 3 methods to run Gparted app:

 a) Execute it with following command on Terminal:

 **linaro@tinkerboard:~$** ``` sudo gparted-pkexec ```

 b) Execute it from “Run” app and key-in “**Gparted- pkexec**” on the popped-up window:

 ![Tinker_gparted-pkexec](https://user-images.githubusercontent.com/89904531/154901692-ccde08a6-742d-4ec2-ae4d-aec91c4fcfc1.png)

 c) Execute it from Gparted icon as shown below:

 ![Tinker_gparted](https://user-images.githubusercontent.com/89904531/154902250-018064b3-3b2b-4665-aa34-f40fd053107e.png)

 5. It would pop-up a window to request the permission as below: (the password is **linaro**)

 ![Tinker_auth_linaro](https://user-images.githubusercontent.com/89904531/154902431-c90942a9-d27a-4155-a59a-3ed073ef441e.png)

 6. Following steps to resize eMMC thru GParted:

 a) Select a partition from mmcblk0 to mmcblk1 (the live partition cannot be resized)

 ![Tinker_eMMCtogparted_a](https://user-images.githubusercontent.com/89904531/154902616-3a8cff0c-f56d-46e3-96a5-b4f906786a96.png)

 b) Click the green arrow 

 c) Pop-up a resize window-- You can set the size from either of the ovals.
    If you set the new size as the minimum size, it might not work as it needs some space to process resizing.

 d) After setting resize, it would be like below shown, then click “Resize/Move” to 
confirm the size -- After setting the size, click “Resize/Move”. (This step just confirms the size, resizing's not been executed yet.)

 ![Tinker_eMMCtogparted_c+d](https://user-images.githubusercontent.com/89904531/154903712-9d3b8f58-a5af-4381-943f-25092f263508.png)

 e) Click the green arrow again

 ![Tinker_eMMCtogparted_e](https://user-images.githubusercontent.com/89904531/154904756-35ebcc63-f345-40c4-bbfe-f782b7a20b14.png)

 f) A warning window will pop up; click “Apply” to execute resize

 g) Click “Close” to finish the procedure once resizing is done

 ![Tinker_eMMCtogparted_g](https://user-images.githubusercontent.com/89904531/154905075-812dc992-24b6-43db-8cd2-f92efe766d02.png)

 The result shows that the the eMMC capacity was resized from 14.61GB to 4.88GB

 ![Tinker_eMMCtogparted_h](https://user-images.githubusercontent.com/89904531/154905357-c80b407d-5d9a-4513-8155-3a2ecb98b62d.png)

 7. Run the following command before creating image thru **dd/Win32DiskImager/Etcher**:

 **linaro@tinkerboard:~$** ``` sudo systemctl enable resize-helper ```

 [NOTE]: This step provides recovering whole capacity when restoring the created image back to the storage.
 8. Now, this eMMC is ready to be created as an image by dd/Win32DiskImager/Etcher.
 9. Then the created image could be restored back to the whole storage of the next board, without resizing the capacity again.


## How to use Serial console? Debug?

### Tinker Board (S)

1.  Prepare an USB to TTL(UART) cable

2. Connect cable to Tinker Board.

    a. Connect TXD pin on the converter to pin 36 on the Tinker Board.

    b. Connect RXD pin on the converter to pin 37 on the Tinker Board.

    c. Connect GND pin on the converter to pin 39 on the Tinker Board.

    [[https://user-images.githubusercontent.com/89904531/154911411-171aa68e-9eb8-40c4-b21e-78822d87cd0b.jpg|width=300px]]

3. Connect Tinker Board to PC with a USB serial cable

4. On PC, open Putty and select Serial. 

	The Serial line can be checked from Windows >Device Manager >Ports (COM & LPT). The speed is 115200 baud.

    ![Tinker_serialconsole2](https://user-images.githubusercontent.com/89904531/154913008-feb44131-401b-4f9c-aa3e-ef14578ad4d7.jpg)

## How to use adb? 

Please visit Android's official website for more information: https://developer.android.com/studio/command-line/adb

### Tinker Board 2/S

1.  Prepare an USB to TTL(UART) cable

2. Connect cable to Tinker Board.

    a. Connect TXD pin on the converter to RX pin on the J6 header.

    b. Connect RXD pin on the converter to TX pin on the J6 header.

    c. Connect GND pin on the converter to Tinker Board 2.

    ![image](https://user-images.githubusercontent.com/5523365/154926945-29259782-8593-4dfc-91a2-62a1a485c44d.png)

## How to control the reserved LED? 

**Use the terminal to enter commands**
* Bright on the reserved led

    echo 1 > /sys/devices/platform/gpio-leds/leds/led1-led/brightness
* Bright off the reserved led

    echo 0 > /sys/devices/platform/gpio-leds/leds/led1-led/brightness

## How to set WIFI as a Hotspot 
   1. Install dnsmasq & hostapd package: 
 
     sudo apt install dnsmasq hostapd 

   2. Unzip SoftAP.zip:
      https://github.com/TinkerBoard/TinkerBoard/files/8107749/SoftAP_debian10_20220127.zip



   3. Open terminal and go to SoftAP folder, then execute the command line: 
    ` chmod 755 Enable_SoftAP.sh Disable_SoftAP.sh `

   4. Enable SoftAP mode：
 
     ./Enable_SoftAP.sh 

      default SSID = TinkerSoftAP 

      default Password = 87654321 

      Disable SoftAP mode：

     ./Disable_SoftAP.sh 

   5. You can modify /etc/hostapd/hostapd.conf for your own softap settings. 

     For example: 

     ssid=TinkerSoftAP 

     wpa_passphrase=87654321 

     channel=6 

        For MAC address access-list 
        0 = accept unless in deny list, deny_mac_file is used to specify deny list. 
        1 = deny unless in accept list, accept_mac_file is used to specify accept list. 
        macaddr_acl=1 
 
       Accept/deny lists are read from separate files (containing list of # MAC addresses, one per line). 
       `accept_mac_file=/etc/hostapd/hostapd.accept` 
       `deny_mac_file=/etc/hostapd/hostapd.deny` 

       After modify hostapd.conf, you need to disable / re-enable softap again.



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
