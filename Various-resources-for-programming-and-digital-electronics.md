## FRC (RoboRio) programming

### Primary resources

* [Installing Eclipse for C++/Java](https://wpilib.screenstepslive.com/s/4485/m/13810/l/145002-installing-eclipse-c-java)
   * Changes from the 2016-2017 FRC instructions:
      * Despite the FRC instructions saying that you need to have the JDK installed, that's really only if you're just going to write Java code for the robot.  We don't, and only the JRE is needed, which can be downloaded from a separate link on the same page.  However, you **must** install the [Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html) version of the tools: Java 9 does not (yet) work in the FRC environment.
      * When downloading Eclipse, don't just use the "Download" link on the main page, and (at least in the lab) don't install it to "Program Files".
         1. Scroll down a little and click on the "Packages" link
         2. Follow the link to the "[Eclipse IDE for C/C++ Developers](https://www.eclipse.org/downloads/packages/eclipse-ide-cc-developers/oxygen1)" package.
         3. Download the archive package that's appropriate for your computer (e.g., 64-bit Windows in the lab).
         4. Open the downloaded archive and copy the Eclipse folder to someplace reasonable on your machine (e.g., your desktop).  Do **not** copy it to the "Program Files" directory.
<!--
      * Before starting Eclipse for the first time, you'll need to modify a file named "Eclipse.ini" (a.k.a. the "Eclipse configuration settings" file) inside the extracted folder.<p /> This is because Oracle has updated Java in a way that causes the current Eclipse build to crash on launch.  There is a work-around (documented [here](https://wiki.eclipse.org/Configure_Eclipse_for_Java_9#Configure_Eclipse_for_Java_9_modules)) until the Eclipse group updates their app.
         1. Open up the extracted folder.
         2. Right-click on the configuration settings file.
         3. Select "Open with | Wordpad" from the menu that appears.
         4. Scroll to the bottom of the file in Wordpad, and type "--add-modules=ALL-SYSTEM" (without quotes) on a line by itself at the end.
         5. Save the file and close Wordpad.  (You should now be able to run Eclipse.)
      * You do **not** need to follow the steps in "Adding Java to C++ Eclipse" or "Setting up the JDK in eclipse".
      * Make sure that you follow the "Option 1: Online Install" for installing the development plugins for Eclipse.
-->

* [Installing Subclipse for version control](https://github.com/subclipse/subclipse/wiki)

* [WPI Library C++ documentation](http://first.wpi.edu/FRC/roborio/release/docs/cpp/)
* [FRC Vision Processing resources](https://wpilib.screenstepslive.com/s/currentCS/m/vision)

### Secondary resources (articles, etc.)

* [Instructable on programming an FRC robot in 2015](http://www.instructables.com/id/Programming-an-FRC-Robot/)

### NavX support articles

* [Magnetometer calibration](http://www.pdocs.kauailabs.com/navx-mxp/software/tools/magnetometer-calibration/)
* [Sample code](http://www.pdocs.kauailabs.com/navx-mxp/examples/)

## Arduino programming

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

## Digital electronics

### Software
* [Fritzing](http://fritzing.org/home/) - a free tool for drawing circuit diagrams (used a lot in the Arduino world)

### Sample circuits
* [Basic NeoPixel strip circuit](https://github.com/quasics/quasics-frc-sw-2015/blob/master/Arduino/CircuitDiagrams/BasicStrip.pdf)

## Version control

Some useful introductory materials:
* [Version control overview (video)](https://www.youtube.com/watch?v=6_JtvswKzII)
* [A visual guide to version control](https://betterexplained.com/articles/a-visual-guide-to-version-control/)
* [Software developers know source control](https://simpleprogrammer.com/2017/01/16/software-developers-know-source-control/)

**TODO(matt): Add more to this section**
