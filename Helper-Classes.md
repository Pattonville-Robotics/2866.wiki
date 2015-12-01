# MRGyroHelper

The MRGyroHelper class is passed a `ModernRoboticsI2cGyro` object to use.

Method | Description
------ | -----------
`calibrateAndWait` | Calibrates the gyro and waits until the calibration is complete. The robot must remain stationary!
`getIntegratedZValue` | Gets the hardware-integrated rotational displacement around the Z-axis in `int` precision.

# ArmController

The ArmController class gets the two arm motors from the provided `HardwareMap`. It contains methods to help performing climbing tasks.

Method | Description
------ | -----------
`advanceArm` | Changes the arms' target positions by the specified encoder tick amount.
`moveArm` | Deprecated, Sets the power of both motors simultaneously.