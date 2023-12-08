Note: The following was prompted by a question raised on the [SCRA Discord server](https://discord.com/channels/949509990845149244/).  Content is still ***very*** much under development.

| Software  | Team laptops? | Driver's stations? (*) | Lab machines? | Work at home? | Notes |
| ------------- | ------------- |------------- |------------- |------------- |------------- |
| [WPILib tools](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/wpilib-setup.html)  | Yes  | Yes (for us)  | Yes  | Yes | These are the basic tools used to write/build/deploy code for the robots.  |
| [Subversion tools](https://github.com/quasics/quasics-frc-sw-2015/wiki/Setting-up-2022-Programming-tools#phase-3-installing-subversion-tools-to-access-the-github-repository) | Yes | Yes (for us) | Yes | Yes | Used to get/update copies of the team's code base, and to check in changes to it. |
| [FRC Game Tools](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/frc-game-tools.html)  | Yes  | Yes  | No | No | These include the driver's station software (obvious usage) and the tools to do updates to the RoboRio OS, etc. |
| [Balena Etcher](https://etcher.balena.io/) | Yes | Yes (for us) | No | No | Software to take an OS image (e.g., for the RoboRio2 or a Raspberry PI) and "burn" it onto an SD card, so that it can be installed as a new OS build on some device that *uses* an SD card for storage.  (Note that the original RoboRio doesn't use SD storage, so updating those can only be done with the NI tools and a USB cable; this is also needed to *finish* updating a Rio2, to set the team #.) |
| [Radio configuration utility](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-3/radio-programming.html) | Yes | Yes (for us) | No | No | Used to reprogram/configure the radios on an FRC robot. |
| [Native compiler](https://github.com/quasics/quasics-frc-sw-2015/wiki/Installing-a-%22native%22-compiler) | Maybe | Maybe (for us) | No | Maybe | Only needed if you're working with a Romi or XRP "training" robot, or writing other code that will run on _your_ machine. |

Additional information:
* (*) A laptop that was *only* used as a driver's station could get along without this, but our team tends to equip all of our laptops identically.  If you're setting up a "pure" workstation, then anything marked as "Yes (for us)" can arguably be skipped.