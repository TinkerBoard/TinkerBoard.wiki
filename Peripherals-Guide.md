# Tinker Board R2.0 / Tinker Board S R2.0
## Pi Supply
### <Pi PoE Switch HAT - Power over Ethernet for Raspberry Pi>
  1. **Open the terminal and run the following command**　
      ````
      git clone --recursive https://github.com/PiSupply/PiPoE.git
      ````
  2. **Move install_tinkerboard.sh, removepower_tinkerboard.py, pipoe_tinkerboard.service and uninstall_tinkerboard.sh to the folder PiPoE**
  3. **Execute install_tinker.sh for installation**
  4. **For uninstallation, please execute uninstall_tinkerboard.sh**
  5. **Commands for LED controlling**
      ````
      gpio -g mode 23 out
      gpio -g write 23 1
      ````
  6. **Turn on the green of the dual LED**
      ````
      gpio -g mode 22 out
      gpio -g mode 24 out
      gpio -g write 22 1
      gpio -g write 24 0
      ````
  5. **Turn on the amber of the dual LED**
      ````
      gpio -g mode 22 out
      gpio -g mode 24 out
      gpio -g write 22 0
      gpio -g write 24 1
      ````
  &nbsp;

### <IoT Gateway HAT for Raspberry Pi (868MHz/915MHz) with LoRa®>
  1. **enable spi in tinker-config then reboot**
      ````
      sudo tinker-config
      # Enable spi2 when using Tinker/Tinker S
      # Enable spi1 when using Tinker2
      sudo reboot
      ````
  2. **copy lorthon_libloragw_modified into device**
  3. **connect to network**
  4. **install dependencies as following steps**
      ````
      cd lorthon_libloragw_modified
      # Install pip on python2.7
      sudo python get-pip.py
      # Install cython
      sudo pip install cython
      ````
  5. **modify library.cfg in lorthon_libloragw_modified/libloragw**
      ````
      nano libloragw/library.cfg
      # The value of PLATFORM represents the config file at libloragw/inc folder, eg iotloragw_tnk2 = inc/iotloragw_tnk2.h
      # For Tinker/Tinker S, set PLATFORM value to iotloragw_tnk
      # For Tinker2, set PLATFORM value to iotloragw_tnk2
      ````
  6. **build python library**
      ````
      cd lorthon_libloragw_modified
      make
      sudo cp output/lorthon.so /usr/lib/python2.7/lorthon.so
      ````
 7. **use python with lorthon library**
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
  4. All modification based on following links, and just for research
https://github.com/galalmounir/lorthon
https://github.com/PiSupply/lora_gateway

&nbsp;

# Tinker Board 2 / Tinker Board 2S
## Pi Supply
### <Pi PoE Switch HAT - Power over Ethernet for Raspberry Pi>
  1. **Open the terminal and run the following command**　
      ````
      git clone --recursive https://github.com/PiSupply/PiPoE.git
      ````
  2. **Move install_tinkerboard.sh, removepower_tinkerboard.py, pipoe_tinkerboard.service and uninstall_tinkerboard.sh to the folder PiPoE**
  3. **Execute install_tinker.sh for installation**
  4. **For uninstallation, please execute uninstall_tinkerboard.sh**
  5. **Commands for LED controlling**
      ````
      gpio -g mode 23 out
      gpio -g write 23 1
      ````
  6. **Turn on the green of the dual LED**
      ````
      gpio -g mode 22 out
      gpio -g mode 24 out
      gpio -g write 22 1
      gpio -g write 24 0
      ````
  5. **Turn on the amber of the dual LED**
      ````
      gpio -g mode 22 out
      gpio -g mode 24 out
      gpio -g write 22 0
      gpio -g write 24 1
      ````
  &nbsp;

### <IoT Gateway HAT for Raspberry Pi (868MHz/915MHz) with LoRa®>
  1. **enable spi in tinker-config then reboot**
      ````
      sudo tinker-config
      # Enable spi2 when using Tinker/Tinker S
      # Enable spi1 when using Tinker2
      sudo reboot
      ````
  2. **copy lorthon_libloragw_modified into device**
  3. **connect to network**
  4. **install dependencies as following steps**
      ````
      cd lorthon_libloragw_modified
      # Install pip on python2.7
      sudo python get-pip.py
      # Install cython
      sudo pip install cython
      ````
  5. **modify library.cfg in lorthon_libloragw_modified/libloragw＊*
      ````
      nano libloragw/library.cfg
      # The value of PLATFORM represents the config file at libloragw/inc folder, eg iotloragw_tnk2 = inc/iotloragw_tnk2.h
      # For Tinker/Tinker S, set PLATFORM value to iotloragw_tnk
      # For Tinker2, set PLATFORM value to iotloragw_tnk2
      ````
  6. **build python library**
      ````
      cd lorthon_libloragw_modified
      make
      sudo cp output/lorthon.so /usr/lib/python2.7/lorthon.so
      ````
 7. **use python with lorthon library**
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
  4. All modification based on following links, and just for research
