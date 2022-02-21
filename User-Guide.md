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


<ul>
	<li>
	<h2>The IO Mapping of 40 Pin</h2>
	</li>
</ul>

<table border="1">
	<tbody>
		<tr>
			<th>Chip,line</th>
			<th>Device Path</th>
			<th>GPIO number</th>
			<th>Function2</th>
			<th>Function1</th>
			<th>GPIO</th>
			<th>Pin#</th>
			<th>&nbsp;</th>
			<th>Pin#</th>
			<th>GPIO</th>
			<th>Function1</th>
			<th>Function2</th>
			<th>GPIO number</th>
			<th>Device Path</th>
			<th>Chip,line</th>
		</tr>
		<tr>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>VCC3.3V_IO</td>
			<td>&nbsp;</td>
			<td style="background-color: rgb(255, 255, 0);">1</td>
			<td>&nbsp;</td>
			<td style="background-color: rgb(255, 0, 0);"><span style="color:#FFFFFF;">2</span></td>
			<td>&nbsp;</td>
			<td>VCC5V_SYS</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<td>8,4</td>
			<td>GPIO:/sys/class/gpio/gpio252<br />
			I2C:/dev/i2c-1</td>
			<td>252</td>
			<td>&nbsp;</td>
			<td>I2C1_SDA</td>
			<td>GPIO8_A4</td>
			<td style="background-color: rgb(0, 204, 0);"><span style="color:#FFFFFF;">3</span></td>
			<td>&nbsp;</td>
			<td style="background-color: rgb(255, 0, 0);"><span style="color:#FFFFFF;">4</span></td>
			<td>&nbsp;</td>
			<td>VCC5V_SYS</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<td>8,5</td>
			<td>GPIO:/sys/class/gpio/gpio253<br />
			I2C:/dev/i2c-1</td>
			<td>253</td>
			<td>&nbsp;</td>
			<td>I2C1_SCL</td>
			<td>GPIO8_A5</td>
			<td style="background-color: rgb(0, 204, 0);"><span style="color:#FFFFFF;">5</span></td>
			<td>&nbsp;</td>
			<td style="background-color: rgb(0, 0, 0);"><span style="color:#FFFFFF;">6</span></td>
			<td>&nbsp;</td>
			<td>GND</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<td>0,17</td>
			<td>GPIO:/sys/class/gpio/gpio17</td>
			<td>17</td>
			<td>&nbsp;</td>
			<td>TEST_CLKOUT</td>
			<td>GPIO0_C1</td>
			<td style="background-color: rgb(0, 204, 0);"><span style="color:#FFFFFF;">7</span></td>
			<td>&nbsp;</td>
			<td style="background-color: rgb(0, 204, 0);"><span style="color:#FFFFFF;">8</span></td>
			<td>GPIO5_B1</td>
			<td>UART1_TXD</td>
			<td>&nbsp;</td>
			<td>161</td>
			<td>GPIO:/sys/class/gpio/gpio161<br />
			UART:/dev/ttyS1</td>
			<td>5,9</td>
		</tr>
		<tr>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>GND</td>
			<td>&nbsp;</td>
			<td style="background-color: rgb(0, 0, 0);"><span style="color:#FFFFFF;">9</span></td>
			<td>&nbsp;</td>
			<td style="background-color: rgb(0, 204, 0);"><span style="color:#FFFFFF;">10</span></td>
			<td>GPIO5_B0</td>
			<td>UART1_RXD</td>
			<td>&nbsp;</td>
			<td>160</td>
			<td>GPIO:/sys/class/gpio/gpio160<br />
			UART:/dev/ttyS1</td>
			<td>5,8</td>
		</tr>
		<tr>
			<td>5,12</td>
			<td>GPIO:/sys/class/gpio/gpio164<br />
			SPI:/dev/spidev0<br />
			UART:/dev/ttyS4</td>
			<td>164</td>
			<td>UART4_CTSN</td>
			<td>SPI0_CLK</td>
			<td>GPIO5_B4</td>
			<td style="background-color: rgb(0, 204, 0);"><span style="color:#FFFFFF;">11</span></td>
			<td>&nbsp;</td>
			<td style="background-color: rgb(0, 204, 0);"><span style="color:#FFFFFF;">12</span></td>
			<td>GPIO6_A0</td>
			<td>I2S_SCLK</td>
			<td>&nbsp;</td>
			<td>184</td>
			<td>GPIO:/sys/class/gpio/gpio184</td>
			<td>6,0</td>
		</tr>
		<tr>
			<td>5,14</td>
			<td>GPIO:/sys/class/gpio/gpio166<br />
			SPI:/dev/spidev0<br />
			UART:/dev/ttyS4</td>
			<td>166</td>
			<td>UART4_TXD</td>
			<td>SPI0_TXD</td>
			<td>GPIO5_B6</td>
			<td style="background-color: rgb(0, 204, 0);"><span style="color:#FFFFFF;">13</span></td>
			<td>&nbsp;</td>
			<td style="background-color: rgb(0, 0, 0);"><span style="color:#FFFFFF;">14</span></td>
			<td>&nbsp;</td>
			<td>GND</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<td>5,15</td>
			<td>GPIO:/sys/class/gpio/gpio167<br />
			SPI:/dev/spidev0<br />
			UART:/dev/ttyS4</td>
			<td>167</td>
			<td>UART4_RXD</td>
			<td>SPI0_RXD</td>
			<td>GPIO5_B7</td>
			<td style="background-color: rgb(0, 204, 0);"><span style="color:#FFFFFF;">15</span></td>
			<td>&nbsp;</td>
			<td style="background-color: rgb(0, 204, 0);"><span style="color:#FFFFFF;">16</span></td>
			<td>GPIO5_B2</td>
			<td>UART1_CTSN</td>
			<td>&nbsp;</td>
			<td>162</td>
			<td>GPIO:/sys/class/gpio/gpio162<br />
			UART:/dev/ttyS1</td>
			<td>5,10</td>
		</tr>
		<tr>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>VCC3.3V_IO</td>
			<td>&nbsp;</td>
			<td style="background-color: rgb(255, 255, 0);">17</td>
			<td>&nbsp;</td>
			<td style="background-color: rgb(0, 204, 0);"><span style="color:#FFFFFF;">18</span></td>
			<td>GPIO5_B3</td>
			<td>UART1_RTSN</td>
			<td>&nbsp;</td>
			<td>163</td>
			<td>GPIO:/sys/class/gpio/gpio163<br />
			UART:/dev/ttyS1</td>
			<td>5,11</td>
		</tr>
		<tr>
			<td>8,9</td>
			<td>GPIO:/sys/class/gpio/gpio257<br />
			SPI:/dev/spidev2</td>
			<td>257</td>
			<td>&nbsp;</td>
			<td>SPI2_TXD</td>
			<td>GPIO8_B1</td>
			<td style="background-color: rgb(0, 204, 0);"><span style="color:#FFFFFF;">19</span></td>
			<td>&nbsp;</td>
			<td style="background-color: rgb(0, 0, 0);"><span style="color:#FFFFFF;">20</span></td>
			<td>&nbsp;</td>
			<td>GND</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<td>8,8</td>
			<td>GPIO:/sys/class/gpio/gpio256<br />
			SPI:/dev/spidev2</td>
			<td>256</td>
			<td>&nbsp;</td>
			<td>SPI2_RXD</td>
			<td>GPIO8_B0</td>
			<td style="background-color: rgb(0, 204, 0);"><span style="color:#FFFFFF;">21</span></td>
			<td>&nbsp;</td>
			<td style="background-color: rgb(0, 204, 0);"><span style="color:#FFFFFF;">22</span></td>
			<td>GPIO5_C3</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>171</td>
			<td>GPIO:/sys/class/gpio/gpio171</td>
			<td>5,19</td>
		</tr>
		<tr>
			<td>8,6</td>
			<td>GPIO:/sys/class/gpio/gpio254<br />
			SPI:/dev/spidev2</td>
			<td>254</td>
			<td>&nbsp;</td>
			<td>SPI2_CLK</td>
			<td>GPIO8_A6</td>
			<td style="background-color: rgb(0, 204, 0);"><span style="color:#FFFFFF;">23</span></td>
			<td>&nbsp;</td>
			<td style="background-color: rgb(0, 204, 0);"><span style="color:#FFFFFF;">24</span></td>
			<td>GPIO8_A7</td>
			<td>SPI2_CSN0</td>
			<td>&nbsp;</td>
			<td>255</td>
			<td>GPIO:/sys/class/gpio/gpio255<br />
			SPI:/dev/spidev2.0</td>
			<td>8,7</td>
		</tr>
		<tr>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>GND</td>
			<td>&nbsp;</td>
			<td style="background-color: rgb(0, 0, 0);"><span style="color:#FFFFFF;">25</span></td>
			<td>&nbsp;</td>
			<td style="background-color: rgb(0, 204, 0);"><span style="color:#FFFFFF;">26</span></td>
			<td>GPIO8_A3</td>
			<td>SPI2_CSN1</td>
			<td>&nbsp;</td>
			<td>251</td>
			<td>GPIO:/sys/class/gpio/gpio251<br />
			SPI:/dev/spidev2.1</td>
			<td>8,3</td>
		</tr>
		<tr>
			<td>7,17</td>
			<td>GPIO:/sys/class/gpio/gpio233<br />
			I2C:/dev/i2c-4</td>
			<td>233</td>
			<td>&nbsp;</td>
			<td>I2C4_SDA</td>
			<td>GPIO7_C1</td>
			<td style="background-color: rgb(0, 0, 255);"><span style="color:#FFFFFF;">27</span></td>
			<td>&nbsp;</td>
			<td style="background-color: rgb(0, 0, 255);"><span style="color:#FFFFFF;">28</span></td>
			<td>GPIO7_C2</td>
			<td>I2C4_SCL</td>
			<td>&nbsp;</td>
			<td>234</td>
			<td>GPIO:/sys/class/gpio/gpio234<br />
			I2C:/dev/i2c-4</td>
			<td>7,18</td>
		</tr>
		<tr>
			<td>5,13</td>
			<td>GPIO:/sys/class/gpio/gpio165<br />
			SPI:/dev/spidev0.0<br />
			UART:/dev/ttyS4</td>
			<td>165</td>
			<td>UART4_RTSN</td>
			<td>SPI0_CSN0</td>
			<td>GPIO5_B5</td>
			<td style="background-color: rgb(0, 204, 0);"><span style="color:#FFFFFF;">29</span></td>
			<td>&nbsp;</td>
			<td style="background-color: rgb(0, 0, 0);"><span style="color:#FFFFFF;">30</span></td>
			<td>&nbsp;</td>
			<td>GND</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<td>5,16</td>
			<td>GPIO:/sys/class/gpio/gpio168<br />
			SPI:/dev/spidev0.1</td>
			<td>168</td>
			<td>&nbsp;</td>
			<td>SPI0_CSN1</td>
			<td>GPIO5_C0</td>
			<td style="background-color: rgb(0, 204, 0);"><span style="color:#FFFFFF;">31</span></td>
			<td>&nbsp;</td>
			<td style="background-color: rgb(0, 204, 0);"><span style="color:#FFFFFF;">32</span></td>
			<td>GPIO7_C7</td>
			<td>UART2_TXD</td>
			<td>PWM3</td>
			<td>239</td>
			<td>GPIO:/sys/class/gpio/gpio239<br />
			UART:/dev/ttyS2<br />
			PWM:/sys/class/pwm/pwmchip3</td>
			<td>7,23</td>
		</tr>
		<tr>
			<td>7,22</td>
			<td>GPIO:/sys/class/gpio/gpio238<br />
			UART:/dev/ttyS2<br />
			PWM:/sys/class/pwm/pwmchip2</td>
			<td>238</td>
			<td>PWM2</td>
			<td>UART2_RXD</td>
			<td>GPIO7_C6</td>
			<td style="background-color: rgb(0, 204, 0);"><span style="color:#FFFFFF;">33</span></td>
			<td>&nbsp;</td>
			<td style="background-color: rgb(0, 0, 0);"><span style="color:#FFFFFF;">34</span></td>
			<td>&nbsp;</td>
			<td>GND</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<td>6,1</td>
			<td>GPIO:/sys/class/gpio/gpio185</td>
			<td>185</td>
			<td>&nbsp;</td>
			<td>I2S_LRCKRX</td>
			<td>GPIO6_A1</td>
			<td style="background-color: rgb(0, 204, 0);"><span style="color:#FFFFFF;">35</span></td>
			<td>&nbsp;</td>
			<td style="background-color: rgb(0, 204, 0);"><span style="color:#FFFFFF;">36</span></td>
			<td>GPIO7_A7</td>
			<td style="background-color: rgb(204, 204, 0);">UART3_RXD</td>
			<td>&nbsp;</td>
			<td>223</td>
			<td>GPIO:/sys/class/gpio/gpio223<br />
			UART:/dev/ttyS3</td>
			<td>7,7</td>
		</tr>
		<tr>
			<td>7,8</td>
			<td>GPIO:/sys/class/gpio/gpio224<br />
			UART:/dev/ttyS3</td>
			<td>224</td>
			<td>&nbsp;</td>
			<td style="background-color: rgb(204, 204, 0);">UART3_TXD</td>
			<td>GPIO7_B0</td>
			<td style="background-color: rgb(0, 204, 0);"><span style="color:#FFFFFF;">37</span></td>
			<td>&nbsp;</td>
			<td style="background-color: rgb(0, 204, 0);"><span style="color:#FFFFFF;">38</span></td>
			<td>GPIO6_A3</td>
			<td>I2S_SDI</td>
			<td>&nbsp;</td>
			<td>187</td>
			<td>GPIO:/sys/class/gpio/gpio187</td>
			<td>6,3</td>
		</tr>
		<tr>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>GND</td>
			<td>&nbsp;</td>
			<td style="background-color: rgb(0, 0, 0);"><span style="color:#FFFFFF;">39</span></td>
			<td>&nbsp;</td>
			<td style="background-color: rgb(0, 204, 0);"><span style="color:#FFFFFF;">40</span></td>
			<td>GPIO6_A4</td>
			<td>I2S_SDO0</td>
			<td>&nbsp;</td>
			<td>188</td>
			<td>GPIO:/sys/class/gpio/gpio188</td>
			<td>6,4</td>
		</tr>
	</tbody>
</table>

## Sample code for controlling GPIO
For GPIO API, please refer to the documentation on the Tinker Board website: https://tinker-board.asus.com/doc_tbs.html#gpio

WiringPi C: https://github.com/TinkerBoard/gpio_lib_c

WiringPi Python: https://github.com/TinkerBoard/gpio_lib_python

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