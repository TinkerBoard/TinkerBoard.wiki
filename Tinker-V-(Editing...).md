# 1. Build image

1. Build environment:   

   | Linux Host PC | Used as build/debug environment, 100GB free space on HDD is necessary |
   |--- | --- | 
   | **OS** | **Ubuntu 18.04 LTS or 20.04 LTS, 64 bit OS must be used** |

2. Before starting the build, run the commands below on the Linux Host PC to install packages used for building the BSP.

   ````
   $ sudo apt-get update
   $ sudo apt-get install -y gawk wget git-core diffstat unzip texinfo gcc-multilib \
   build-essential chrpath socat cpio python python3 python3-pip python3-pexpect \
   xz-utils debianutils iputils-ping libsdl1.2-dev xterm p7zip-full sudo \
   libyaml-dev libssl-dev
   ````

3. Run the commands below to start a build.   
`$ ./build.sh`

4. After the build is successfully completed, it will show a similar output, and the command prompt will return.
![圖片1](https://github.com/TinkerBoard/TinkerBoard/assets/97945168/37dbe793-a7ee-41d3-8d4a-78098e846e1f)

5. The image generated will be located in the _build/tmp/deploy/images_ directory.   
**Image files for Tinker V**

   | Item | File Name |
   |--- | --- | 
   | Linux Kernel | Image-rzfive-tinker-v.bin |
   | Device tree file | Image-r9a07g043f01-tinker-v.dtb |
   | root file system | core-image-bsp-rzfive-tinker-v.tar.bz2 |
   | Bootloader | spl-rzfive-tinker-v.srec, fit-rzfive-tinker-v.srec |
   | Flash Writer | Flash_Writer_SCIF_TINKER_V.mot |   

&nbsp;

# 2. Flash image
## 2.1 Flash bootloader

1. Booting Flash Writer   
   1. Please set the SW1 dipswitches to ‘on-on-on-on’.  

      | SW1 Dip Switch | Status |
      |--- | --- | 
      | SW1-1 | ON |
      | SW1-2 | ON |
      | SW1-3 | ON |
      | SW1-4 | ON |

      ![圖片1](https://github.com/TinkerBoard/TinkerBoard/assets/97945168/c00bf1d2-bbc1-445b-a328-de52a79e479d)

   2. Connect the power adapter to the Tinker V, and it’ll print the message of ‘ Load Program to System RAM’ on Tera Term terminal.
      
      ![2-1-2](https://github.com/TinkerBoard/TinkerBoard/assets/97945168/8eebbdbf-b398-41c7-9152-cf86c901ddf4)

   3. Below is an example using [Tera Term](https://ttssh2.osdn.jp/index.html.en). Open a “Send file” dialog by selecting “File” → “Send file” menu.


&nbsp;

## 2.2 Create microSD card image
&nbsp;

## 2.3 Flash image to eMMC
&nbsp;