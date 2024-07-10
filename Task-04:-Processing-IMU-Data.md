In the _data_ directory are sensor recordings of two different Inertial Measurement Units (IMU):\
_imu\_raw\_kvh1750\_static.json_ and _imu\_raw\_phidgets\_static.json_.

Both recordings were captured with the two IMUs at rest and a data rate of 250 Hz.
The sensors were placed on a table with the z-axes of the sensors pointing upwards.
The duration of the sensor capture is approximately 30 seconds.
In contrast to the Sensor Cube IMU no magnetometer data is included in the messages.

1. Write a program that opens the IMU data files. First, the program should read all the sensor readings in memory, such that the individual measurements are easily accessible for further processing. Second, compute the average magnitude of the static acceleration (average length of the vector $\left( a_x, a_y, a_z \right)^T$) and print the result. Third, compute the mean and standard deviation of the individual acceleration and angular velocity components.\
Hint: You can use the example _processIMU_ as a starting point!
2. Inspect the sensor data. If all other parameters (size, price, energy budget, etc.) are unimportant, which sensor would you choose just based on the provided data captures? The KVH 1750 IMU (_imu\_raw\_kvh1750\_static.json_), the Phidget Spatial (_imu\_raw\_phidgets\_static.json_), or the IMU in the Sensor Cube? Explain your decision.

<p align=center>
<img src="https://github.com/JMUWRobotics/sensorcube/blob/main/doc/images/phidgets_spatial_kvh_fog.jpg" width="400">