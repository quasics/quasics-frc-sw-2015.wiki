Note: The following was prompted by a question raised on the [SCRA Discord server](https://discord.com/channels/949509990845149244/).  Content is still ***very*** much under development.

| Software  | Team laptops? | Driver's stations? | Lab machines? | Work at home? | Notes |
| ------------- | ------------- |------------- |------------- |------------- |------------- |
| WPILib tools  | Yes  | Yes (for us)  | Yes  | Yes | These are the basic tools used to write/build/deploy code for the robots.  A laptop that was *only* used as a driver's station could get along without this, but our team tends to equip all of our laptops identically.  |
| TortoiseSVN (or equivalent) | Yes | Yes (for us) | Yes | Yes | Used to get/update copies of the team's code base, and to check in changes to it. |
| NI Tools  | Yes  | Yes  | No | No | These include the driver's station software (obvious usage) and the tools to do updates to the RoboRio OS, radio firmware, etc. |
| Balena Etcher | Yes | Yes | No | No | Software to take an OS image (e.g., for the RoboRio2 or a Raspberry PI) and "burn" it onto an SD card, so that it can be installed as a new OS build on some device that *uses* an SD card for storage.  (Note that the original RoboRio doesn't use SD storage, so updating those can only be done with the NI tools and a USB cable; this is also needed to *finish* updating a Rio2, to set the team #.) |
