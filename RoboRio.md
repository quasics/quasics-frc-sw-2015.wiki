# NI RoboRio
As the main robot controller for all FIRST Robotics Competition robots, the National Instruments RoboRio is the most important piece of the Control System. All other commands fall to the RoboRio, even those delegated to other controllers (such as the Arduino) and communicates directly with the driver laptop outside of competition, and the FMS during competition. The Rio gets its power from the [[Power Distribution Panel (PDP) | Power Distribution Panel]], and connects to the [[Robot Radio | FRC Radio]].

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
    * Main taken from the NavX MXP, and is used to communicate with the Arduino through a logic translator ([Fritzing diagram download](https://github.com/quasics/quasics-frc-sw-2015/raw/master/Arduino/Fritzing/Logic%20Translator%20Demo.fzz))
    * 3.3 Volts
  *[I%C2%B2C](https://en.wikipedia.org/wiki/I%C2%B2C)