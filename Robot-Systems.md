# Robot Systems   
  This Page is designed as a breakout for the various system pages, giving descriptions of what falls under each category.

*Core Requirements*

   The things which FIRST mandates must be present on every bot, mainly the control and power systems:
   * [[RoboRio]]
   * [[Power Distribution Panel (PDP) | Power Distribution Panel]]
   * [[Voltage Regulator Module (VRM) | Voltage Regulator Module]]
   * [[Robot Signal Light (RSL) | Robot Signal Light]]
   * [[Battery | FRC Batteries]]
   * [[Radio | FRC Radio]]

*Motor Controllers and Other PWM Actuators*

   These are the actual interfaces between the RoboRio and the motors, and allow motor speeds to be set.
   * [[Jaguar | Jaguar (Motor Controller)]]
   * [[Spark | Spark (Motor Controller)]]
   * [[Talon SR | Talon SR (Motor Controller)]]
   * [[Victor | Victor (Motor Controller)]]
   * [[Spike Relay]]  
      * **Note: The spike Relay only has full forward and full back settings, no in-between**
   * [[Servo]]

*Sensors*

  * [[Quadrature Encoders]]
      * Sense rotation speed, direction, and distance.

*Pneumatics system*
   Generate and use compressed air to generate powerful and fast, binary state actuation
   * **[[Pneumatic Control Module (PCM)| Pneumatic Control Module]]**
      * Central Controller for all things Pneumatic

   * [[Analog Pressure Sensor]]
      * Allows for the code to monitor tank Pressure

   * **Pressure Switch**
      * Automatically turns off the compressor to prevent over-pressure situations
      * Plugs into the "PRESSURE SW." leads on the [[PCM| Pneumatic Control Module]]

   * **Pressure Gage**
      * Allows anyone to check robot pressure without powering up the robot
      * A simple black dial

   * **[[Air Compressor]]**
      * Compresses air for use in the pneumatic sub-system
      * Can be on board or off board, but must always be powered from the "COMPRESSOR OUT" leads on the [[PCM| Pneumatic Control Module]] for safety reasons

   * [[Solenoids]]
      * Come in [single](http://www.andymark.com/product-p/am-2344.htm) and [double](http://www.andymark.com/CKD-4GA120-M5-E01-4-double-solenoid-valve-p/am-2343.htm) variants
      * Controlled from the [[PCM| Pneumatic Control Module]], and control the flow of air from the tanks to the actuators (analogous to [Motor Controllers](https://github.com/quasics/quasics-frc-sw-2015/wiki/Robot-Systems#motor-controllers))

   * **[[Pneumatic Tanks]]**
      * Store air, allowing working pressure to be maintained even while the [[Air Compressor]] is recharging the system

   * [[Pneumatic Actuators (Pistons)]]
      * Mainly pistons anyways. These actually turn the compressed air stored in the [[tanks | Pneumatic Tanks]] into motion.

   * **[[Downstream Flow Regulator]]**
      * Limits air to actuators, allows rationing of air power (this is a good thing), and prevents the actuators from self-destructing ([this is a bad thing](https://youtu.be/jbreKn4PoAc?t=77))

   * **[[Pneumatic Fittings and Tubing]]** 
      * The veins of the pneumatic system, hold in the compressed air (this is a good thing)
      

   _NOTE: **Bold lines are safety requirements**_

*Extra stuff*

   * [[Cameras]]
   * [[Co-processing]]
   * [[LED Lighting]]

## Motors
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
   * [PG-71 (link is our most commonly used model)] (http://www.andymark.com/PG71-Gearmotor-With-Encoder-p/am-2971.htm)
      * Massively slow, but ungodly powerful. Often used in elevators and shoulder motors for its massive torque and built-in encoder
      * No Load RPM: 75 rpm
      * Max Torque: 22.51 N-m

## Extras
### Cameras
* Microsoft LifeCam - a good option for a driver's view camera.  Can also be used for basic image processing using the [image pipelines supported by the FRC libraries](https://wpilib.screenstepslive.com/s/4485/m/24194).
* CMU Pixy - designed to provide basic image (color) recognition in embedded module, which means that you don't need to write any code in order to find the "bounding box" for stuff that you care about.  You just teach the camera what colors (or color codes) you care about, and then ask it, "Where do you see the stuff I want?"

### Co-processing
These provide an option for off-loading some processing from the Rio (e.g., for lights, vision control, etc.), which can make it easier to get stuff done.

* Arduino
* Raspberry Pi

### LED Lighting
If you want to add lighting effects to your robot, LED strips are a great way to start it out.

#### Analog LED strips

Analog LED strips basically work from an electrical standpoint as though they are a single (*huge*) LED.  As a result, while you can get some interesting effects with them (e.g., flashing, "breathing", etc.), you're going to be turning the whole strip on/off at once every time.  However, this can also make them easier to work with than a digital LED strip, and you can easily work up your lighting effects with a single RGB LED plugged into the circuit outside of the robot, and then just swap in the LED strip and everything will work exactly the same way (other than a higher power requirement).

You may choose to control the LEDs directly from the Rio, or you may choose to have a co-processor (Arduino, Raspberry Pi, etc.) do so, optionally under some sort of "remote control" from the Rio.

Some sources for analog LED strips:
* AdaFruit [Analog RGBW LED Strip - RGB plus Cool White](https://www.adafruit.com/products/2440) - We used these (or something similar) on our 2016 FRC robot ("Dante").  They're also available in just RGB form, or in varying densities.
* Amazon (various options, including [this one](https://www.amazon.com/Flexible-Non-waterproof-Christmas-Decoration-Daylight/dp/B00HSF65MC)).

#### Digital LED strips

Digital LED strips have tiny microprocessors embedded into the strip along with the lights.  As a result, each LED is individually programmable, allowing you to do more sophisticated stuff (e.g., use different colors along the strip, "chasing" lights that run around the strip, etc.).

But with this sophistication comes greater complexity of control: you're pretty much going to *have* to use a computer of some sort (e.g., an Arduino, Raspberry Pi, etc.) to drive them, which drives up the cost of materials and programming effort.  It's also likely that it's *not* going to be your Rio that's directly controlling the lights, which means you'll also need to have a way for the Rio to communicate with the co-processor (e.g., via a serial port, SPI, or other interface).

* Adafruit NeoPixels (e.g., [this RGB strip with 30 lights/meter](https://www.adafruit.com/products/1376)) was an option that we used on our 2017 FRC robot ("Nike").  In addition to flexible LED strips (both RGB and RGBW, and in varying densities), NeoPixels are also available as rings, 8-pixel boards, or even individual elements, which can be a lot easier to use in an Arduino-powered circuit when writing the code to generate different patterns.
* Other products from Adafruit include "[Digital RGB LED Weatherproof Strip - LPD8806 32 LED](https://www.adafruit.com/products/306)".
* Other seller options exist, such as [this one on Amazon](https://www.amazon.com/NooElec-Addressable-Waterproof-Connectors-Pre-Soldered/dp/B008F05N54).