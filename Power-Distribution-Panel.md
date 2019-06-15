![PDP Image](http://www.ctr-electronics.com/media/catalog/product/cache/1/image/c96a280f94e22e3ee3823dd0a1a87606/2/1/217-4244.jpg)

If the [[RoboRio]] was the brain of the robot, the **Power Distribution Panel (PDP)**  would be the heart. Connected to the [[battery | FRC Batteries]] through the main breaker, the PDP powers the RoboRIO, [[VRM | Voltage Regulator Module]], and various high power devices (e.g. motors) directly.

## Electrical Connections
At its bottom (bottom right in page picture) the PDP has inputs for the [[battery | FRC Batteries]] and a set of 4 [CAN bus](https://en.wikipedia.org/wiki/CAN_bus) ports. The negative/black lead to the battery input can connect directly to the PDB, but the positive/red lead must connect through the [[main breaker | FRC Main Breaker]]. In addition, for safety reasons the [[RoboRio]] must be connected to the PDP through the CAN bus.

In order to bring one of the side-facing pairs of sockets online, a circuit breaker must be inserted into the holes adjacent to the red socket of the pair. The larger ports require a 40 amp breaker, while the smaller ports can accept either 20 or 30 amp breakers as needed. All ports output at 12 volts.

Along its top edge the 

At the bottom of the image are 6 small connectors, in-between a 20 and a 10 amp car fuse. The pair furthest to the right (closest to the 10 A fuse) is the dedicated power supply for the [[RoboRio]]. The four remaining terminals provide power to the [[Voltage Regulator Module]] and the [[Pneumatic Control Module]].

In order to be competition Legal, the [[RoboRio]] **MUST** connect to the PDB over [CAN](https://en.wikipedia.org/wiki/CAN_bus) for safety reasons. This can also be used to monitor current draw from specific terminals in code.

## Other Resources
* [WPILib C++ Reference](http://first.wpi.edu/FRC/roborio/release/docs/cpp/classfrc_1_1PowerDistributionPanel.html)
* [CTR Electronics Product Page](http://www.ctr-electronics.com/control-system/pdp.html#product_tabs_description_tabbed)