# 1. Flash Image

* Debian Source code:    
   https://github.com/TinkerEdgeR

* Android Source code:    
   https://github.com/TinkerEdgeR-Android

1. Flash old version image

   **Flash the image released before 2021/8/1**

   Please refer to the following web page. 

   https://tinker-board.asus.com/documentation/ter.html#started

&nbsp;

2. Flash image from old version to new version

   **Flash the image from versions before 2021/8/1 to versions after 2021/8/1**

   Pleaase refer to the following file.

   [TinkerEdgeR-Flash Image-UMS mode.pdf](https://github.com/TinkerBoard/TinkerBoard/files/12801859/TinkerEdgeR-Flash.Image-UMS.mode.pdf)

&nbsp;

3. Flash new version image

   **Flash the image released after 2021/8/1**

   ***Booting  from  onboard  eMMC**

   > NOTE: Booting from the onboard eMMC is only available for models with eMMC.

   Requirement:

   • 1 x Type-C® cable with data transfer function

   • 1 x Power supply

   • 1 x Monitor

   • 1 x Keyboard and Mouse set

   Setting Up:

   1. Make sure there is no jumper on the Recovery header. 

   2. Connect the Tinker Edge R to a PC using a Type-C® cable.

   3. Connect the power adapter to the Tinker Edge R.

   4. Download the TinkerOS image from the Tinker Board website (https://tinker-board.asus.com/download-list.html?product=tinker-edge-r) and burn it into the Tinker Board using a third-party ISO software, such as [balenaEtcher](https://www.balena.io/etcher/).

   5. After the TinkerOS image is successfully burned, disconnect all cables from the Tinker Board.

   6. Connect the power supply, keyboard, mouse, and monitor to your Tinker Board to boot up.

&nbsp;

# 2. Hardware Guide

## 2.1 How to use GPO

## 2.1.1 GPIO config table

| Chip, line | Device Path | Function2 | Function1 | GPIO | Pin# | Pin# | GPIO | Function1 | Function2 | Device Path | Chip, line |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  | VCC3.3V_IO | | 1 | 2 |  | VCC5V_SYS |  |  |  |
| 2, 9 | GPIO: /sys/class/gpio/gpio73   I2C: /dev/i2c-6 |  | I2C6_SDA | GPIO2_B1 | 3 | 4 |  | VCC5V_SYS |  |  |  |
| 2, 10 | GPIO: /sys/class/gpio/gpio74   I2C: /dev/i2c-6 |  | I2C6_SCL | GPIO2_B2 | 5 | 6 |  | GND |  |  |  |
| 2, 25 | GPIO: /sys/class/gpio/gpio89 |  | TEST_CLKOUT1 | GPIO2_D1 | 7 | 8 | GPIO2_C1 | UART0_TXD |  | GPIO: /sys/class/gpio/gpio81   UART: /dev/ttyS0 | 2, 17 |
|  |  |  | GND |  | 9 | 10 | GPIO2_C0 | UART0_RXD |  | GPIO: /sys/class/gpio/gpio80   UART: /dev/ttyS0 | 2, 16 |
| 2, 19 | GPIO: /sys/class/gpio/gpio83   UART: /dev/ttyS0 |  | UART0_RTSN | GPIO2_C3 | 11 | 12 | GPIO3_D0 | I2S0_SCLK |  | GPIO: /sys/class/gpio/gpio120 | 3, 24 |
| 2, 21 | GPIO: /sys/class/gpio/gpio85   SPI: /dev/spidev5 |  | SPI5_TX | GPIO2_C5 | 13 | 14 |  | GND |  |  |  |
| 2, 20 | GPIO: /sys/class/gpio/gpio84   SPI: /dev/spidev5 |  | SPI5_RX | GPIO2_C4 | 15 | 16 | GPIO2_C6 | SPI5_CLK |  | GPIO: /sys/class/gpio/gpio86 SPI: /dev/spidev5 | 2, 22 |
|  |  |  | VCC3.3V_IO |  | 17 | 18 | GPIO2_C7 | SPI5_CSN0 |  | GPIO: /sys/class/gpio/gpio87   SPI: /dev/spidev5.0 | 2, 23 |
| 1, 8 | GPIO: /sys/class/gpio/gpio40   SPI: /dev/spidev1 UART: /dev/ttyS4 | UART4_TXD | SPI1_TXD | GPIO1_B0 | 19 | 20 |  | GND |  |  |  |
| 1, 7 | GPIO: /sys/class/gpio/gpio39   SPI: /dev/spidev1 UART: /dev/ttyS4 | UART4_RXD | SPI1_RXD | GPIO1_A7 | 21 | 22 | GPIO3_D4 | I2S0_SDO3 |  | GPIO: /sys/class/gpio/gpio124 | 3, 28 |
| 1, 9 | GPIO: /sys/class/gpio/gpio41   SPI: /dev/spidev1 | | SPI1_CLK | GPIO1_B1 | 23 | 24 | GPIO1_B2 | SPI1_CSN0 | | GPIO: /sys/class/gpio/gpio42 SPI: /dev/spidev1.0 | 1, 10 |
|  |  |  | GND |  | 25 | 26 | GPIO0_A6 | PWM3A_IR |  | GPIO: /sys/class/gpio/gpio6   PWM: /sys/class/pwm/pwmchip3 | 0, 6 |
| 2, 7 | GPIO: /sys/class/gpio/gpio71   I2C: /dev/i2c-7 |  | I2C7_SDA | GPIO2_A7 | 27 | 28 | GPIO2_B0 | I2C7_SCL |  | GPIO: /sys/class/gpio/gpio72   I2C: /dev/i2c-7 | 2, 8 |
| 3, 30 | GPIO: /sys/class/gpio/gpio126 |  | I2S0_SDO1 | GPIO3_D6 | 29 | 30 |  | GND |  |  |  |
| 3, 29 | GPIO: /sys/class/gpio/gpio125 |  | I2S0_SDO2 | GPIO3_D5 | 31 | 32 | GPIO4_C2 | PWM0 |  | GPIO: /sys/class/gpio/gpio146   ​PWM: /sys/class/pwm/pwmchip0 | 4, 18 |
| 4, 22 | GPIO: /sys/class/gpio/gpio150   PWM: /sys/class/pwm/pwmchip1 |  | PWM1 | GPIO4_C6 | 33 | 34 |  | GND |  |  |  |
| 3, 25   3, 26 | GPIO: /sys/class/gpio/gpio121   GPIO: /sys/class/gpio/gpio122 |  | I2S0_RX   I2S0_TX | GPIO3_D1   GPIO3_D2 | 35 | 36 | GPIO2_C2 | UART0_CTSN |  | GPIO: /sys/class/gpio/gpio82   UART: /dev/ttyS0 | 2, 18 |
| 4, 21 | GPIO: /sys/class/gpio/gpio149 |  | SPDIF_TX | GPIO4_C5 | 37 | 38 | GPIO3_D3 | I2S1_SDI0 |  | GPIO: /sys/class/gpio/gpio123 | 3, 27 |
|  |  |  | GND |  | 39 | 40 | GPIO3_D7 | I2S1_SDO0 |  | GPIO: /sys/class/gpio/gpio127 | 3, 31 |

&nbsp;

## 2.1.2 GPIO sample code

**Python**

Python is a programming language that lets you work quickly and integrate systems more effectively. The default tinker Edge R image have installed the gpio library for python . You can ignore the step 2 and 3.

1. Reference the pin mapping by the above tables

2. Navigate to folder

````
cd /usr/local/share/gpio_lib_python_rk3399PRO
````

3. Install Python GPIO library for Tinker Board 2 for python and python3

````
sudo python setup.py install
sudo python3 setup.py install
````

4. Reference code. There’re few sample codes under this folder

````
cd /usr/local/share/gpio_lib_python_rk3399PRO/test
````

To check the sample code by ‘nano forloop.py’ and you can see the following codes.

Sample forloop functions: set the all gpio value to high and then set all gpio value to low

````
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
````

To run the python sample code by the following commands:

````
sudo python forloop.py
````

Ps: Please reference the pin value by ‘gpio readall’.

&nbsp;

**Mraa library for debian**

* Class

| class | constructor | class | constructor |
| --- | --- | --- | --- |
| Gpio | Gpio(int pin_index) | Pwm | Pwm (int pin_index) | 
| I2c | I2c (int i2c_index) | Uart | Uart(int uart_index) | 
| Spi | Spi (int spi_index) |  |  | 

* Index Class

-Gpio

| TinkerBoard | Field | Index Value | 
| --- | --- | --- |
| TinkerBoard | TINKERBOARD_PIN3 | 3 | 
| TinkerBoard | TINKERBOARD_PIN5 | 5 |
| TinkerBoard | TINKERBOARD_PIN7 | 7 |
| TinkerBoard | TINKERBOARD_PIN8 | 8 |
| TinkerBoard | TINKERBOARD_PIN10 | 10 |
| TinkerBoard | TINKERBOARD_PIN11 | 11 |
| TinkerBoard | TINKERBOARD_PIN12 | 12 |
| TinkerBoard | TINKERBOARD_PIN13 | 13 |
| TinkerBoard | TINKERBOARD_PIN15 | 15 |
| TinkerBoard | TINKERBOARD_PIN16 | 16 |
| TinkerBoard | TINKERBOARD_PIN18 | 18 |
| TinkerBoard | TINKERBOARD_PIN19 | 19 |
| TinkerBoard | TINKERBOARD_PIN21 | 21 |
| TinkerBoard | TINKERBOARD_PIN22 | 22 |
| TinkerBoard | TINKERBOARD_PIN23 | 23 |
| TinkerBoard | TINKERBOARD_PIN24 | 24 |
| TinkerBoard | TINKERBOARD_PIN26 | 26 |
| TinkerBoard | TINKERBOARD_PIN27 | 27 |
| TinkerBoard | TINKERBOARD_PIN28 | 28 |
| TinkerBoard | TINKERBOARD_PIN29 | 29 |
| TinkerBoard | TINKERBOARD_PIN31 | 31 |
| TinkerBoard | TINKERBOARD_PIN32 | 32 |
| TinkerBoard | TINKERBOARD_PIN33 | 33 |
| TinkerBoard | TINKERBOARD_PIN35 | 35 |
| TinkerBoard | TINKERBOARD_PIN36 | 36 |
| TinkerBoard | TINKERBOARD_PIN37 | 37 |
| TinkerBoard | TINKERBOARD_PIN38 | 38 |
| TinkerBoard | TINKERBOARD_PIN40 | 40 |

-I2C

| TinkerBoard2I2C | Field | Index Value | The Uart Interface |
| --- | --- | --- | --- |
| TinkerBoard2I2C | TINKEREDGE_R_I2C6 | 0 | I2c6 |
| TinkerBoard2I2C | TINKEREDGE_R_I2C7 | 1 | I2c7 |

-Spi

| TinkerBoard2UART | Field | Index Value | The Uart Interface |
| --- | --- | --- | --- |
| TinkerBoard2UART | TINKEREDGE_R_SPI1 | 0 | Spi1 |
| TinkerBoard2UART | TINKEREDGE_R_SPI5 | 1 | Spi5 |

-Uart

| TinkerBoard2UART | Field | Index Value | The Uart Interface |
| --- | --- | --- | --- |
| TinkerBoard2UART | TINKEREDGE_R_UART0 | 0 | uart0 |
| TinkerBoard2UART | TINKEREDGE_R_UART4 | 1 | uart4 |

* Reference the Mraa API link:
   https://iotdk.intel.com/docs/master/mraa/python/index.html

* How to test the 40 pin functions

-GPIO

-> mraa-gpio tools

````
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
````

````
List 40 GPIO functions
root@linaro-alip:/# mraa-gpio list
01         3V3: 
02          5V: 
03 GPIO2B1:I2C: GPIO I2C  
04          5V: 
05 GPIO2B2:I2C: GPIO I2C  
06         GND: 
07 GPIO2D1:TES: GPIO 
08 GPIO2C1:UAR: GPIO UART 
09         GND: 
10 GPIO2C0:UAR: GPIO UART 
11 GPIO2C3:UAR: GPIO UART 
12 GPIO3D0:I2S: GPIO 
13 GPIO2C5:SPI: GPIO SPI  
14         GND: 
15 GPIO2C4:SPI: GPIO SPI  
16 GPIO2C6:SPI: GPIO SPI  
17         3V3: 
18 GPIO2C7:SPI: GPIO SPI  
19 GPIO1B0:SPI: GPIO SPI  UART 
20         GND: 
21 GPIO1A7:SPI: GPIO SPI  UART 
22 GPIO3D4:I2S: GPIO 
23 GPIO1B1:SPI: GPIO SPI  
24 GPIO1B2:SPI: GPIO SPI  
25         GND: 
26 GPIO0A6:PWM: GPIO PWM  
27 GPIO2A7:I2C: GPIO I2C  
28 GPIO2B0:I2C: GPIO I2C  
29 GPIO3D6:I2S: GPIO 
30         GND: 
31 GPIO3D5:I2S: GPIO 
32 GPIO4C2:PWM: GPIO PWM  
33 GPIO4C6:PWM: GPIO PWM  
34         GND: 
35 GPIO3D1:I2S: GPIO 
36 GPIO2C2:UAR: GPIO UART 
37 GPIO4C5:SPD: GPIO 
38 GPIO3D3:I2S: GPIO 
39         GND: 
40 GPIO3D7:I2S: GPIO 
````

````
Set the GPIO PIN3
root@linaro-alip:/# sudo mraa-gpio set 3 1    //PIN3 pull high
root@linaro-alip:/# sudo mraa-gpio set 3 0    //PIN3 pull low
````

-> Python3 API

````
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
````

- I2C

-> Firstly, modify the /boot/config.txt file as following and then reboot to enable I2C6 and I2C7.

````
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
````

-> mraa-i2c tools

````
Check mraa-i2c tools functions
root@linaro-alip:/# mraa-i2c --help
Invalid command, options are:
version                   Get mraa version and board name
list                      List available busses
detect bus                List detected devices on specified bus
get bus device reg        Get value from specified device register
set bus device reg value  Set specified device register to value
````

````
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
````

- Pwm

-> Firstly, modify the /boot/config.txt file as following and then reboot to enable PWM0, PWM1 and PWM3a.

````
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
````

-> Python3 API


````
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
````

- Spi

-> Firstly, modify the /boot/config.txt file as following and then reboot to enable SPI1 and SPI5.

````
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
````

-> Python3 API

````
root@linaro-alip:/# python3 spi_loopback.py

spi_loopback.py:
=============================================================================
# Example Usage: Loopbacks data between SPI1 MISO and MOSI 100 times

import mraa as m
import random as rand

# intialise SPI
dev = m.Spi(m.TINKEREDGE_R_SPI1)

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
=============================================================================
````

- Uart

-> Firstly, modify the /boot/config.txt file as following and then reboot to enable UART0 and UART4.

````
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
````

-> mraa-uart tools

````
Check mraa-uart tool functions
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
````

````
List UART device infromation by mraa-uart
root@linaro-alip:/# mraa-uart list
0. /dev/ttyS0   <undefined>       115200 8N1 (none) (none) 
1. /dev/ttyS4   <undefined>         9600 8N1 (none) XONXOFF
````

````
est UART0 TX and RX with UART cable and putty app.
// Wait 10 seconds to listen the "HELLO" String from the Host putty.
root@linaro-alip:/# mraa-uart dev 0 baud 115200 recv 10
H
E
L
L
O

// The Host putty console will print "HELLO_SEND" messages.
root@linaro-alip:/# mraa-uart dev 0 baud 115200 send HELLO_SEND
````

-> Python3 API

````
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
u = mraa.Uart(mraa.TINKEREDGE_R_UART0)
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
````

mraa_gpio_40pin.py
[mraa_gpio_40pin.zip](https://github.com/user-attachments/files/18191345/mraa_gpio_40pin.zip)

gpio.py
[gpio.zip](https://github.com/user-attachments/files/18191375/gpio.zip)

spi_loopback.py
[spi_loopback.zip](https://github.com/user-attachments/files/18191378/spi_loopback.zip)

pwm.py
[pwm.zip](https://github.com/user-attachments/files/18191380/pwm.zip)

uart_send_write.py
[uart_send_write.zip](https://github.com/user-attachments/files/18191383/uart_send_write.zip)


&nbsp;

## 2.1.3 GPIO application note

Due to hardware design limitations of certain pins, some designs incorporate level shifters, so there are a few things to keep in mind when using them.

- The location of pins with level shifter:
- Pins number: 7, 12, 13, 15, 16, 18, 19, 21, 22, 23, 24, 26, 29, 31, 35, 38, 40
![image](https://user-images.githubusercontent.com/97945168/194475856-ebcb8127-677e-4edc-9fd5-7b80c5bd22d5.png)


**Precautions for use:**

If used as a GPI

- A pull-up/ pull-down resistor is needed to automatically restore the default state.
- If default status=1, need to add an external pull-up resistor and must be less than 1.65KΩ.
- If default status=0, it is recommended to use 100KΩ resistor to pull-down.
- This pin can no longer be set to GPO by the software (unless the external resistor design is modified!).

Requirements in the datasheet for input:

![1](https://user-images.githubusercontent.com/97945168/192922029-1f36e537-d083-43f2-a102-5ac168efdad1.png)

Recommended circuits:

![2](https://user-images.githubusercontent.com/97945168/192922637-8e17a1a8-ebfb-49c1-acc8-1bc7e333636c.png)

&nbsp; 

## 2.2 FAN control

**Control GPIO4_D6 the high speed or low speed by software**

1. High speed setting on FAN_SPD_CTRL

````
sudo echo "158" > /sys/class/gpio/export
sudo echo "out" > /sys/class/gpio/gpio158/direction
sudo echo "1" /sys/class/gpio/gpio154/value
````

2. Low speed setting on FAN_SPD_CTRL

````
sudo echo "158" > /sys/class/gpio/export
sudo echo "out" > /sys/class/gpio/gpio158/direction
sudo echo "0" > /sys/class/gpio/gpio158/value
````

&nbsp; 

## 2.3 Setting up a serial port console

**Tinker Edge R console log port: Pin8/pin10**

![2](https://github.com/user-attachments/assets/b8de2ed2-9117-4d19-b451-c3c39734a325)

1. Connect Tinker Board Edge R to PC with a USB serial cable

2. On PC, open Putty and select Serial. 

3. The Serial line can be checked from Windows >Device Manager >Ports (COM & LPT). The speed is **115200** baud.

   ![TinkerBoard2S_serialportconsole_2](https://user-images.githubusercontent.com/89904531/154972496-06c7b06d-6c68-4793-9126-cfc155e5fdf8.png)

4. Click the Open button on Putty and power the board, and some boot logs will be printed on Putty from PC

&nbsp; 

# 3. Others

## 3.1 ASUS IoT API

* [ASUS Connectivity Manager Command Line Interface User Manual V1.0](https://tinker-board.asus.com/download/Asus_Connectivity_Manager_v1.0_20220208.pdf)