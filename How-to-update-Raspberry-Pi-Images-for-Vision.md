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
![](https://www.google.com/url?sa=i&url=https%3A%2F%2Fdocs.wpilib.org%2Fen%2Fstable%2Fdocs%2Fsoftware%2Fvision-processing%2Fwpilibpi%2Fthe-raspberry-pi-frc-console.html&psig=AOvVaw0tLMVMzhWKi_cYQEF-xlQf&ust=1631919658216000&source=images&cd=vfe&ved=0CAsQjRxqFwoTCNC7y87MhPMCFQAAAAAdAAAAABAE)
* Change the team number to your current team number
* Change the Camera Resolution to the according resolution and frames(check with coaches)
* If a vision file exists please select it
11. To create a back up image on your laptop retrieve the SD card, put it into the adapter, plug it back into the computer.
12. Open Windows Disk 32 Imager, if the computer doesn't have the application follow this link: https://sourceforge.net/projects/win32diskimager/ and download it.
13. Create a place for the imaging file to be placed and then read the SD card. Once the SD card is read, there is now an image backup on the computer and to re image other SD cards repeat steps 5 - 8. The settings do not need to be changed due to the imaging already possesses all the proper settings.
14. Please do not re-image the SD card already in the Raspberry Pi, in case something goes wrong you want a card that is fully functionable.