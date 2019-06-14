# Robot Systems   
  This Page is designed as a breakout for the various system pages, giving descriptions of what falls under each category.

## *Core Requirements*

   The things which FIRST mandates must be present on every bot, mainly the control and power systems:
   * [[RoboRio]]
   * [[Power Distribution Panel (PDP) | Power Distribution Panel]]
   * [[Voltage Regulator Module (VRM) | Voltage Regulator Module]]
   * [[Robot Signal Light (RSL) | Robot Signal Light]]
   * [[Battery | FRC Batteries]]
   * [[Radio | FRC Radio]]

## *Motor Controllers and Other PWM Actuators*

   These are the actual interfaces between the RoboRio and the motors, and allow motor speeds to be set.
   * [[Jaguar | Jaguar (Motor Controller)]]
   * [[Spark | Spark (Motor Controller)]]
   * [[Talon SR | Talon SR (Motor Controller)]]
   * [[Victor | Victor (Motor Controller)]]
   * [[Spike Relay]]  
      * **Note: The spike Relay only has full forward and full back settings, no in-between**
   * [[Servo]]

## *Sensors*

  * [[Quadrature Encoders]]
      * Sense rotation speed, direction, and distance.
  * [[Gyroscope]]
      * Sense Robot Orientation
  * [[NavX]]
      * 9-Axis, MXP compatible [AHRS](https://en.wikipedia.org/wiki/Attitude_and_heading_reference_system)

## *Pneumatics system*
   [[See main page | Pneumatic Subsystem]]

## *Extra stuff*

   * [[Cameras]]
   * [[Co-processing]]
   * [[LED Lighting]]

## *Motors*
   The actual electrical motors driving robot motion (links are to supplier websites)
   * [CIM motor](http://www.andymark.com/CIM-Motor-p/am-0255.htm)
      * Motor of choice for the drive base.
      * No load RPM: 5,310 (+/- 10%)
      * Max Torque:  2.42 N-m
         * **Note:** Torque / radius / sin(θ) = force (where force is linear force, R is distance from the center of the motor shaft, and theta is the angle between the radius and where you wish to apply linear force)
   * [Mini CIM](http://www.vexrobotics.com/217-3371.html)
      * The CIM's smaller cousin. Weighs much less, is slightly faster, just over half as strong
      * No load RPM: 5,840 rpm (+/- 10%)
      * Max Torque: 1.4 N-m
   * [BAGMotor](http://www.vexrobotics.com/217-3351.html)
      * Smaller than the Mini-CIM, but much lighter. Excellent for motors on extensions. Much, much faster, and much much much weaker
      * No Load RPM: 13,180 rpm (+/- 10%)
      * Max Torque: 0.4 N-m
   * [PG-71 (link is our most commonly used model)](http://www.andymark.com/PG71-Gearmotor-With-Encoder-p/am-2971.htm)
      * Massively slow, but ungodly powerful. Often used in elevators and shoulder motors for its massive torque and built-in encoder
      * No Load RPM: 75 rpm
      * Max Torque: 22.51 N-m
