# Power Distribution Panel
![imgsweg](http://www.fightingpi.org/Resources/Controls/Beta/2015_Pictures/pdb.jpg)

While the [[RoboRio]] is the brain of the robot, the **Power Distribution Panel** is its heart, providing the separate components with the electricity they need in the quantities they require in the same way that the heart supplies the body with its required oxygen and nutrients.

The board gets its power directly from the main breaker and battery, with its covered inputs in the top right of this page's image. To supply power from any of the pairs, a circuit breaker must be added to the ports adjacent to the red power lead for the chosen port. the breakers for the eight large pairs (closest to the battery in) must be 40 amp, and the output is 12 volts. The lower eight pairs can operate at 20 or 30 amps, also at 12 volts, and require the correct breaker for desired output.

At the bottom of the image are 6 small connectors, in-between a 20 and a 10 amp car fuse. The pair furthest to the right (closest to the 10 A fuse) is the dedicated power supply for the [[RoboRio]]. The four remaining terminals provide power to the [[Voltage Regulator Module]] and the [[Pneumatic Control Module]].

In order to be competition Legal, the [[RoboRio]] **MUST** connect to the PDB over [CAN](https://en.wikipedia.org/wiki/CAN_bus) for safety reasons. This can also be used to monitor current draw from specific terminals in code.

## Other Resources
* [WPILib C++ Reference](http://first.wpi.edu/FRC/roborio/release/docs/cpp/classfrc_1_1PowerDistributionPanel.html)
* [CTR Electronics Product Page](http://www.ctr-electronics.com/control-system/pdp.html#product_tabs_description_tabbed)