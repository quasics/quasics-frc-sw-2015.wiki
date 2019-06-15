![RoboRio Image](https://camo.githubusercontent.com/b342c3674a9c3aec1aa576412ba1dbd844f701ae/68747470733a2f2f6d696c696c616e69726f626f746963732e676974626f6f6b732e696f2f6672632d656c656374726963616c2d6269626c652f636f6e74656e742f726f626f52494f2f696d6167696e672e6a7067)

The National Instruments RoboRIO is the central processor and "brain" of your robot. All commands from the drivers and FMS fall to the RoboRio, even those delegated to other controllers (e.g. [[Arduino]]). The Rio gets its power directly from the [[power distribution panel | Power Distribution Panel]], and connects to the [[Robot Radio | FRC Radio]] over Ethernet and the [[Robot Signal Light]] through a specialized port.

## Available ports
* Ethernet
  * Primarily used to connect to the [[robot radio | FRC Radio]], but can be used for wired connections to the driver station
* Relay
  * Offer connections to [[motor relays | Spike Relay]] In forward and backward directions. 
* DIO
  * Used for digital (On/Off) inputs and outputs (e.g. [[limit switches | Limit Switches]]) not otherwise covered.
* [PWM](https://en.wikipedia.org/wiki/Pulse-width_modulation)
  * Used for (pseudo) analog control of devices
* Analog In
  * Used to read non-digital inputs (e.g. [[potentiometers | Potentiometers]])
* RS-232
  * A basic serial communications port running at 3.3 volts. One transmit line, one receive line, a common ground and nothing else.
* [CAN bus](https://en.wikipedia.org/wiki/CAN_bus)
  * A simple, 2 wire serial bus. Can connect to multiple devices (including [motor controllers](https://github.com/quasics/quasics-frc-sw-2015/wiki/Electrical-Actuators#motor-controllers) and the [[PCM | Pneumatic Control Module]]. The [[PDP | Power Distribution Panel]] must be connected to the RIO over CAN.
* [I<sup>2</sup>C](https://en.wikipedia.org/wiki/I%C2%B2C)
  * Another serial bus. May be used for sensors or for communications between boards.
* [SPI](https://en.wikipedia.org/wiki/Serial_Peripheral_Interface)
  * Yet another serial bus. Similar use cases to the I<sup>2</sup>C
* Expansion Bus
  * Offers expansion capabilities to the RIO. We usually use this for the [[NavX]], but other options are available
* USB A ports
  * Master USB ports. We have historically used these either for power or for single USB cameras.
* USB B port
  * Used to update RIO firmware and as an alternative to Ethernet for driver station communications.

## Resources
* [NI Manual](http://www.ni.com/pdf/manuals/375275a.pdf)
* [General WPI Tips](http://wpilib.screenstepslive.com/s/4485)