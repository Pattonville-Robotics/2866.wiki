# Robot Data

The robot has several values programmed into it. We use this data to accurately track the robot's position using various sensors. The encoders in the robot's motors can track exactly how many inches the robot has gone. By taking these values and the encoders' value, we can determine values like how fast the robot moves, how fast the robot processes orders in relation to speed (by taking ticks per revolution and degree) and how fast the robot moves per tick.

To find the values we followed this procedure:

1. Make an initial guess for the wheel radius
2. Move `x` inches foreward
3. Measure how many inches were *actually* moved, `y`
4. Multiply the radius guess by `x / y`

The reason this works is because all functions involved with finding the circumference of the wheel and the distance travelled are linear. Any composition of linear functions is itself a linear function, so we can use a simple ratio to correct the value.

Data | Value
---- | -----
Effective Wheel Radius | 1.2906in or 3.278 cm
Wheel Circumference | 8.109in or 20.597 cm
Encoder Ticks / Revolution | 1440t
Encoder Ticks / Degree | 4 t/deg
Inches / Encoder Tick |  0.0056313 in/t or 0.0143035 cm/t