# Arduino programming

* [Arduino project site](https://www.arduino.cc)
   * [Arduino IDE download](https://www.arduino.cc/en/Main/Software)
   * [Arduino language reference](https://www.arduino.cc/en/Reference/HomePage)
* Some tutorials
   * [One possible pathway for our team](https://github.com/quasics/quasics-frc-sw-2015/wiki/Arduino-and-digital-electronics-pathway)
   * [From the Arduino project](https://www.arduino.cc/en/Tutorial/HomePage)
   * Some commercial kits we've picked up
      * [Sunfounder](https://www.sunfounder.com/learn)
      * [Elegoo](https://www.elegoo.com/download/)
   * [Scott's newfangled Extra Credit Program](https://github.com/quasics/quasics-frc-sw-2015/wiki/Scott's-Extra-Credit-Program)

# How to get the hardware

Want to get some hardware to play with?  This is the stuff that Matt has been buying for the team's use, but there's lots of other sellers out there.
* [Arduino Uno](https://smile.amazon.com/gp/product/B01EWOE0UU/)
   * This is a small, single-board unit with a basic set of I/O pins.  It's great for basic experimentation.
* [Arduino Mega](https://www.amazon.com/gp/product/B01H4ZLZLQ)
   * This is the Uno's bigger sibling, providing a number of additional I/O ports and other pins, as well as more memory (so you can store bigger programs or run longer light strips :-).
* [Arduino Nano](https://smile.amazon.com/gp/product/B00CJ7EARG/)
   * This is one of the Uno's _little_ siblings.  It's a single chip (well, OK, technically "a surface mount breadboard embedded version with integrated USB"), generally plugged into a breadboard for use in whipping up a more dedicated circuit.
   * Please note that:
      * You may need to set change the "Processor" setting (on the "Tools" menu in the Arduino IDE) to "ATmega328P (Old Bootloader)" in order to program these devices.
      * A custom serial port driver may need to be installed in order for the Arduino IDE to communicate with them, depending on which version of the Nano you buy: the original version used a chip from FTDI for USB, which is supported by most operating systems, but is more expensive than the CH340 chips used in a lot of clones (and which is _not_ necessarily built into every OS).  These drivers can be found by doing a search for "CH340 drivers <your operating system>".
* A couple of kits from SunFounder, providing LEDs, motors, wires, etc., and available with/without an Arduino:
   * [kit 1](https://www.amazon.com/gp/product/B00CXMMDZI)
   * [kit 2](https://www.amazon.com/gp/product/B00D9M4BQU)
* A couple of kits from Elegoo:
   * [basic kit](https://www.amazon.com/gp/product/B01DGD2GAO)
   * [super starter kit](https://www.amazon.com/gp/product/B01D8KOZF4)

# Sample code
* [Code developed by/for Quasics](https://github.com/quasics/quasics-frc-sw-2015/tree/master/Arduino)
* Network communications (e.g., for controlling an Arduino from a RoboRio)
   * [Arduino UDP sample program](https://github.com/quasics/quasics-frc-sw-2015/blob/master/Arduino/Samples/UdpClient/UdpClient.ino) - demonstrates how an Arduino can listen for commands from another device on the network
   * [Linux UDP sample program](https://github.com/quasics/quasics-frc-sw-2015/blob/master/Linux/Samples/UdpControl/controller.c) - demonstrates how to send commands via UDP from Linux devices (e.g., a RoboRio)