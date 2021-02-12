A gyroscope, or “gyro,” is a sensor that is used to measure "an angular rate of turn" (i.e., how fast you're turning in one direction or another along a given axis).

These are frequently available either for single-axis rotation (think of it as "left or right"), or for 3-axis rotation ("pitch, yaw, and roll").  They don't usually track your actual direction, but only the *change* in direction over time; however, that often can be used to compute a heading relative to some known starting point.

For FRC's purposes, we normally care about rotation on a single axis (the "Z" axis, or "yaw"), which can be used to do things like "drive straight ahead", or "turn N degrees to the right", etc.

WPILib natively provides specific support for the some gyro hardware (e.g., the ADXRS450 gyro is directly supported, while more general support for a wider variety of analog gyros is provided through the AnalogGyro class).  Some other gyros may require additional libraries to be added to your code in order to use them, but the core functionality and interface is usually pretty similar to the "stock" versions.

Note: Gyros are also sometimes talked about in the same category as "inertial measurement units" (or "IMUs").  An IMU is an electronic device that measures the specific forces working on an object (e.g., due to gravity or other acceleration) and angular rate (the gyro part), possibly along with its orientation (direction), using a combination of accelerometers, gyroscopes, and sometimes magnetometers.

## Resources
* [Analog Device's gyros for FRC](https://wiki.analog.com/first)
   * Links to data sheets, brief discussions of pros/cons for each, and summaries of how they're installed/used
* [FRC control system docs on Gyros](https://docs.wpilib.org/en/stable/docs/software/sensors/gyros-software.html)
   * This includes sample code for creating and interacting with a gyro in C++/Java
