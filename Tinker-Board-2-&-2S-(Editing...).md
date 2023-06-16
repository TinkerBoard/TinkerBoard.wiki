# 1. Linux Development

## 1.1 Flash image

### 1.1.1 Boot mode

&nbsp;

### 1.1.2 Flash image

&nbsp;

## 1.2 How to check image version
&nbsp;

## 1.3 How to get the SN
&nbsp;

## 1.4 Resize image/partition
&nbsp;

## 1.5 Changing the boot logo
&nbsp;

## 1.6 Swapfile
&nbsp;

## 1.7 Power management tool
&nbsp;

## 1.8 How to use power manager APP
&nbsp;

## 1.9 How to install OpenCV
&nbsp;

## 1.10 How to control the reserved LED
&nbsp;

## 1.11 How to set WIFI as a Hotspot
&nbsp;

## 1.12 How to run the application at startup
&nbsp;

## 1.13 How to set a script from startup
&nbsp;

# 2. Android development

## 2.1 Build image
&nbsp;
 
## 2.2 Flash image

### 2.2.1 Boot mode
&nbsp;

### 2.2.2 Flash image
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