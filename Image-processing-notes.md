
## Some useful FIRST documentation
* [FIRST docs on image processing, including distance computation](https://github.com/wpilibsuite/frc-docs/blob/master/source/docs/software/vision-processing/introduction/identifying-and-processing-the-targets.rst)
* [Discussion of identifying the likely target, and performing distance computation from 2017 game](https://docs.wpilib.org/en/latest/docs/software/vision-processing/introduction/2017-vision-examples.html)

### GRIP
* [GRIP project home](https://github.com/WPIRoboticsProjects/GRIP/)
   * [Link to Installer](https://wpiroboticsprojects.github.io/GRIP/#/)
   * [Wiki](https://github.com/WPIRoboticsProjects/GRIP/wiki)
* [Intro to GRIP from FIRST](https://docs.wpilib.org/en/latest/docs/software/vision-processing/grip/introduction-to-grip.html)
* [Generating code from GRIP](https://docs.wpilib.org/en/latest/docs/software/vision-processing/grip/generating-code-from-grip.html)
* [Some advice on using code produced by GRIP on your robot](https://docs.wpilib.org/en/latest/docs/software/vision-processing/grip/using-generated-code-in-a-robot-program.html)


### Sample images and code
* For the 2019 game:
   * [Pre-made Vision System for 2019 Season: Chicken Vision](https://www.chiefdelphi.com/t/pre-made-vision-system-for-2019-season-chicken-vision/340583)
* [For the 2018 game](https://github.com/wpilibsuite/roboRIOVisionExamples/tree/master/2018)

## OpenCV documentation of interest
* [Calibrating your camera (to remove distortion)](https://docs.opencv.org/2.4/doc/tutorials/calib3d/camera_calibration/camera_calibration.html)

## Code and discussion from other teams
* [Vision Tracking in FRC — What I’ve Learned this Year](https://medium.com/@christopherariagno/vision-tracking-in-frc-what-ive-learned-this-year-2bbb2e713794)
* [Another team's sample code, including distance computation using the images](https://github.com/TheGuyWhoCodes/LiftTracker)
* [GarnetSquadron4901/rpi-vision-processing](https://github.com/GarnetSquadron4901/rpi-vision-processing)
* [Tower Tracker 1.0](https://www.chiefdelphi.com/forums/showthread.php?t=142173&highlight=towertracker)
* ["What did you use?" thread on CD](https://www.chiefdelphi.com/forums/showthread.php?t=147984)
* [Notes from GoS on creating a GRIP pipeline](https://github.com/GirlsOfSteelRobotics/GRIPonGalileo/wiki/Creating-the-GRIP-pipeline)
* [Vedu's Blog - FRC Vision](https://blog.vmallela.com/frcvision)

## Additional resources
* [Find distance from camera to object/marker using Python and OpenCV](https://www.pyimagesearch.com/2015/01/19/find-distance-camera-objectmarker-using-python-opencv/)

## (Possibly) Required hardware
* [LED rings](https://www.superbrightleds.com/search/led-products/led+ring/)
   * You're generally going to want something really bright, and tuned to a color that's unlikely to show up on the field (so red&blue are bad, but green is pretty popular).  You'll also want a ring that will fit well around the camera/lens (60mm is pretty popular).

## Working on the Driver's Station
### Things to consider
* The default URL for a USB camera plugged into the Rio is http://<ipaddress>:1181/stream.mjpg.  (For example, in the the lab using radio C, that's http://10.26.56.31:1181/stream.mjpg.)
* [Reading network table data on the robot (e.g., data from the DS)](https://wpilib.screenstepslive.com/s/3120/m/7912/l/80205-writing-a-simple-networktables-program-in-c-and-java-with-a-java-client-pc-side)

### Using GRIP to do the work
* [Specs for data when published by GRIP over HTTP](https://github.com/WPIRoboticsProjects/GRIP/wiki/HTTP)
   * Sample URL for data (assuming table name is "quasicsContoursReport", and you're browsing from the same machine): http://localhost:2084/GRIP/data?quasicsContoursReport

* Accessing NetworkTables data on the robot
   * [NetworkTable class documentation (from WPILib)](http://first.wpi.edu/FRC/roborio/release/docs/cpp/classnt_1_1NetworkTable.html)
   * [Reading array values published by NetworkTables](https://wpilib.screenstepslive.com/s/currentCS/m/vision/l/479908-reading-array-values-published-by-networktables)
   * [Using TableViewer to see NetworkTable values (for debugging purposes)](https://wpilib.screenstepslive.com/s/3120/m/7912/l/84115-using-tableviewer-to-see-networktable-values)

### Other ways to write the code
* https://www.pyimagesearch.com/
* http://robotpy.readthedocs.io/en/stable/guide/nt.html
* [Demo of streaming modified video from a camera (in Python)](https://github.com/robotpy/robotpy-cscore/blob/master/examples/httpcvstream.py)
