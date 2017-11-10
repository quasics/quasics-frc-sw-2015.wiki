# FRC (RoboRio) programming

## Setting up Eclipse for FRC development

To install Eclipse, you'll need to follow a subset of the instructions from [FIRST's documentation](https://wpilib.screenstepslive.com/s/4485/m/13810/l/145002-installing-eclipse-c-java), with the changes outlined below:

   1. [Getting Java](https://wpilib.screenstepslive.com/s/4485/m/13810/l/145002-installing-eclipse-c-java#getting_java)
      * Despite the FRC instructions saying that you need to have the JDK installed, that's really only if you're just going to write Java code for the robot.  We don't, and only the JRE is needed, which can be downloaded from a separate link on the same page.  However, you **must** install the [Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html) version of the tools: Java 9 does not (yet) work in the FRC environment.
   2. [Installing the C++ Toolchains](https://wpilib.screenstepslive.com/s/4485/m/13810/l/145002-installing-eclipse-c-java#installing_the_c_toolchains_c_teams_only)
   3. To get Eclipse, use this process:
      1. [Eclipse IDE for C/C++ Developers](https://www.eclipse.org/downloads/packages/eclipse-ide-cc-developers/oxygen1)" package
      2. Download the archive package that's appropriate for your computer (e.g., 64-bit Windows in the lab).
      3. Open the downloaded archive (e.g., by double-clicking on the downloaded file) and copy the "Eclipse" folder inside it to someplace reasonable on your machine (e.g., your desktop).  Do **not** copy it to the "Program Files" directory.
   4. [Starting Eclipse for the first time](https://wpilib.screenstepslive.com/s/4485/m/13810/l/145002-installing-eclipse-c-java#starting_eclipse_for_the_first_time)
   5. [Configuring Eclipse](https://wpilib.screenstepslive.com/s/4485/m/13810/l/145002-installing-eclipse-c-java#Configuring-eclipse)
   6. [Installing the development plugins - Option 1: Online Install](https://wpilib.screenstepslive.com/s/4485/m/13810/l/145002-installing-eclipse-c-java#Installing-the-development-plugins---Option-1:-Onl)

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

To install Subclipse for version control: <!-- (https://github.com/subclipse/subclipse/wiki) -->
   1. Open Eclipse
   2. Select "Help | Install new software"
   3. Click on the "Add..." button, then fill in the "Add Repository" dialog with:
      * Name: Subclipse
      * Location: https://dl.bintray.com/subclipse/releases/subclipse/latest/
   4. Click "OK" to add the new software repository.
   5. Eclipse will scan the repository, and then present a list of components to be installed.  Select:
      * <b style="color: red;">TODO: Matt needs to fill this in</b>
   6. Click "Next".
   7. Click "Next" again.
   8. Click on the radio button to accept the licensing terms, then click "Finish".
   9. After a bit, Eclipse will display a prompt to ask if you're willing to install unsigned software.  Tell it to continue.
   10. After installing the software, Eclipse will ask permission to restart.  Tell it to do so.

* Check out a copy of the team's source code.
   * <b style="color: red;">TODO: Matt needs to fill this in</b>

## Primary resources

* [WPI Library C++ documentation](http://first.wpi.edu/FRC/roborio/release/docs/cpp/)
* [FRC Vision Processing resources](https://wpilib.screenstepslive.com/s/currentCS/m/vision)

## Secondary resources (articles, etc.)

* [Instructable on programming an FRC robot in 2015](http://www.instructables.com/id/Programming-an-FRC-Robot/)

### NavX support articles

* [Magnetometer calibration](http://www.pdocs.kauailabs.com/navx-mxp/software/tools/magnetometer-calibration/)
* [Sample code](http://www.pdocs.kauailabs.com/navx-mxp/examples/)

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
