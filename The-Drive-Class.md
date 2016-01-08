# The Drive Class

## Features

The Drive class controls all general autonomous operation on the robot. This file also contains the robot data, such as the wheel circumference and wheel radius. It sets the motor names, such as the two motors being "motorLeft" and "motorRight" More niche code is shunted to the helper classes, while straight movement, rotation, and motor power control are implemented in here. This class includes all conversion ratios for using encoder ticks.

## How to Use

The Drive class requires a LinearOpMode to function properly, and gets the two drive motors and the gyro on initialization. It includes certain methods that write through to the LinearOpMode, such as `waitForNextHardwareCycle()`.

## Highlights

There are two variants of the `rotateDegrees` method. The first, which is currently the most accurate, uses the gyro sensor to turn. The second uses the radius of the wheelbase to calculate the distance each tread needs to travel in opposite directions for a given degree turn. We use the gyro version because it is more robust when dealing with obstacles than the encoder method.