https://github.com/galalmounir/lorthon
https://github.com/PiSupply/lora_gateway

&nbsp;

### <PaPiRus ePaper / eInk Screen HAT for Raspberry Pi>
  1. **enable i2c6 and spi1 in tinker-config then reboot device**
  2. **connect to network**
  3. **sudo apt-get update**
  4. **install PaPiRus kit as follow steps**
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
  5. **config the screen size 1.44 | 2.0 | 2.7**
      ````
      sudo papirus-set [1.44 | 2.0 | 2.7 ]
      or
      sudo papirus-config
      ````
  6. **execute the python scipt in PaPiRus/bin**

  **Note**
  1. couse of HW limitation, SW1 can't work on HAT, and SW2 can't work on PHAT, board pin 36 is pulled high to 3.3V by HW
  2. need to execute setup.py command every time modify files in PaPiRus
  3. some python script use RPI kit, we don't support it, like papirus-snake and  papirus-can etc.
  4. all modification base on follow link, and just for research, https://github.com/PiSupply/PaPiRus


&nbsp;

### <PaPiRus Zero ePaper/eInk pHAT v1.2>
  1. **enable i2c6 and spi1 in tinker-config then reboot device**
  2. **connect to network**
  3. **sudo apt-get update**
  4. **install PaPiRus kit as follow steps**
      ````
      # Install dependencies
      sudo apt-get install git bc i2c-tools fonts-freefont-ttf whiptail make gcc -y
      # For Python 2
      sudo apt-get install python-pil python-smbus python-dateutil -y
      # For Python 3
      sudo apt-get install python3-pil python3-smbus python3-dateutil python3-distutils -y

      git clone --depth=1　https://github.com/PiSupply/PaPiRus.git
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
  5. **config the screen size 1.44 | 2.0 | 2.7**
      ````
      sudo papirus-set [1.44 | 2.0 | 2.7 ]
      or
      sudo papirus-config
      ````
  6. **execute the python scipt in PaPiRus/bin**

  **Note**
  1. couse of HW limitation, SW1 can't work on HAT, and SW2 can't work on PHAT, board pin 36 is pulled high to 3.3V by HW
  2. need to execute setup.py command every time modify files in PaPiRus
  3. some python script use RPI kit, we don't support it, like papirus-snake and  papirus-can etc.
  4. all modification base on follow link, and just for research, https://github.com/PiSupply/PaPiRus

&nbsp;

### <Pi PoE Switch HAT - Power over Ethernet for Raspberry Pi>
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
  6. **Turn on the green of the dual LED**
      ````
      gpio -g mode 84 out 
      gpio -g mode 87 out 
      gpio -g write 84 1 
      gpio -g write 87 0
      ````
  5. **Turn on the amber of the dual LED**
      ````
      gpio -g mode 84 out
      gpio -g mode 87 out
      gpio -g write 84 0
      gpio -g write 87 1
      ````
  &nbsp;

### <IoT Gateway HAT for Raspberry Pi (868MHz/915MHz) with LoRa®>
  1. **enable spi in tinker-config then reboot**
      ````
      sudo tinker-config
      # Enable spi2 when using Tinker/Tinker S
      # Enable spi1 when using Tinker2
      sudo reboot
      ````
  2. **copy lorthon_libloragw_modified into device**
  3. **connect to network**
  4. **install dependencies as following steps**
      ````
      cd lorthon_libloragw_modified
      # Install pip on python2.7
      sudo python get-pip.py
      # Install cython
      sudo pip install cython
      ````
  5. **modify library.cfg in lorthon_libloragw_modified/libloragw＊*
      ````
      nano libloragw/library.cfg
      # The value of PLATFORM represents the config file at libloragw/inc folder, eg iotloragw_tnk2 = inc/iotloragw_tnk2.h
      # For Tinker/Tinker S, set PLATFORM value to iotloragw_tnk
      # For Tinker2, set PLATFORM value to iotloragw_tnk2
      ````
  6. **build python library**
      ````
      cd lorthon_libloragw_modified
      make
      sudo cp output/lorthon.so /usr/lib/python2.7/lorthon.so
      ````
 7. **use python with lorthon library**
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
  4. All modification based on following links, and just for research
https://github.com/galalmounir/lorthon
https://github.com/PiSupply/lora_gateway

&nbsp;

