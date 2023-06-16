# 1. Linux Development

## 1.1 Build image

**Build OS, Kernel & Uboot instruction**

&nbsp;

## 1.2 Flash image

### 1.2.1 Boot mode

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

1. Plug the Jumper on the Maskrom mode.
(force to boot from SD, jump out the eMMC)
2. Flash the Image (any can bootable) to SD card.
3. Plug the SD card to the board.
4. Booting the board.
It would boot up to the RootFS.
5. use either command dd or methods to flash new image file to eMMC(mmcblk1).

&nbsp;

### 1.2.2 Flash image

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

4. Insert the bootable micro SD card into your Tinker Board, then connect the power supply, keyboard, mouse, and monitor to boot up.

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

## 1.3 How to check image version
&nbsp;

## 1.4 How to get the SN
&nbsp;

## 1.5 Resize image/partition
&nbsp;

## 1.6 Changing the boot logo
&nbsp;

## 1.7 Swapfile
&nbsp;

## 1.8 Power management tool
&nbsp;

## 1.9 How to use power manager APP
&nbsp;

## 1.10 How to install OpenCV
&nbsp;

## 1.11 How to control the reserved LED
&nbsp;

## 1.12 How to set WIFI as a Hotspot
&nbsp;

## 1.13 How to run the application at startup
&nbsp;

## 1.14 How to set a script from startup
&nbsp;

# 2. Android development

## 2.1 Build image
&nbsp;
 
## 2.2 Flash image

### 2.2.1 Boot mode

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

1. Plug the Jumper on the Maskrom mode.
(force to boot from SD, jump out the eMMC)
2. Flash the Image (any can bootable) to SD card.
3. Plug the SD card to the board.
4. Booting the board.
It would boot up to the RootFS.
5. use either command dd or methods to flash new image file to eMMC(mmcblk1).

&nbsp;

### 2.2.2 Flash image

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

4. Insert the bootable micro SD card into your Tinker Board, then connect the power supply, keyboard, mouse, and monitor to boot up.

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

## 2.3 How to use adb
&nbsp;

## 2.4 Get log file through adb
&nbsp;

## 2.5 How to get the SN
&nbsp;

## 2.6 How to use ASUS debugger
&nbsp;

## 2.7 Changing the boot logo
&nbsp;

## 2.8 Tinker Config Application
&nbsp;


# 3. Hardware Guide
&nbsp;

# 4. Peripherals Guide

