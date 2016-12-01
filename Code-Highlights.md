### The Vuforia target-seeking method:
```
while (linearOpMode.opModeIsActive()) {
vuforiaNav.getNearestBeaconLocation();
location = vuforiaNav.getLocation();
locationTelemetry.setValue(Arrays.toString(location));

double distanceToBeacon = location[1] / VuforiaNav.MM_PER_INCH, distanceFromCenter = location[0] / VuforiaNav.MM_PER_INCH;

if (FastMath.abs(distanceToBeacon) < 4)
    break;

Orientation orientation = Orientation.getOrientation(vuforiaNav.getLastLocation(), AxesReference.EXTRINSIC, AxesOrder.XYZ, AngleUnit.DEGREES);

double correction = (-distanceFromCenter / 50) + (orientation.thirdAngle / 90);
Log.e("ANGLE", "Angle: " + orientation.thirdAngle);

double leftPower = approachSpeed + correction;
double rightPower = approachSpeed - correction;

powerTelemetry.setValue("Left: " + leftPower + " Right: " + rightPower);

drive.moveFreely(leftPower, rightPower);
linearOpMode.telemetry.update();
}
```