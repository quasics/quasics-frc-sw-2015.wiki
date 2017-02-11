# NI RoboRio

![yolo](https://camo.githubusercontent.com/b342c3674a9c3aec1aa576412ba1dbd844f701ae/68747470733a2f2f6d696c696c616e69726f626f746963732e676974626f6f6b732e696f2f6672632d656c656374726963616c2d6269626c652f636f6e74656e742f726f626f52494f2f696d6167696e672e6a7067)

As the main robot controller for all FIRST Robotics Competition robots, the National Instruments RoboRio is the most important piece of the Control System. All other commands fall to the RoboRio, even those delegated to other controllers (such as the [[Arduino]]) and communicates directly with the driver laptop outside of competition, and the FMS during competition. The Rio gets its power from the [[Power Distribution Panel (PDP) | Power Distribution Panel]], and connects to the [[Robot Radio | FRC Radio]].

## Communications possibilities
* 6-Volt PWM Rail
  * Most often used with Motor Controllers and servos
  * **NOT** an input
  * PWM stands for [**P**ulse **W**idth **M**odulation](https://en.wikipedia.org/wiki/Pulse-width_modulation)
* 5-Volt DIO Rail
  * Mostly used for communication with sensors, such as [[Encoders | Quadrature Encoders]]
  * Stands for **D**igital **I**nput and **O**utput
* 5-Volt Analog In Rail
  * Used for analog sensors (such as [potentiometers](https://en.wikipedia.org/wiki/Potentiometer]))
  * **NOT** an output
* Relay Rail
  * Used exclusively with Relays (such as the [[Spike Relay]])
* CAN Bus
  * Used for various devices, such as
    * [[Power Distribution Panel]]
    * [[Pneumatic Control Module]]
    * Some Motor Controllers, such as the [[Jaguar | Jaguar (Motor Controller)]]
  * Stands for [**C**ontroller **A**rea **N**etwork](https://en.wikipedia.org/wiki/CAN_bus)
* Various Serial Communications Ports
  * [SPI](https://en.wikipedia.org/wiki/Serial_Peripheral_Interface_Bus)
  * [UART](https://en.wikipedia.org/wiki/Universal_asynchronous_receiver/transmitter)
    * Main taken from the [[navX-MXP]], and is used to communicate with the [[Arduino]] through a logic translator 
      * ([Fritzing diagram download here](https://github.com/quasics/quasics-frc-sw-2015/raw/master/Arduino/Fritzing/Logic%20Translator%20Demo.fzz))
    * 3.3 Volts
  * [I2C](https://en.wikipedia.org/wiki/I%C2%B2C)
  * [Ethernet](https://en.wikipedia.org/wiki/Ethernet)
    * Primarily used to communicate with the [[radio | FRC Radio]]
    * Can be extended with Ethernet hubs, and other objects (mainly [[cameras|Cameras]]) can be connected to over Ethernet
    * Can be used to directly connect to the RoboRio, without the need for a radio
  * USB-B Port
    * Another wired-communications option, the fallback.
    * **IMPORTANT** You must use this port to image the RoboRio at the start of each new season, and it is your best option when updating the firmware
  * [USB-A Ports](https://en.wikipedia.org/wiki/USB) (2)
    * What you think when you hear USB
    * Commonly used to power [[Arduino]] and to communicate with [[USB Cameras| Cameras]] such as the Microsoft LifeCam

## Resources
* [NI Manual](http://www.ni.com/pdf/manuals/375275a.pdf)
* [General WPI Tips](http://wpilib.screenstepslive.com/s/4485)