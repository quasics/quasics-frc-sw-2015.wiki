As a part of writing code that uses the FRC "trajectory" support to define paths for a robot to follow (e.g., to move through a game field while avoiding fixed obstacles), we need to identify various robot-specific values for things like "voltage" (kS), "volt seconds per meter" ("kV"), "volt seconds squared per meter" ("kA"), etc., that are used to help profile its performance.

This data can be obtained via the [FRC characterization tool](https://docs.wpilib.org/en/stable/docs/software/wpilib-tools/robot-characterization/index.html).

As these values **are** robot-specific, it's helpful to have a place to capture the results for future reference: hence, this page. :-)

Here is the data for Scott Healy's Romi, obtained on 02Mar2021:

![Scott's toy constants](https://user-images.githubusercontent.com/47063590/109741224-a0546e80-7b9a-11eb-88e1-7122a953de21.PNG)

Here is the data for Mr. Healy's Romi, obtained on 06Mar2021:

![MattsToyConstants-06Mar2021](https://user-images.githubusercontent.com/47063590/110217059-11887000-7e80-11eb-84d4-5ac7322dabdc.PNG)

Here is the data for Nike, obtained on 06Mar2021:

![Nike Constants](https://user-images.githubusercontent.com/47063590/110216023-ca4bb080-7e7a-11eb-80a7-eb54952f0aba.PNG)


### Resources
* [FRC characterization docs](https://docs.wpilib.org/en/stable/docs/software/wpilib-tools/robot-characterization/index.html)
* Sample support for Romi devices:
   * [CD thread: Trajectory following with the Romi](https://www.chiefdelphi.com/t/trajectory-following-with-the-romi/390505)
   * [Romi characterization template project](https://github.com/bb-frc-workshops/romi-examples/tree/main/romi-characterization)
      * **Important note:** Be sure to review the comments and diagram in the "ReadMe" for the project, particularly including the information about adjusting the presets and units in "Step 3".
   * [Modified version of FRC trajectory example, rewritten to work with the Romi](https://github.com/bb-frc-workshops/romi-examples/tree/main/romi-trajectory-ramsete)
* [Presentation on characterization](https://pietroglyph.github.io/trajectory-presentation/) (a video link is also available)