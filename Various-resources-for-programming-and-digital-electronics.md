# FRC (RoboRio) programming

## Setting up tools and getting the code
### Current instructions
   * 2019 season:
      * Instructions from FIRST on installing the core tools are available [here](https://wpilib.screenstepslive.com/s/currentCS/m/cpp/l/1027500-installing-c-and-java-development-tools-for-frc).
      * A page with the instructions for setting up our build environment have been started [here](Setting-up-2019-RoboRio-tools), but are not yet finished.

### Other versions
The following instructions are for other versions of the tools/IDE.  **DO NOT USE THESE FOR 2019 CODING** unless you really know what you're doing (and even then, talk to Matt first).

   * 2019 pre-season:
      * [Instructions from FIRST for setting up the Alpha version of tools](https://wpilib.screenstepslive.com/s/currentCS/m/79833/c/259485)
      * Additional notes from the Alpha:
         * If installing VS Code on a Mac, you may need to run the command "<code>xattr -d com.apple.quarantine <i>/path/to/where/you/installed/</i>Visual\ Studio\ Code.app</code>" in order to allow it to [automatically] update itself.
         * The documented process for converting Eclipse projects to VS Code appears to not work (at least when attempted on a Mac): clicking on the "Upgrade Project" button doesn't actually *do* anything. :-(
   * Old:
      * 2018 season: [Instructions for setting up the tools and getting the code](Setting-up-2018-RoboRio-tools)
      * 2017-2018 pre-season: [Instructions for setting up the tools and getting the code](Setting-up-(2017)-tools-for-programming-the-RoboRio)

## Primary resources

* [WPI Library C++ documentation](http://first.wpi.edu/FRC/roborio/release/docs/cpp/)
   * The [WPILib project home](https://github.com/wpilibsuite)
* Video/vision processing
   * [FRC Vision Processing resources](https://wpilib.screenstepslive.com/s/currentCS/m/vision)
   * [Using a Raspberry Pi as a vision coprocessor](https://wpilib.screenstepslive.com/s/currentCS/m/85074)
   * [Notes from 2018 work](Image-processing-notes)<br />
* [Pneumatics Manual](https://firstfrc.blob.core.windows.net/frc2017/pneumatics-manual.pdf)
* [Sensor handling](https://wpilib.screenstepslive.com/s/currentCS/m/cpp/c/88682), a subset of which includes:
   * [Limit switches](https://wpilib.screenstepslive.com/s/currentCS/m/cpp/l/241867-switches-using-limit-switches-to-control-behavior)
   * [Accelerometers](https://wpilib.screenstepslive.com/s/currentCS/m/cpp/l/241870-accelerometers-measuring-acceleration-and-tilt)
   * [Ultrasonic sensors (for distance measurement)](https://wpilib.screenstepslive.com/s/currentCS/m/cpp/l/241873-ultrasonic-sensors-measuring-robot-distance-to-a-surface)
   * [Encoders](https://wpilib.screenstepslive.com/s/currentCS/m/cpp/l/241875-encoders-measuring-rotation-of-a-wheel-or-other-shaft)
   * [Operating the robot with feedback from sensors (PID control)](https://wpilib.screenstepslive.com/s/currentCS/m/cpp/l/241879-operating-the-robot-with-feedback-from-sensors-pid-control)

## Secondary resources (articles, etc.)

* [Instructable on programming an FRC robot in 2015](http://www.instructables.com/id/Programming-an-FRC-Robot/)
* [FRC Programming Done Right](https://frc-pdr.readthedocs.io/en/latest/)
<!-- https://www.chiefdelphi.com/forums/showthread.php?t=166071&page=7 -->

### NavX support articles

* [Magnetometer calibration](http://www.pdocs.kauailabs.com/navx-mxp/software/tools/magnetometer-calibration/)
* [Sample code](http://www.pdocs.kauailabs.com/navx-mxp/examples/)
* [Code documentation](http://www.kauailabs.com/public_files/navx-mxp/apidocs/c++/annotated.html)
   * NavX project home: https://github.com/kauailabs/
   * NavX library repository URL: https://github.com/kauailabs/navxmxp.git

### Analog FRC Gyro information
* [ADXRS450 Gyroscope product information](http://www.analog.com/en/products/sensors-mems/gyroscopes/adxrs450.html)
   * [FRC-related product info](https://ez.analog.com/blogs/engineeringmind/2017/01/18/using-the-first-gyro-board-in-frc-labview), including pictures of installation on a Rio
   * [C++ docs for working with a gyro](http://first.wpi.edu/FRC/roborio/release/docs/cpp/classfrc_1_1AnalogGyro.html)
   * [AndyMark product page](http://www.andymark.com/product-p/am-3555.htm)

### Version control

Some useful introductory materials:
* [Version control overview (video)](https://www.youtube.com/watch?v=6_JtvswKzII)
* [A visual guide to version control](https://betterexplained.com/articles/a-visual-guide-to-version-control/)
* [Software developers know source control](https://simpleprogrammer.com/2017/01/16/software-developers-know-source-control/)
* [Quick-start guide to TortoiseSVN (for Microsoft Windows)](https://tortoisesvn.net/docs/nightly/TortoiseSVN_en/tsvn-quick-start.html)

**TODO(matt): Add more to this section**

## Alternate programming options
* [Programming robots in Python](https://robotpy.readthedocs.io/en/stable/guide/)
   * [Using NetworkTables](http://robotpy.readthedocs.io/en/stable/guide/nt.html)

# SysAdmin resources

<!-- ## For the robot -->
* [NI roboRio manual](http://www.ni.com/pdf/manuals/374474a.pdf)
   * Among other things, this provides documentation for LED status/color codes, etc.
* [Re-imaging the RoboRio](https://wpilib.screenstepslive.com/s/currentCS/m/getting_started/l/144984-imaging-your-roborio)
* [IT resources and trouble-shooting advice from FIRST](https://wpilib.screenstepslive.com/s/currentCS/m/troubleshooting)
* [Programming the radio](https://github.com/quasics/quasics-frc-sw-2015/wiki/Programming-the-radios-for-FRC)

# Arduino programming

* [Arduino project site](https://www.arduino.cc)
   * [Arduino IDE download](https://www.arduino.cc/en/Main/Software)
   * [Arduino language reference](https://www.arduino.cc/en/Reference/HomePage)
* Some tutorials
   * [One possible pathway for our team](https://github.com/quasics/quasics-frc-sw-2015/wiki/Arduino-and-digital-electronics-pathway)
   * [From the Arduino project](https://www.arduino.cc/en/Tutorial/HomePage)
   * Some commercial kits we've picked up
      * [Sunfounder](https://www.sunfounder.com/learn)
      * [Elegoo](https://www.elegoo.com/download/)
   * [Scott's newfangled Extra Credit Program](https://github.com/quasics/quasics-frc-sw-2015/wiki/Scott's-Extra-Credit-Program)

Want to get some hardware to play with?  This is the stuff I've been buying for the team's use, but there's lots of other sellers out there.
* [Arduino Uno](https://smile.amazon.com/gp/product/B01EWOE0UU/)
   * This is a small, single-board unit with a basic set of I/O pins.  It's great for basic experimentation.
* [Arduino Mega](https://www.amazon.com/gp/product/B01H4ZLZLQ)
   * This is the Uno's bigger sibling, providing a number of additional I/O ports and other pins, as well as more memory (so you can store bigger programs or run longer light strips :-).
* [Arduino Nano](https://smile.amazon.com/gp/product/B00CJ7EARG/)
   * This is one of the Uno's _little_ siblings.  It's a single chip (well, OK, technically "a surface mount breadboard embedded version with integrated USB"), generally plugged into a breadboard for use in whipping up a more dedicated circuit.
   * Please note that:
      * You may need to set change the "Processor" setting (on the "Tools" menu in the Arduino IDE) to "ATmega328P (Old Bootloader)" in order to program these devices.
      * A custom serial port driver may need to be installed in order for the Arduino IDE to communicate with them, depending on which version of the Nano you buy: the original version used a chip from FTDI for USB, which is supported by most operating systems, but is more expensive than the CH340 chips used in a lot of clones (and which is _not_ necessarily built into every OS).  These drivers can be found by doing a search for "CH340 drivers <your operating system>".
* A couple of kits from SunFounder, providing LEDs, motors, wires, etc., and available with/without an Arduino:
   * [kit 1](https://www.amazon.com/gp/product/B00CXMMDZI)
   * [kit 2](https://www.amazon.com/gp/product/B00D9M4BQU)
* A couple of kits from Elegoo:
   * [basic kit](https://www.amazon.com/gp/product/B01DGD2GAO)
   * [super starter kit](https://www.amazon.com/gp/product/B01D8KOZF4)

# Digital electronics

## Software
* [Fritzing](http://fritzing.org/home/) - a free tool for drawing circuit diagrams (used a lot in the Arduino world)

## Sample circuits
* [Basic NeoPixel strip circuit](https://github.com/quasics/quasics-frc-sw-2015/blob/master/Arduino/CircuitDiagrams/BasicStrip.pdf)

## Misc. notes
* [[LED Lighting]]
* [Bi-Directional Logic Level Converter Hookup Guide](https://learn.sparkfun.com/tutorials/bi-directional-logic-level-converter-hookup-guide)
   * These converters can be used to (safely) connect the serial port on a Robo Rio to a serial line on an Arduino (e.g., to allow the Rio to send commands for lighting control to an Arduino, or to ask it for information being obtained from a Pixy camera or sensors that are wired to the Arduino).  They allow signals (such as serial port data) that may be running at different voltages between the two devices to be translated cleanly (e.g., between the 5V used by an Arudino, and the 3.3V used by a device such as a RoboRio).

# C++ programming resources
## Online compilers
* [Online GDB](https://www.onlinegdb.com/online_c++_compiler)
   * Includes debugging support, which is very useful.
   * Also supports a host of other languages, including Java, Python, and JavaScript.
* [C++ Shell](http://cpp.sh/)
## Books
* Bruce Eckel's "Thinking in C++" ([volume 1](https://www.cs.rit.edu/~mjh/books/TICPP-2nd-ed-Vol-one/html/), [volume 2](https://www.cs.rit.edu/~mjh/books/TICPP-2nd-ed-Vol-two/html/))
   * The editions linked to above are a little dated (having been published in 2000), but for what we do with the robots, the basics are all the same.  And this edition of each of the books was made freely available, which makes it convenient for our use.
## Problems
* [Some little projects that Mr. Healy has been writing up](https://www.cs.rit.edu/~mjh/classes/quasics/problems/)

<hr />

# General FRC resources
* [The FRC Survival Guide](http://fernbanklinks.com/wp-content/uploads/2017/08/FRC_Survival_Guide_V2.pdf)
* [An Idiot's 'Complete' Guide to FRC](https://hcwilson.weebly.com/uploads/3/8/4/6/38463501/frc_guide_-_arpan_rao.pdf)

