# Command Based Programming
![Chain of command](https://angrystaffofficer.files.wordpress.com/2015/09/wpid-wp-1442686042167.jpg)

Command Based programming is a method of developing your robot's code with built-in [Abstraction Layers](https://en.wikipedia.org/wiki/Abstraction_layer), officially supported and designed by FIRST to be easy to set up, develop, and implement. Used by Quasics from the 2016 season, [FIRST Stronghold](https://en.wikipedia.org/wiki/FIRST_Stronghold) with our robot, Dante, and has been used since.

## Overview
The Command based programming structure divides the task of programming the robot into numerous, hierarchical [Abstraction Layers](https://en.wikipedia.org/wiki/Abstraction_layer). 

### Subsystem
The Lowest Layer is the **Subsystem** layer. As the name implies this layer handles the most basic level of communication with the objects on the robot. One standard example of this for almost every FRC Robot is the drive base. A drive base subsystem would handle interaction with the motor controllers in the drive base, as well as any sensors solely attributed to the drive base subsystem, including (but not limited to) encoders, gyroscopes, and accelerometers.

Each subsystem will have its own set of basic functions, called primitives. These are the most basic commands (not to be confused with [Commands]()

### Commands