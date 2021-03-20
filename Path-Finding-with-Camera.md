This is for the Path Pickup in the 2021 Season of Infinite Recharge.
Use this to find Pathing, and to use to have a reference if using this with vision & for the robot to pick the correct path.

Current path finding is being done, but in the Galactic Search section, the robot has to distinguish between two paths. Using vision would be the easiest, and most of the code seems to be done on the vision side. Using trig, or using how big the ball appears are the two options.

Messing around with some ways to show certain data points, in Python, can be found under [Vision.py](https://github.com/quasics/quasics-frc-sw-2015/blob/master/Quasics2021Code/Vision.py) in the Quasics2021Code 

_**Logic (how we perceive it):**_

_Paths 1A and 1B would be the red alliance in this example, Path 2A and 2B would be the blue alliance in this example._

**Path A:**

If you are standing in the middle of the starting zone, the center ball will either be the largest or the smallest. If the ball is the largest, then it would be Path 1A, if not, the path would be Path 1B.

If the order from largest to smallest goes like this: center, right, left, then it would be Path 1A.

If the order from largest to smallest goes like this: right, left, center, then it would be Path 2A.

**Path B:**

If you are standing in the middle of the starting zone, there is no true center ball, but there are sides. If the ball is the largest on the left, then it is Path 1B. If the path is largest on the right, then it is Path 2B.

If the ball on the right is the second largest, then it would be Path 1B.

If the ball on the left is the second largest, then it would be Path 2B.
 

 ![](https://user-images.githubusercontent.com/73316806/111710648-777ddb80-8820-11eb-8967-f777a93c6dce.PNG)



