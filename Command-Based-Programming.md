# Command Based Programming
![Chain of command](https://angrystaffofficer.files.wordpress.com/2015/09/wpid-wp-1442686042167.jpg)

Command Based programming is a method of developing your robot's code with built-in [Abstraction Layers](https://en.wikipedia.org/wiki/Abstraction_layer), officially supported and designed by FIRST to be easy to set up, develop, and implement. Used by Quasics from the 2016 season, [FIRST Stronghold](https://en.wikipedia.org/wiki/FIRST_Stronghold) with our robot, Dante, and has been used since.

## Overview
The Command based programming structure divides the task of programming the robot into numerous, hierarchical [Abstraction Layers](https://en.wikipedia.org/wiki/Abstraction_layer). 

### Subsystem
The Lowest Layer is the **Subsystem** layer. As the name implies this layer handles the most basic level of communication with the objects on the robot. One standard example of this for almost every FRC Robot is the drive base. A drive base subsystem would handle interaction with the motor controllers in the drive base, as well as any sensors solely attributed to the drive base subsystem, including (but not limited to) encoders, gyroscopes, and accelerometers.

Each subsystem will have its own set of basic functions, called primitives. These are the most basic commands (not to be confused with [Commands](https://github.com/quasics/quasics-frc-sw-2015/wiki/Command-Based-Programming#commands)) that the associated subsystem can handle. Quasics' 2017 season ([FIRST Steamworks](https://en.wikipedia.org/wiki/FIRST_Steamworks)) robot had the following primitives for its Drive Base Subsystem ([code here](https://github.com/quasics/quasics-frc-sw-2015/blob/master/Quasics2017Code/Nike/src/Subsystems/DriveBase.h)):
* Read/Reset the [[Gyroscope]]
* Set power to the Left/Right drive [Motors](https://github.com/quasics/quasics-frc-sw-2015/wiki/Robot-Systems#motor-controllers-and-other-pwm-actuators)
* Read Left/Right drive base speed given by the [[Encoder|Quadrature Encoders]]
* Read Left/Right drive base distance traveled as given by the [[Encoder|Quadrature Encoders]]
* Read the raw, unprocessed counts given by the Left/Right [[Encoder|Quadrature Encoders]]
* Reset the Left/Right [[Encoder|Quadrature Encoders]] Distance/Raw Reading
* Stop both [Motors](https://github.com/quasics/quasics-frc-sw-2015/wiki/Robot-Systems#motor-controllers-and-other-pwm-actuators)

Note that all of the mentioned primitives serve as the most basic building blocks of any robot movement (setting the robot to move at a speed, understanding where it is pointing, and knowing how far/fast it has gone). Anything more complicated than this most basic level of functionality Is handled at higher levels

### Commands
Commands organize the building blocks of the primitives into more complex chains of action. By convention, these commands generally only use one subsystem each. More coordinated action between subsystems is generally accomplished in the next level up, the [Command Group](https://github.com/quasics/quasics-frc-sw-2015/wiki/Command-Based-Programming#command-group). 

These commands claim use of their respective subsystem(s) using the **Requires** tag. For example:

`Requires(Robot::driveBase.get());`

This would tell the [Scheduler](https://github.com/quasics/quasics-frc-sw-2015/wiki/Command-Based-Programming#scheduler) that this command uses the subsystem that the **driveBase** pointer (generally a shared pointer) from the **Robot** class references. Claiming use of a subsystem in this manner has a two-fold impact. Firstly, it allows the use of that specific subsystem's primitives. Secondly, the command cancels any other command attempting to use the same subsystem, calling the already running command's interrupted function. This second function assures that the first can be used

### Command Group

### Scheduler