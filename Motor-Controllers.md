_Combining several pages to make them easy to find. Raymond Healy compiled the information_

## TODO: Comparison table

# Jaguar (Motor Controller)

![](http://www.vexrobotics.com/media/catalog/product/cache/11/image/296x/5e06319eda06f020e43594a9c230972d/2/1/217-3367-jaguar-motor-controller-a.jpeg)

The VEXpro Jaguar motor controller (now discontinued) is (obviously) a motor controller. Larger than any other type employed by Quasics, it can communicate with the [[RoboRio]] over [PWM](https://en.wikipedia.org/wiki/Pulse-width_modulation) or over the [CAN Bus](https://en.wikipedia.org/wiki/CAN_bus). Usually a last choice in terms of motor control for its increased footprint, and the fact that it is no longer sold, but still an old, reliable tool if it is needed.

## Other Resources
* [User Manual](https://content.vexrobotics.com/docs/217-3367-VEXpro_Jaguar_GettingStartedGuide_20130215.pdf)
* [Store Link](http://www.vexrobotics.com/217-3367.html)
* [PWM Coding Reference](http://first.wpi.edu/FRC/roborio/release/docs/cpp/classfrc_1_1SpeedController.html)
* [CAN Coding Reference](http://first.wpi.edu/FRC/roborio/release/docs/cpp/classfrc_1_1CANSpeedController.html)


# SPARK (Motor Controller)

![](http://cdn6.bigcommerce.com/s-t3eo8vwp22/products/112/images/733/SPARKonWhite__74165.1472440737.1280.1280.jpg?c=2)

The [REV Robotics](http://www.revrobotics.com/) SPARK motor controller is (surprise surprise) a motor controller. The SPARK is designed by FRC veterans with FRC in mind. The SPARK has built in limit switch support, allowing you to plug limit switches to force the motor to cut power without the need for a full soft or hard stop to be built in. 

## ~~Sonic~~ Raymond Sez

The SPARK is clearly designed to be an improved successor to the [[Talon SR|Talon SR (Motor Controller)]], continuing its legacy as one of the most reliable, durable, fan-less, low footprint, lightweight motor controllers. We are moving towards using them as a dominant motor controller type as of the 2017 season.

## Useful Links
* [REV Robotics buy page](http://www.revrobotics.com/spark/)
* [Amazon Prime buy page](https://smile.amazon.com/SPARK-Motor-Controller-REV-Robotics/dp/B0187YCAFI/ref=s9_simh_gw_g328_i1_r?_encoding=UTF8&fpl=fresh&pf_rd_m=ATVPDKIKX0DER&pf_rd_s=desktop-1&pf_rd_r=VJVVW9Q0WVB0P4PVWPZM&pf_rd_r=VJVVW9Q0WVB0P4PVWPZM&pf_rd_t=36701&pf_rd_p=1cded295-23b4-40b1-8da6-7c1c9eb81d33&pf_rd_p=1cded295-23b4-40b1-8da6-7c1c9eb81d33&pf_rd_i=desktop)
* [User Manual](http://www.revrobotics.com/content/docs/LK-ATFF-SXAO-UM.pdf)
* [Code Reference](http://first.wpi.edu/FRC/roborio/release/docs/cpp/classfrc_1_1SpeedController.html)

The [SPARK MAX](http://www.revrobotics.com/rev-11-2158/) from Rev Robotics is a member of the SPARK motor controller family, which can support both "brushed" and "brushless" DC motors, and supports PWM, CAN, and USB connectivity.

The USB interface (USB-C) is largely for configuration and control, allowing teams to test prototypes and tune controller settings without having to write full-scale code.

Other features include:
* Smart control modes
   * Closed-loop control
   * Follower mode
* Data port
   * Analog input
   * Limit switch input
   * Quadrature encoder input with index
* Brushless DC sensor connector
   * 3-phase hall sensors
   * Motor temperature sensor

## Important safety tips

* Spark Maxes cannot be used safely to control brushless motors without also ensuring that the encoder cables are connected between the motor and controller.  (We saw evidence of this while debugging a bad motor/controller on the drive base in 2022, when we "let the magic blue smoke out" of the motor; we later found a warning about this [in the documentation](https://docs.revrobotics.com/sparkmax/gs-sm/wiring-the-spark-max).)

## Additional comments

The SPARK MAX was first deployed by the team on our test bed platform as we prepped for the 2020 build season.  We paired each with a [[NEO Brushless Motor]] and used CAN for wiring, and found that we got **significantly** faster performance than in previous iterations (which used brushed motors).

We subsequently used them as the drive motors for our robots in 2020 (Nike), 2021 (Mae), and 2022 (Sally), as well as for the shooter and climbers on our 2022 robot.

Sometimes the Rev Client Will not be able to see the Spark Maxs. If this is the case, power off so nothing interferes, plug in from spark max into laptop via usb c and update individually

## Useful URLs
* [Rev robotics product page](https://www.revrobotics.com/rev-11-2158/)
* [Rev robotics documentation](https://docs.revrobotics.com/sparkmax/)
* [Rev robotics software resources](https://www.revrobotics.com/software/), including firmware updates and the REV Hardware Client (used to configure/manage/update the controllers)
* [Library installation](https://docs.revrobotics.com/sparkmax/software-resources/spark-max-api-information#c++-and-java)
* API documentation: [Java](https://codedocs.revrobotics.com/java/com/revrobotics/package-summary.html), [C++](https://codedocs.revrobotics.com/cpp/namespacerev.html)
* [Code examples](https://docs.revrobotics.com/sparkmax/software-resources/spark-max-code-examples)

# Victor Motor Controllers

![yolo](https://mililanirobotics.gitbooks.io/frc-electrical-bible/content/Motor_Controllers/victor.png)

The Victor Motor controller is a discontinued motor controller once produced be VexPro. Simple, reliable, and with active cooling from the small computer fan on standoffs above the main circuitry, powered from the battery leads

## Useful Links 
 *  [Programming Reference](http://first.wpi.edu/FRC/roborio/release/docs/cpp/classfrc_1_1SpeedController.html)

# Talon SR (Motor Controller)
![](http://cdn3.volusion.com/vyfsn.knvgw/v/vspfiles/photos/am-Talon-discontinued-2T.jpg?1442240393)

The (sadly discontinued (rip in peperoni)) **Talon Motor Controller** is a motor controller (no kidding, I never would have guessed (shut up you)). Simple, lightweight, fan-less, durable, reliable, and with a small real-estate requirement on the robot, the Talon was the primary choice, and is a tied contender with the [[SPARK Motor Controller|Spark (Motor Controller)]] for main use, being phased out as time marches steadily onward.

## Other Resources
* [Programming Reference](http://first.wpi.edu/FRC/roborio/release/docs/cpp/classfrc_1_1PWMSpeedController.html)
* [User Manual](http://files.andymark.com/Talon_User_Manual_1_3.pdf)

The Victor SPX motor controller is part of the Victor product line from Cross the Road Electronics, and supports both PWM & CAN, as well as including many features from the Talon controller line (including voltage control and closed loop position control).  It was co-developed by VEX Robotics and CTRE, and is 10% smaller and 25% lighter than the Victor SP.

![vsx_pic1__88956 1623362278](https://user-images.githubusercontent.com/5693091/153775337-a9a521cb-2433-48bd-8a30-48c67b9f36d4.jpg)

## Programming

* When wired using PWM, the Victor SPX is controlled using standard WPILib classes, such as the `frc::PWMVictorSPX` C++ class.
* When wired using CAN, the Victor SPX is controlled using the `ctre::phoenix::motorcontrol::can::VictorSPX` C++ class, which is included in the CTRE APIs (available [here](https://store.ctr-electronics.com/software/)).

## Useful links
* [Manufacturer web page](https://store.ctr-electronics.com/victor-spx/) - includes links to software, hardware user manual, CAD & drawings, and firmware

This is a page designed to walk(the reader) through how to change motor values for all functions of the Robot. These will be the values directly linked to the controllers used to control the robot's functions.
1. At the competition the radio will need to be connected to via ethernet cable(from the radio to the laptop)
2. Open the 2022 WPILIB VS CODE, if the Rapid React Code isn't open do the following:
![1](https://user-images.githubusercontent.com/83793330/180335337-013be5b2-e30b-424e-98ac-775d517379a4.PNG)
    1. Click on File
![2](https://user-images.githubusercontent.com/83793330/180335342-b64c9ecf-6370-4090-88b6-53dc3ca25d79.PNG)
    2. Open Folder
    3. In the file explorer navigate to the desktop and find the folder names either "Robotics", "Quasics" or something along those lines
![3](https://user-images.githubusercontent.com/83793330/180335345-99643921-f048-4a49-a3f5-4268608d2a5d.PNG)
    4. Naviage to folder named "Quasics 2022 Code"
![4](https://user-images.githubusercontent.com/83793330/180335350-c8263f90-2b3b-40cb-9c8b-14e16d3338a4.PNG)
    5. Select the folder named "Rapid React"
![5](https://user-images.githubusercontent.com/83793330/180335352-abfbd056-e5f0-4204-acc6-9afd0494445e.PNG)
    6. Click the open folder, then
![6](https://user-images.githubusercontent.com/83793330/180335358-628a128a-9738-43e5-8581-2ce76d6c07ea.PNG)
3. Click on the following drop downs:
    1. Src
![7](https://user-images.githubusercontent.com/83793330/180335359-ffd023c6-1908-4cf6-a8b8-1339ab01bfb2.PNG)
    2. Main
![8](https://user-images.githubusercontent.com/83793330/180335360-83204bfb-247b-4769-b30e-7bcd2c4b6cbd.PNG)
    3. Include
![9](https://user-images.githubusercontent.com/83793330/180335367-82a9a79b-259e-40cf-af71-3b94504ba5af.PNG))
4. Click on the file called "FORCOMPETITIONRobotConstants.h"
![10](https://user-images.githubusercontent.com/83793330/180335372-3a4399cd-1f5f-455d-8c1c-372a22ee0538.PNG)
5. Change whatever values that need to be altered
6. Click on the following icon(the white "W" with the black background and red outline)
![11](https://user-images.githubusercontent.com/83793330/180335374-03da61c7-f3e1-4f51-949c-6e1cbe7b0530.PNG)
7. In the search bar begin typing "Build Robot Code", Select that option
8. Once the Robot Code Builds, Click on the following icon(the white "W" with the black background and red outline). IF THE ROBOT CODE FAILS TO BUILD, CLICK SOMEWHERE IN THE FILE AND SPAM CONTROL Z UNTIL ALL CHANGES ARE REVERTED
9. MAKE SURE YOU ARE CONNECTED TO THE ROBOT VIA ETHERNET, in the search bar start typing "Deploy Robot Code", Select that option
10. Once the Robot Code deploys you may disconnect the ethernet cable from the RoboRio and YOU ARE ALL SET!
