# IMU (Inertial Measurement Unit)

An Inertial Measurement Unit (IMU) is an electronic device that measures an object's linear acceleration and angular velocity. In a quadcopter, the IMU is critical for tracking orientation, position, and movement within a 3D space.

Depending on the configuration, an IMU integrates the following sensors:

* [Accelerometer](accelerometer.md)
* [Gyroscope](gyroscope.md)
* [Magnetometer](magnetometer.md)

## Degrees of Freedom (DoF)
The capabilities of an IMU depend on the number of integrated sensors, typically ranging from 6-DoF to 9-DoF:

* 6-DoF: Uses only an accelerometer and a gyroscope (3 axes of acceleration + 3 axes of rotation).

* 9-DoF: Adds a 3-axis magnetometer to the 6-DoF setup for absolute orientation tracking relative to Earth's magnetic north.

## Driver Selection

* [ICM-42688-P Driver Library Evaluation](icm42688p_driver.md)
