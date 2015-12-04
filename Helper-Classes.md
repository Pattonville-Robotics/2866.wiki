# MRGyroHelper

The `MRGyroHelper` class is passed a `ModernRoboticsI2cGyro` object to use. It contains helper method for the gyro.

Method | Description
------ | -----------
`calibrateAndWait` | Calibrates the gyro and waits until the calibration is complete. The robot must remain stationary!
`getIntegratedZValue` | Gets the hardware-integrated rotational displacement around the Z-axis in `int` precision.

# ArmController

The `ArmController` class gets the two arm motors from the provided `HardwareMap`. It contains methods to help performing climbing tasks.

Method | Description
------ | -----------
`advanceArm` | Changes the arms' target positions by the specified encoder tick amount. Interacts with motors.
`moveArm` | Deprecated, Sets the power of both motors simultaneously. Interacts with motors.

# Blocker

The `Blocker` class gets the two servos that control the position of the blocker from the provided `HardwareMap`. It provides easy methods to move the blocker up or down.

Method | Description
------ | -----------
`move` | Takes in a Direction and sets the servos to the `UP` position or the `DOWN` position accordingly. Interacts with servos.
`toggle` | Toggles the `UP` or `DOWN` state of the servos. Interacts with servos.

# ClimbAssist

The `ClimbAssist` class gets the two lift motors and the chain motor from the provided `HardwareMap`. It makes raising the lowering the center section of the robot easier, and facilitates chain motion.

Method | Description
------ | -----------
`moveLift` | Sets the lift powers. Interacts with motors.
`moveChain` | Sets the chain powers. Interacts with motors.
`stopLift` | Stops the lift motion. Interacts with motors.
`stopChain` | Stops the chain motion. Interacts with motors.

# ClimberDumper

The `ClimberDumper` class gets the dumper servo from the provided `HardwareMap`.

Method | Description
------ | -----------
`move` | Takes in a direction and moves the servo there. Interacts with servos.

# ZipRelease

The `ZipRelease` class gets the side servos from the provided `HardwareMap`. It has methods to extend and retract the releases.

Method | Description
------ | -----------
`moveLeft` | Moves the left release to the specified position Interacts with servos.
`moveRight` | Moves the right release to the specified position Interacts with servos.