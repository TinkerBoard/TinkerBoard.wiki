# Tinker Board R2.0 / Tinker Board S R2.0

# Tinker Board 2 / Tinker Board 2S
## Pi Supply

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