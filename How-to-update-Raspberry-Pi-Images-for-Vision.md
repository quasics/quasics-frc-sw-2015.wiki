# Introduction

# What you need to have
* A computer with SD card reader/writer
* A micro SD card (with SD adapter, if needed for reader)
* Network connection
* Raspberry Pi

# Process
1. Get SD card with adapter and plug into computer, the opening on the computer should look something like this 
![](https://www.wikihow.com/images/5/5c/Mount-an-SD-Card-Step-16-Version-3.jpg)
2. Then go to https://github.com/wpilibsuite/WPILibPi/releases and scroll down until the downloads are shown they will be under the Assets drop down menu(see image) the download you want to click will be something like this: WPILibPi_image-v2021.3.1.zip the numbers will be different due to the latest release available.
3. Save the download release into the file explorer where it can be accessed for later.
4. Next go to https://sourceforge.net/projects/etcher.mirror/ click the green download button(see image)
5. When it is done downloading open the file.
6. A grey tab will open and you need to click the button flash from file
7. Select the file that you have downloaded earlier and then select the SD card in the menu that appears.
8. Once SD card is flashed you have updated it, but its setting have been reset to default. It is recommended that you plug the SD card back into the Raspberry Pi in order to change its setting to its correct ones.
9. If you are going to adjust Raspberry Pi settings connect to it through the Robot(same way as you would connect to any wifi network) then open a browser and type http://wpilibpi.local/ into the browser search bar.
10. It is recommended to stay in the Read Only Tab for as much as possible. When switching one of the settings first switch into the Write tab and change the following:
* Change the team number to your current team number
* Change the Camera Resolution to the according resolution and frames(check with coaches)
* If a vision file exists please select it

1. Get SD card plug into laptop, download latest release of imaging, Download Etcher https://sourceforge.net/projects/etcher.mirror/, a grey tab will appear, select release download from windows explorer, select SD card, flash, once Sd card is flashed put back in pi, plug in pi, connect to bot, connect to pi with http://wpilibpi.local/, change team #, change camera res to 320, 240, 30, select vision python file for now, then get sd back out from pi, plug it back into laptop, windows disk 32 imager, create place to put imaging file, read, then from there repeat etcher process an image from file to remainning SD cards, check one again in rasberry pi, bot to make sure its working. Do not re image the orignal SD card as u might need to use it for backupl purposes