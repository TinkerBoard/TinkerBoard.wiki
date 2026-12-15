# 1. Linux Development

## 1.1 Build image

* Source code:    
   https://github.com/TinkerBoard-Linux/rockchip-linux-manifest/tree/linux5.10-rk356x

### 1.1.1 Kernel 5.10  

   1. **Install Docker environment**

   * Uninstall old versions

   ````
   sudo apt-get remove docker docker-engine docker.io containerd runc
   ````

   * Install Docker Engine – Community

   ````
   sudo apt-get update
   sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common
   curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
   sudo apt-key fingerprint 0EBFCD88
   sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
   sudo apt-get update
   sudo apt-get install docker-ce docker-ce-cli containerd.io
   sudo docker run hello-world
   ````

   **Reference: https://docs.docker.com/engine/install/ubuntu/**

   * Manage Docker as a non-root user
   
   ````
   sudo groupadd docker
   sudo usermod -aG docker $USER
   newgrp docker
   docker run hello-world
   ````

   **Reference: https://docs.docker.com/engine/install/linux-postinstall/**

   2. **Download the source code:**

   ````
   repo init -u https://github.com/TinkerBoard-Linux/rockchip-linux-manifest.git -b linux5.10-rk356x
   ````

   3. **Code compiling**

   * Go to the directory where you have downloaded the code base and execute the script. This will take a while to install the necessary packages on the host and build the Docker image.

   ````
   ./docker_builder/docker-builder-run.sh
   ````

   Once the above is done, you are in the shell of the newly started Docker container as the following. You can start to issue commands as usual.

   ````
   Options to run docker: --privileged --rm -it --volume /mnt/2T-disk/linux5.10-rk356x_0620:/source
   your_usernmae@292c696527f6:/source$
   ````

   * You can issue the following command to build all the images for **Debian**. All the images will be saved in the directory rockdev.
   
   ````
   ./build.sh rockchip_rk3566_tinker_board_3_debain_defconfig
   ./build.sh
   ````

   It will generate a file which named sdcard_full.img and located at [source tree]/rockdev/sdcard_full.img

   * You can issue the following command to build all the images for **Yocto**. All the images will be saved in the directory rockdev.

   ````
   ./build.sh rockchip_rk3566_tinker_board_3_yocto_defconfig
   ./build.sh
   ````

   It will generate a file which named sdcard_full.img and located at [source tree]/rockdev/sdcard_full.img

   4. **Compiling u-boot/Kernel/Debian separately**

   * u-boot

   ````
   ./build.sh uboot
   ````

   It will generate a file which named uboot.img and located at [source tree]/u-boot/uboot.img

   * Kernel

   ````
   ./build.sh kernel
   ````

   It will generate a file which named boot.img and located at [source tree]/kernel/boot.img

   * Debian

   ````
   ./build.sh debian
   ````

   It will generate a file which named linaro-rootfs.img and located at [source tree]/debian/linaro-rootfs.img

   * Yocto

   ````
   ./build.sh yocto
   ````

   It will generate a file which named linaro-rootfs.img and located at [source tree]/ yocto/build/latest/rootfs.img

&nbsp; 

## 1.2 Flash image

### 1.2.1 Booting from external Micro SD card

* **Requirement:**   
• 1 x Micro SD card with at least 8GB capacity   
• 1 x 12~19V, DC 5.5/2.5 power supply   
• 1 x Monitor with HDMI™ cable or Micro USB cable   
• 1 x Keyboard and Mouse set   

* **Setting Up:**  

1. Insert the micro SD card into a Windows® PC.

