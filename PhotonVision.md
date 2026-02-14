# PhotonVision setup
We use the BeeLink mini PC for vision processing at this moment; references to a raspberry pi are outdated/from previous seasons. To be cleaned up more


## Installing PhotonVision on a "normal" RasPi
The basic installation process for the a "stock" image running on a Raspberry Pi can be found [on the PhotonVision web site](https://docs.photonvision.org/en/latest/docs/installation/sw_install/raspberry-pi.html).

### Configuring the RasPi for read-only booting

The PhotonVision team provides an image that is configured to boot as a "read/writable" image.  This is great for initial set-up/configuration of the pipeline, but it risks corrupting the filesystem if power is unexpectedly cut to the Raspberry Pi.  In our case, this means *whenever the robot gets turned off* (so... a lot of risk over time).

The solution is to update the OS configuration (preferably _after_ the camera/pipeline is fully in place) so that it will default to booting in a way that the filesystem is treated as read-only data.

There are directions for doing this [here](https://medium.com/@andreas.schallwig/make-your-raspberry-pi-file-system-read-only-raspbian-buster-c558694de79), along with information on how to temporarily make the image "writeable" if changes are required (e.g., new versions of the PhotonVision software, updating the camera configuration, etc.).

### Step By Step Process:

**Step 1:** Download current version of photon vision from [here](https://github.com/PhotonVision/photonvision/releases) - select the most recent revision -> assets -> "photonvision-vXXXX.XX.X-linuxarm64_RaspberryPi.img.xz

**Step 2:** With the SD card in the computer, use something like [Balena Etcher](https://github.com/balena-io/etcher/releases/tag/v1.18.11) to flash the SD card from the raspberry Pi with the current image.

**Step 3:** Put the MicroSD card back into the raspberry pi, then configure the pipelines using the web interface.  (This should be available [here](http://photonvision.local:5800/#/dashboard) when you're on the same network as the RasPi, so make sure you're connected to the robot and the raspberry pi is also connected before opening this link.)  This will let you get the camera set up, resolution, apriltag family, etc. This _can_ be changed later, if needed, but it's easier to do before putting the Pi into read-only mode by default.

**Step 4:** Disconnect the raspberry pi from the robot's networ, and connect it to a monitor with a mouse, keyboard, ethernet, HDMI, and power.

**Step 5:** Follow [the website guide](https://medium.com/@andreas.schallwig/make-your-raspberry-pi-file-system-read-only-raspbian-buster-c558694de79) to configure it for read-only mode, as well as the optional "ro/rw" switcher thing.
* Note, use 'sudo nano [insert file name here]' to open and edit a file. Make the changes, then hit ctrl+o, enter, then ctrl+x to save then exit.
* To log onto the Pi, use the username "pi" and the password "raspberry".

**Step 6:** Once everything is working, [MAKE A CLONE AND SAVE IT](https://thepihut.com/blogs/raspberry-pi-tutorials/17789160-backing-up-and-restoring-your-raspberry-pis-sd-card). This is a tedious process, so saving yourself the pain of redoing all that makes reimaging it much easier.(You will need another img file to clone the current file, you can download a new raspberry pi image from the GitHub and then overwrite it in said cloning software)

**Step 7:** If you needed to adjust the pipeline after setting up read-only mode, connect to the raspberry pi through the robot, then log onto it using PuTTY to set the pi to read-write mode before making your changes then returning it to read-only mode. If the changes are major, consider cloning the sd card again just to be safe. 


**Notes:**
* The process of configuring the Pi to boot in read-only mode is somewhat complex (lots of steps).  You'll need to have the Pi plugged into a network with Internet access, and it's easiest if you can have both a keyboard/monitor connected to it (for console access) *and* can connect to it via SSH (e.g., using "Putty" to connect to "photonvision.local" as user "pi", password "raspberry"). The easiest way to do this is to go to one of the monitors, unplug the mouse, keyboard, hdmi, and ethernet cable and plug them all into the raspberry pi. Then plug the power in (micro usb or usb c)
* *Because* this process is complex, it's a **very** good idea to make a backup image of the RasPi's SD card before you get started (so, capturing any initial PhotonVision pipelines, etc.), and after you've got everything working (so that you can quickly deploy a replacement image if things happen like your RasPi's SD card getting physically damaged; "ask us how we know!").
* When asked to edit a file, using "sudo nano [insert file locations]" and make the required edits
* Corrections to the tutorial (**Check here if anything is spitting back errors**): 
   * When creating the read-only and read-write swap command, remove the " ; sudo mount -o remount,ro /boot" part from the parts that say alias and replace it with " ; sudo systemctl daemon-reload"
   * When making the bash.bash_logout file, make sure to add "sudo" before the commands, additionally, omit the "mount -o remount,ro /boot" and add the command "sudo systemctl daemon-reload"

### Configuring the BeeLink for Smart Dashboard configuration
- Once the Bee Link is configured (TODO: How was this done?), connect it to the roboRio. Connect to [http://photonvision.local:5800/#/dashboard](http://photonvision.local:5800/#/dashboard). Note that if you put in `https://`, you will likely get a security warning. This is because the photon vision setup does not provide secure HTTP, so the browser tries to protect you from treating it like a secure website. (By putting `http://` we are telling the browser that we do not expect the website to be secure/encrypted). 
- Go to the "Camera Matching" tab to activate the connected cameras. 
- Go to the "Settings" tab to import old settings (These are checked into Git for 2025 [here](https://github.com/quasics/quasics-frc-sw-2015/blob/master/Quasics2025Code/photonvision-settings-export.zip).), or export current settings (Please check them into git!)
- If it is not connecting to the smart dashboard, check that your "Team Number/Network Tables address" is set to 2656.
![Screenshot](https://github.com/user-attachments/assets/01aa369a-a468-43dd-aa1e-0c56c80871fe)





### Additional resources

* [How to backup/restore a RasPi SD card](https://thepihut.com/blogs/raspberry-pi-tutorials/17789160-backing-up-and-restoring-your-raspberry-pis-sd-card)
  * This is helpful to be able to "snapshot" versions of the RasPi installation as you make progress.  (For example, after initial setup of PhotonVision with an initial pipeline, or after configuring the Pi to automatically boot as read-only, etc.)

# Setting up PhotonVision on a Mini PC
* [External documentation](https://docs.google.com/document/d/1lOSzG8iNE43cK-PgJDDzbwtf6ASyf4vbW8lQuFswxzw/edit#heading=h.an3vavbx1wdo)

* https://www.chiefdelphi.com/t/photonvision-beta-2023-apriltags/415626/24

Linking April Tags with Autonomous Code:
Here are the calculations under the 2023 charged up code, DriveWithVision, that at least try to explain how it was found where the robot should end up being.

![IMG_0620](https://github.com/quasics/quasics-frc-sw-2015/assets/47063590/62725b4a-9ecc-44c4-9331-da0340e93cc0)
![IMG_0619](https://github.com/quasics/quasics-frc-sw-2015/assets/47063590/bc4fcccd-5432-4e7b-8cb7-66d05f29db26)
![IMG_0618](https://github.com/quasics/quasics-frc-sw-2015/assets/47063590/567ff542-8ee0-411f-aff7-c25926c30003)


### Additional software:

It was helpful to also install the following software packages (using `sudo apt-get install <PACKAGE_NAME>`):

* net-tools
* avahi-utils
* avahi-daemon
* overlayroot

It was also helpful to set up configurations for the avahi-daemom, which lets you "discover" the computer via [Zero-conf](https://en.wikipedia.org/wiki/Zero-configuration_networking)/[Bonjour](https://en.wikipedia.org/wiki/Zero-configuration_networking#Apple_Bonjour), advertising the following services (and using "%h" for service names):

* [for SSH](https://github.com/avahi/avahi/blob/master/avahi-daemon/ssh.service)
* [for http](https://sosheskaz.github.io/tutorial/2016/09/26/Avahi-HTTP-Service.html), pointing at port 5800

### Getting rid of boot delays from network manager

As discussed in the set-up docs referenced above, installing PhotonVision will also add the "network manager" service to the machine, which will *significantly* slow down the boot process.  The docs talk about how to disable this service, and this is also discussed in a number of places on the net, including [this post on "AskUbuntu"](https://askubuntu.com/questions/972215/a-start-job-is-running-for-wait-for-network-to-be-configured-ubuntu-server-17-1).

### Configuring the Beelink for read-only booting

The docs above talk about how to use "overlayroot" to boot the box in read-only mode in order to keep the SSD from being corrupted in case of an "unexpected power failure", which is *very* important for us since power can fail at any time.  (Specifically, when the robot is turned off.)  However, the "how-to" is a little sketchy.

What Mr. Healy has done on our box for 2024 is outlined below.  (Note: at each step along the way, the changes were tested by re-running `sudo update-grub` and then rebooting the box and performing the specified confirmation steps.)

1. Update `/etc/default/grub` with the following settings:<br/>
```
# timeout styles: hidden (default on install), menu, countdown
GRUB_TIMEOUT_STYLE=menu
# timeout in seconds (default on install was 0)
GRUB_TIMEOUT=3
```
  * **Confirmation steps:** on reboot, the computer should display a menu of boot configurations and let you select which one to use; after 3 seconds, it should simply boot using the first configuration.
2. Set up an additional option in GRUB2, allowing us to configure an alternate boot mode, using the approach discussed [here](https://askubuntu.com/questions/1155064/grub2-create-2nd-boot-entry-with-different-kernel-command-line-options-in-grub).<br/>Changes to `/etc/default/grub`:<br/>
```
export GRUB_CMDLINE_LINUX_EXTRA=""
```
Changes to `/etc/grub.d/10_linux`:<br/>
```
# mhealy: Start of second (custom) option
linux_entry "${OS} (test)" "${version}" simple \
"${GRUB_CMDLINE_LINUX} ${GRUB_CMDLINE_LINUX_DEFAULT} ${GRUB_CMDLINE_LINUX_EXTRA}"
# mhealy: End of second (custom) option
```
  * **Confirmation steps:** on reboot, the computer should include a new boot configuration ("Ubuntu (test)") in the menu.  Selecting this option should boot normally.
3. Change the `GRUB_CMDLINE_LINUX_EXTRA` variable in `/etc/default/grub` to be: `export GRUB_CMDLINE_LINUX_EXTRA="quiet splash"`
  * **Confirmation steps:** on reboot, boot using the configuration you've added.  The boot should run normally, but nearly all of the messages displayed during the boot should be hidden.
4. Change the `GRUB_CMDLINE_LINUX_EXTRA` variable in `/etc/default/grub` to be: `export GRUB_CMDLINE_LINUX_EXTRA="overlayroot=\"tmpfs:swap=1,recurse=0\""`
  * **Confirmation steps:** on reboot, boot using the configuration you've added.  Log on, and create a test file (can be empty) in your home directory.  Reboot (again, using the new configuration), log on, and confirm that the test file isn't there.
5. Make some final changes to the configuration files:<br/>
Change the `GRUB_DEFAULT` variable in `/etc/default/grub` to be:<br/>
```
GRUB_DEFAULT=1   # Default to the read-only configuration (#2 in the list)
```
Change the line in `/etc/grub.d/10_linux` that generates the new configuration to:<br/>
```
# mhealy: Start of second (custom) option
linux_entry "${OS} (read-only)" "${version}" simple \
"${GRUB_CMDLINE_LINUX} ${GRUB_CMDLINE_LINUX_DEFAULT} ${GRUB_CMDLINE_LINUX_EXTRA}"
# mhealy: End of second (custom) option
```
  * **Confirmation steps:** on reboot, the new configuration should now be named "Ubuntu (read-only)", and should be selected by default.

Notes:

* We tried following some [guidance on the GRUB2 settings](https://www.howtogeek.com/196655/how-to-configure-the-grub2-boot-loaders-settings/), and making additional changes to `/etc/default/grub` that would allow us to remember the selected boot configuration, making it a little easier to flip back and forth during testing, etc.  However (as might be expected), booting in read-only mode meant that the last boot mode wasn't saved.
* Some other settings can be configured in GRUB2, as outlined [here](https://help.ubuntu.com/community/Grub2/Setup#Configuring_GRUB_2).

### Additional information

* Per Beelink's technical support, the barrel jack size for the power interface is 5.5mm x 2.5mm.
* Configuring a [Beelink EQ* for autoboot on power-on](https://www.reddit.com/r/BeelinkOfficial/comments/13lqrz4/beelink_eq12_eq12pro_how_to_set_auto_power_on/)
* If someone accidentally installs/enables a graphical login, this can significantly impact the machine's performance.  Be sure to switch it back to a "multi-user" default ([resource 1](https://www.linuxuprising.com/2020/01/how-to-boot-to-console-text-mode-in.html), [resource 2](https://www.linuxquestions.org/questions/debian-26/how-do-i-disable-x-at-boot-time-so-that-the-system-boots-in-text-mode-4175630991/))

## Installing PhotonVision on an OrangePi

### Basic outline
1. Install the [OrangePi PhotonVision image](https://docs.photonvision.org/en/latest/docs/installation/sw_install/orange-pi.html) on an SD card, and boot the OrangePi.
  * Default account is user `pi`, password `raspberry`.
  * Note that the directions provided by PhotonVision indicate that additional steps are needed on an OrangePi **4** that aren't required for an OrangePi **5**.
2. Change default shell to Bash via `chsh`, and type `/usr/bin/bash` when prompted for the new shell.
  * This will change the default command interface to something that supports arrow keys for history/editing, along with other "niceties".
  * After changing the shell, you may want to log out and back in again (allowing it to take effect)
3. Update the system:
  * `sudo apt-get update`
  * `sudo apt-get upgrade`
  * `sudo apt-get dist-upgrade`
  * `sudo reboot`
4. Install additional packages: `sudo apt-get install net-tools avahi-utils avahi-daemon overlayroot`
5. Set up advertising configurations for the avahi-daemom, which lets you "discover" the computer via [Zero-conf](https://en.wikipedia.org/wiki/Zero-configuration_networking)/[Bonjour](https://en.wikipedia.org/wiki/Zero-configuration_networking#Apple_Bonjour), advertising the following services (and using "%h" for service names):
  * [for SSH](https://github.com/avahi/avahi/blob/master/avahi-daemon/ssh.service)
  * [for http](https://sosheskaz.github.io/tutorial/2016/09/26/Avahi-HTTP-Service.html), pointing at port 5800


### Scratch notes

* Default Debian image password: `orangepi`
* Directions to get a Debian image booting on the OrangePi are [on the OrangePi wiki](http://www.orangepi.org/orangepiwiki/index.php/Orange_Pi_5#Starting_Orange_Pi_5_for_the_first_time).

## Installing PhotonVision on a Romi

Base directions are available [on the PhotonVision site](https://docs.photonvision.org/en/latest/docs/getting-started/installation/install/romi.html)

Based on Mr. Healy's experiments with the process outlined above, there appear to be some additional "tweaks" that are needed on the Romi.

* The Romi currently needs to be in "read/write" mode _whenever_ PhotonVision is running (including when auto-started).
   * The PhotonVision docs suggest that this is only needed when trying to save logs and configurations; however, the program appears to fail to load the configuration or connect to the camera if the Romi is in read-only mode when you connect to the PhotonVision server via a web browser.
   * [A bug](https://github.com/PhotonVision/photonvision/issues/634) has been filed about this with the PhotonVision team.
   * For now, a work-around appears to be to connect to the Romi web interface first, and switch the Romi to "writeable" before connecting to the PhotoVision web interface.

* The memory being allocated for the JVM when running PhotonVision appears to be too low.
   * The file at `/lib/systemd/system/photonvision.service` should be updated to change the `-Xmx512m` parameter (.5GB) to `-Xmx1024m` (1GB).  (If you're not familiar with editing files under Linux, please talk to Mr. Healy.)

* The installer provided for "Other Debian-Based Co-Processor Installation" appears to install the generic JAR file (for use on Windows, Linux, etc.).
   * This is documented in an [existing bug](https://github.com/PhotonVision/photonvision/issues/566) with the PhotoVision project.
   * There is a separate JAR file in the PhotonVision download set that is apparently specific to the Raspberry Pi; this file needs to be downloaded to the Pi, moved into the correct directory, and reconfigured for appropriate use.
   * For example:
```
% sudo wget "https://github.com/PhotonVision/photonvision/releases/download/v2023.1.1-beta-6/photonvision-v2023.1.1-beta-6-raspi.jar" -O /opt/photonvision/photonvision.jar
% sudo chown root.root /opt/photonvision/photonvision.jar
% sudo chmod a+x /opt/photonvision/photonvision.jar
```

## Standard connection info
* For Gladys:
   * [PhotonVision app](http://10.26.56.24:5800/)
   * SSH as pi@10.26.56.24
   * The hostname "photonvision.local" _may_ work, but it depends on mDNS resolution being enabled

* Sally Raspberry Pi SSH login
   * Username: pi
   * Password: raspberry

* For Romi:
   * [PhotonVision app](http://10.0.0.2:5800/#/dashboard)
   * SSH as pi@10.0.0.2

## Additional resources
* [Using PhotonVision in FRC](https://docs.google.com/presentation/d/1jWI084k_ajXSdM9D9Yv7fgtcw47BqAu9SVIZjuO7Lkc/edit#slide=id.p) (presentation from Dec2023 SCRA Academy)

# Setting up image streams on the driver's station

This should simply be a matter of:
* Bringing up Shuffleboard on the driver's station
* Pulling open the tab on the left-hand side of the window
* Clicking on the "Camera Server" section
* Dragging one of the camera streams onto a sufficiently large region of the main window

**Worst-case** scenario, you can also try opening a web browser and pointing it at either the [raw image stream](http://photonvision.local:1181/) or the [processed stream](http://photonvision.local:1182/), and then adjusting windows on the laptop to suit the drive team's needs.

## Trouble-shooting

* If the Camera Server list is empty:
  * Make sure that the coprocessor running PhotonVision is actually running.
  * Make sure that PhotonVision is _running_ on the coprocessor (e.g., try connecting to http://photonvision.local:5800, assuming that the coprocessor's hostname _is_ "photonvision").
  * Make sure that the camera(s) are detected, and the image streams are active (e.g., by checking the main page for PhotonVision on the coprocessor, or browsing the streams directly).
  * Check the configuration settings in PhotonVision, and make sure that the team number is configured.  (If it isn't, then PhotonVision won't "know" what robot to connect to in order to publish the information.)


### OLD VERSIONS
## Infinite Recharge

Using cv-inrange-demo.py on the example image captured, the following bounding values were obtained for the retro-reflective tape on the high goal:
- H: 21/77
- S: 31/255
- V: 148/255


# Raspi writeup from 2021

# What you need to have
* A computer with SD card reader/writer
* A micro SD card (with SD adapter, if needed for reader)
* Network connection
* Raspberry Pi

# Notes
* The instructions outlined under "Process" (below) assume that you're using a Microsoft Windows computer.
   * The same tasks can be done using a Mac/Linux/ChromeOS box, but some pieces (e.g., the software used to burn the image to an SD card, or to clone it for backup after configuration) will be different.
   * See [the Raspberry Pi website](https://www.raspberrypi.org/documentation/computers/getting-started.html) for some additional information.

* Always try to use a second SD card when installing a new Raspberry Pi image.
   * This allows you to keep the SD card already in use for vision on the robot as a fully-configured fallback, just in case anything goes wrong during setup.
   * It's also a good idea to keep the card configured with the old software as a backup for at least a little while (e.g., until after the new image has been fully tested and proven to be working as needed).


# Process

## Burning the new image
1. Get SD card with adapter and plug into computer, the opening on the computer should look something like this 
![](https://www.wikihow.com/images/5/5c/Mount-an-SD-Card-Step-16-Version-3.jpg)
2. Then go to https://github.com/wpilibsuite/WPILibPi/releases and scroll down until the downloads are shown they will be under the Assets drop down menu(see image) the download you want to click will be something like this: WPILibPi_image-v2021.3.1.zip the numbers will be different due to the latest release available.
3. Save the download release into the file explorer where it can be accessed for later.
4. Launch the "Etcher" app.
   * If this is not installed on the machine, go to https://sourceforge.net/projects/etcher.mirror/, download the installer, then install the application on the machine.
5. After launching "Etcher", a grey tab will open and you need to click the button flash from file
![](https://upload.wikimedia.org/wikipedia/commons/1/15/BalenaEtcher_v1.5.97.png)
6. Select the file that you have downloaded earlier and then select the SD card in the menu that appears.
7. Once SD card is flashed you have updated it, but its setting have been reset to default (e.g., wrong team number, camera customization and vision processing app are lost, etc.). It is recommended that you plug the SD card back into the Raspberry Pi in order to change its setting to its correct ones.

## Updating settings on the Raspberry Pi (and backing it up)
1. Plug the SD card into the Raspberry Pi on the robot, and then turn the robot on.
2. Connect to it through the Robot's radio (the same way as you would connect to any wifi network).
3. Open a browser and type http://wpilibpi.local/ into the browser search bar.
4. It is recommended to stay in the "Read Only" mode for as much as possible. When switching one of the settings first switch into the Write mode, save the changes, and then switch back to "Read only" mode. 
5. The following settings need to be altered (you will need to toggle tabs on the left hand side of the screen in order to get to the settings):
![](https://docs.wpilib.org/en/stable/_images/system-status.png)
* Change the team number to your current team number (e.g., "2656").
* Change the Camera Resolution to the according resolution and frames (check with coaches).
* If an app should be installed on the RasPi for vision process (e.g., as was done for "Infinite Recharge At Home"), upload it to the RasPi.
6. **TODO: Add steps for how to confirm the settings added above, especially camera.**
7. After updating the configuration, create a back up image on your laptop by first removing the SD card from the RasPi, putting it into the adapter, and plugging it back into the computer.
8. Open Windows Disk 32 Imager.
   * If the computer doesn't have the application, it can be installed from https://sourceforge.net/projects/win32diskimager/.
![](https://a.fsdn.com/con/app/proj/win32diskimager/screenshots/Win32DiskImager-1.0.png/max/max/1)
9. Create a place for the imaging file to be placed and then read the SD card. Once the SD card is read, there is now an image backup on the computer.
   * Note: To re-image other SD cards, you can use the backup image (rather than the "default" version downloaded from GitHub) and follow steps 4 - 6 from the "Burning the new image" section (above), using the backup copy on the computer.
   * The settings should not need to be changed when using the backup image, as it is already configured for the team's robot.
