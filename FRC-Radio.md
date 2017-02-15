#FRC Radio

![](http://cdn3.volusion.com/vyfsn.knvgw/v/vspfiles/photos/am-3205-2.jpg?1476382101)

The Robot Radio allows wireless communications between the robot and the FMS during competitions, and between the robot and the driver laptop at other times. The radio for the 2017 competition (as of 2/14/2017) is an "_[Open-Mesh OM5P-AC Dual Band 1.17 Gbps Access Point](http://www.open-mesh.com/grp-om5p-ac-cloud-access-point.html)_" (AndyMark link _[here](http://www.andymark.com/FRC-Radio-OM5P-AC-p/am-3205.htm)_).

The radio is powered from the 12V/2A leads on the [[Voltage Regulator Module]]

##Formatting

To allow robot use, the radio must be formatted, with separate processes for formatting for FMS use and formatting for home use.

###FMS/Competition Use

This is the easy one. when you get to competition, take the radio to pit admin. Every competition with an FMS has a table set up with laptops and radio power supplies to image radios. Just follow the onscreen instructions to plug in the radio, enter "2656" or whatever future Quasics' number is (hey future Quasics, how are you doing?), and hit the image button.

###Home use

_[sourced from WPILib ScreenStepsLive](http://wpilib.screenstepslive.com/s/4485/m/13503/l/144986?data-resolve-url=true&data-manual-id=13503)_

**NOTE:** WPILib radio configuration tool can be downloaded _[here](https://usfirst.collab.net/sf/frs/do/viewRelease/projects.wpilib/frs.frc_radio_configuration_utility.frc_radio_configuration_utilit_3;jsessionid=+miD9roxUYY-ZUEk9LZcSUtd.tf)_

1. Power the radio (can be done from the [[VRM|Voltage Regulator Module]], and is often done from the previous year's bot)
2. Launch the config utility
  * Default location on _**64-bit**_ systems is **C:\Program Files (x86)\FRC Radio Configuration Utility**
  * Default location on _**32-bit**_ systems is **C:\Program Files\FRC Radio Configuration Utility\**
3. Chose LAN on the popup, and plug the radio into the port specified in the instructions (I believe it is the furthest from the power lead, but check to be safe)
4. click load firmware, and follow any onscreen instructions
5. after loading firmware, power cycle, and then enter the team number in the proper box, the robot name in the secondary box (if you need to distinguish between main and practice bots, and a password if you want (be sure to record the password, or you will need to re-image the radio later), and then hit the configure button)
