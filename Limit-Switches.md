Limit Switches are sensors that tell you when something is touching it or not. They can be used to prevent mechanisms from moving too far in one direction or another, or if your robot has hit something (if the switch is mounted on the outside of your robot).

Any sort of a switch that can reset itself when the pressure comes off can be used as a limit switch.  One common style looks like this:

![Simple mechanical limit switch](https://user-images.githubusercontent.com/5693091/109240149-fc874f00-77a4-11eb-9f60-ca6c76fbad66.png)

### Wiring

Limit switches are connected to the digital in/out (DIO) ports on a RoboRio.

When wiring a limit switch to a RoboRio, you can use a normal PWM cable. The wire may be soldered directly to the limit switch, or you may use connectors like [these](http://www.andymark.com/product-p/am-2212.htm) to make a quick-connect wire.

Connect the black/brown wire to the "ground" port on the switch, and then the white/yellow wire to the "NO" (normally open, or *not* signaled) or "NC" (normally closed, or signaled) port on the switch.

### Resources
* [WPI documentation for proximity switches](https://docs.wpilib.org/en/stable/docs/hardware/sensors/proximity-switches.html)
* [Article from FRC Programming Done Right](https://frc-pdr.readthedocs.io/en/latest/motors/limitswitch.html) - covers not only programming, but also how to wire them to a Rio, or directly to several types of motors
* [CD post about elevators and limit switches](https://www.chiefdelphi.com/t/elevator-with-limit-switch/483231)
