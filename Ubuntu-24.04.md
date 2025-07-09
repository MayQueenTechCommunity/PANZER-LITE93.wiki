# Ubuntu 24.04 LTS Instruction for the PANZER-LITE93

![](https://img.shields.io/badge/Release-v24.04-green.svg)
![](https://img.shields.io/badge/License-GPL3.0-orange.svg)

****
## Software Specifications
|Feature||
|---|---|
|System|Ubuntu 24.04 LTS|
|Display|LXQt Desktop 1.4.0 <br> X11 framework 1.21.1.4 |
|Browser|Chromium 114.0.5735.35 |
|Networking|Network-Manager 1.46.0 (Ethernet/WiFi)|
|Nerual Network|NPU + Tensorflow-Lite 2.16.2|
|Featured functions|apt-get source list, libgpiod|
|Audio support format|WAV, MP3, AAC|
|U-boot|2024.04|
|Kernel|6.12.3|

username:password = ubuntu:ubuntu

****
## Flashing images

Press the download link of demo image from Ubuntu zone.

### Step 1
Extract the zip file of the archive.

### Step 2
Preparing a three USB type-C cables, plug them into the power input, debug console, and OTG port respectively, then connect to the target board from host PC, detail can refer the figure as following:

<img src="https://github.com/user-attachments/assets/70a3507f-8809-458b-a884-0608b38a262c" width="400"> <br>
<img src="https://github.com/user-attachments/assets/ebe45528-c21b-4f64-80b7-3e2f75932e88" width="400">

Note that the debug console setting, if you use Ubuntu host, choose /dev/ttyACM0 with 115200 buadrate using minicom relate tools. But if you use Windows host, you need to checking the device manager first, to know the specific COM port number, and use putty or relate tools with 115200 baudrate.
  
### Step 3
Boot into u-boot prompt (press any key when u-boot stage, it will stay in u-boot prompt).

Then issue command to mount the eMMC as a storage

`# ums 0 0`

Then you're able to see a disk on your host PC.

### Step 4
Ubuntu host PC:
Please use bmaptools to flash the image to the eMMC storage as follows command:

    $ sudo apt update
    $ sudo apt install bmap-tools
    $ sudo bmaptool copy PANZER-LITE93_UBUNTU-2204-R001-BETA.img /dev/sdb --nobmap

Windows host PC:

Please download balenaEchter and install to your host PC, then choose the image to flashing into the target storage


### Step 5

After the image is successfully flashed, you can either disconnect the power or exit UMS mode by pressing Ctrl+C in the debug console. Then issue the command `reset` to reboot into the system. Enjoy!


> **Note:** By the way, 
> if your U-Boot becomes permanently unbootable due to an incorrect operation, you’ll need a microSD card with the image flashed onto it. You’ll also need to remove the screw shown in the attached photo and switch the boot mode to SD card boot (you may need tweezers to do this).
Once the system boots from the SD card and you reach the U-Boot prompt, follow the steps above to flash the image back to the eMMC.
After that, simply switch the boot mode back to its original setting.

<img src="https://github.com/user-attachments/assets/4cb1a6ac-c2a7-4fbd-9e2b-74ea0ea6c367" width="400">

eMMC boot (Default)

DIP switch: 0 1 0 0 <br>
<img src="https://github.com/user-attachments/assets/e79801fc-f3b3-4435-8b4c-662c0b276d2e" width="400">


uSD boot

DIP switch: 1 1 0 0 <br>
<img src="https://github.com/user-attachments/assets/788b4561-07b8-4655-a512-669cfe694f9f" width="400">


****
## Mayqueen e-paper application

Please refer to our e-paper product page, applications for both A55 and M33 are already available, as shown in the user guide below.

[A55 demo](https://github.com/MayQueenTechCommunity/PIXPAPER-213-C/blob/main/FRDM-IMX93_PIXPAPAER-213-C.md) <br>
[M33 demo](https://github.com/MayQueenTechCommunity/PIXPAPER-213-C/blob/main/FRDM-IMX93-M33_PIXPAPAER-213-C.md)



We are currently developing the DRM driver — stay tuned!


****
## NPU demo

Connect a UVC camera via USB port, then issue the command

    openCV + TFLite demo
    $ export DELEGATE_PATH=/usr/lib/aarch64-linux-gnu/libethosu_delegate.so
    $ export CAMERA_NUM=2
    $ sudo chmod a+x /dev/ethosu0
    $ cd ~/ai/TensorFlow-Lite-Object-Detection-on-Android-and-Raspberry-Pi/
    $ python3.12 TFLite_detection_webcam.py --modeldir=./  --edgetpu
    (If you want to running on CPU only, please take out "--edgetpu" parameter)

    Simple TFLite test
    $ sudo chmod a+x /dev/ethosu0
    $ python3.12 ./classification.py -i grace_hopper.bmp -m mobilenet_v1.1.0_224_quant.tflite -l labels_mobilenet_quant_v1_224.txt -e /usr/lib/aarch64-linux-gnu//libethosu_delegate.so
    (If you want to running on CPU only, please take out "-e /usr/lib/aarch64-linux-gnu//libethosu_delegate.so" parameter

