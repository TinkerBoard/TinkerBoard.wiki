## Flash Image

### For Tinker Board 2/S

1. Booting from external Micro SD card

    **Requirement:**

    • 1 x Micro SD card with at least 8GB capacity

    • 1 x 12~19V, DC 5.5/2.5 power supply

    • 1 x Monitor with HDMI™ cable or USB Type-C® (DP) cable

    • 1 x Keyboard and Mouse set

    **Setting Up:**

    1. Insert the micro SD card into a Windows® PC.

    2. Download the TinkerOS image from the Tinker Board website (https://tinker-board.asus.com/download.html) and burn it into the micro SD card using 
    a third-party ISO software, such as Etcher.

    3. Insert the bootable micro SD card into your Tinker Board 2 / Tinker Board 2S, then connect the power supply, keyboard, mouse, and monitor to boot up.

2. Booting  from  onboard  eMMC

    NOTE: Booting from the onboard eMMC is only available for Tinker Board 2S models with eMMC.

    **Requirement:**

    • 1 x USB Type-C® cable with data transfer function

    • 1 x 12~19V, DC 5.5/2.5 power supply

    • 1 x Monitor with HDMI™ cable or USB Type-C® (DP) cable

    • 1 x Keyboard and Mouse set

    **Setting Up:**

    1.	Connect the Tinker Board 2S to a PC using a USB Type-C® cable.

    2. Connect the power adapter to the Tinker Board 2S.

    3. Download the TinkerOS image from the Tinker Board website (https://tinker-board.asus.com/download. html) and burn it into the Tinker Board 2S using a third-party ISO software, such as Etcher.

    4. After the TinkerOS image is successfully burned, disconnect all cables from the Tinker Board 2S.

    5. Connect the power supply, keyboard, mouse, and monitor to your Tinker Board 2S to boot up.

## GPIO Config Table

### GPIO Config Table for Tinker Board and Tinker Board S:

| Chip,line | Device Path | GPIO number | Function2 | Function1 | GPIO | Pin# | Pin# | GPIO | Function1 | Function2 | GPIO number | Device Path | Chip,line | 
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --- | --- | --- | --- | VCC3.3V_IO | --- |  1   |   2  | --- | VCC5V_SYS | --- | --- | --- | --- |
| 8,4 | GPIO:/sys/class/gpio/gpio252 I2C:/dev/i2c-1 | 252 | --- | I2C1_SDA | GPIO8_A4 | 3 | 4 | --- | VCC5V_SYS | --- | --- | --- | ---|
| 8,5 | GPIO:/sys/class/gpio/gpio253 I2C:/dev/i2c-1 | 253 | --- | I2C1_SCL | GPIO8_A5 | 5 | 6 | --- | GND | --- | --- | --- | ---|
| 0,17 | GPIO:/sys/class/gpio/gpio17	 | 17 | --- | TEST_CLKOUT | GPIO0_C1 | 7 | 8 | GPIO5_B1	 | UART1_TXD | --- | 161 | GPIO:/sys/class/gpio/gpio161 UART:/dev/ttyS1 | 5,9 |
| --- | --- | --- | --- | GND | --- | 9 | 10 | GPIO5_B0	| UART1_RXD | --- | 160 | GPIO:/sys/class/gpio/gpio160 UART:/dev/ttyS1 | 5,8 |
| 5,12 | GPIO:/sys/class/gpio/gpio164 SPI:/dev/spidev0 UART:/dev/ttyS4 | 164 | UART4_CTSN | SPI0_CLK | GPIO5_B4 | 11 | 12 | GPIO6_A0 | I2S_SCLK	| 184 | GPIO:/sys/class/gpio/gpio184 | --- | 6,0 |
| 5,14 | GPIO:/sys/class/gpio/gpio166 SPI:/dev/spidev0 UART:/dev/ttyS4 | 166 | UART4_TXD | SPI0_TXD | GPIO5_B6 | 13 | 14 | --- | GND | --- | --- | --- | ---| --- | 
| 5,15 | GPIO:/sys/class/gpio/gpio167 SPI:/dev/spidev0 UART:/dev/ttyS4 | 167 | UART4_RXD | SPI0_RXD | GPIO5_B7 | 15 | 16 | GPIO5_B2 | UART1_CTSN | --- | 162 | GPIO:/sys/class/gpio/gpio162 UART:/dev/ttyS1 | 5,10 |
| --- | --- | --- | --- | VCC3.3V_IO | --- | 17 | 18 | GPIO5_B3 | UART1_RTSN | --- | 163 | GPIO:/sys/class/gpio/gpio163 UART:/dev/ttyS1 | 5,11 |
| 8,9 | GPIO:/sys/class/gpio/gpio257 SPI:/dev/spidev2 | 257 | --- | SPI2_TXD | GPIO8_B1 | 19 | 20 | --- | GND | --- | --- | --- | --- |
| 8,8 | GPIO:/sys/class/gpio/gpio256 SPI:/dev/spidev2 | 256 | --- | SPI2_RXD | GPIO8_B0 | 21 | 22 | GPIO5_C3 | --- | --- | 171 | GPIO:/sys/class/gpio/gpio171 | 5,19 |
| 8,6 | GPIO:/sys/class/gpio/gpio254 SPI:/dev/spidev2 | 254 | --- | SPI2_CLK | GPIO8_A6 | 23 | 24 | GPIO8_A7 | SPI2_CSN0 | --- | 255 | GPIO:/sys/class/gpio/gpio255 SPI:/dev/spidev2.0 | 8,7 |
| --- | --- | --- | --- | GND | --- | 25 | 26 | GPIO8_A3 | SPI2_CSN1 | --- | 251 | 	GPIO:/sys/class/gpio/gpio251 SPI:/dev/spidev2.1 | 8,3 |
| 7,17 | GPIO:/sys/class/gpio/gpio233 I2C:/dev/i2c-4 | 233 | --- | I2C4_SDA | GPIO7_C1 | 27 | 28 | GPIO7_C2 | I2C4_SCL | --- | 234 | GPIO:/sys/class/gpio/gpio234 I2C:/dev/i2c-4 | 7,18 |
| 5,13 | GPIO:/sys/class/gpio/gpio165 SPI:/dev/spidev0.0 | 165 | UART4_RTSN | SPI0_CSN0 | GPIO5_B5 | 29 | 30 | --- | GND | --- | --- | --- | --- |
| 5,16 | GPIO:/sys/class/gpio/gpio168 SPI:/dev/spidev0.1 | 168 | --- | SPI0_CSN1 | GPIO5_C0 | 31 | 32 | GPIO7_C7 | UART2_TXD | PWM | 239 | GPIO:/sys/class/gpio/gpio239 UART:/dev/ttyS2 PWM:/sys/class/pwm/pwmchip3 | 7,23 |
| 7,22 | GPIO:/sys/class/gpio/gpio238 UART:/dev/ttyS2 PWM:/sys/class/pwm/pwmchip2 | 238 | PWM2 | UART2_RXD | GPIO7_C6 | 33 | 34 | --- | GND | --- | --- | --- | --- |
| 6,1 | GPIO:/sys/class/gpio/gpio185 | 185 | --- | I2S_LRCKRX | GPIO6_A1 | 35 | 36 | I2S_LRCKRX | UART3_RXD | --- | 233 | GPIO:/sys/class/gpio/gpio223 UART:/dev/ttyS3 | 7,7 |
| 7,8 | GPIO:/sys/class/gpio/gpio224 UART:/dev/ttyS3 | 224 | --- | UART3_TXD  | GPIO7_B0 | 37 | 38 | GPIO6_A3 | I2S_SDI | --- | 187 | GPIO:/sys/class/gpio/gpio187 | 6,3 |
| --- | --- | --- | --- | GND | --- | 39 | 40 | GPIO6_A4 | I2S_SDO0 | --- | 188 | GPIO:/sys/class/gpio/gpio188 | 6,4 |

### GPIO Config Table for Tinker Board 2S:

| Chip,line | Device Path | Function2 | Function1 | GPIO| Pin# | Pin# | GPIO | Function1 | Function2 | Device Path |  Chip,line | 
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | 
| --- | --- | --- | VCC3.3V_IO | --- | 1 | 2 | --- | VCC5V_SYS | --- | --- | --- |
| 2,9 | GPIO: /sys/class/gpio/gpio73 I2C: /dev/i2c-6 | --- | I2C6_SDA | GPIO2_B1 | 3 | 4 | --- | VCC5V_SYS | --- | --- | --- |
| 2,10 | GPIO: /sys/class/gpio/gpio74 I2C: /dev/i2c-6 | --- | I2C6_SCL | GPIO2_B2 | 5 | 6 | --- | GND | --- | --- | --- |
| 0,8 | GPIO: /sys/class/gpio/gpio8	 | --- | TEST_CLKOUT2 | GPIO2_B0 | 7 | 8 | GPIO2_C1 | UART0_TXD | --- | GPIO: /sys/class/gpio/gpio81 UART: /dev/ttyS0 | 2,17 |
| --- | --- | --- |GND | --- | 9 | 10 | GPIO0_C0 | UART0_RXD | --- | GPIO: /sys/class/gpio/gpio80 UART: /dev/ttyS0 | 2, 16 |
| 2,19 | GPIO: /sys/class/gpio/gpio83 UART: /dev/ttyS0 | --- | UART0_RTSN | GPIO2_C3 | 11 | 12 | GPIO3_D0 | I2S0_SCLK | --- | GPIO: /sys/class/gpio/gpio120	| 3,24 |
| 2,21 | GPIO: /sys/class/gpio/gpio85 SPI: /dev/spidev5 | --- | SPI5_TX | GPIO2_C5 | 13 | 14 | --- | GND | --- | --- | --- |
| 2,20 | GPIO: /sys/class/gpio/gpio84 SPI: /dev/spidev5 | --- | SPI5_RX | GPIO2_C4 | 15 | 16 | GPIO2_C6 | SPI5_CLK | --- | GPIO: /sys/class/gpio/gpio86 SPI: /dev/spidev5 | 2,22 |
| --- | --- | --- | VCC3.3V_IO | --- | 17 | 18 | GPIO2_C7 | SPI5_CSN | --- | GPIO: /sys/class/gpio/gpio87 SPI: /dev/spidev5.0 | 2, 23 |
| 1,8 | GPIO: /sys/class/gpio/gpio40 SPI: /dev/spidev1 UART: /dev/ttyS4 | UART4_TXD | SPI1_TXD | GPIO1_B0 | 19 | 20 | --- | GND | --- | --- | --- |
| 1,7 | GPIO: /sys/class/gpio/gpio39 SPI: /dev/spidev1 UART: /dev/ttyS4 | UART4_RXD | SPI1_RXD | GPIO1_A7 | 21 | 22 | GPIO3_D4 | I2S0_SDO3 | --- | GPIO: /sys/class/gpio/gpio124 | 3,28 |
| 1,9 | GPIO: /sys/class/gpio/gpio41 SPI: /dev/spidev1 | --- | SPI1_CLK | GPIO1_B1 | 23 | 24 | GPIO1_B2 | SPI1_CSN | --- | GPIO: /sys/class/gpio/gpio42 SPI: /dev/spidev1.0 | 1,10 |
| --- | --- | --- | GND | --- | 25 | 26 | GPIO0_A6 | PWM3A_IR | --- | GPIO: /sys/class/gpio/gpio6 PWM: /sys/class/pwm/pwmchip3 | 0,6 |
| 2,7 | GPIO: /sys/class/gpio/gpio71 I2C: /dev/i2c-7 | --- | I2C7_SDA | GPIO2_A7 | 27 | 28| GPIO2_B0 | I2C7_SCL | --- | GPIO: /sys/class/gpio/gpio72 I2C: /dev/i2c-7 | 2,8 |
| 3,30 | GPIO: /sys/class/gpio/gpio126 | --- | I2S0_SDO1 | GPIO3_D6 | 29 | 30 | --- | GND | --- | --- | --- |
| 3,29 | GPIO: /sys/class/gpio/gpio125 | --- | I2S0_SDO2 | GPIO3_D5 | 31 | 32 | GPIO4_C2 | PWM0 | --- | GPIO: /sys/class/gpio/gpio146 PWM: /sys/class/pwm/pwmchip0 | 4,18 |
| 4,22 | GPIO: /sys/class/gpio/gpio150 PWM: /sys/class/pwm/pwmchip1 | --- | GPIO4_C6 | 33 | 34 | --- | GND | --- | --- | --- |
| 3,25 | GPIO: /sys/class/gpio/gpio121 | --- | I2S0_FS | GPIO3_D1 | 35 | 36 | GPIO2_C2 | UART0_CTSN | --- | GPIO: /sys/class/gpio/gpio82 UART: /dev/ttyS0 | 2,18 |
| 4,21 | GPIO: /sys/class/gpio/gpio149 | --- | SPDIF_TX | GPIO4_C5 | 39 | 40 | GPIO3_D7 | I2S0_SDO0 | --- | GPIO: /sys/class/gpio/gpio127 | 3,31 |


## Sample code for controlling GPIO
### Tinker Board and Tinker Board S:

For GPIO API, please refer to the documentation on the Tinker Board website: https://tinker-board.asus.com/doc_tbs.html#gpio

WiringPi C: https://github.com/TinkerBoard/gpio_lib_c

WiringPi Python: https://github.com/TinkerBoard/gpio_lib_python

### Tinker Board 2S:
**C:**

C is a general-purpose, imperative computer programming language, supporting structured programming, lexical variable scope and recursion, while a static type system prevents many unintended operations.

Ps: The GPIO WiringPi for C library has been installed in Tinker Board 2S by deafult. Step 1 and 2 can be ignored.

1. Navigate to folder

`cd /usr/local/share/gpio_lib_c_rk3399`

2. Install C GPIO library for Tinker Board 2

`sudo ./build`

3. Check install success or not

`gpio readall`

![Tinker 2S_GPIO](https://user-images.githubusercontent.com/89904531/154948131-d2750741-b174-4a2a-add4-d81e8bfe6945.png)

4. Reference codes

There’re few sample codes under this folder

`/usr/local/share/gpio_lib_c_rk3399/examples`

To make a simple script create a file with ‘nano blink.c’ and input the following code.

Sample LED blink: Please reference the pin map results about gpio readall.

 - GPIO

```
#include <stdio.h>

#include <wiringPi.h>


// LED Pin - wiringPi pin 30 is GPIO2A7 71.

#define LED     30

int main (void)

{

  printf ("Tinker board 2 blink\n") ;

  wiringPiSetup () ;

  pinMode (LED, OUTPUT) ;


  for (;;)

  {

    digitalWrite (LED, HIGH) ;  // On

    delay (500) ;               // mS

    digitalWrite (LED, LOW) ;   // Off

    delay (500) ;

  }

  return 0 ;


}

```

To run the script run the command:

`sudo gcc -o blink blink.c -lwiringPi`

To run the newly compiled led run the command ‘`sudo ./blink`’ 

.sh file for Tinker_2S_Test_input_gpio: https://github.com/TinkerBoard/TinkerBoard/files/8109019/Tinker_2S_Test_input_gpio.zip


**I2C wiringPi for C library**: 


Firstly, modify the /boot/config.txt file as following and then reboot to enable I2C6 (wiringPi only support 1 I2C interface).

```
##### Hardware Interface Config #####

## Note: uart4 and spi1 are the same pins. Set the latter one while both on. ##

intf:fiq_debugger=on
#intf:uart0=off
#intf:uart4=off
intf:i2c6=on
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
*    Compiler the followng sample codes for DS3231 RTC device

```
1. Sample codes ds3231.c
==============================================================
#include <wiringPi.h>
#include <wiringPiI2C.h>  
#include <stdio.h>
 
#define DS3231_Address 0x68
//seconds,minutes,hours,weekdays,days,months,yeas
char  buf[]={0x00,0x00,0x22,0x06,0x27,0x12,0x19};
char  *str[]  ={"SUN","Mon","Tues","Wed","Thur","Fri","Sat"};
int fd,i;
 
void pcf8563SetTime()
{
    for(i = 0;i < 7;i++)
    {
        wiringPiI2CWriteReg8(fd,i,buf[i]);
    }
}
 
void pcf8563ReadTime() 
{   
    for(i = 0;i < 7;i++)
    {
        buf[i] = (char)wiringPiI2CReadReg8(fd,i);
    }
} 
 
int main(int argc, char **argv)  
{  
    if(wiringPiSetup() < 0)return 1;  
       fd = wiringPiI2CSetup(DS3231_Address);
    printf("DS3231 Test Program ...\n\n"); 
 
    pcf8563SetTime(); 
    while(1)  
    {  
           pcf8563ReadTime();
        buf[0] = buf[0]&0x7F; //sec
        buf[1] = buf[1]&0x7F; //min
        buf[2] = buf[2]&0x3F; //hour
        buf[3] = buf[3]&0x07; //week
        buf[4] = buf[4]&0x3F; //day
        buf[5] = buf[5]&0x1F; //mouth
        //year/month/day
        printf("20%02x/%02x/%02x  ",buf[6],buf[5],buf[4]);
        //hour:minute/second
        printf("%02x:%02x:%02x  ",buf[2],buf[1],buf[0]);
        //weekday
        printf("%s\n",str[(unsigned char)buf[3]]);
        delay(1000); 
    } 
    return 0;  
}
==============================================================

```
1. Compiler sample code by wiringPi library and then get the ds3231 binary file
  
` $ gcc -o ds3231 ds3231.c -lwiringPi`

2. Execute the ds3231 file to get the RTC time

` $ ./ds3231`

.C file of ds3231: https://github.com/TinkerBoard/TinkerBoard/files/8108998/ds3231.zip


Reference of the wiringPi API:  http://wiringpi.com/reference/i2c-library/

**Python:**

Python is a programming language that lets you work quickly and integrate systems more effectively.

Ps: The GPIO WiringPi for Python library has been installed in Tinker Board 2S by deafult. Step 1 and 2 can be ignored.

1. Please refer to the pin mapping table above

2. Navigate to folder

`cd /usr/local/share/gpio_lib_python_rk3399`

3. Install Python GPIO library for Tinker Board 2 for python and python3

```

sudo python setup.py install

sudo python3 setup.py install
```
4. Reference codes

There’re few sample codes under this folder

`cd /usr/local/share/gpio_lib_python_rk3399/test`

To check the sample code by ‘`nano forloop.py`’ and you can see the following codes.

Sample forloop functions: set the all gpio value to high and then set all gpio value to low

```

import ASUS.GPIO as GPIO
import unittest
import time
# to use ASUS tinker board pin numbers
GPIO.setmode(GPIO.BOARD)

# set up GPIO output channel, we set GPIO4 (Pin 7) to OUTPUT


n = 40


for counter in range (1, n+1):
        if counter == 1 or \
           counter == 2 or \
           counter == 4 or \
           counter == 6 or \
           counter == 9 or \
           counter == 14 or \
           counter == 17 or \
           counter == 20 or \
           counter == 25 or \
           counter == 30 or \
           counter == 34 or \
           counter == 39 :
                continue

        GPIO.setup(counter, GPIO.OUT)
        GPIO.output(counter,GPIO.HIGH)
        time.sleep(1)




for counter in range (1, n+1):
        if counter == 1 or \
           counter == 2 or \
           counter == 4 or \
           counter == 6 or \
           counter == 9 or \
           counter == 14 or \
           counter == 17 or \
           counter == 20 or \
           counter == 25 or \
           counter == 30 or \
           counter == 34 or \
           counter == 39 :
                continue

        GPIO.output(counter,GPIO.LOW)
        time.sleep(1)

```

To run the python sample code by the following commands:

`sudo python forloop.py`

Ps: Please reference the pin value by ‘gpio readall’.


## Power management tool

### Debian only

1. Open a terminal in full screen mode and run the following command:

    `$ tinker-power-management`

2. Adjust CPU or GPU Governor:

    a. Press 'C' or 'G' to open the menu. 'C' is for CPU Governor and 'G' is for GPU Governor. 

    There are 4 options to select: "auto", "manual", "powersave", and "performance".

    b. Use the left or right arrow key to select. Option selected is shown in bold.

    Press the space bar to confirm, or press 'q' to cancel. 

3. Adjust CPU frequency:

    a. Follow Step 2 above to adjust CPU or GPU Governor to "manual"

    b. Take CPU as example:

        When CPU Governor = manual, options for CPU frequency adjustment will be highlighted.

        There are 4 options: "min.freq for A53", "max.freq for A53", "min.freq for A72", and "max.freq for A72".

        Use the arrow keys to select. Option selected is shown in bold.

        Press the space bar to confirm and open the selected CPU frequency menu.

        Follow step 2. to adjust CPU or GPU Governor.

    c. Once the frequency menu is shown

        Use the left or right arrow key to select. Option selected is shown in bold.

        Press the space bar to confirm, or press 'Q' to cancel. 

    Frequency menu needs to be confirmed or closed before adjusting CPU or GPU Governor again.

4. Press "Ctrl" + "C" to exit Tinker Power Management anytime. 

## Swapfile
Follow along the steps to use eMMC as swap: 
1.   ```sudo mkdir /media/linaro/emmc ```
2.  add command line below in  ```sudo vi /etc/fstab```
         ```/dev/mmcblk1p1  /media/linaro/emmc           ext4        defaults      1      1 ```
3.   ```sudo mount -a ```
4.   ```df  ```

5.  ``` sudo vi /etc/dphys-swapfile  ``` to adjust the size and location of the swap
         ```CONF_SWAPFILE=/media/linaro/emmc/swap ```
        ``` CONF_SWAPSIZE=1000 ``` (Unit = MB, so it'd be 1G) 
6.   ```sudo service dphys-swapfile restart ```
7.   ```sudo swapon ```
     and the result prints
      ```linaro@tinkerboard:/media/linaro/emmc$ sudo swapon
     NAME                    TYPE  SIZE USED PRIO
     /var/swap               file  100M   0B   -1
     /media/linaro/emmc/swap file 1000M   0B   -2 ```
     
Success
## OpenCV how to install

### Debian

1. Install the required packages

    ```
    $ sudo apt-get update
    $ sudo apt-get -y upgrade
    $ sudo apt-get -y install aptitude
    $ sudo apt-get aptitude libavcodec-dev
    $ sudo apt-get -y install build-essential cmake git pkg-config libgtk-3-dev \
        libavcodec-dev libavformat-dev libswscale-dev libv4l-dev \
        libxvidcore-dev libx264-dev libjpeg-dev libpng-dev libtiff-dev \
        gfortran openexr libatlas-base-dev python3-dev python3-numpy \
        libtbb2 libtbb-dev libdc1394-22-dev`
    ```

2. Clone the OpenCV’s and OpenCV contrib repositories with the following commands:

    ```
    $ mkdir ~/opencv_build && cd ~/opencv_build
    $ git clone https://github.com/opencv/opencv.git
    $ git clone https://github.com/opencv/opencv_contrib.git
    ```

3. Set up the build
    ```
    $ cd ~/opencv_build/opencv
    $ mkdir build && cd build
    $ cmake -D CMAKE_BUILD_TYPE=RELEASE \
        -D CMAKE_INSTALL_PREFIX=/usr/local \
        -D INSTALL_C_EXAMPLES=ON \
        -D INSTALL_PYTHON_EXAMPLES=ON \
        -D OPENCV_GENERATE_PKGCONFIG=ON \
        -D OPENCV_EXTRA_MODULES_PATH=~/opencv_build/opencv_contrib/modules \
        -D BUILD_EXAMPLES=ON ..
    ```

4. Build & install OpenCV

    ```
    $ make -j4
    $ sudo make install
    ```

Reference:
https://linuxize.com/post/how-to-install-opencv-on-debian-10/

**Install Opencv library by the following command**

OpenCV for Python:
 ```
$ sudo apt-get update 
$ sudo apt-get install python-dev python-opencv
 ```

OpenCV for Python3:
 ```
$ sudo apt-get update
$ sudo apt-get install python3-dev python3-opencv
 ```

Confirm the Opencv library

OpenCV for Python:
```
$ python -c "import cv2; print(cv2.__version__)"
```
OpenCV for Python3:
```
$ python3 -c "import cv2; print(cv2.__version__)"
```
