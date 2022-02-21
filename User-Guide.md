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
## Sample code for controlling GPIO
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

## swapfile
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