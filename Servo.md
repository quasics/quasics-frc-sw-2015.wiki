# Servos

Servos are their own class of actuators, separate from motors and pneumatic devices. 

### Rotational Servos
![servo](https://www.servocity.com/media/catalog/product/cache/1/image/438x280/602f0fa2c1f0d1ba5e241f914e856ff9/s/e/servoblock_standard_hitech_main_1.jpg)

They come in two flavors, Continuous, and angled (stuck between 0 and 180 degrees (generally speaking). Continuous servos are essentially low-powered, directly PWM controlled  motors, good for fast response, reasonable torque, and speed (accessory cam gears?). 

Standard servos are stuck between 0 and 180 degrees. Give them an angle between those, and it will quickly match and hold that angle.

### Linear Servos

![linear Actuator](https://www.servocity.com/media/catalog/product/cache/1/image/438x280/602f0fa2c1f0d1ba5e241f914e856ff9/l/1/l12-r-100-50-6-angle-3-1500px.jpg)

In the second photo is shown a linear servo, which offers linear motion through the same interface as its rotational cousins. It may not recognize full 0-180, so be prepared to set maxes and mins inside of the normal range.

### Smart/Programmable Servos

![Smart Servo With Remote](http://cdn6.bigcommerce.com/s-t3eo8vwp22/products/116/images/635/REV-31-1108-2__70805.1472438032.1280.1280.JPG?c=2)

These servos can interface with an outside controller to set maximums and minimums, as well as change from continuous to angled servos.

## External Links
 *  [Programming Reference](http://first.wpi.edu/FRC/roborio/release/docs/cpp/classfrc_1_1Servo.html)
 *  [Servo City Servo Topic](https://www.servocity.com/servos)
 *  [Rev Robotics Smart Servo Page](http://www.revrobotics.com/frc/motion/smart-servo/)