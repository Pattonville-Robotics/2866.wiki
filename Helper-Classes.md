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
`advanceArm` | Changes the arms' target positions by the specified encoder tick amount.
`moveArm` | Deprecated, Sets the power of both motors simultaneously.

# Blocker

The `Blocker` class gets the two servos that control the position of the blocker from the provided `HardwareMap`. It provides easy methods to move the blocker up or down.

Method | Description
------ | -----------
`move` | Takes in a Direction and sets the servos to the `UP` position or the `DOWN` position accordingly.
`toggle` | Toggles the `UP` or `DOWN` state of the servos.