2. Download the TinkerOS image from the Tinker Board website (https://tinker-board.asus.com/download.html) and burn it into the micro SD card using 
a third-party ISO software, such as Etcher.

3. Insert the bootable micro SD card into your Tinker Board 3, then connect the power supply, keyboard, mouse, and monitor to boot up.

&nbsp;

### 1.2.2 Booting  from  onboard  eMMC (Flash emmc by emmc UMS mode)

* **Requirement:**   
• 1 x Micro USB cable with data transfer function   
• 1 x 12~19V, DC 5.5/2.5 power supply   
• 1 x Monitor with HDMI™ cable or Micro USB cable   
• 1 x Keyboard and Mouse set   

* **Setting Up:** 
1. Keep the dip1 pin of MASK1 to Right  
   
   ![圖片1](https://github.com/TinkerBoard/TinkerBoard/assets/97945168/fd22a46f-656b-4db1-ad8e-ac6cef93d61f)

2. Connect the Tinker Board 3 to a PC using a Micro USB cable.

3. Connect the power adapter to the Tinker Board 3.

4. Download the TinkerOS image from the Tinker Board website (https://tinker-board.asus.com/download. html) and burn it into the Tinker Board 3 using a third-party ISO software, such as Etcher.

5. After the TinkerOS image is successfully burned, disconnect all cables from the Tinker Board 3.

6. Connect the power supply, keyboard, mouse, and monitor to your Tinker Board 3 to boot up.


### 1.2.3 How to recover a failed flash

1. Insert the micro SD card into a Windows® PC.

2. Download the TinkerOS image from the Tinker Board website (https://tinker-board.asus.com/download.html) and burn it into the micro SD card using a third-party ISO software, such as Etcher.

3. Insert the SD card to Tinker Board 3 -> Keep the dip1 pin of MASK1 to Right

   ![圖片2](https://github.com/TinkerBoard/TinkerBoard/assets/97945168/cf8a9f7a-7fb8-4967-8df8-8589fa17cb5d)

4. Connect the Tinker Board 3 to a PC using a Micro USB cable.

5. Connect the power adapter to the Tinker Board 3.

6. Download the TinkerOS image from the Tinker Board website (https://tinker-board.asus.com/download. html) and burn it into the Tinker Board 3 using a third-party ISO software, such as Etcher.

7. After the TinkerOS image is successfully burned, disconnect all cables and remove the sd card from the Tinker Board 3

8. Connect the power supply, keyboard, mouse, and monitor to your Tinker Board 3 to boot up.

&nbsp;

## 1.3 How to Check Image Version

You can issue the following command to get the version of the image.

````
cat /etc/version
````

&nbsp;  

## 1.4 How to Get the SN (PPID)

**Note:** PPID (unique ID for Tinker board)

1. Copy the tinker_3_read_sn.zip file to device.
  
   [tinker_3_read_sn.zip](https://github.com/user-attachments/files/16136134/tinker_3_read_sn.zip)
 
2. Unzip tinker_3_read_sn.zip.

3. You can issue the following command to get the serial number.

````
sudo bash tinker_3_read_sn.sh
````

&nbsp;

## 1.5 Resize image/partition 

**Purpose:**

   Providing a method to create a minimized image from an existing storage and this image is also able to restore back to the storage of the next board.

**The environment:**

 * Board: Tinker Board 3

 * OS: Tinker_Board_3-Debian-Bullseye-v1.0.2-20240612-debug

 * microSD card: With another Debian installed (It could be flashed an image thru Etcher or Win32DiskImager under Windows environment or dd under Linux.)

**Procedures:**

   1. Insert microSD card to the Tinker Board 3
   
   2. Power on the Tinker Board 3 and it would boot from microSD card

   3. Install gparted by the following command: (Ensure the Ethernet/WIFI is workable)

      ![圖片1](https://github.com/user-attachments/assets/f4c36021-1740-4681-891c-39a21275ca8c)   

      ![圖片2](https://github.com/user-attachments/assets/d8b2d60a-ef38-4c47-a970-3c60d132868c)

   4. There’re 3 methods to run Gparted app:
   
      a) Execute it with following command on Terminal:

      ![圖片4](https://github.com/user-attachments/assets/186b8df7-8bd5-49dd-9a6d-5a8b1a7c9b14)


      b) Execute it from “Run Program…” app and key-in “GParted” on the popped-up window:

      ![圖片5](https://github.com/user-attachments/assets/263df170-7ceb-4bc6-9c69-42a83e9845ac)

      c) Execute it from GParted icon as shown below:
      
      ![圖片6](https://github.com/user-attachments/assets/39e1fa63-d70b-4d7e-8816-cc1534081973)

   5. It would pop-up a window to request the permission as below: (the password is **linaro**)

      ![圖片7](https://github.com/user-attachments/assets/6c072e93-1f33-49b9-a7ea-beac85c43465)

   6. Following steps to resize eMMC thru GParted:

      a) Select a partition mmcblk0 (the live partition cannot be resized)

      * Select mmckblk0 which indicates to the eMMC.

      ![圖片8](https://github.com/user-attachments/assets/b17e648b-46b2-4527-a5c5-4b16ed3f8df2)

      b) Click the green arrow

      * Select /dev/mmcblk0p8 and click grey arrow.

      ![圖片9](https://github.com/user-attachments/assets/8f382d25-ad96-41bf-8f35-d81851cbcf18)

      c) Pop-up a resize window

      * You could set the size either one of the ovals.

         (If you set the new size as the minimum size, it might not work. It needs some space to process resizing.)
      
      ![圖片10](https://github.com/user-attachments/assets/87433633-6a24-46d5-a3ee-603e975eeb7e)

      d) After setting resize, it would be like below shown, then click “Resize/Move” to confirm the size

      * After setting the size, click “Resize/Move”.

         (This step just confirms the size, not execute resize yet.)

      ![圖片11](https://github.com/user-attachments/assets/f8b2752a-eb26-429d-bf28-282baa60b5c3)

      e) It would like below, then click another green arrow

      * Click another green arrow.

      ![圖片12](https://github.com/user-attachments/assets/de3b1682-2766-4c20-ae36-9ef63a9b5c27)

      f) Pop-up a warning, and click “Apply” to execute resize

      * Click “Apply” into resize processing.

      ![圖片13](https://github.com/user-attachments/assets/863b6597-07b3-42ed-bd07-7ccf5da0cb68)

      g) Resize is processing

      ![圖片14](https://github.com/user-attachments/assets/44f88345-60dc-4826-a765-5f716369bd23)

      h) Click “Close” to finish the procedure

      ![圖片15](https://github.com/user-attachments/assets/50c2d980-d193-45f2-9647-202c3a7aabc8)

      i) Finally, the eMMC capacity was resized from 14.31GB to 4.88GB

      ![圖片16](https://github.com/user-attachments/assets/bf1fac0c-89c1-4d3e-ad24-5c6ac3f887be)

   7. Now, this eMMC is ready to be created as an image by dd/Win32DiskImager/Etcher.

   8. Then the created image could be restored back to the whole storage of the next board, without resizing the capacity again.

&nbsp;

## 1.6 How to change LOGO

* **For Debian OS**

* **Method 1:**

1. Convert the logo file to 24 bit BMP file. It is recommended to use Window Paint for conversion.

    **Note:** After converting to 24 bit BMP file, the BMP file MUST less than 700K bytes.

2. Rename the BMP file to logo.bmp

3. Copy logo.bmp and rename it to logo_kernel.bmp

4. Replace logo.bmp and logo_kernel.bmp with logo.bmp and logo_kernel.bmp under sourcecode/kernel.

5. Build kernel image and flash kernel image.

&nbsp;

* **Method 2:**

1. Convert the logo file to 24 bit BMP file. It is recommended to use Window Paint for conversion

    **Note:** After converting to 24 bit BMP file, the BMP file MUST less than 700K bytes.

2. Rename the BMP file to logo.bmp

3. Copy logo.bmp to sourcecode/kernel/scripts/

4. Execute the following command on the ubuntu server:

    ````
    ./bmpconvert logo.bmp
    ````

5. You will see the following message after the command is successful
  
   <img width="415" alt="圖片3" src="https://github.com/TinkerBoard/TinkerBoard/assets/97945168/77888ef7-8c66-4a09-b35e-2903fc77ac41">

   Execute follow command to enter fastboot mode

   ````
   adb reboot fastboot
   ````

6. Execute follow command to flash logo.bmp into splash partition

   ````
   fastboot flash splash logo.bmp
   ````

7. Reboot device

&nbsp;

## 1.7 How to create Swapfile

In this example, we will create and activate 1G of swap. To create a bigger swap, replace 1G with the size of the desired swap space.

The steps below show how to add swap space on Debian 11.

1. First create a file which will be used for swap:

   ````
   sudo fallocate -l 1G /swapfile
   ````
2. Only the root user should be able to read and write to the swap file. Issue the command below to set the correct permissions:

   ````
   sudo chmod 600 /swapfile
   ````
3. Use the mkswap tool to set up a Linux swap area on the file:
   
   ````
   sudo mkswap /swapfile
   ````
4. Activate the swap file:

   ````
   sudo swapon /swapfile
   ````

5. To make the change permanent open the /etc/fstab file:
 
   ````
   sudo vim /etc/fstab
   ````
   and paste the following line:

   ````
   /swapfile swap swap defaults 0 0
   ````
6. Verify whether the swap is active using either the swapon or free command as shown below:

   ````
   sudo swapon --show
   ````

   ````
   Output
   NAME      TYPE  SIZE   USED PRIO
   /swapfile file 1024M   0B   -2
   ````

   ````
   sudo free -h
   ````

   ````
   Output
                  total        used        free      shared  buff/cache   available
   Mem:           3.8Gi        162Mi       3.4Gi      4.0Mi    279Mi        3.6Gi
   Swap:          1.0Gi                    0B         1.0Gi    

   ````

**Reference link: https://linuxize.com/post/how-to-add-swap-space-on-debian-10/**

&nbsp;

## 1.8 Power management tool

1. Open a terminal in full screen mode and run the following command:
   
   ````
   tinker-power-management
   ````

2. Adjust CPU or GPU Governor:
	
   a. Press 'C' or 'G' to open the menu. 'C' is for CPU Governor and 'G' is for GPU Governor. 
      There are 4 options to select: "auto", "manual", "powersave", and "performance".

   b. Use the left or right arrow key to select. Option selected is shown in bold.
   Press the space bar to confirm, or press 'q' to cancel. 

3. Adjust CPU frequency:
	
   a. Follow Step 2 above to adjust CPU or GPU Governor to "manual"

   b. Take CPU as example:
      When CPU Governor = manual, options for CPU frequency adjustment will be highlighted.
      There are 2 options: "min.freq for A55" and "max.freq for A55".
      Use the arrow keys to select. Option selected is shown in bold.
      Press the space bar to confirm and open the selected CPU frequency menu.
      *Follow step 2. to adjust CPU or GPU Governor.

   c. Once the frequency menu is shown
      Use the left or right arrow key to select. Option selected is shown in bold.
      Press the space bar to confirm, or press 'Q' to cancel. 
      *Frequency menu needs to be confirmed or closed before adjusting CPU or GPU Governor again.

4. Press "Ctrl" + "C" to exit Tinker Power Management anytime. 

&nbsp;

## 1.9 How to use power manager APP

* **CPU(A55)** Governor setting is in /sys/devices/system/cpu/cpufreq/policy0/scaling_governor, use 'echo' to change.

   EX: echo ondemand > /sys/devices/system/cpu/cpufreq/policy0/scaling_governor

   CPU(A55) minimum frequency: /sys/devices/system/cpu/cpu0/cpufreq/scaling_min_freq

   CPU(A55) maximum frequency: /sys/devices/system/cpu/cpu0/cpufreq/scaling_max_freq

**Note: Check available parameter for CPU(A55) in /sys/devices/system/cpu/cpu0/cpufreq before setting.**

* **GPU(G52)** Governor setting: /sys/class/devfreq/fde60000.gpu/governor

   GPU minimum frequency: /sys/class/devfreq/fde60000.gpu/min_freq

   GPU maximum frequency: /sys/class/devfreq/fde60000.gpu/max_freq

**Note: Check available parameter for GPU(G52) in /sys/class/devfreq/fde60000.gpu before setting.**

&nbsp;

## 1.10 How to Install OpenCV

1. The OpenCV Python module is available from the Debian repository, so first, use the following command to update the packages list:

   ````
   sudo apt update
   ````
2. And to obtain the OpenCV Python Module, execute the following line in the terminal:

   ````
   sudo apt install python3-opencv
   ````
Reference: https://vegastack.com/tutorials/how-to-install-opencv-on-debian-11/

&nbsp;

## 1.11 How to control the reserved LED

**Use the terminal to enter commands**

* Bright on the reserved led   
   echo 1 > /sys/devices/platform/gpio-leds/leds/rsv-led/brightness

* Bright off the reserved led   
   echo 0 > /sys/devices/platform/gpio-leds/leds/rsv-led/brightness

&nbsp;

## 1.12 How to set WIFI as a Hotspot

1. Install dnsmasq & hostapd package

   ````
   sudo apt install dnsmasq hostapd 
   ````

2. Unzip SoftAP.zip 

   [SoftAP_debian10_20220127.zip](https://github.com/TinkerBoard/TinkerBoard/files/12417090/SoftAP_debian10_20220127.zip)

3. Open terminal and go to SoftAP folder, then

   ````
   chmod 755 Enable_SoftAP.sh Disable_SoftAP.sh 
   ````

4. Enable SoftAP mode：

   ````
   ./Enable_SoftAP.sh 
   default SSID = TinkerSoftAP 
   default Password = 87654321 
   ````

5. Disable SoftAP mode：

   ````
    ./Disable_SoftAP.sh 
   ````

6. You can modify /etc/hostapd/hostapd.conf for your own softap settings. 

   Ex.    
   ssid=TinkerSoftAP    
   wpa_passphrase=87654321   
   channel=6    

   ````
   # For MAC address access-list 
   # 0 = accept unless in deny list, deny_mac_file is used to specify deny list. 
   # 1 = deny unless in accept list, accept_mac_file is used to specify accept list. 
   macaddr_acl=1
   ````

   ````
   # Accept/deny lists are read from separate files (containing list of # MAC addresses, one per line). 
   accept_mac_file=/etc/hostapd/hostapd.accept 
   deny_mac_file=/etc/hostapd/hostapd.deny 
   ````

   After modify hostapd.conf, you need to disable / re-enable softap again.

&nbsp;

## 1.13 How to run the application at startup

Applications can be automatically started in a couple of ways:

1. Via GUI

   a. Click Applications Menu > Settings > Settings Manager and then choose the Session and Startup option

   ![圖片1](https://github.com/TinkerBoard/TinkerBoard/assets/97945168/49935eff-b54b-4161-b06c-34a82af13a4f)

   b. Click “Apllication Autostart”

   ![圖片2](https://github.com/TinkerBoard/TinkerBoard/assets/97945168/9176bd02-013b-4a42-8212-010e62ae7e79)

   c. Add application name by the following item

   ![圖片3](https://github.com/TinkerBoard/TinkerBoard/assets/97945168/e34e818f-5184-4e01-90d5-4b9209129d25)

   d. Click “OK” button to get the following item.

   ![圖片4](https://github.com/TinkerBoard/TinkerBoard/assets/97945168/2b40c2c9-7242-4f23-89f8-198ab3a2fe6d)

2. Via config file

   a. Edit autostart file

   ````
   vim ~/.config/autostart/termianl-xfce4.desktop
   ````

   b. Add application contents

      For example: Execute the xfce4-terminal autostart

   ![圖片5](https://github.com/TinkerBoard/TinkerBoard/assets/97945168/99b48f32-c88b-4d08-9dc5-8a59b5caf2b1)


**Reference link: https://wiki.archlinux.org/title/xfce**

&nbsp;


## 1.14 How to set a script from startup

* **For Debian OS**

**Sample setting for starting up the applications when into Debian**  
This is a sample to print logs into dmesg, to set the applications will automatically run when into the Debian system.

1. Create tb3_start.sh or copy tb3_start.sh file into /usr/local/bin/ folder
      
   ````
   root@linaro-alip:/# vi /usr/local/bin/tb3_start.sh
   #!/bin/bash
   echo "tinker board 3 start up !!" > /dev/kmsg
   ````

2. Setting the permission

   ````
   root@linaro-alip:/# chmod a+x /usr/local/bin/tb3_start.sh
   ````

3. Create tb3-start.service or copy tb3-start.service into /lib/systemd/system/ folder

   ````
   root@linaro-alip:/# sudo vi /lib/systemd/system/tb3-start.service
   [Unit]
   Description=Tinker Board 3 Start up Service
   
   [Service]
   Type=simple
   WorkingDirectory=/usr/local/bin
   ExecStart=/bin/bash /usr/local/bin/tb3_start.sh

   [Install]
   WantedBy=multi-user.target
   ````

4. Execute below command to enable service

   ````
   systemctl enable tb3-start.service
   ````

5. Reboot the Debian system and the message “tinker board 3 start up !!” will be shown on dmesg.

&nbsp;

## 1.15 How to collect log

* **For Debian OS**

1. Open Terminal and text the following command:

   ````
   sudo tar -cvf /home/linaro/Desktop/$(date +'%Y%m%d_%H%M')_log.tar /var/log
   ````

2. Generate the file name like the following example

   ````
   ls ~/Desktop/

   20230908_0313_log.tar
   ````

3. Decompress the tar

   ````
   tar -xvf 20230908_0313_log.tar
   ````
## 1.16 ASUS API Documentation
* ASUS API Programming Guide: 
[Asus_API_Programming_Guide_v1.06_20240516.pdf](https://github.com/user-attachments/files/17674797/Asus_API_Programming_Guide_v1.06_20240516.pdf)
* ASUS EAPI (Library, header files, and sample code): 
[asusapi_1.0.7-1_aarch64-linux-gnu.tgz.zip](https://github.com/user-attachments/files/19628919/asusapi_1.0.7-1_aarch64-linux-gnu.tgz.zip)


&nbsp;



## 1.17 How to switch HDMI or DSI display

The default display is HDMI, you can use the following steps to switch to DSI.

Enable LKW070N13000-V2 touch panel:

Use terminal to modify the /boot/config.txt file and reboot the device.

1. Enable i2c5  
 
````
from #intf:i2c5=off 
to   intf:i2c5=on
````
   
2. Disable HDMI and Enable DSI0

````
from conf:HDMI=on
     conf:DSI0=off

to   conf:HDMI=off
     conf:DSI0=on
````

3. Add panel and touch dtbo

````
from overlay=
to   overlay=i2c5_ilitek dsi_LKW070N13000-V2
````     

&nbsp;

# 2. Android Development
## 2.1 Android Build Instructions

### Android 14

1. **Establish a build environment** 

   Please refer to [Install Docker Engine](https://docs.docker.com/engine/install/) to install Docker engine.

2. **Download the Android source** 

   Please refer to [Installing Repo](https://source.android.com/setup/develop#installing-repo) to install the Repo Launcher and [Downloading the Source](https://source.android.com/setup/build/downloading) to understand how to download the Android source.
 
3. **Initialize a Repo client**

   Run repo init to get the latest version of Repo with its most recent bug fixes. You must specify a URL for the manifest, which specifies where the various repositories included in the Android source are placed within your working directory. For different projects, you must also specify the manifest branch or revision with option "-b REVISION".
   ```
   repo init -u https://github.com/TinkerBoard-Android/rockchip-android-manifest.git -b REVISION
   ```

   Optionally, you can also specify the initial manifest file with "-m NAME.xml" for the specific release for that project.

   ```
   repo init -u https://github.com/TinkerBoard-Android/rockchip-android-manifest.git -b REVISION -m NAME.xml
   ```

   **Android 14:**

   ```
   repo init -u https://github.com/TinkerBoard-Android/rockchip-android-manifest.git -b android14-rockchip
   ```

4. **Download the Android source tree**
   To download the Android source tree to your working directory from the repositories as specified in the default manifest, run:

   ```
   repo sync
   ```

5. **Build Android** 

   Go to the directory where you have downloaded the Android source and execute the script as the following. This will take a while to install the necessary packages on the host, build the Docker image, and start the container:

   ```
   ./docker_builder/docker-builder-run.sh
   ```

   Once it is done, you are in the shell of this newly started Docker container and you are ready to build Android.

   ```
   source build/envsetup.sh
   lunch Tinker_Board_3-userdebug
   ./build.sh -UCKAu
   ```

   The image which is able to be flashed to the board via UMS mode will be stored as the following in the directory where you have downloaded the source:

   ```
   ./rockdev/Image-Tinker_Board_3/Tinker_Board_3-raw.img
   ```

### Android 16

The Android 16 image is built from two source trees: the Android 16 tree provides the system, system_ext and product partitions, and an Android 14 tree provides the vendor-side images (vendor, odm, boot, kernel, dtbo). The two trees are merged automatically at the end of the build. Docker and Repo are installed in the same way as steps 1 and 2 of Android 14 above.

1. **Install Git LFS**

   The Android 16 tree stores Chromium.apk in Git LFS. Without Git LFS you only get a text pointer file and the build fails.

   ```
   sudo apt install git-lfs
   git lfs install
   ```

2. **Download the Android source trees**

   Place the two trees side by side in the **same parent directory**, because the Docker builder mounts that parent directory as `/source`.

   ```
   mkdir -p ~/tinker && cd ~/tinker

   mkdir android16-rockchip && cd android16-rockchip
   repo init -u https://github.com/TinkerBoard-Android/rockchip-android-manifest.git -b android16-rockchip -m tinker_board_3-android16-1.0.1.xml
   repo sync -c -j8
   cd ..

   mkdir android14-rockchip && cd android14-rockchip
   repo init -u https://github.com/TinkerBoard-Android/rockchip-android-manifest.git -b android14-rockchip -m tinker_board_3-android16-1.0.1-vendor.xml
   repo sync -c -j8
   cd ..
   ```

   * The Android 14 tree here is only the vendor part for the Android 16 build (the `-vendor.xml` manifest), not the complete Android 14 release.
   * `Chromium.apk` in the Android 14 tree is a small placeholder file; the real Chromium comes from the Android 16 tree. See the README of the manifest repository for details.
   * If Git LFS was installed after `repo sync`, run `git lfs pull` in `android16-rockchip/vendor/rockchip/common/apps`.

3. **Start the Docker build environment**

   Run the script from the Android 16 tree:

   ```
   cd ~/tinker/android16-rockchip
   ./docker_builder/docker-builder-run.sh
   ```

   You are now in a shell inside the container. The two trees are available as `/source/android16-rockchip` and `/source/android14-rockchip`.

4. **Build Android**

   ```
   cd /source/android16-rockchip
   rkbuild setup -l Tinker_Board_3-userdebug -d rk3566-tinker_board_3 -p /source/android14-rockchip -j 16
   source build/envsetup.sh
   lunch ssi_16_arm64-bp2a-userdebug
   rkbuild_build all 2>&1 | tee build.log
   ```

   Adjust the `-j 16` option of `rkbuild setup` according to the number of CPU cores of your build machine.

   The image which is able to be flashed to the board will be stored as the following in the directory where you have downloaded the Android 16 source:

   ```
   ./rockdev/Image-Tinker_Board_3/update.img
   ```
## 2.2 Flash Image

### 2.2.1 Booting from external Micro SD card

* **Requirement:** 
  * 1 x Micro SD card with at least 8GB capacity
  * 1 x 12~19V, DC 5.5/2.5 power supply
  * 1 x Monitor with HDMI™ cable or Micro USB cable
  * 1 x Keyboard and Mouse set

* **Setting Up:**  
1. Insert the micro SD card into a Windows® PC.

2. Download the TinkerOS image from the Tinker Board website (https://tinker-board.asus.com/download.html) and burn it into the micro SD card using a third-party ISO software, such as Etcher.

3. Insert the bootable micro SD card into your Tinker Board 3, then connect the power supply, keyboard, mouse, and monitor to boot up.

### 2.2.2 Booting  from  onboard  eMMC

* **Requirement:**
  * 1 x Micro USB cable with data transfer function
  * 1 x 12~19V, DC 5.5/2.5 power supply
  * 1 x Monitor with HDMI™ cable or Micro USB cable
  * 1 x Keyboard and Mouse set

* **Setting Up:** 

   **1. Flash emmc by emmc UMS mode**

   1.Keep the dip1 pin of MASK1 to Right

![image](https://github.com/user-attachments/assets/1cf8a9ea-503a-4f54-913b-969ca55311a2)

   2.Connect the Tinker Board 3 to a PC using a Micro USB cable.

   3.Connect the power adapter to the Tinker Board 3.

   4.Download the TinkerOS image from the Tinker Board website (https://tinker-board.asus.com/download. html) and burn it into the Tinker Board 3 using a third-party ISO software, such as Etcher.

   5.After the TinkerOS image is successfully burned, disconnect all cables from the Tinker Board 3.

   6.Connect the power supply, keyboard, mouse, and monitor to your Tinker Board 3 to boot up.

   **2. Flash emmc by SD card UMS mode**

   1.Insert the micro SD card into a Windows® PC.

   2.Download the TinkerOS image from the Tinker Board website (https://tinker-board.asus.com/download.html) and burn it into the micro SD card using a third-party ISO software, such as Etcher.

   3.Insert the SD card to Tinker Board 3 -> Keep the dip1 pin of MASK1 to Right

![image](https://github.com/user-attachments/assets/5f18b402-a676-4b19-97ea-b22f314d260c)

   4.Connect the Tinker Board 3 to a PC using a Micro USB cable.

   5.Connect the power adapter to the Tinker Board 3.

   6.Download the TinkerOS image from the Tinker Board website (https://tinker-board.asus.com/download. html) and burn it into the Tinker Board 3 using a third-party ISO software, such as Etcher.

   7.After the TinkerOS image is successfully burned, disconnect all cables and remove the sd card from the Tinker Board 3

   8.Connect the power supply, keyboard, mouse, and monitor to your Tinker Board 3 to boot up.

## 2.3 How to use adb

1. Prepare an USB micro-B to Type-A cable

2. Enable USB debugging in the device system settings, under Developer options.

3. The Developer options screen is hidden by default. To make it visible, go to Settings > About tablet and tap Build number seven times. Return to the previous screen to find Developer options at the System > Advanced.

4. You can now connect your device with USB. Connect cable micro-B side to Tinker Board 3 and Type-A side to PC.

5. You can verify that your device is connected by check Device Manager.

   ![圖片3](https://github.com/user-attachments/assets/75675f86-e9e0-4cf7-8861-23f871f658e4)

6. If you have ever installed the ASUS_Android_USB_drivers_for_Windows, the device will appear as ASUS Android device.

   ![圖片4](https://github.com/user-attachments/assets/fe120b33-6ce2-4b25-b490-423902ec84cc)

7. Executing adb devices from the android_sdk/platform-tools/ directory. If connected, you'll see the device name listed as a device. The platform-tools can download from android website.

   ![圖片5](https://github.com/user-attachments/assets/6cb5c8ff-9adf-441f-809c-cb3e651fff43)

Ref: Android Debug Bridge (adb)  |  Android Developers (https://developer.android.com/tools/adb)

&nbsp; 

## 2.4 Get log file through adb

* For Logcat:

```
adb logcat > logcat.txt
```
Logcat will save as logcat.txt


* For Kernel:

```
adb shell dmesg > kernel.txt
```
Logcat will save as kernel.txt

Reference:   
https://developer.android.com/studio/command-line/adb   
https://developer.android.com/studio/command-line/logcat

&nbsp;

## 2.5 How to use ASUS debugger

**This file describes behaviors with the new version - AsusdeDugger v3.11**

1. Start AsusDebugger

   You **CAN’T** find AsusDebugger icon in Launcher, now. Please get into it from **"Setting"** Application

   1. In Launcher, You can find Setting APK. Click to start Setting.
   
   2. Click “About tablet” on the bottom of the list of the preference

   <img width="539" alt="1" src="https://github.com/TinkerBoard/TinkerBoard/assets/97945168/f43f2b87-6bb3-4186-95a9-67d8d1958f5a">

   3. Click “Android Version” preference.

   <img width="556" alt="2" src="https://github.com/TinkerBoard/TinkerBoard/assets/97945168/803a5edb-4cc9-4de0-8839-6bf96fb6e200">

   4. Continuously click “Kernel version“ preference 10 times and will start open the AsusDebugger. 

   <img width="494" alt="3" src="https://github.com/TinkerBoard/TinkerBoard/assets/97945168/1494e854-e9ae-4e7c-bf9b-bb8a3b9109f1">

   **Note:** There is a quick way. Please see Section 6

2. Set the configuration of logs

   1. The path of capturing logs is shown at **"Log file location"**, it is default set to **"/sdcard/Logs"**

   2. **"Logcat/kernel/tcpdump rotate number"** is used to decide the number of log rotation. It affects logcat, kernel, and tcpdump. 

   3. **"Logcat/kernel file size"** is used to decide the size of log files. It affects logcat, and kernel. 

   ![4](https://github.com/TinkerBoard/TinkerBoard/assets/97945168/6e61ac01-f3c1-45b9-a7e5-d4deb99a80e2)

3. Start to catch logs

   1. In Debugger, the logcat logs and kernel logs have been separated, if you need **"Enable capture logcat"** and **"Enable capture kernel"**, make sure those toggles are checked.

   ![5](https://github.com/TinkerBoard/TinkerBoard/assets/97945168/3960657b-cb5f-4ddd-b670-3e05113d6cda)

   2. To enable tcpdump log for debugging internet related issue, make sure **"Enable tcpdump"** toggle is checked.

   ![6](https://github.com/TinkerBoard/TinkerBoard/assets/97945168/43598bc3-324f-41d7-b884-2a7faaa46002)

4. Collecting Logs

   1. When a bug is found, please press **"COLLECT LOGS"** button in AsusDebugger. You can describe your findings with short log or simply leave it blank.

   ![7](https://github.com/TinkerBoard/TinkerBoard/assets/97945168/d12173b0-2bd1-431b-af92-ace2846ac471)

   2. AsusDebugger runs dumpstate automatically when you request collecting logs and it will take some time (1~2 minutes) to generate current system state and information.

   ![8](https://github.com/TinkerBoard/TinkerBoard/assets/97945168/3400865f-f6eb-4451-8f67-0cbd3defd402)

   Moreover, AsusDebugger collect logs you captured. Once collecting procedure is done, a dialog will be prompted to inform you of the path of the collected logs as follow. 

   ![9](https://github.com/TinkerBoard/TinkerBoard/assets/97945168/1d8564b7-6b97-4f23-a07b-8b0a4ff0ff49)

5. Output Debugger files

   1. After connecting device to computer, drag the status bar and press **"USB connected"**. Then select **"File transfers"**

   ![10](https://github.com/TinkerBoard/TinkerBoard/assets/97945168/d364fd1a-02c8-4862-a251-e08267c2b229)

   ![11](https://github.com/TinkerBoard/TinkerBoard/assets/97945168/5ad825a0-a71d-4833-8eb7-91232cc88214)

   2. Log files in **/sdcard/logs** are logs for current capture session.

   3. All collected logs go to **/sdcard/Logs_collected/** directory

6. Quickly enter AsusDebugger

   In **Section 3 - "Start to catch logs"**, if any log toggles are enabled, you can see a notification shown the Logging mode is Debugger. You can quickly get into AsusDebugger activity by clicking.

   ![12](https://github.com/TinkerBoard/TinkerBoard/assets/97945168/265cd28e-6d6c-4bd1-84d3-197c53f0d70f)

7. Other function

   1. **Detect reboot**

      If you want to detect whether the device is rebooted, make sure **"Detect reboot"** toggle is checked.

      ![12](https://github.com/TinkerBoard/TinkerBoard/assets/97945168/fda0ee68-4921-4aed-8e1e-a30d59286bfd)

      If detect the device is rebooted, there is a full-screen floating window shown and display timestamp. Remove window by clicking it.

      ![13](https://github.com/TinkerBoard/TinkerBoard/assets/97945168/94f78782-987b-41bd-95a7-1f495dd4637d)

   2. **Display usage** 

      If you want to know the device’s usage, includes the information of CPU, Memory, and Battery, make sure **"Display CPU/GPU/MEM usage and battery level"** toggle is checked. A floating window displays information at right-bottom corner. 

      ![14](https://github.com/TinkerBoard/TinkerBoard/assets/97945168/cb9bf67b-1c82-4391-a612-c0996f7c69a8)

      ![15](https://github.com/TinkerBoard/TinkerBoard/assets/97945168/05dcde03-0609-4892-919c-4a044ebdbf22)

   3. **Ping test**

      If you want to test the network connection, can use **"Run PING test command"** to run ping test

      ![16](https://github.com/TinkerBoard/TinkerBoard/assets/97945168/af56654b-2c41-4fc2-9496-6e452b107f56)

      ![17](https://github.com/TinkerBoard/TinkerBoard/assets/97945168/487272b0-205e-435b-9752-949a81433212)

&nbsp;

## 2.6 Changing the boot logo

### 2.6.1 Changing the boot logo

1. Launch Tinker Config App

   ![圖片1](https://github.com/user-attachments/assets/6f49e452-9350-419d-b8ca-3903e6478686)

2. Press “Boot Logo” button.

   ![圖片2](https://github.com/user-attachments/assets/59afd5c0-9571-4011-9b02-250a1e5a5213)

3. Press “Change Image” button.

   ![圖片3](https://github.com/user-attachments/assets/a20afda2-2c06-4194-9ee6-212280149d87)

4. Select the image(size limit: 233k pixels / 700KB) you want to set, and press “Apply” button.

   ![圖片4](https://github.com/user-attachments/assets/1c9da45c-d3d4-4b8f-8708-905579616f9c)

5. Reboot the device, you can get your own boot logo.

### 2.6.2 Changing the boot animation

1. Requirements
   
   a. Micro USB cable

   b. bootanimation.zip file

   (You can create a bootanimation.zip by yourself or download it from the Internet.)

2. Connect Tinker Board 3 to PC with Micro USB cable.

3. Push bootanimation.zip to Tinker Board 3

   ```
   $ adb root
   $ adb remount
   $ adb push bootanimation.zip /system/media/bootanimation.zip
   $ adb reboot
   ```   

4. After reboot, you can get your own Android boot animation.

&nbsp;

## 2.7 Tinker config application

**Introduction**

Tinker Config is an Android-based application that offers flexibility and an easy way to configure I/O interfaces on 40pin header, the MIPI DSI connector as well as Linux kernel Device tree overlays while using Tinker Board 3.

![圖片1](https://github.com/user-attachments/assets/fc8fe6cf-73f2-42fb-a99b-df3944e8e7f6)

**Prerequisites**

Tinker Board 3 with Android 14 OS v.1.0.1 (or later) installed. For image installation, please visit Tinker Board’s [wiki page](https://github.com/TinkerBoard/TinkerBoard/wiki/User-Guide#flash-image) on Github.   
Optional: hardware accessories such as LED modules, monitors … etc.   
Tinker Config is built-in and can be found in the app list.

![圖片2](https://github.com/user-attachments/assets/68789778-1d99-4381-aace-fdf28e76b54e)

**Features**

* ***Interface:** allows users to configure functions for 40 pin GPIO header. The complete GPIO config table can be found on Github wiki. Below are the supported functions:*    
   >UART Settings: UART0, UART1, UART4   

   >I2C Settings: I2C1, I2C5   

   >AUDIO Settings: I2S3_2CH, SPDIF_8CH   

   >SPI Settings: SPI2 SPI3   

   >PWM Settings: PWM0, PWM1, PWM2, PWM5, PWM7, PWM8   

   >OTHER Settings: XIN32K, AUTO_UMS   

   ![圖片4](https://github.com/user-attachments/assets/5d68cba1-e650-4c9a-93f5-4e55431efd32)

   Reset the all functions to default setting icon:   
   ![圖片5](https://github.com/user-attachments/assets/07859164-9698-4381-8732-84aacaac0191)

   *Note: Changes will not take effect immediately, please reboot the board each time after changes are made.*


* ***Linux Kernel Devicetree Overlays:** For DSI panel and touch support to change configuration.* 

   Device tree blob (DTB) supported include: dsi_LKW070N13000-V2, dsi_in_main_display_LKW070N13000-V2, i2c5_ilitek, mipi2edp_G156HAB02

   ![圖片6](https://github.com/user-attachments/assets/be1b88c3-d640-4ebc-a992-bbfeb8395907)

   *Note: Changes will not take effect immediately, please reboot the board each time after changes are made.*

* ***Application Whitelisting:** allows users to prevent running applications being terminated when out of memory (OOM) occurred. Applications ticked in the Whitelist will be allowed running when OOM.*

   ![圖片7](https://github.com/user-attachments/assets/cd404d4f-401b-42d9-8c1a-76c9c26af4d1)

   *Note: Changes will not take effect immediately, please reboot the board each time after changes are made.*

* ***Power Management:** users can scale the CPU and GPU frequency in order to either save power or enhance improvement. Below are the supported options of power policies:*

   CPU:   
      Governor: interactive, conservative, ondemand, userspace, powersave, performance, schedutil   
      Core Frequency: 408000, 600000, 816000, 1104000, 1416000, 1608000, 1800000

   GPU:   
      Governor: rknpu_ondemand, dmc_ondemand, vop2_ondemand, vdec2_ondemand, venc_ondemand, userspace, powersave, performance, simple_ondemand

   USB:   
      Enable, Disable, and Reset the power of USB3.0 and USB2.0

   ![圖片8](https://github.com/user-attachments/assets/f326c238-c7c2-4dde-9cee-78bd69fa02a9)

   ![圖片9](https://github.com/user-attachments/assets/abf599c2-2cf4-48e2-89cb-9827b2d8bce6)

   ![圖片10](https://github.com/user-attachments/assets/4fb03bbf-e1ef-49d3-91fa-d68f9d8bc39c)

* ***Boot Logo:** This feature allows user to change the image shown when the board is booting.   
Select an image (size limit: 233k pixels / 700KB), click “Change image“, and click “Apply”.*

   ![圖片11](https://github.com/user-attachments/assets/d604d54e-1763-4868-acc5-af7590409b67)

   ![圖片12](https://github.com/user-attachments/assets/28591137-97a3-4ea1-ac5c-b06629398515)

   *Note: Changes will not take effect immediately, please reboot the board each time after changes are made.*

   *The boot image change stays even when the board is reset to factory settings. Please wipe and re-flash the OS image to change boot logo back to default settings.*

* ***Power Scheduling:** Allow users to set a scheduler to boot or shutdown the devices, users can be notified by SMS, email or system notification before the scheduler is triggered.*

   ![圖片13](https://github.com/user-attachments/assets/1cbb67a8-ca32-458f-9f60-abc51662fbdb)

   Add scheduler: Click the “+” icon button at the corner, choose the action, execution time, repeat, and notification and press “Save”. 

   ![圖片14](https://github.com/user-attachments/assets/1918ab07-aeae-4c9f-801d-7c3bb29b8767)

   ***Note: The default status of a new scheduler is disable, please remember to enable it by clicking the toggle button on the right side of the scheduler.***

   Modify scheduler: Click the scheduler to be modified, after setting the scheduler, press “Apply”.   
   Delete scheduler: Click the scheduler to be deleted, then click the delete button.

   ![圖片15](https://github.com/user-attachments/assets/c19f8e7b-58c6-4c70-8b7b-eb3b2887efe2)

   Notification: Enable or disable the notification and set the notify time before the scheduler triggered.

   ![圖片16](https://github.com/user-attachments/assets/77491bbd-88cd-4ed3-a6d7-4ecd13a0a8fa)

   The mail server settings can be set up by clicking the “Set up” button.

   ![圖片17](https://github.com/user-attachments/assets/7ea56c1b-016b-49ab-afd1-d81e8e509c7a)

   History: Shows the scheduler related logs and the reasons for the last shutdown.

   ![圖片18](https://github.com/user-attachments/assets/0db37d7a-387a-49d5-a919-ab16dbe137f0)

&nbsp;

## 2.8 Root Permission Control

> **Enabling root access grants full control of the system. Incorrect operations may cause system instability, data loss, or permanent device damage. Proceed only if you fully understand the risks.**

> > Supported on firmware version v1.0.9(Android 14) and later.

1. Select "Setting" > "About tablet". Scroll down to find "Build number"

![WIN_20250819_11_16_54_Pro](https://github.com/user-attachments/assets/c500cf3e-f603-4b0f-ba39-67bf6363bfbf)

2. Click "Build number" continuously. Until "You are now a developer!" notification pop up.

![WIN_20250819_11_17_21_Pro](https://github.com/user-attachments/assets/4bf352ab-cf20-4613-a730-a6968c6862ea)

3. Select "System" > "Developer options".

![WIN_20250819_11_17_54_Pro](https://github.com/user-attachments/assets/35f1365e-2778-4b40-b105-c4122bb2cb7e)

4. You will see "Get rooted". Enable "Get rooted" to get root permission.

![WIN_20250819_11_18_11_Pro](https://github.com/user-attachments/assets/36189426-d550-44b7-9322-5394572bf424)


## 2.9 Kiosk Setting APP

![WIN_20251014_13_48_28_Pro](https://github.com/user-attachments/assets/5e79bd14-c3d6-4625-80d3-a102126e8ea9)

1. Kiosk mode: Used to enable/disable Kiosk mode. After enabling kiosk mode, the following options can be selected. Leave this page and the settings will be activated. Press Back key or Home Key to leave this page.

   If kiosk mode is enabled, the screen will be locked to a fixed app, or several apps you set.

2. Allowed apps: Used to select apps that can be used and switched in the kiosk mode.

3. Auto launch app: Apps to automatically open after leaving the kiosk setting. Only one can be set.

4. Auto Start: Choose whether to automatically start the auto launch app after restarting the device.

5. Password protection: If you set a password, you need to enter the password to enter the Kiosk Setting app.

6. Show navigation bar in app: Whether the app displays the navigation bar when it is in kiosk mode.

7. Display button: If Item 6 is enabled, you can select the key for the navigation bar to display.

8. Exit gesture: When the app is locked in the foreground, you can exit the app using the exit gesture.



&nbsp;

# 3. Hardware Guide

## 3.1 How to set a serial port console log

Hardware:
* Tinker Board 3

   ![圖片1](https://github.com/user-attachments/assets/283e179d-afe1-430b-bc7e-ab49605dd712)

* Usb serial cable

   ![圖片2](https://github.com/user-attachments/assets/dd24abdc-9f11-4d46-a40c-4d3465e91555)

1. Connect Tinker Board 3 to PC with a USB serial cable

2. On PC, open Putty and select Serial. 

3. The Serial line can be checked from Windows >Device Manager >Ports (COM & LPT). The speed is 1500000 baud.

   ![圖片3](https://github.com/user-attachments/assets/f9b78bfb-0171-4e8b-ae8e-081024dbdd1e)

4. Click the Open button on Putty and power the board, and some boot logs will be printed on Putty from PC:

   ![圖片4](https://github.com/user-attachments/assets/11068c0e-07cf-4200-9186-5200e699c8e8)

&nbsp;

## 3.2 How to use GPIO

### 3.2.1 GPIO config table

| Chip, line | Device Path | Function3 | Function2 | Function1 | GPIO | Pin# | Pin# | GPIO | Function1 | Function2 | Device Path | Chip, line |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | 
| | | | | VCC3.3V_IO | | 1 | 2 | | VCC5V_SYS |  | | |
| 0, 12 | GPIO: /sys/class/gpio/gpio12  I2C: /dev/i2c-1 | | | I2C1_SDL | GPIO0_B4 | 3 | 4 | | VCC5V_SYS |  | | |
| 0, 11 | GPIO: /sys/class/gpio/gpio11  I2C: /dev/i2c-1 | | | I2C1_SCA | GPIO0_B3 | 5 | 6 | | GND |  | | |
| 0, 8 | GPIO: /sys/class/gpio/gpio8 | | CLK32K_IN | CLK32K_OUT0 | GPIO0_B0 | 7 | 8 | GPIO0_C1 | UART0_TX | PWM2_M0 | GPIO: /sys/class/gpio/gpio17   UART: /dev/ttyS0 | 0, 17 |
|  |  |  |  | GND |  | 9 | 10 | GPIO0_C0 | UART0_RX | PWM1_M0 | GPIO: /sys/class/gpio/gpio16   UART: /dev/ttyS0 | 0, 16 |
| 4, 18 | GPIO: /sys/class/gpio/gpio146 |  | PWM14_M1 | SPI3_CLK_M1 | GPIO4_C2 | 11 | 12 | GPIO3_A3 | I2S3_SCLKM0 |  | GPIO: /sys/class/gpio/gpio99 | 3, 3 |
| 4, 19 | GPIO: /sys/class/gpio/gpio147   SPI: /dev/spidev3 |  | PWM15_IR_M1 | SPI3_MOSI_M1 | GPIO4_C3 | 13 | 14 |  | GND |  |  |  |
| 4, 21 | GPIO: /sys/class/gpio/gpio149   SPI: /dev/spidev3 | UART9_TX_M1 | PWM12_M1 | SPI3_MISO_M1 | GPIO4_C5 | 15 | 16 | GPIO0_C7 | UART0_CTSn | PWM0_M1 | GPIO: /sys/class/gpio/gpio23 | 0, 23 |
|  |  |  |  | VCC3.3V_IO |  | 17 | 18 | GPIO0_C4 | UART0_RTSn | PWM5 | GPIO: /sys/class/gpio/gpio20 | 0, 20 |
| 2, 19 | GPIO: /sys/class/gpio/gpio83   SPI: /dev/spidev2 |  |  | SPI2_MOSI_M0 | GPIO2_C3 | 19 | 20 |  | GND |  |  |  |
| 2, 18 | GPIO: /sys/class/gpio/gpio82   SPI: /dev/spidev2 |  |  | SPI2_MISO_M0 | GPIO2_C2 | 21 | 22 | GPIO3_C5 | SPDIF_TX_M1 | PWM15_IR_M0 | GPIO: /sys/class/gpio/gpio117 | 3, 21 |
| 2, 17 | GPIO: /sys/class/gpio/gpio81   SPI: /dev/spidev2 |  |  | SPI2_CLK_M0 | GPIO2_C1 | 23 | 24 | GPIO2_C4 | SPI2_CS0_M0 |  | GPIO: /sys/class/gpio/gpio84   SPI: /dev/spidev2.0 | 2, 20 |
|  |  |  |  | GND |  | 25 | 26 | GPIO2_C5 | SPI2_CS1_M0 |  | GPIO: /sys/class/gpio/gpio85   SPI: /dev/spidev2.1 | 2, 21 |
| 3, 12 | GPIO: /sys/class/gpio/gpio108   I2C: /dev/i2c-5 |  |  | I2C5_SDA_M0 | GPIO3_B4 | 27 | 28 | GPIO3_B3 | I2C5_SCL_M0 |  | GPIO: /sys/class/gpio/gpio107   I2C: /dev/i2c-5 | 3, 11 |
| 4, 22 | GPIO: /sys/class/gpio/gpio150 | UART9_RX_M1 | PWM13_M1 | SPI3_CS0_M1 | GPIO4_C6 | 29 | 30 |  | GND |  |  |  |
| 0, 22 | GPIO: /sys/class/gpio/gpio22 |  | PWM7_IR |  | GPIO0_C6 | 31 | 32 | GPIO3_B2 | UART4_TX_M1 | PWM9_M0 | GPIO: /sys/class/gpio/gpio106   UART: /dev/ttyS4 | 3, 10 |
| 3, 9 | GPIO: /sys/class/gpio/gpio105   PWM: /sys/class/pwm/pwmchip1 |  | PWM8_M0 | UART4_RX_M1 | GPIO3_B1 | 33 | 34 |  | GND |  |  |  |
| 3, 4 | GPIO: /sys/class/gpio/gpio100 |  |  | I2S3_LRCKM0 | GPIO3_A4 | 35 | 36 | GPIO2_B3 | UART1_RX_M0 |  | GPIO: /sys/class/gpio/gpio75   UART: /dev/ttyS1 | 2, 11 |
| 2, 12 | GPIO: /sys/class/gpio/gpio76   UART: /dev/ttyS1 |  |  | UART1_TX_M0 | GPIO2_B4 | 37 | 38 | GPIO3_A6 | I2S3_SDI_M0 |  | GPIO: /sys/class/gpio/gpio102 | 3, 6 |
|  |  |  |  | GND |  | 39 | 40 | GPIO3_A5 | I2S0_SDO_M0 |  | GPIO: /sys/class/gpio/gpio101 | 3, 5 |

* Input control example
  
   ```
   # Export the GPIO pin (For example. pin#11)
   echo 11 > /sys/class/gpio/export
   # Set the GPIO pin to INPUT mode
   echo in > /sys/class/gpio/gpio11/direction
   # Get the value
   cat /sys/class/gpio/gpio11/value
   ```   

* Output control example
  
   ```
   # Export the GPIO pin (For example. pin#11)
   echo 11 > /sys/class/gpio/export
   # Set the GPIO pin to INPUT mode
   echo out > /sys/class/gpio/gpio11/direction
   # Pull the GPIO to HIGH (0 for LOW)
   echo 1 > /sys/class/gpio/gpio11/value
   ``` 

&nbsp;

### 3.2.2 GPIO Driving

| Chip, line | Current | Drive Strength | PWR | Pull | external pull up/down | Name | Physical Pin | Physical Pin | Name | external pull up/down | Pull | PWR | Drive strength | Current | Chip, line |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| | 600mA | *Note2 | 3.3V | | | VCC3V3_40PIN | 1 | 2 | VCC5V0_40PIN | | | 5V | *Note3 | 2A | |
| 0,11 | 3mA | Level 0 *Note1 | 3.3V | up | 2.2K up 3.3V | 40_GP0B3_I2C1_SDA | 3 | 4 | VCC5V0_40PIN | | | 5V | *Note3 | 2A | |
| 0,12 | 3mA | Level 0 *Note1 | 3.3V | up | 2.2K up 3.3V | 40_GP0B4_I2C1_SCL | 5 | 6 | GND | | | 0V | | | |
| 0,8 | 3mA | Level 0 *Note1 | 3.3V | up | 10K up 3.3V | 40_GP0B0_CLK32K_OUT0 | 7 | 8 | 40_GP0C1_UART0_TX | | down | 3.3V | Level 0 *Note1 | 3mA | 0,17 |
| | | | 0V | | | GND | 9 | 10 | 40_GP0C0_UART0_RX | | down | 3.3V | Level 0 *Note1 | 3mA | 0,16 |
| 4,18 | 5mA | Level 1 *Note1 | 3.3V | down | | 40_GP4C2_SPI3_CLK_M1 | 11 | 12 | 40_GP3A3_I2S3_SCLK_M0 | | down | 3.3V | Level 1 *Note1 | 5mA | 3,3 |
| 4,19 | 5mA | Level 1 *Note1 | 3.3V | down | | 40_GP4C3_SPI3_MOSI_M1 | 13 | 14 | GND | | | 0V | | | |
| 4,21 | 5mA | Level 1 *Note1 | 3.3V | down | | 40_GP4C5_SPI3_MISO_M1 | 15 | 16 | 40_GP0C7_UART0_CTSn | | down | 3.3V | Level 0 *Note1 | 3mA | 0,23 |
| | 600mA | *Note2 | 3.3V | | | VCC3V3_40PIN | 17 | 18 | 40_GP0C4_UART0_RTSn | | down | 3.3V | Level 0 *Note1 | 3mA | 0,20 |
| 2,19 | 5mA | Level 1 *Note1 | 3.3V | down | | 40_GP2C3_SPI2_MOSI_M0 | 19 | 20 | GND | | | 0V | | | |
| 4,18 | 5mA | Level 1 *Note1 | 3.3V | down | | 40_GP2C2_SPI3_MISO_M0 | 21 | 22 | 40_GP3C5_SPDIF_TX_M1 | | down | 3.3V | Level 1 *Note1 | 5mA | 3,21 |
| 4,17 | 5mA | Level 1 *Note1 | 3.3V | down | | 40_GP2C1_SPI3_CLK_M0 | 23 | 24 | 40_GP2C4_SPI_CS0_M0 | | down | 3.3V | Level 1 *Note1 | 5mA | 2,20 |
| | | | 0V | | | GND | 25 | 26 | 40_GP2C5_SPI2_CS1_M0 | | down | 3.3V | Level 1 *Note1 | 5mA | 2,21 |
| 3,12 | 5mA | Level 1 *Note1 | 3.3V | up | 2.2K up 3.3V | 40_GP3B4_I2C5_SDA_M0 | 27 | 28 | 40_GP3B3_I2C5_SCL_M0 | 2.2K up 3.3V | up | 3.3V | Level 1 *Note1 | 5mA | 3,11 |
| 4,22 | 5mA | Level 1 *Note1 | 3.3V | down | | 40_GP4C6_SPI3_CS0_M1 | 29 | 30 | GND | | | 0V | | | |
| 0,22 | 3mA | Level 0 *Note1 | 3.3V | up | 10K up 3.3V | 40_GP0C6_PWM7_IR_CN | 31 | 32 | 40_GP3B2_PWM9_M0 | | down | 3.3V | Level 1 *Note1 | 5mA | 3,10 |
| 3,9 | 5mA | Level 1 *Note1 | 3.3V | down | | 40_GP3B1_PWM8_M0 | 33 | 34 | GND | | | 0V | | | |
| 3,4 | 5mA | Level 1 *Note1 | 3.3V | down | | 40_GP3A4_I2S3_LRCK_M0 | 35 | 36 | 40_GP2B3_UART1_RX_M0 | | up | 3.3V | Level 3 *Note1 | 15mA | 2,11 |
| 2,12 | 15mA | Level 3 *Note1 | 3.3V | up | | 40_GP2B4_UART1_TX_M0 | 37 | 38 | 40_GP3A6_I2S3_SDI_M0 | | down | 3.3V | Level 1 *Note1 | 5mA | 3,6 |
| | | | 0V | | | GND | 39 | 40 | 40_GP3A5_I2S3_SDO_M0 | | down | 3.3V | Level 1 *Note1 | 5mA | 3,5 |


**Note1:**
The following data represents the current corresponding to each drive level. GPIO Drvie strength level can be set by SW.
Drive level 0 : 3mA
Drive level 1 : 5mA
Drive level 2 : 10mA
Drive level 3 : 15mA
Drive level 4 : 20mA
Drive level 5 : 25mA

**Note2:**
Total current supports  600mA on Pin1,17 for 3V3 power
 
**Note3:**
Total current supports 2A share on pin 2,4 for 5V power



&nbsp;

### 3.2.3 MRAA library for Android

* MRAA for Java for Tinker Series (Tinker Board, Tinker Board 2, Tinker Board 3, Tinker Edge R, and Tinker Edge T)
[mraa_java_doc.zip](https://github.com/user-attachments/files/18982138/mraa_java_doc.zip)

* Android Archive file for the IO interface of 14 pins on ASUS Tinker Board 3

   [mraa-2.2.1.zip](https://github.com/user-attachments/files/18857163/mraa-2.2.1.zip)

* The apk of Mraa API for Tinker Board 3

   [Tinker3_40Pin_v1.1.zip](https://github.com/user-attachments/files/18406984/Tinker3_40Pin_v1.1.zip)

* Class

| class | constructor | class | constructor |
| --- | --- | --- | --- |
| Gpio | Gpio(int pin_index) | Pwm | Pwm (int pin_index) |
| I2c | I2c (int i2c_index) | Uart | Uart(int uart_index) | 
| Spi | Spi (int spi_index) | Aio | Aio(int adc_index) | 

* **Index Class**

-- GPIO

| Tinker Board | Field | Index Value |
|--- | --- | --- |
| Tinker Board | TINKERBOARD_PIN3	 | 3 |
| Tinker Board | TINKERBOARD_PIN5	 | 5 |
| Tinker Board | TINKERBOARD_PIN7	 | 7 |
| Tinker Board | TINKERBOARD_PIN8	 | 8 |
| Tinker Board | TINKERBOARD_PIN10	 | 10 |
| Tinker Board | TINKERBOARD_PIN11	 | 11 |
| Tinker Board | TINKERBOARD_PIN12	 | 12 |
| Tinker Board | TINKERBOARD_PIN13	 | 13 |
| Tinker Board | TINKERBOARD_PIN15	 | 15 |
| Tinker Board | TINKERBOARD_PIN16	 | 16 |
| Tinker Board | TINKERBOARD_PIN18	 | 18 |
| Tinker Board | TINKERBOARD_PIN19	 | 19 |
| Tinker Board | TINKERBOARD_PIN21	 | 21 |
| Tinker Board | TINKERBOARD_PIN22	 | 22 |
| Tinker Board | TINKERBOARD_PIN23	 | 23 |
| Tinker Board | TINKERBOARD_PIN24	 | 24 |
| Tinker Board | TINKERBOARD_PIN26	 | 26 |
| Tinker Board | TINKERBOARD_PIN27	 | 27 |
| Tinker Board | TINKERBOARD_PIN28	 | 28 |
| Tinker Board | TINKERBOARD_PIN29	 | 29 |
| Tinker Board | TINKERBOARD_PIN31	 | 31 |
| Tinker Board | TINKERBOARD_PIN32	 | 32 |
| Tinker Board | TINKERBOARD_PIN33	 | 33 |
| Tinker Board | TINKERBOARD_PIN35	 | 35 |
| Tinker Board | TINKERBOARD_PIN36	 | 36 |
| Tinker Board | TINKERBOARD_PIN37	 | 37 |
| Tinker Board | TINKERBOARD_PIN38	 | 38 |
| Tinker Board | TINKERBOARD_PIN40	 | 40 |

-- I2C

| TinkerBoard3I2C | Field | Index Value | The Uart Interface |
|--- | --- | --- | --- |
| TinkerBoard3I2C | TINKERBOARD_3_I2C1 | 0 | I2c1 |
| TinkerBoard3I2C | TINKERBOARD_3_I2C5 | 1 | I2c5 |

-- SPI

| TinkerBoard3SPI | Field | Index Value | The Uart Interface |
|--- | --- | --- | --- |
| TinkerBoard3SPI | TINKERBOARD_3_SPI2 | 0 | Spi2 |
| TinkerBoard3SPI | TINKERBOARD_3_SPI3 | 1 | Spi3 |

-- Uart

| TinkerBoard3UART | Field | Index Value | The Uart Interface |
|--- | --- | --- | --- |
| TinkerBoard3UART | TINKERBOARD_3_UART0 | 0 | Uart0 |
| TinkerBoard3UART | TINKERBOARD_3_UART1 | 1 | Uart1 |
| TinkerBoard3UART | TINKERBOARD_3_UART4 | 2 | Uart4 |
| TinkerBoard3UART | TINKERBOARD_3_UART9 | 3 | Uart9 |

-- PWM

| TinkerBoard3PWM | Field | Pin Index Value | The Uart Interface |
|--- | --- | --- | --- |
| TinkerBoard3PWM | TINKERBOARD_3_PWM0 | 1 | PWM0 |
| TinkerBoard3PWM | TINKERBOARD_3_PWM1 | 2 | PWM1 |
| TinkerBoard3PWM | TINKERBOARD_3_PWM2 | 3 | PWM2 |
| TinkerBoard3PWM | TINKERBOARD_3_PWM5 | 4 | PWM5 |
| TinkerBoard3PWM | TINKERBOARD_3_PWM7 | 5 | PWM7 |
| TinkerBoard3PWM | TINKERBOARD_3_PWM8 | 6 | PWM8 |
| TinkerBoard3PWM | TINKERBOARD_3_PWM9 | 7 | PWM9 |
| TinkerBoard3PWM | TINKERBOARD_3_PWM12 | 8 | PWM12 |
| TinkerBoard3PWM | TINKERBOARD_3_PWM13 | 9 | PWM13 |
| TinkerBoard3PWM | TINKERBOARD_3_PWM14 | 10 | PWM14 |
| TinkerBoard3PWM | TINKERBOARD_3_PWM15 | 11 | PWM15 |

* **The mraa API Class for Android**

-- GPIO

| Methods | Parameter| Description | Return |
|--- | --- | --- | --- |
| dir(Dir dir) | Dir | Set input/output | Result |
| readDir() | void | Read input/output dir | Dir |
| read() | void | Set input and read gpio value | 0/1 |
| write(int v) | 0/1 | Set output value | Result |

-- I2C

| Methods | Parameter| Description | Return |
|--- | --- | --- | --- |
| address(short a) | 0x00-0xFF | Set i2c address | Result |
| readByte() | void | Read a byte data form i2c | short |
| writeByte(short b) | Mode | Write a byte data to i2c | Result |
| read(byte[] buf) | byte[] | Read a byte[] data form i2c | read size |
| write(byte[] buf) | byte[] | Write a byte[] data to i2c | Result |
| readReg(short a) | 0x00-0xFF | Read a byte data form i2c addr | short |
| writeReg(short a, short d) | 0x00-0xFF, 0x00-0xFF | Write a byte data to i2c addr | Result |
| readWordReg(short a) | 0x00-0xFF | Read a byte[2] data form i2c addr | int |
| writeWordReg(short a, int d) | 0x00-0xFF, 0x0000-0xFFFF | Write a byte[2] data to i2c addr | Result |
| readBytesReg(short a, byte[] b) | 0x00-0xFF, byte[] | Read a byte[] data form i2c addr | int |

-- PWM

| Methods | Parameter| Description | Return |
|--- | --- | --- | --- |
| period(float s) | 0.0001 - 2.147483 | Set pwm period | Result |
| period_ms(int m) | 1 - 2147 | Set pwm period | Result |
| period_us(int u) | 1 - 2147483 | Set pwm period | Result |
| pulsewidth(float s) | 0.0001 - 2.147483 | Set pwm duty | Result |
| pulsewidth_ms(int m) | 1 - 2147 | Set pwm duty | Result |
| pulsewidth_us(int u) | 1 - 2147483 | Set pwm duty | Result |
| max_period() | void | Get pwm max period | int(us) |
| min_period() | void | Get pwm min period | int(us) |
| read() | void | Get pwm period/duty | 0.0 - 1.0 |
| write(float p) | 0.0 - 1.0 | Set pwm period/duty percentage | Result |
| enable(boolean e) | true/false | dis/enable pwm | Result |

-- SPI

| Methods | Parameter| Description | Return |
|--- | --- | --- | --- |
| defaultConfig() | void | Set mraa default config (mode0,lsb=0,bits=8) | Result |
| mode(Spi_Mode m) | void  | Set spi mode | Result |
| frequency(int f) | int | Set spi frequency max=48000000 | Result |
| lsbmode(boolean l) | true/false | Set spi lsmode | Result |
| bitPerWord(long b) | 8/16 | Set spi bit_pre_word | Result |
| writeByte(short a) | 0x00-0xFF | Write a byte data to spi | int(recv data) |
| writeWord(int a) | 0x0000-0xFFFF | Write a byte[2] data to spi | int(recv data) |
| write(byte[] b) | byte[] | Write a byte[] data to spi | byte[](recv data) |

-- UART

| Methods | Parameter| Description | Return |
|--- | --- | --- | --- |
| setBaudRate(long b) | long  | Set uart baudrate max=150000000 | Result |
| setMode(int bytesize, UartParity parity, int stopbits) | int | Set the transfer mode | Result |
| setFlowcontrol(boolean xonxoff, boolean rtscts) | true/false | Set the flowcontrol | Result |
| setTimeout(int read, int write, int interchar) | -1 - int_max | Set the timeout for read and write operations | Result |
| setNonBlocking(boolean b) | true/false | Set the blocking state for write operations | Result |
| sendBreak(int b) | 0 - max_int | Send a break to the device | Result |
| flush() | void | Flush the outbound data | Result |
| dataAvailable() | void | Check to see if data is available on the device for reading, return immediately | boolean |
| dataAvailable(long timeout) | 1 - int_max  | Check to see if data is available on the device for reading and time out | boolean |
| readStr(int length) | 1 - int_max | Read bytes from the device into a String object | String |
| writeStr(String s) | String | write bytes in String object to a device | int |

-- AIO

| Methods | Parameter| Description | Return |
|--- | --- | --- | --- |
| getBit() | int | Gets the bit value mraa is shifting the analog read to | int |
| read() | void  | Read a value from the AIO pin | long |
| readFloat() | void | Read a value from the AIO pin and return it as a normalized float | float |
| setBit(int bits) | int | Set the bit value which mraa will shift the raw reading from the ADC to | Result |

* **Example for 14 pin hardware interface**

-- GPIO

   ```
   import mraa.*;
   
   // Test GPIO 5 hardware interface
   Gpio gpio5 = new Gpio(TinkerBoard.TINKERBOARD_PIN5.swigValue());
   gpio5.dir(Dir.DIR_OUT);
   gpio5.write(1);
   ```

-- I2C

Enable I2C function by modify /dtoverlay/config.txt. Then, reboot the device.
   - “#intf:i2c1=off” → “intf:i2c1=on”
   - “#intf:i2c5=off” → “intf:i2c5=on”

   ```
   import mraa.*;
   
   // Test I2c5 interface
   I2c i2c = new I2c(TinkerBoard3I2C.TINKERBOARD_3_I2C5.swigValue());
   // Test by ADXL345 accelerometer I2c device
   i2c.address((short) 0x53);
   i2c.writeReg((short)0x01, (short) 0x57);
   try {
       Thread.sleep(1000);
   } catch (InterruptedException e) {
       e.printStackTrace();
   }
   i2c.address((short) 0x50);
   Log.d(TAG, "i2c5 read: 0x" + Integer.toHexString(i2c.readReg((short)0x01)));
   ```

-- PWM

Enable PWMs function by modify /dtoverlay/config.txt. Then, reboot the device.

   - “#intf:pwm0=off” → “intf:pwm0=on”
   - “#intf:pwm1=off” → “intf:pwm1=on”
   - “#intf:pwm2=off” → “intf:pwm2=on”
   - “#intf:pwm5=off” → “intf:pwm5=on”
   - “#intf:pwm7=off” → “intf:pwm7=on”
   - “#intf:pwm8=off” → “intf:pwm8=on”
   - “#intf:pwm9=off” → “intf:pwm9=on”
   - “#intf:pwm12=off” → “intf:pwm12=on”
   - “#intf:pwm13=off” → “intf:pwm13=on”
   - “#intf:pwm14=off” → “intf:pwm14=on”
   - “#intf:pwm15=off” → “intf:pwm15=on”

   ```
   import mraa.*;

   //enable the pwm15 signal
   Pwm pwm = new Pwm(TinkerBoard.TINKERBOARD_PIN6.swigValue());
   pwm.period_us(20000);
   pwm.write((float) 0.5);
   pwm.enable(true);

   // release the pwm signal
   pwm.enable(false);
   pwm.unexport();
   ```

-- SPI

Enable SPI function by modify /dtoverlay/config.txt. Then, reboot the device.
   - “#intf:spi2=off” → “intf:spi2=on”
   - “#intf:spi3=off” → “intf:spi3=on”

   ```
   import mraa.*;
   
   // Test Spi3 interface
   Spi spi = new Spi(TinkerBoard3SPI.TINKERBOARD_3_SPI3.swigValue());
   byte[] recv = spi.write(new byte[]{0x41, 0x61});
   Log.d(TAG, String.format("onCreate: recv[0]=0x%x, recv[1]=0x%x", recv[0], recv[1]));
   ```

-- UART

Enable UARTs function by modify /dtoverlay/config.txt. Then, reboot the device.
   - “#intf:uart0=off” → “intf:uart0=on”
   - “#intf:uart1=off” → “intf:uart1=on”

   ```
   import mraa.*;
   
   // Test Uart0 interface
   Uart uart = new Uart(TinkerBoard3UART.TINKERBOARD_3_UART0.swigValue());
   uart.defaultConfig();
   uart.setBaudRate(115200);
   uart.writeStr("ASUS Tinker Board 3");
   String read = uart.readStr(6);
   Log.d(TAG, "uart read: " + read);
   ```

&nbsp;

### 3.2.4 Sample code for Debian

* Program with python-periphery

   ```
   python3 -m pip install python-periphery
   ```

* GPIO
   - Input control example

   ```
   from periphery import GPIO

   # Open GPIO /dev/gpiochip0 line 11 with input direction
   gpio_in = GPIO("/dev/gpiochip0", 11, "in")
   # Open GPIO /dev/gpiochip0 line 12 with output direction
   gpio_out = GPIO("/dev/gpiochip0", 12, "out")

   value = gpio_in.read()
   gpio_out.write(not value)

   gpio_in.close()
   gpio_out.close()
   ```

* PWM
   - Enable PWMs function by modify /boot/config.txt. Then, reboot the device.
       - “#intf:pwm0=off” → “intf:pwm0=on”
       - “#intf:pwm1=off” → “intf:pwm1=on”
       - “#intf:pwm2=off” → “intf:pwm2=on”
       - “#intf:pwm5=off” → “intf:pwm5=on”
       - “#intf:pwm7=off” → “intf:pwm7=on”
       - “#intf:pwm8=off” → “intf:pwm8=on”
       - “#intf:pwm9=off” → “intf:pwm9=on”
       - “#intf:pwm12=off” → “intf:pwm12=on”
       - “#intf:pwm13=off” → “intf:pwm13=on”
       - “#intf:pwm14=off” → “intf:pwm14=on”
       - “#intf:pwm15=off” → “intf:pwm15=on”

   - Example.

   ```
   from periphery import PWM

   # Open PWM chip 0, channel 10
   pwm = PWM(0, 10)

   # Set frequency to 1 kHz
   pwm.frequency = 1e3
   # Set duty cycle to 75%
   pwm.duty_cycle = 0.75

   pwm.enable()

   # Change duty cycle to 50%
   pwm.duty_cycle = 0.50

   pwm.close()
   ```

* UART
   - Enable UARTs function by modify /boot/config.txt. Then, reboot the device.
      - “#intf:uart0=off” → “intf:uart0=on”
      - “#intf:uart1=off” → “intf:uart1=on”
      - “#intf:uart4=off” → “intf:uart4=on”
      - “#intf:uart9=off” → “intf:uart9=on”

   - Example.

   ```
   from periphery import Serial

   # Open /dev/ttyS0 with baudrate 115200, and defaults of 8N1, no flow control
   serial = Serial("/dev/ttyS0", 115200)

   serial.write(b"Hello World!")

   # Read up to 128 bytes with 500ms timeout
   buf = serial.read(128, 0.5)
   print(buf)

   serial.close()
   ```

* I2C

   - Enable I2C function by modify /boot/config.txt. Then, reboot the device.
      - “#intf:i2c1=off” → “intf:i2c1=on”
      - “#intf:i2c5=off” → “intf:i2c5=on”

   - Example.

   ```
   from periphery import I2C

   # Open i2c-1 controller
   i2c = I2C("/dev/i2c-1")

   # Read byte at address 0x100 of EEPROM at 0x50
   msgs = [I2C.Message([0x01, 0x00]), I2C.Message([0x00], read=True)]
   i2c.transfer(0x50, msgs)
   print("0x100: 0x{:02x}".format(msgs[1].data[0]))

   i2c.close()
   ```

* SPI

   - Enable SPI function by modify /boot/config.txt. Then, reboot the device.
      - “#intf:spi2=off” → “intf:spi2=on”
      - “#intf:spi3=off” → “intf:spi3=on”

   - Example.

   ```
   from periphery import SPI

   # Open spidev2.0 with mode 0 and max speed 1MHz
   spi = SPI("/dev/spidev2.0", 0, 1000000)

   data_out = [0xaa, 0xbb, 0xcc, 0xdd]
   data_in = spi.transfer(data_out)

   print("shifted out [0x{:02x}, 0x{:02x}, 0x{:02x}, 0x{:02x}]".format(*data_out))
   print("shifted in  [0x{:02x}, 0x{:02x}, 0x{:02x}, 0x{:02x}]".format(*data_in))

   spi.close()
   ```
&nbsp;

### 3.2.5 How to configure GPIO as an individual function

Use the terminal and edit the config file.

After saving the edited file, reboot the device to enable new setting.

1. The path of config file: /boot/config.txt

2. The default configuration of 40 pins in config.txt:

   ```
   #intf:uart0=off
   #intf:uart1=off
   #intf:uart4=off
   #intf:uart9=off
   #intf:i2c1=off
   #intf:i2c5=off
   #intf:i2s3_2ch=off
   #intf:spi2=off
   #intf:spi3=off
   #intf:spdif_8ch=off
   #intf:pwm0=off
   #intf:pwm1=off
   #intf:pwm2=off
   #intf:pwm5=off
   #intf:pwm7=off
   #intf:pwm8=off
   #intf:pwm9=off
   #intf:pwm12=off
   #intf:pwm13=off
   #intf:pwm14=off
   #intf:pwm15=off
   #intf:xin32k=off
   ```
3. All configuration with ‘#’ will be set as default function in original device-tree.

   a. To turn on an individual function, remove ‘#’ and set the configuration to on, for example:

      **Edit #intf:uart0=off to intf:uart0=on**

   b. Similarly, to turn off an individual function to GPIO, remove ‘#’ and set the configuration to off, for example:

      **Edit #intf:uart0=off to intf:uart0=off**

   c. If you want to set a configuration back to default function in original device-tree, add ‘#’ at the front of the configuration line.

      **#intf:uart0=off**

&nbsp;

## 3.3 CPU Fan On/Off

1. Fan speed control   
echo 0 > /sys/class/hwmon/hwmon2/fan_speed --> low fan speed   
echo 1 > /sys/class/hwmon/hwmon2/fan_speed --> high fan speed   

2. Fan Power control   
echo 0 > /sys/class/hwmon/hwmon2/fan_power --> turn off fan power   
echo 1 > /sys/class/hwmon/hwmon2/fan_power --> turn on fan power   

**Note:** CPU fan power supply shall be 5V, with current consumption of approximately 0.2A or less.

<img width="625" height="198" alt="下載1" src="https://github.com/user-attachments/assets/340025fe-b3dc-48c5-9cda-07327302bc42" />




