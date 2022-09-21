# Tinker Board R2.0 / Tinker Board S R2.0

# Tinker Board 2 / Tinker Board 2S
## Pi Supply

### <PaPiRus ePaper / eInk Screen HAT for Raspberry Pi>
  1. **enable i2c6 and spi1 in tinker-config then reboot device**
  2. **connect to network**
  3. **sudo apt-get update**
  4. **install PaPiRus kit as follow steps**
      ````
      $ cd [source code]
      $ make ARCH=arm64 tinker2_defconfig
      $ make ARCH=arm64 rk3399-tinker_board_2.img CROSS_COMPILE=aarch64-linux-gnu- -j8
      ````
      

### <PaPiRus Zero ePaper/eInk pHAT v1.2>