# On "[KatherineTrainer](https://github.com/quasics/quasics-frc-sw-2015/tree/master/Quasics2018Code/KatherineTrainer)" (2019 pre-season training platform)

## Easier
   1. Compass Box: Using the "Navigation" and "DriveBase" sub-systems, create a "TurnToCompassHeading" command.  Then, create a CommandGroup that can move in a small square (first moving North, then East, then South, then West).
   2. Simple Square: Using the "Navigation" and "DriveBase" sub-systems, create a "TurnLeft" command that will turn the robot 90 degrees counter-clockwise.  Then, create a CommandGroup that can move in a small square (move, turn, move, turn, etc.).
   3. Dancing Robot: Define a simple sequence of moves for Grace to perform, and have her do them.  (This can't just be moving forward and backward, but it doesn't have to be [this](https://www.youtube.com/watch?v=ouZb_Yb6HPg), either).

## More challenging
   1. K-turn: Create a command group (including any new commands needed) to make the robot perform a "[3-point turn](https://en.wikipedia.org/wiki/Three-point_turn)".  (Hint: you'll need to be able to move both forward and backward into various turns.)
   2. Better Compass Box: Can you implement the "Compass Box" challenge from above, but _also_ make the robot always wind up facing in the same direction that it started?  (This is somewhat harder than it may sound.)
