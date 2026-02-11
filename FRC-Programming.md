# Setting up tools and getting the code
## Current instructions
   * 2026 season:
     * [In-team instructions for software setup](https://github.com/quasics/quasics-frc-sw-2015/wiki/Setting-up-2026-Programming-tools)
      * Instructions from FIRST on installing the tools are available on [[http://docs.wpilib.org]], beginning [here](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/offline-installation-preparations.html).
   * A list of [software to consider for broader FRC use](Software-to-consider-for-FRC), including for the driver station laptops.

## Other versions
The following instructions are for other versions of the tools/IDE.  **DO NOT USE THESE FOR 2024 CODING** unless you really know what you're doing (and even then, talk to Matt first).

   * 2024 season:
     * [In-team instructions for software setup](https://github.com/quasics/quasics-frc-sw-2015/wiki/Setting-up-2024-Programming-tools)
      * Instructions from FIRST on installing the tools are available on [[http://docs.wpilib.org]], beginning [here](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/offline-installation-preparations.html).

   * 2022/2023 season:
      * In-team instructions may be found [here](Setting-up-2022-Programming-tools).
      * Instructions from FIRST on installing the tools are available on [[http://docs.wpilib.org]], beginning [here](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/offline-installation-preparations.html).

   * 2021 season:
      * In-team instructions may be found [here](Setting-up-2021-Programming-tools).
      * Instructions from FIRST on installing the tools are available on [[http://docs.wpilib.org]], beginning [here](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/offline-installation-preparations.html).
   * 2020 season:
      * In-team instructions may be found [here](Setting-up-2020-RoboRio-tools).
      * Instructions from FIRST on installing the tools are available on [[http://docs.wpilib.org]], beginning [here](https://docs.wpilib.org/en/latest/docs/getting-started/getting-started-frc-control-system/offline-installation-preparations.html).
   * 2019 season:
      * Instructions from FIRST on installing the core tools are available [here](https://wpilib.screenstepslive.com/s/currentCS/m/cpp/l/1027500-installing-c-and-java-development-tools-for-frc).
      * A page with the instructions for setting up our build environment have been started [here](Setting-up-2019-RoboRio-tools), but are not yet finished.
   * 2019 pre-season:
      * [Instructions from FIRST for setting up the Alpha version of tools](https://wpilib.screenstepslive.com/s/currentCS/m/79833/c/259485)
      * Additional notes from the Alpha:
         * If installing VS Code on a Mac, you may need to run the command "<code>xattr -d com.apple.quarantine <i>/path/to/where/you/installed/</i>Visual\ Studio\ Code.app</code>" in order to allow it to [automatically] update itself.
         * The documented process for converting Eclipse projects to VS Code appears to not work (at least when attempted on a Mac): clicking on the "Upgrade Project" button doesn't actually *do* anything. :-(
      * 2018 season: [Instructions for setting up the tools and getting the code](Setting-up-2018-RoboRio-tools)
      * 2017-2018 pre-season: [Instructions for setting up the tools and getting the code](Setting-up-(2017)-tools-for-programming-the-RoboRio)

# Primary resources

* [WPI Library C++ documentation](http://first.wpi.edu/FRC/roborio/release/docs/cpp/)
   * The [WPILib project home](https://github.com/wpilibsuite)
* Video/vision processing
   * Using "machine learning" to process video streams/images
      * [WPILib documentation](https://docs.wpilib.org/en/latest/docs/software/examples-tutorials/machine-learning/index.html)
   * [FRC Vision Processing resources](https://docs.wpilib.org/en/latest/docs/software/vision-processing/index.html)
   * [Vision Processing Guide from FIRST (2017)](http://firstinspires-shanghai.org/guide/technical-guide/Vision_Processing.pdf)
   * [Using a Raspberry Pi as a vision coprocessor](https://wpilib.screenstepslive.com/s/currentCS/m/85074)
      * [Configuring a camera on the RasPi server](Configuring-a-camera-on-the-Raspberry-Pi-server)
      * [Backing up a RasPi image](https://pimylifeup.com/backup-raspberry-pi/)
      * [Running GRIP on a Raspberry Pi 2](https://github.com/WPIRoboticsProjects/GRIP/wiki/Running-GRIP-on-a-Raspberry-Pi-2)
   * [Notes from previous Quasics work (mostly 2018+)](Image-processing-notes)<br />
   * [Information about color spaces](https://programmingdesignsystems.com/color/color-models-and-color-spaces/index.html) - this is useful when working with "color isolation" in vision processing, when you're trying to spot things that are a specific color
* [Pneumatics Manual](https://firstfrc.blob.core.windows.net/frc2017/pneumatics-manual.pdf)
* [Sensor handling](https://wpilib.screenstepslive.com/s/currentCS/m/cpp/c/88682), a subset of which includes:
   * [Limit switches](https://wpilib.screenstepslive.com/s/currentCS/m/cpp/l/241867-switches-using-limit-switches-to-control-behavior)
   * [Accelerometers](https://wpilib.screenstepslive.com/s/currentCS/m/cpp/l/241870-accelerometers-measuring-acceleration-and-tilt)
   * [Ultrasonic sensors (for distance measurement)](https://wpilib.screenstepslive.com/s/currentCS/m/cpp/l/241873-ultrasonic-sensors-measuring-robot-distance-to-a-surface)
   * [Encoders](https://wpilib.screenstepslive.com/s/currentCS/m/cpp/l/241875-encoders-measuring-rotation-of-a-wheel-or-other-shaft)
   * [Operating the robot with feedback from sensors (PID control)](https://wpilib.screenstepslive.com/s/currentCS/m/cpp/l/241879-operating-the-robot-with-feedback-from-sensors-pid-control)

# Secondary resources (articles, etc.)

* [Instructable on programming an FRC robot in 2015](http://www.instructables.com/id/Programming-an-FRC-Robot/)
* [FRC Programming Done Right](https://frc-pdr.readthedocs.io/en/latest/)
<!-- https://www.chiefdelphi.com/forums/showthread.php?t=166071&page=7 -->

## NavX support articles

* [Magnetometer calibration](http://www.pdocs.kauailabs.com/navx-mxp/software/tools/magnetometer-calibration/)
* [Sample code](http://www.pdocs.kauailabs.com/navx-mxp/examples/)
* [Code documentation](http://www.kauailabs.com/public_files/navx-mxp/apidocs/c++/annotated.html)
   * NavX project home: https://github.com/kauailabs/
   * NavX library repository URL: https://github.com/kauailabs/navxmxp.git

## Analog FRC Gyro information
* [ADXRS450 Gyroscope product information](http://www.analog.com/en/products/sensors-mems/gyroscopes/adxrs450.html)
   * [FRC-related product info](https://ez.analog.com/blogs/engineeringmind/2017/01/18/using-the-first-gyro-board-in-frc-labview), including pictures of installation on a Rio
   * [C++ docs for working with a gyro](http://first.wpi.edu/FRC/roborio/release/docs/cpp/classfrc_1_1AnalogGyro.html)
   * [AndyMark product page](http://www.andymark.com/product-p/am-3555.htm)

## Color sensors
* [Rev Robotics Color Sensor v3](http://www.revrobotics.com/rev-31-1557/)

## Alternate programming options
* [Programming robots in Python](https://robotpy.readthedocs.io/en/stable/guide/)
   * [Using NetworkTables](http://robotpy.readthedocs.io/en/stable/guide/nt.html)
