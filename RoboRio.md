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
  * Used exclusively with Relays (such as the [[Spike Relays|Spike Relay]])
* CAN Bus
  * Used for various devices, such as
    *Power Distribution Pannel