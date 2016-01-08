# MRGyroHelper

This is an example LinearOpMode that shows how to use the Modern Robotics Gyro. The `MRGyroHelper` class is passed a `ModernRoboticsI2cGyro` object to use. It contains helper method for the gyro.

Method | Description | Interactions
------ | ----------- | ------------
`calibrateAndWait` | Calibrates the gyro and waits until the calibration is complete. The robot must remain stationary! | Sensors
`getIntegratedZValue` | Gets the hardware-integrated rotational displacement around the Z-axis in `int` precision. | Sensors

# ArmController

The `ArmController` class gets the two arm motors from the provided `HardwareMap`. It contains methods to help performing climbing tasks.

Method | Description | Interactions
------ | ----------- | ------------
`advanceArm` | Changes the arms' target positions by the specified encoder tick amount. | Motors
`moveArm` | Deprecated, Sets the power of both motors simultaneously. | Motors

# Blocker

The `Blocker` class gets the two servos that control the position of the blocker from the provided `HardwareMap`. It provides easy methods to move the blocker up or down. 

Method | Description | Interactions
------ | ----------- | ------------
`move` | Takes in a Direction and sets the servos to the `UP` position or the `DOWN` position accordingly. | Servos
`toggle` | Toggles the `UP` or `DOWN` state of the servos. | Servos

# Gets cut off in print

# ClimbAssist

The `ClimbAssist` class gets the two lift motors and the chain motor from the provided `HardwareMap`. It makes raising the lowering the center section of the robot easier, and facilitates chain motion.

Method | Description | Interactions
------ | ----------- | ------------
`moveLift` | Sets the lift powers. | Motors
`moveChain` | Sets the chain powers. | Motors
`stopLift` | Stops the lift motion. | Motors
`stopChain` | Stops the chain motion. | Motors

# ClimberDumper

The `ClimberDumper` class gets the dumper servo from the provided `HardwareMap`.

Method | Description | Interactions
------ | ----------- | ------------
`move` | Takes in a direction and moves the servo there. | Servos

# ZipRelease

The `ZipRelease` class gets the side servos from the provided `HardwareMap`. It has methods to extend and retract the releases.

Method | Description | Interactions
------ | ----------- | ------------
`moveLeft` | Moves the left release to the specified position | Servos
`moveRight` | Moves the right release to the specified position | Servos