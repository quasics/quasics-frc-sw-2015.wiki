Create and control motion... WITH ELECTRICITY and magnets<sub>how do they work</sub>

## Controllers
### Motor Controllers
These control the power flow from the [[PDP | Power Distribution Panel]] to the motors, allowing control of the speed/torque applied.

* [[Spark Max | Spark Max (Motor Controller)]]
* [[Spark | Spark (Motor Controller)]]
* [[Talon SRX | Talon SRX (Motor Controller)]]
* [[Victor SPX | Talon SPX (Motor Controller)]]
* **Deprecated**
  * [[Victor | Victor (Motor Controller)]]
  * [[Talon SR | Talon SR (Motor Controller)]]
  * [[Jaguar | Jaguar (Motor Controller)]]

### Servos
Servos both control and generate their own motion. Most servos communicate over [PWM](https://en.wikipedia.org/wiki/Pulse-width_modulation), and the control on most is over position in a limited angle range, rather than speed/power over a continuous angle range.

* [[Servo]]
  * Set the rotational position in the general range
* [[L-16 Linear Actuator]]
  * Set linear extension from a minimum to a maximum
* [[Continuous Servo]]
  * Basically a small motor/motor controller pair. Continuous rotational motion with a set speed, rather than position

### Misc Controllers
If it fits nowhere else...

* [[Spike Relay]]  
  * Full forward motion, full backward motion, or no motion, and nothing else

## Motors
   The actual electrical motors driving robot motion

* [[NEO Brushless Motors]]
* [[CIM]]
* [[Mini CIM]]
* [[BAGMotor]]
* [[PG-71]]