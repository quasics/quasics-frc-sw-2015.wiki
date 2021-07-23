Some quick notes/links on path following with the WPILib tools

* References on path following:
   * [Characterization](https://docs.wpilib.org/en/stable/docs/software/wpilib-tools/robot-characterization/index.html) is required in order to make sure that you've got some calibrated "magic numbers" (specific to a given robot) for use in "trajectory" (path) following.
      * For some notes from 2021, check out the [Robot specific characterization constants](https://github.com/quasics/quasics-frc-sw-2015/wiki/Robot-specific-characterization-constants)
      * [Presentation on characterization](https://pietroglyph.github.io/trajectory-presentation/) (a video link is also available)
   * Definition of a path for a robot to follow can be done pretty easily (like, "click-and-drag") using the [Pathweaver](https://docs.wpilib.org/en/stable/docs/software/wpilib-tools/pathweaver/index.html) tool.
   * Use in code is a little more complicated, but we have some examples in the [RobotContainer](https://github.com/quasics/quasics-frc-sw-2015/blob/master/Quasics2021Code/MaeTester/src/main/cpp/RobotContainer.cpp) class from the 2021 challenge.  (Look for the "GenerateRamseteCommandFromPathFile" method.)

* [Trajectory tutorial](https://docs.wpilib.org/en/stable/docs/software/examples-tutorials/trajectory-tutorial/trajectory-tutorial-overview.html)

* Sample support for Romi devices:
   * [CD thread: Trajectory following with the Romi](https://www.chiefdelphi.com/t/trajectory-following-with-the-romi/390505)
   * [Romi characterization template project](https://github.com/bb-frc-workshops/romi-examples/tree/main/romi-characterization)
      * **Important note:** Be sure to review the comments and diagram in the "ReadMe" for the project, particularly including the information about adjusting the presets and units in "Step 3".
   * [Modified version of FRC trajectory example, rewritten to work with the Romi](https://github.com/bb-frc-workshops/romi-examples/tree/main/romi-trajectory-ramsete)
