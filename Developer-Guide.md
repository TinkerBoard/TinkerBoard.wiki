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

## How to check image version?

You can execute the following command to get the version of the image:

`$ cat /etc/version`


## How to get the SN? 

For Tinker Board 2S

1. Copy the tinker_2_read_sn.zip file to device: https://github.com/TinkerBoard/TinkerBoard/files/8109960/tinker_2_read_sn.zip

2. Unzip tinker_2_read_sn.zip and execute the following command to get the serial number: 
`$ sudo bash tinker_2_read_sn.sh`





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

## Setting up a serial port console on Tinker Board 2S

Hardware:

![TinkerBoard2S_serialportconsole_1](https://user-images.githubusercontent.com/89904531/154971537-c9ae65e3-025e-47a2-8d4d-7b3cc9ab05c3.png)

![Tinker Board 2S Block diagram](https://tinker-board.asus.com/images/doc/tb2_qsg_05.jpg)

1.	Connect Tinker Board 2S to PC with a USB serial cable

2.	On PC, open Putty and select Serial. 

3.	The Serial line can be checked from Windows >Device Manager >Ports (COM & LPT). The speed is 115200 baud.

![TinkerBoard2S_serialportconsole_2](https://user-images.githubusercontent.com/89904531/154972496-06c7b06d-6c68-4793-9126-cfc155e5fdf8.png)

4.	Click the Open button on Putty and power the board, and some boot logs will be printed on Putty from PC:


## How to use adb? 

1. Prepare an USB Type-C to Type-A cable

2. Enable USB debugging in the device system settings, under Developer options.

3. The Developer options screen is hidden by default. To make it visible, go to Settings > About tablet and tap Build number seven times. Return to the previous screen to find Developer options at the System > Advanced.

4. You can now connect your device with USB. Connect cable Type-C side to Tinker Board 2 and Type-A side to PC.

5. You can verify that your device is connected by check Device Manager.

![Tinker Board 2_UsingAdb_1](https://user-images.githubusercontent.com/89904531/154975660-5f5d3d0f-264e-4613-b2f9-8ef06c493146.png)

6. If you have ever installed the ASUS_Android_USB_drivers_for_Windows, the device will appear as ASUS Android device.

![Tinker Board 2_UsingAdb_2](https://user-images.githubusercontent.com/89904531/154975793-4028b9d7-286a-4bb0-bd4f-8df0c4872044.png)

7. Executing adb devices from the android_sdk/platform-tools/ directory. If connected, you'll see the device name listed as a device. The platform-tools can download from android website.

![Tinker Board 2_UsingAdb_3](https://user-images.githubusercontent.com/89904531/154975871-002fa24a-07e0-4be7-ba3b-d5fd7a6fa0bb.png)

[Ref: Android Debug Bridge (adb)  |  Android Developers](https://developer.android.com/studio/command-line/adb)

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

**This instruction describes behaviors with the version AsusDebugger v3.10 (supports Android OS)**

**1. Start AsusDebugger**:  Please get into it from "Settings" Application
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


**This instruction describes behaviors with the version AsusDebugger v3.11 (supports Android OS)**
**1. Start AsusDebugger**:  
You CAN’T find AsusDebugger icon in Launcher, now. Please get into it from "Setting" Application
1. In Launcher, You can find Setting APK. Click to start Settings.
2. Click “About tablet” on the bottom of the list of the preference.

![AsusDebugger_v3 11_1](https://user-images.githubusercontent.com/89904531/154978477-b38ddc0e-1625-42f8-866c-e7e658ea08ff.png)

3. Click “Android Version” preference.

![AsusDebugger_v3 11_2](https://user-images.githubusercontent.com/89904531/154978592-5693675a-9cd0-4eff-993f-1205981aecfd.png)

4. Continuously click “Build number“ preference 10 times and the AsusDebugger will start. (P.S.: There is a quick way. Please see Section 6.)

<img width="574" alt="AsusDebugger_v3 11_3" src="https://user-images.githubusercontent.com/89904531/154979491-baed2cd8-a3f3-496b-91e0-3b9d0210deb9.png">

**2. Set the configuration of logs**:
1. The path of capturing logs is shown at "Log file location", it is default set to "/sdcard/Logs"
2. "Logcat/kernel/tcpdump rotate number" is used to decide the number of log rotation. It affects logcat, kernel, and tcpdump. 
3. "Logcat/kernel file size" is used to decide the size of log files. It affects logcat, and kernel. 

![AsusDebugger_v3 11_4](https://user-images.githubusercontent.com/89904531/154978728-b93c85b5-4f5c-42a5-994c-48e731f02fe1.png)

**3. Start to catch logs**:
1. In Debugger, the logcat logs and kernel logs have been separated, if you need "Enable capture logcat" and "Enable capture kernel", make sure those toggles are checked.

![AsusDebugger_v3 11_5](https://user-images.githubusercontent.com/89904531/154979696-767ee390-694a-4b5c-b267-2a8ccc651956.png)

2. To enable tcpdump log for debugging internet related issue, make sure "Enable tcpdump" toggle is checked.

![AsusDebugger_v3 11_6](https://user-images.githubusercontent.com/89904531/154979818-237813d9-acdd-4fe2-aec9-2c12ccae7980.png)

**4. Collecting Logs**:
1. When a bug is found, please press "COLLECT LOGS" button in AsusDebugger. You can describe your findings with short log or simply leave it blank.

![AsusDebugger_v3 11_7](https://user-images.githubusercontent.com/89904531/154979963-7b0421d2-2928-4062-ae1e-af19c3066d1b.png)

2. AsusDebugger runs dumpstate automatically when you request collecting logs and it will take some time (1~2 minutes) to generate current system state and information.

![AsusDebugger_v3 11_8](https://user-images.githubusercontent.com/89904531/154980022-afe7b0ad-7665-4d1b-a674-34540ed3c0b8.png)

Moreover, AsusDebugger collect logs you captured. Once collecting procedure is done, a dialog will be prompted to inform you of the path of the collected logs as follows. 

![AsusDebugger_v3 11_9](https://user-images.githubusercontent.com/89904531/154980213-deac3991-a700-4cb9-b1ad-6d314e52729a.png)

**5. Output Debugger files**:
1. After connecting device to computer, drag the status bar and press "USB connected". Then select "File transfers".

![AsusDebugger_v3 11_10](https://user-images.githubusercontent.com/89904531/154980351-d36679f7-b22c-472c-85a1-981a3c3bfa2a.png)

![AsusDebugger_v3 11_11](https://user-images.githubusercontent.com/89904531/154980398-94db149b-813c-4b1f-bfee-0d94e165ece4.png)

2. Log files in **/sdcard/logs** are logs for current capture session.
3. All collected logs go to **/sdcard/Logs_collected/ ** directory

**6. Quickly enter AsusDebugger**:

In **Section 3 - "Start to catch logs"**, if any log toggles are enabled, you can see a notification shown the Logging mode is Debugger. You can quickly get into AsusDebugger activity by clicking.

![AsusDebugger_v3 11_12](https://user-images.githubusercontent.com/89904531/154980665-bb14cad3-ac2e-4807-99d9-e2d8fcc91365.png)

**7. Other function**:
1. Detect reboot: If you want to detect whether the device is rebooted, make sure "Detect reboot" toggle is checked.

![AsusDebugger_v3 11_13](https://user-images.githubusercontent.com/89904531/154980835-9f1627ea-ee50-4353-99ba-fc87a1c9033f.png)

If detect the device is rebooted, there is a full-screen floating window shown and display timestamp. Remove window by clicking it.
 
![AsusDebugger_v3 11_14](https://user-images.githubusercontent.com/89904531/154980885-6208ae62-3745-41c9-8ba0-2fa427dc7459.png)

2. Display usage: If you want to know the device’s usage, includes the information of CPU, Memory, and Battery, make sure "Display CPU/GPU/MEM usage and battery level" toggle is checked. A floating window displays information at right-bottom corner. 

![AsusDebugger_v3 11_15-1](https://user-images.githubusercontent.com/89904531/154981000-8a60f409-2a8e-4afa-b7b3-a64a7ee234f7.png)
![AsusDebugger_v3 11_15-2](https://user-images.githubusercontent.com/89904531/154981092-f384055c-cf2c-477f-86fe-2629705e8d6f.png)

3. Ping test: If you want to test the network connection, can use "**Run PING test command**" to run ping test

![AsusDebugger_v3 11_16](https://user-images.githubusercontent.com/89904531/154981498-3738157a-e8df-4b2d-a3f1-00ceab044697.png)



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

      ```
      $ adb root
      $ adb remount 
      $ adb push bootanimation.zip product/media/bootanimation.zip 
      $ adb reboot

      ```
4.	After reboot, you can get your own Android boot animation.

## Changing the Boot Logo

**This instruction is for Tinker Board 2S on Android OS**

1. Download and Install Tinker Config App
a.   Tinker Config App: 

[TinkerConfig_1.0.2_20220210.apk.zip](https://github.com/TinkerBoard/TinkerBoard/files/8110293/TinkerConfig_1.0.2_20220210.apk.zip)

b.   Use the following command install app: `$ adb install TinkerConfig_1.0.2_20220210.apk`

2. Launch Tinker Config App

![Tinker Board 2_ChangeBootLogo_1](https://user-images.githubusercontent.com/89904531/154982475-6bb758fc-57af-4eb1-a409-d296f376ab5f.png)

3. Press “Boot Logo” button.

![Tinker Board 2_ChangeBootLogo_2](https://user-images.githubusercontent.com/89904531/154982497-1f22acd3-f013-4b44-92d6-76179bf8dae9.png)

4. Press “Change Image” button.

![Tinker Board 2_ChangeBootLogo_3](https://user-images.githubusercontent.com/89904531/154982505-2f8a8abc-d01c-48ee-8752-c110386917b1.png)

5. Select the image you want to set, and press “Apply” button.

![Tinker Board 2_ChangeBootLogo_4](https://user-images.githubusercontent.com/89904531/154982511-9e8227f8-8fbf-4e8a-bcc3-d3d2e816b20f.png)

6. Reboot the device, and you can get your own boot logo.

## How to configure GPIO as an individual function and the function work? 
**Tinker Board 2S**: 
   * The IO mapping can be found at: https://github.com/TinkerBoard/TinkerBoard/wiki/User-Guide#gpio-config-table-for-tinker-board-2s


  * Class
	  
| class | constructor | class | constructor |
| --- | --- | --- | --- |
| Gpio | Gpio(int pin_index) | Pwm | Pwm (int pin_index) |
| I2c | I2c (int i2c_index) | Uart | Uart(int uart_index) | 
| Spi | Spi (int spi_index)	| --- | --- | 


  * Index Class
	  
| Tinker Board | Field | Index Value |
|--- | --- | --- |
| Tinker Board | TINKERBOARD_PIN3	 | 3 |
| Tinker Board | TINKERBOARD_PIN3	 | 5 |
| Tinker Board | TINKERBOARD_PIN3	 | 7 |
| Tinker Board | TINKERBOARD_PIN3	 | 8 |
| Tinker Board | TINKERBOARD_PIN3	 | 10 |
| Tinker Board | TINKERBOARD_PIN3	 | 11 |
| Tinker Board | TINKERBOARD_PIN3	 | 12 |
| Tinker Board | TINKERBOARD_PIN3	 | 13 |
| Tinker Board | TINKERBOARD_PIN3	 | 15 |
| Tinker Board | TINKERBOARD_PIN3	 | 16 |
| Tinker Board | TINKERBOARD_PIN3	 | 18 |
| Tinker Board | TINKERBOARD_PIN3	 | 19 |
| Tinker Board | TINKERBOARD_PIN3	 | 21 |
| Tinker Board | TINKERBOARD_PIN3	 | 22 |
| Tinker Board | TINKERBOARD_PIN3	 | 23 |
| Tinker Board | TINKERBOARD_PIN3	 | 24 |
| Tinker Board | TINKERBOARD_PIN3	 | 26 |
| Tinker Board | TINKERBOARD_PIN3	 | 27 |
| Tinker Board | TINKERBOARD_PIN3	 | 28 |
| Tinker Board | TINKERBOARD_PIN3	 | 29 |
| Tinker Board | TINKERBOARD_PIN3	 | 31 |
| Tinker Board | TINKERBOARD_PIN3	 | 32 |
| Tinker Board | TINKERBOARD_PIN3	 | 33 |
| Tinker Board | TINKERBOARD_PIN3	 | 35 |
| Tinker Board | TINKERBOARD_PIN3	 | 36 |
| Tinker Board | TINKERBOARD_PIN3	 | 37 |
| Tinker Board | TINKERBOARD_PIN3	 | 38 |
| Tinker Board | TINKERBOARD_PIN3	 | 40 |

* I2c

| TinkerBoard2I2C |	Field |	Index Value | The Uart Interface |
|--- | --- | --- | --- |
| TinkerBoard2I2C | TINKERBOARD_2_I2C6 | 0 | I2c6 |
| TinkerBoard2I2C | TINKERBOARD_2_I2C7 | 1 | I2c7 |

* Spi

| TinkerBoard2UART | Field | Index Value | The Uart Interface |
|--- | --- | --- | --- |
| TinkerBoard2UART | TINKERBOARD_2_SPI1 | 0 | Spi1 |
| TinkerBoard2UART | TINKERBOARD_2_SPI5 | 1	| Spi5 |
 
* Uart

| TinkerBoard2UART | Field | Index Value | The Uart Interface |
|--- | --- | --- | --- |
| TinkerBoard2UART | TINKERBOARD_2_UART0 | 0 | uart0 |
| TinkerBoard2UART | TINKERBOARD_2_UART4 | 1 | uart4 |

* Reference the Mraa API link: http://iotdk.intel.com/docs/master/mraa/python/index.html

TinkerBoard2S_Mraa_lib_for_Debian.zip: https://github.com/TinkerBoard/TinkerBoard/files/8109654/TinkerBoard2S_Mraa_lib_for_Debian.zip


 **How to test the 40 pin functions**

   Gpio
           -> mraa-gpio tools


```
Check mraa-gpio tools functions
root@linaro-alip:/# mraa-gpio --help
Invalid command, options are:
list              List pins
set pin level     Set pin to level (0/1)
setraw pin level  Set pin to level (0/1) via mmap (if available)
get pin           Get pin level
getraw pin        Get pin level via mmap (if available)
monitor pin       Monitor pin level changes
version           Get mraa version and board name

```


```
List 40 GPIO functions
root@linaro-alip:/# mraa-gpio list
01         3V3: 
02          5V: 
03        SDA6: GPIO I2C  
04          5V: 
05        SCL6: GPIO I2C  
06         GND: 
07   TEST_CLK2: GPIO 
08        TXD0: GPIO UART 
09         GND: 
10        RXD0: GPIO UART 
11       RTSN0: GPIO UART 
12   I2S0_SCLK: GPIO 
13      SPI5TX: GPIO SPI  
14         GND: 
15      SPI5RX: GPIO SPI  
16     SPI5CLK: GPIO SPI  
17         3V3: 
18     SPI5CS0: GPIO SPI  
19 SPI1TX,TXD4: GPIO SPI  UART 
20         GND: 
21 SPI1RX,RXD4: GPIO SPI  UART 
22   I2S0_SDO3: GPIO 
23     SPI1CLK: GPIO SPI  
24     SPI1CS0: GPIO SPI  
25         GND: 
26       PWM3A: GPIO PWM  
27        SDA7: GPIO I2C  
28        SCL7: GPIO I2C  
29   I2S0_SDO1: GPIO 
30         GND: 
31   I2S0_SDO2: GPIO 
32        PWM0: GPIO PWM  
33        PWM1: GPIO PWM  
34         GND: 
35     I2S0_FS: GPIO 
36       CTSN0: GPIO UART 
37     SPDIFTX: GPIO 
38   I2S0_SDI0: GPIO 
39         GND: 
40   I2S0_SDO0: GPIO 


```


```

Set the GPIO PIN3
root@linaro-alip:/# sudo mraa-gpio set 3 1    //PIN3 pull high
root@linaro-alip:/# sudo mraa-gpio set 3 0    //PIN3 pull low

```




-> Python3 API



```

root@linaro-alip:/# python3 gpio.py

gpio.py:
=============================================================================
# Example Usage: Toggles GPIO 3 and 5 continuously in an alternative pattern

import mraa
import time

# initialise gpio 3
gpio_1 = mraa.Gpio(mraa.TINKERBOARD_PIN3)

# initialise gpio 5
gpio_2 = mraa.Gpio(mraa.TINKERBOARD_PIN5)

# set gpio 3 to output
gpio_1.dir(mraa.DIR_OUT)

# set gpio 5 to output
gpio_2.dir(mraa.DIR_OUT)

# toggle both gpio's
while True:
    gpio_1.write(1)
    gpio_2.write(0)

    time.sleep(1)

    gpio_1.write(0)
    gpio_2.write(1)

    time.sleep(1)
=============================================================================

```








-> I2c 

     -> Firstly, modify the /boot/config.txt file as following and then reboot to enable I2C6 and I2C7. 



```

##### Hardware Interface Config #####

## Note: uart4 and spi1 are the same pins. Set the latter one while both on. ##

intf:fiq_debugger=on
#intf:uart0=off
#intf:uart4=off
intf:i2c6=on
intf:i2c7=on
#intf:i2s0=off
#intf:spdif=off
#intf:spi1=off
#intf:spi5=off
#intf:pwm0=off
#intf:pwm1=off
#intf:pwm3a=off
#intf:test_clkout2=off

```


-> mraa-i2c tools



```

Check mraa-i2c tools functions
root@linaro-alip:/# mraa-i2c --help
Invalid command, options are:
version                   Get mraa version and board name
list                      List available busses
detect bus                List detected devices on specified bus
get bus device reg        Get value from specified device register
set bus device reg value  Set specified device register to value

```


```

Test by DS3231 RTC device for i2c6
root@linaro-alip:/# sudo mraa-i2c detect 0
00: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- 57 -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- 68 -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
root@linaro-alip:/# sudo mraa-i2c set 0 0x68 0x7 0x3B
Device 68, Register = 07, Value = 3B
root@linaro-alip:/# sudo mraa-i2c get 0 0x68 0x7
Register 0X7 = 0X3B

```




->  Pwm
    -> Firstly, modify the /boot/config.txt file as following and then reboot to enable PWM0, PWM1 and PWM3a.



```
##### Hardware Interface Config #####

## Note: uart4 and spi1 are the same pins. Set the latter one while both on. ##

intf:fiq_debugger=on
#intf:uart0=off
#intf:uart4=off
#intf:i2c6=off
#intf:i2c7=off
#intf:i2s0=off
#intf:spdif=off
#intf:spi1=off
#intf:spi5=off
intf:pwm0=on
intf:pwm1=on
intf:pwm3a=on
#intf:test_clkout2=off

```


-> Python3 API



```

root@linaro-alip:/# python3 pwm.py

pwm.py:
=============================================================================
# Example Usage: Generates PWM0 at a step rate of 0.01 continuously.

import mraa
import time

# initialise PWM
x = mraa.Pwm(mraa.TINKERBOARD_PIN32)

# set PWM period
x.period_us(700)

# enable PWM
x.enable(True)

value= 0.0

while True:
    # write PWM value
    x.write(value)

    time.sleep(0.05)

    value = value + 0.01
    if value >= 1:
        value = 0.0
=============================================================================

```


-> Spi

->    Firstly, modify the /boot/config.txt file as following and then reboot to enable SPI1 and SPI5.





```

##### Hardware Interface Config #####

## Note: uart4 and spi1 are the same pins. Set the latter one while both on. ##

intf:fiq_debugger=on
#intf:uart0=off
#intf:uart4=off
#intf:i2c6=off
#intf:i2c7=off
#intf:i2s0=off
#intf:spdif=off
intf:spi1=on
intf:spi5=on
#intf:pwm0=off
#intf:pwm1=off
#intf:pwm3a=off
#intf:test_clkout2=off

```


-> Python3 API


```

root@linaro-alip:/# python3 spi_loopback.py

spi_loopback.py:
=============================================================================
# Example Usage: Loopbacks data between SPI1 MISO and MOSI 100 times

import mraa as m
import random as rand

# intialise SPI
dev = m.Spi(m.TINKERBOARD_2_SPI1)

for x in range(0,100):
    txbuf = bytearray(4)
    for y in range(0,4):
        txbuf[y] = rand.randrange(0, 256)

    print("txbuf=",txbuf)

    # send and receive data through SPI
    rxbuf = dev.write(txbuf)
    print("rxbuf=",rxbuf)
    if rxbuf != txbuf:
        print("Data mismatch!")
        exit(1)
============================================================================

```

-> Uart

->    Firstly, modify the /boot/config.txt file as following and then reboot to enable UART0 and UART4.




```

##### Hardware Interface Config #####

## Note: uart4 and spi1 are the same pins. Set the latter one while both on. ##

intf:fiq_debugger=on
intf:uart0=on
intf:uart4=on
#intf:i2c6=off
#intf:i2c7=off
#intf:i2s0=off
#intf:spdif=off
#intf:spi1=off
#intf:spi5=off
#intf:pwm0=off
#intf:pwm1=off
#intf:pwm3a=off
#intf:test_clkout2=off

```



-> mraa-uart tools



```

Check mraa-gpio tool functions
root@linaro-alip:/# mraa-uart --help
Usage: mraa-uart { list | dev device } [ baud bps ] [ databits d ] [ parity p ] [ stopbits s ] [ ctsrts mode ] [ send string ] [ recv timeout ] [ show ]

Simple tool to test UART functionality. Needs either list or dev arguments, the others are optional
   list     : lists uarts on the system (non intrusive)
   dev      : select uart device, can be by name, by device name or by index (as listed in list)
   baud     : set the baudrate to given parameter, in bits per second
   parity   : set parity mode to given parameter - can be E, O, or N
   stopbits : set the number of stopbits - can be 1 or 2
   ctsrts   : set CTS/RTS flow control to either on or off
   send     : transmits a string
   recv     : reads data on uart for timeout seconds, and displays the result on stdout
   show     : show settings of selected uart

```


```

List UART device infromation by mraa-uart
root@linaro-alip:/# mraa-uart --help
0. /dev/ttyS0   <undefined>       115200 8N1 (none) (none) 
1. /dev/ttyS4   <undefined>         9600 8N1 (none) XONXOFF

```


```
Test UART0 TX and RX with UART cable and putty app.
// Wait 10 seconds to listen the "HELLO" String from the Host putty.
root@linaro-alip:/# mraa-uart dev 0 baud 115200 recv 10
H
E
L
L
O

// The Host putty console will print "HELLO_SEND" messages.
root@linaro-alip:/# mraa-uart dev 0 baud 115200 send HELLO_SEND

```

![MRAA_UART_PUTTY](https://user-images.githubusercontent.com/89904531/154967679-3ffe2a70-ccc0-4305-bd97-475f993c4d56.png)



-> Python3 API



```

Test UART0 interface by python3 mraa API.
root@linaro-alip:/# python3 uart_send_write.py

uart_send_write.py:
=============================================================================
# Example Usage: Sends some info messages in the form of bytearray and strings
#                along with `X` flag and prints the response from other end.
#                This example requires uart_receiver.py to be running on the
#                other end.

import mraa
import sys

sys.stdout.write("Initializing UART...")
u = mraa.Uart(mraa.TINKERBOARD_2_UART0)
print("...done")

print("Setting UART parameters: baudrate 115200, 8N1, no flow control")
u.setBaudRate(115200)
u.setMode(8, mraa.UART_PARITY_NONE, 1)
#u.setFlowcontrol(False, False)

msg_b = bytearray("Hello, mraa byte array!", "ascii")
print("Sending message as a byte array: '{0}'".format(msg_b))
u.write(msg_b)
# Make sure the message gets out to the line.
# It's generally unnecessary (and performance-degrading) to do this explicitly,
# UART driver normally takes care of that, but it may be useful with specific
# half-duplex endpoints, like Dynamixel servos.
u.flush()

print("...sent, awaiting response...")
while True:
    if u.dataAvailable():
        # We are doing 1-byte reads here
        data_byte = u.readStr(1)
        print(data_byte)

        # Just a two-way half-duplex communication example, "X" is a flag
        if data_byte == "X":
            u.writeStr("Yes, master!")
=============================================================================

```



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
