Generate and use compressed air to generate powerful and fast, binary state actuation.

# Sample pneumatic layout
<table><tr>
<td>
Sample on-board pneumatic layout
<br>
<img width="500" alt="Sample on-board pneumatic layout" src="https://user-images.githubusercontent.com/5693091/67623887-8d889780-f7f8-11e9-94e7-27b5d8776f81.png">
</td>
<td>
Sample Pneumatic Layout
<br>
<img alt="Sample Pneumatic Layout" src="https://user-images.githubusercontent.com/5693091/67623841-fae7f880-f7f7-11e9-82e0-df149699ed5c.jpg">
</td>
</tr></table>

# Components

## Electronics
* [[Pneumatic Control Module (PCM)| Pneumatic Control Module]]
  * Required central controller for all things pneumatic and FRC
* [[Pressure Switch]]
  * Automatically turns off the compressor to prevent over-pressure situations
* [[Air Compressor]]
  * Compresses air for use in the pneumatic sub-system
* [[Analog Pressure Sensor]]
  * Allows for the code to monitor tank Pressure
* [[Solenoids]]
  * Come in single and double varieties, electronically controls airflow downstream

## Actuators
* [[Pistons]]
  * Linear Pneumatic Actuators. The bread and butter of your pneumatic toolkit

## "Plumbing"
* [[Pressure Gauge]]
  * Provides a way to easily (visually) check robot pressure without powering up the system
* [[Pneumatic Tanks]]
  * Store air, allowing working pressure to be maintained even while the [[Air Compressor]] is recharging the 
* [[Downstream Flow Regulator]]
  * Limits air to actuators, allows rationing of air power (this is a good thing), and prevents the actuators from self-destructing ([this is a bad thing](https://youtu.be/jbreKn4PoAc?t=77))
* [[Pneumatic Fittings and Tubing]] 
  * The veins of the pneumatic system, hold in the compressed air (this is a good thing)

# Additional resources
* http://team358.org/files/pneumatic/
* https://firstfrc.blob.core.windows.net/frc2017/pneumatics-manual.pdf
* [WPILib docs](https://github.com/wpilibsuite/frc-docs/blob/master/source/docs/software/actuators/pneumatics.rst)