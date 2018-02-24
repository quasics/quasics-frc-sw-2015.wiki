# FRC (RoboRio) programming

   * 2018 season: [Instructions for setting up the tools and getting the code](Setting-up-2018-RoboRio-tools)
   * 2017-2018 pre-season: [Instructions for setting up the tools and getting the code](Setting-up-(2017)-tools-for-programming-the-RoboRio)

## Primary resources

* [WPI Library C++ documentation](http://first.wpi.edu/FRC/roborio/release/docs/cpp/)
   * The [WPILib project home](https://github.com/wpilibsuite)
* [FRC Vision Processing resources](https://wpilib.screenstepslive.com/s/currentCS/m/vision)
   * [Notes from 2018 work](Image-processing-notes)<br />
   * The [GRIP project home](https://github.com/WPIRoboticsProjects/GRIP)
   * [Sample images for the 2018 game](https://github.com/wpilibsuite/roboRIOVisionExamples/tree/master/2018)
   * Some useful FIRST documentation on specific aspects of image processing
      * [Some advice on using code produced by GRIP on your robot](https://wpilib.screenstepslive.com/s/currentCS/m/24194/l/674733-using-generated-code-in-a-robot-program)
      * [FIRST docs on image processing, including distance computation](https://wpilib.screenstepslive.com/s/currentCS/m/vision/l/288985-identifying-and-processing-the-targets)
      * [Discussion of distance computation from 2017 game](https://wpilib.screenstepslive.com/s/currentCS/m/vision/l/683625-processing-images-from-the-2017-frc-game)
   * Stuff to consider when doing image processing on the driver's station:
      * Default URL for a USB camera plugged into the Rio is http://<ipaddress>:1181/stream.mjpg.  (For example, in the the lab using radio C, that's http://10.26.56.31:1181/stream.mjpg.)
      * [Reading network table data on the robot (e.g., data from the DS)](https://wpilib.screenstepslive.com/s/3120/m/7912/l/80205-writing-a-simple-networktables-program-in-c-and-java-with-a-java-client-pc-side)
   * OpenCV documentation of interest
      * [Calibrating your camera (to remove distortion)](https://docs.opencv.org/2.4/doc/tutorials/calib3d/camera_calibration/camera_calibration.html)
   * Stuff from other teams
      * [Vision Tracking in FRC — What I’ve Learned this Year](https://medium.com/@christopherariagno/vision-tracking-in-frc-what-ive-learned-this-year-2bbb2e713794)
      * [Another team's sample code, including distance computation using the images](https://github.com/TheGuyWhoCodes/LiftTracker)

## SysAdmin resources
* [Re-imaging the RoboRio](https://wpilib.screenstepslive.com/s/currentCS/m/getting_started/l/144984-imaging-your-roborio)

## Secondary resources (articles, etc.)

* [Instructable on programming an FRC robot in 2015](http://www.instructables.com/id/Programming-an-FRC-Robot/)

### NavX support articles

* [Magnetometer calibration](http://www.pdocs.kauailabs.com/navx-mxp/software/tools/magnetometer-calibration/)
* [Sample code](http://www.pdocs.kauailabs.com/navx-mxp/examples/)
* [Code documentation](http://www.kauailabs.com/public_files/navx-mxp/apidocs/c++/annotated.html)
   * NavX project home: https://github.com/kauailabs/
   * NavX library repository URL: https://github.com/kauailabs/navxmxp.git

### Version control

Some useful introductory materials:
* [Version control overview (video)](https://www.youtube.com/watch?v=6_JtvswKzII)
* [A visual guide to version control](https://betterexplained.com/articles/a-visual-guide-to-version-control/)
* [Software developers know source control](https://simpleprogrammer.com/2017/01/16/software-developers-know-source-control/)

**TODO(matt): Add more to this section**

# Arduino programming

* [Arduino project site](https://www.arduino.cc)
   * [Arduino IDE download](https://www.arduino.cc/en/Main/Software)
   * [Arduino language reference](https://www.arduino.cc/en/Reference/HomePage)
* Some tutorials
   * [From the Arduino project](https://www.arduino.cc/en/Tutorial/HomePage)
   * Some commercial kits we've picked up
      * [Sunfounder](https://www.sunfounder.com/learn)
      * [Elegoo](https://www.elegoo.com/download/)

Want to get some hardware to play with?  This is the stuff I've been buying for the team's use, but there's lots of other sellers out there.
* [Arduino Uno](https://smile.amazon.com/gp/product/B01EWOE0UU/)
* [Arduino Mega](https://www.amazon.com/gp/product/B01H4ZLZLQ)
* A couple of kits from SunFounder, available with/without an Arduino: [kit 1](https://www.amazon.com/gp/product/B00CXMMDZI), [kit 2](https://www.amazon.com/gp/product/B00D9M4BQU)
* A couple of kits from Elegoo: [basic kit](https://www.amazon.com/gp/product/B01DGD2GAO), [super starter kit](https://www.amazon.com/gp/product/B01D8KOZF4)

# Digital electronics

## Software
* [Fritzing](http://fritzing.org/home/) - a free tool for drawing circuit diagrams (used a lot in the Arduino world)

## Sample circuits
* [Basic NeoPixel strip circuit](https://github.com/quasics/quasics-frc-sw-2015/blob/master/Arduino/CircuitDiagrams/BasicStrip.pdf)

## Misc. notes
* [[LED Lighting]]
* [Bi-Directional Logic Level Converter Hookup Guide](https://learn.sparkfun.com/tutorials/bi-directional-logic-level-converter-hookup-guide)
   * These converters can be used to (safely) connect the serial port on a Robo Rio to a serial line on an Arduino (e.g., to allow the Rio to send commands for lighting control to an Arduino, or to ask it for information being obtained from a Pixy camera or sensors that are wired to the Arduino).  They allow signals (such as serial port data) that may be running at different voltages between the two devices to be translated cleanly (e.g., between the 5V used by an Arudino, and the 3.3V used by a device such as a RoboRio).