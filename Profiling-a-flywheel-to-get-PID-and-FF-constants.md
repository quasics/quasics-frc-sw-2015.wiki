
Generating good PID/feedforward values for a flywheel is _really_ important for ensuring that we've got a stable shooter that will reliably put the balls/rings/whatever where you're trying to put them, and there's a couple of approaches that you can consider.

Note that the following assumes that we're using onboard closed-loop control of a SparkMax, vs. other motors or the WPILib's `PIDController`.  Adjust accordingly if that assumption is broken.  Also note that using onboard closed-loop control is usually _much_ better than using the WPILib controller, simply because it will be **much** more responsive to external changes (e.g., due to the flywheel actually starting to move something) because of its faster cycle time (e.g., 1000x per second with a SparkMax vs. ~50x per second with WPILib).

1. Use the SysId tool (arguably the best way)
   * You need to set up the standard SysIdRoutine commands for the subsystem, but this isn't too hard.  (And there's plenty of examples to choose from, including in our codebase.)
   * IIRC, when analyzing the data, you'd select:
      * "Simple motor" as the mechanism type.
      * "Velocity" (not "Position") as the analysis type.
      * "Rotations" as the units"
      * 1.0" for the units/revolution (if you aren't gearing the motor to the flywheel)
      * "REV Brushless Encoder Port" as the gain presets (in the "Feedback analysis" block)
2. Manual characterization (fast, but less precise)
   * Start by setting kP, kI, and kD to 0.
   * Figure out the feedforward value by increasing the feedforward gain until the flywheel reaches your target RPM (see below) using only feedforward.
      * For this target value, we'll aim for the RPM to be right around (or just below) what we think we want to use for the shooting speed.
      * Note that this means that we can also generate different values if we want to have different speeds for different ranges, etc.
   * Gradually increase kP until the flywheel comes back up to speed quickly after we fire the ball.
      * This is where logging/displaying the motor speed within the dashboard is be helpful, though a "calibrated eardrum" may be a little helpful in trying to find this this (by listening to the motor speed).

Also worth noting:
* For flywheels, you can generally ignore kI and kD.  The latter can cause instability, and usually isn't needed; if we see a persistent small gap between the target RPM and what we're actually getting out of the subsystem, then try adding a tiny bit of kI (it'll add up quickly).
* kS usually isn't a factor for a high-speed flywheel, so you can generally treat this as 0.
* kP will usually be a very small number (e.g., 0.0001 to 0.0005) because of the high-speed updating provided by the onboard control.
   * If you see the motor stuttering or making a high-pitched noise, the kP value is too high for the update cycle, and you need to reduce it.