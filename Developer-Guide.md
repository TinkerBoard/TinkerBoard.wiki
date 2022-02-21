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



### Tinker Board 2/S

1.  Prepare an USB to TTL(UART) cable

2. Connect cable to Tinker Board.

    a. Connect TXD pin on the converter to RX pin on the J6 header.

    b. Connect RXD pin on the converter to TX pin on the J6 header.

    c. Connect GND pin on the converter to Tinker Board 2.

    ![image](https://user-images.githubusercontent.com/5523365/154926945-29259782-8593-4dfc-91a2-62a1a485c44d.png)

## How to use adb? 

Please visit Android's official website for more information: https://developer.android.com/studio/command-line/adb

## Get log files through adb

For Logcat:

`$ adb logcat > logcat.txt`

Logcat will save as logcat.txt

For Kernel:

`$ adb shell dmesg > kernel.txt`

Logcat will save as kernel.txt

Reference:
https://developer.android.com/studio/command-line/adb
https://developer.android.com/studio/command-line/logcat

## How to use AsusDebugger? 

This instruction describes behaviors with the new version - AsusdeDugger v3.10 (supports Android OS)

**1. Start AsusDebugger**:  Please get into it from "Setting" Application
1. In Launcher, You can find the Settings icon. Go to Settings and click "About tablet".
2. Continuously click 7 times the preference of “Kernel version” and will get into AsusDebugger. When clicking, the Toast will be shown up the remaining times. (P.S. There is a quick way. Please see Section 6.)


![AsusDebugger_1](https://user-images.githubusercontent.com/89904531/154930170-3867b33f-8dc4-4e1c-9de3-6da593e51c8c.png)

**2. Set the configuration of logs**:
1. The path of capturing logs is shown at "Log file location", it is default set to "/sdcard/Logs"
2. "Logcat/kernel/tcpdump rotate number" is used to decide the number of log rotation. It affects logcat, kernel, and tcpdump. 
3. "Logcat/kernel file size" is used to decide the size of log files. It affects logcat, and kernel.

![AsusDebugger_2](https://user-images.githubusercontent.com/89904531/154931142-34829d9b-7131-4ce5-977d-52410978695d.png)

 
**3. Start to catch logs**:
1. In Debugger, the logcat logs and kernel logs have been separated, if you need "Enable capture logcat" and "Enable capture kernel", make sure those toggles are checked. 
2. To enable tcpdump log for debugging internet related issue, make sure "Enable tcpdump" toggle is checked.

![AsusDebugger_3](https://user-images.githubusercontent.com/89904531/154935572-dcd6e5b7-3929-488b-8596-057cef13313c.png)

**4. Collecting Logs**:
1. When a bug is found, please press "COLLECT LOGS" button in AsusDebugger. You can describe your findings with short log or simply leave it blank.

![AsusDebugger_4-1](https://user-images.githubusercontent.com/89904531/154931539-bfff8a3e-9698-43cd-a676-820bf2aab29f.png)

2. AsusDebugger runs dumpstate automatically when you request collecting logs and it will take some time (2~3 minutes) to generate current system state and information. 

![AsusDebugger_4-2](https://user-images.githubusercontent.com/89904531/154931669-31d4ec9c-4872-46fc-8c96-9544aa7c21c6.png)

Moreover, AsusDebugger collect logs you captured. Once collecting procedure is done, a dialog will be prompted to inform you of the path of the collected logs as follow.

![AsusDebugger_4-3](https://user-images.githubusercontent.com/89904531/154931755-0cb7b045-3fc0-46bc-bf60-6ed2d3cf97f8.png)

**5. Output Debugger files**:
1. After connecting device to computer, drag the status bar and press "USB drive". 

<img width="807" alt="AsusDebugger_5" src="https://user-images.githubusercontent.com/89904531/154932340-0bfb5e83-4e0d-4566-90a7-0ec5f3a4c8ca.png">

2. Log files in /sdcard/logs are logs for current capture session.
3. All collected logs go to /sdcard/Logs_collected/ directory
4. Copy collected log to USB drive

**6. Quickly enter AsusDebugger**:
In Section 3 - "Start to catch logs", if any log toggles are enabled, you can see a notification shown the Logging mode is Debugger. You can quickly get into AsusDebugger activity by clicking. 

![AsusDebugger_6](https://user-images.githubusercontent.com/89904531/154932645-b0fe7346-64ac-4e04-ab48-4ba3a573343d.png)


**7. Other function**:
1. Detect reboot: If you want to detect whether the device is rebooted, make sure "Detect reboot" toggle is checked.

![AsusDebugger_7-1](https://user-images.githubusercontent.com/89904531/154932845-c50bd246-e170-40e3-abfe-f564ad025e7a.png)

If detect the device is rebooted, there is a full-screen floating window shown and display timestamp. Remove window by clicking it.

![AsusDebugger_7-2](https://user-images.githubusercontent.com/89904531/154932888-ca2c1145-1751-4583-b9d8-4d098f0f6008.png)
 
2. Display usage: If you want to know the device’s usage, includes the information of CPU, GPU, Memory, and Battery, make sure "Display CPU/GPU/MEM usage and battery level" toggle is checked. A floating window displays information at right-bottom corner. 

![AsusDebugger_7-3](https://user-images.githubusercontent.com/89904531/154933295-58300366-5de4-4a38-8cc6-f8a6b1a0d243.png)

PS. GPU usage cannot be shown on Tinker Board.

3. Ping test: If you want to test the network connection, can use "Run PING test command" to run ping test
![AsusDebugger_7-4](https://user-images.githubusercontent.com/89904531/154933618-24980ffb-17f1-4b55-9c0f-12648e62b81d.png)
![AsusDebugger_7-5](https://user-images.githubusercontent.com/89904531/154933632-2af4eedf-7fab-4b32-b73f-70aa8c8abbde.png)


## How to use power manager APP? 

CPU(A17) Governor setting is in `/sys/devices/system/cpu/cpufreq/policy0/scaling_governor`, use '**echo**' to change.
EX: `echo ondemand > /sys/devices/system/cpu/cpufreq/policy0/scaling_governor`

`CPU minimum frequency: /sys/devices/system/cpu/cpufreq/policy0/scaling_min_freq`
`CPU maximum frequency: /sys/devices/system/cpu/cpufreq/policy0/scaling_max_freq`

Note: Check available parameter for CPU(A17) in /sys/devices/system/cpu/cpufreq/policy0 before setting.

GPU(T76X) Governor setting: `/sys/class/devfreq/ffa30000.gpu/governor`
`GPU minimum frequency: /sys/class/devfreq/ffa30000.gpu/min_freq`
`GPU maximum frequency: /sys/class/devfreq/ffa30000.gpu/max_fre`q

Note: Check available parameter for GPU(T76X) in `/sys/class/devfreq/ffa30000.gpu` before setting.

## Changing the Android Boot Animation
This instruction is applicable for Tinker Board, Tinker Board S Tinker Board R2.0, Tinker Board 2S with Android 11 OS
1.	Requirements

      a. Type-C USB cable

      b. bootanimation.zip file 
      You can create a bootanimation.zip by yourself or download it from the Internet.

2.	Connect Tinker Board 2 to PC with Type-C USB cable.

3.	Push bootanimation.zip to Tinker Board 2/S

      `$ adb root`

      `$ adb remount`
 
      `$ adb push bootanimation.zip product/media/bootanimation.zip`
 
      `$ adb reboot`

4.	After reboot, you can get your own Android boot animation.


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
