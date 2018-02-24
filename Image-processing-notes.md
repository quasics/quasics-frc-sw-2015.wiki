
## Some useful FIRST documentation
* [Some advice on using code produced by GRIP on your robot](https://wpilib.screenstepslive.com/s/currentCS/m/24194/l/674733-using-generated-code-in-a-robot-program)
* [FIRST docs on image processing, including distance computation](https://wpilib.screenstepslive.com/s/currentCS/m/vision/l/288985-identifying-and-processing-the-targets)
* [Discussion of distance computation from 2017 game](https://wpilib.screenstepslive.com/s/currentCS/m/vision/l/683625-processing-images-from-the-2017-frc-game)

### Sample images and code
* [For the 2018 game](https://github.com/wpilibsuite/roboRIOVisionExamples/tree/master/2018)

## OpenCV documentation of interest
* [Calibrating your camera (to remove distortion)](https://docs.opencv.org/2.4/doc/tutorials/calib3d/camera_calibration/camera_calibration.html)

## Stuff from other teams
* [Vision Tracking in FRC — What I’ve Learned this Year](https://medium.com/@christopherariagno/vision-tracking-in-frc-what-ive-learned-this-year-2bbb2e713794)
* [Another team's sample code, including distance computation using the images](https://github.com/TheGuyWhoCodes/LiftTracker)

## Things to consider when doing image processing on the driver's station
* The default URL for a USB camera plugged into the Rio is http://<ipaddress>:1181/stream.mjpg.  (For example, in the the lab using radio C, that's http://10.26.56.31:1181/stream.mjpg.)
* [Reading network table data on the robot (e.g., data from the DS)](https://wpilib.screenstepslive.com/s/3120/m/7912/l/80205-writing-a-simple-networktables-program-in-c-and-java-with-a-java-client-pc-side)

## GRIP documentation
* [Specs for data when published by GRIP over HTTP](https://github.com/WPIRoboticsProjects/GRIP/wiki/HTTP)
   * Sample URL for data (assuming table name is "quasicsContoursReport", and you're browsing from the same machine): http://localhost:2084/GRIP/data?quasicsContoursReport