## 4.1 Pi Supply
### 4.1.1 PaPiRus ePaper / eInk Screen HAT for Raspberry Pi
  1. **Enable i2c6 and spi1 in tinker-config then reboot device**　
  2. **Connect to network**
  3. **Sudo apt-get update**
  4. **Install PaPiRus kit as follow steps**
      ````
      # Install dependencies
      sudo apt-get install git bc i2c-tools fonts-freefont-ttf whiptail make gcc -y
      # For Python 2
      sudo apt-get install python-pil python-smbus python-dateutil -y
      # For Python 3
      sudo apt-get install python3-pil python3-smbus python3-dateutil python3-distutils -y
     
      ````
      ````
      git clone --depth=1 https://github.com/PiSupply/PaPiRus.git
      cd PaPiRus
      
      git apply papirus-HAT.diff # for HAT ePaper
      or 
      git apply papirus-PHAT.diff # for PHAT ePaper
      
      # For Python 2
      sudo python setup.py install    # Install PaPirRus python library
      # For Python 3
      sudo python3 setup.py install    # Install PaPirRus python library
      ````

   5. config the screen size 1.44 | 2.0 | 2.7
      ````
      sudo papirus-set [1.44 | 2.0 | 2.7 ]
      or
      sudo papirus-config
      ````

   6.execute the python scipt in PaPiRus/bin

  **Note**
  1. couse of HW limitation, SW1 can't work on HAT, and SW2 can't work on PHAT, board pin 36 is pulled high to 3.3V by HW
  2. need to execute setup.py command every time modify files in PaPiRus
  3. some python script use RPI kit, we don't support it, like papirus-snake and  papirus-can etc.
  4. all modification base on follow link, and just for research, https://github.com/PiSupply/PaPiRus

     [gratis.zip](https://github.com/TinkerBoard/TinkerBoard/files/9702608/gratis.zip)

&nbsp;

### 4.1.2 Pi PoE Switch HAT - Power over Ethernet for Raspberry Pi
  1. **Open the terminal and run the following command**
      ````
     git clone --recursive https://github.com/PiSupply/PiPoE.git
      ````
  2. **Move install_tinker2.sh, removepower_tinkerboard2.py, pipoe_tinkerboard2.service and uninstall_tinkerboard2.sh to the folder PiPoE**
  3. **Execute install_tinker2.sh for installation**
  4. **For uninstallation, please execute uninstall_tinkerboard2.sh**
  5. **Commands for LED controlling**
      ````
      gpio -g mode 86 out
      gpio -g write 86 1
      ````
  6. **This will turn on the green of the dual LED**
      ````
      gpio -g mode 84 out 
      gpio -g mode 87 out 
      gpio -g write 84 1 
      gpio -g write 87 0

      ````
  7. **This will turn on the amber of the dual LED**
      ````
      gpio -g mode 84 out
      gpio -g mode 87 out
      gpio -g write 84 0
      gpio -g write 87 1
      ````
[PiPoE.zip](https://github.com/TinkerBoard/TinkerBoard/files/9856890/PiPoE.zip)

&nbsp;

### 4.1.3 Pi Supply PaPiRus Zero ePaper/eInk pHAT v1.2
  1. **Enable i2c6 and spi1 in tinker-config then reboot device**
  2. **Connect to network**
  3. **Sudo apt-get update**
  4. **Install PaPiRus kit as follow steps**
      ````
      # Install dependencies
      sudo apt-get install git bc i2c-tools fonts-freefont-ttf whiptail make gcc -y
      # For Python 2
      sudo apt-get install python-pil python-smbus python-dateutil -y
      # For Python 3
      sudo apt-get install python3-pil python3-smbus python3-dateutil python3-distutils -y

      git clone --depth=1 https://github.com/PiSupply/PaPiRus.git
      cd PaPiRus

      git apply papirus-HAT.diff # for HAT ePaper
      or 
      git apply papirus-PHAT.diff # for PHAT ePaper

      # For Python 2
      sudo python setup.py install    # Install PaPirRus python library
      # For Python 3
      sudo python3 setup.py install    # Install PaPirRus python library
      ````
      
      ````
      sudo apt-get install libfuse-dev -y

      mkdir /tmp/papirus
      cd /tmp/papirus
      git clone https://github.com/repaper/gratis.git

      cd /tmp/papirus/gratis
      git apply gratis.diff

      make rpi EPD_IO=epd_io.h PANEL_VERSION='V231_G2'
      sudo make rpi-install EPD_IO=epd_io.h PANEL_VERSION='V231_G2'
      sudo systemctl enable epd-fuse.service
      sudo reboot
      ````
  5. **Config the screen size 1.44 | 2.0 | 2.7**
      ````
      sudo papirus-set [1.44 | 2.0 | 2.7 ]
      or
      sudo papirus-config
      ````
  6. **Execute the python scipt in PaPiRus/bin**

  **Note**
  1. Couse of HW limitation, SW1 can't work on HAT, and SW2 can't work on PHAT, board pin 36 is pulled high to 3.3V by HW
  2. Need to execute setup.py command every time modify files in PaPiRus
  3. Some python script use RPI kit, we don't support it, like papirus-snake and  papirus-can etc.
  4. All modification base on follow link, and just for research, https://github.com/PiSupply/PaPiRus

     [gratis.zip](https://github.com/TinkerBoard/TinkerBoard/files/9702611/gratis.zip)

&nbsp;

### 4.1.4 IoT Gateway HAT for Raspberry Pi (868MHz/915MHz) with LoRa®
   IOT LoRa Gateway HAT at Raspberry Pi GPIO Pinout
   |Product | SPI interface ID | Reset GPIO ID|
   |-- | -- | --|
   |Tinker/Tinker S | 2.0 | 167|
   |Tinker 2 | 1.0 | 84|
   |Raspberry Pi 3 | 0.0 | 22|

  1. **Enable spi in tinker-config then reboot**
      ````
      sudo tinker-config
      # Enable spi2 when using Tinker/Tinker S
      # Enable spi1 when using Tinker2
      sudo reboot
      ````
  2. **Copy lorthon_libloragw_modified into device**
  3. **Connect to network**
  4. **Install dependencies as following steps**
      ````
      cd lorthon_libloragw_modified
      # Install pip on python2.7
      sudo python get-pip.py
      # Install cython
      sudo pip install cython
      ````
  5. **Modify library.cfg in lorthon_libloragw_modified/libloragw**
      ````
      nano libloragw/library.cfg
      # The value of PLATFORM represents the config file at libloragw/inc folder, eg iotloragw_tnk2 = inc/iotloragw_tnk2.h
      # For Tinker/Tinker S, set PLATFORM value to iotloragw_tnk
      # For Tinker2, set PLATFORM value to iotloragw_tnk2
      ````
  6. **Build python library**
      ````
      cd lorthon_libloragw_modified
      make
      sudo cp output/lorthon.so /usr/lib/python2.7/lorthon.so
      ````
 7. **Use python with lorthon library**
      ````
      sudo python
      =========== in python ============
      import lorthon
      import time
      lorthon.py_LoRaInit("global_conf.json")
      while True:
          time.sleep(1)
          lorthon.py_LoRaRx()
      ````

  **Note**
  1. Use lora-gateway-reset.sh to trigger gateway reset via gpio
      ````
      # For Tinker/Tinker S
      sudo ./tinker-lora-gateway-reset.sh
      # For Tinker2
      sudo ./tinker2-lora-gateway-reset.sh
      ````
  2. To setup gateway, please follow guide at https://www.mobilefish.com/download/lora/lora_part30.pdf to change global_conf.json
  3. For LoRa raw TX test, please use util_tx_test instead of lorthon
      ````
      cd util_tx_test
      ./util_tx_test -r 1257 -f 915 -k 1 -m LORA -b 125 -s 9 -c 2 -l 9
      ````
  4. All modification based on following links, and just for research https://github.com/galalmounir/lorthon https://github.com/PiSupply/lora_gateway


&nbsp;

# 5. Others
&nbsp;