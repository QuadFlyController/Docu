# Gyroscope

These sensors, known as angular velocity sensors, work by measuring the variations in the rotation angle per unit of time, expressed in degrees per second (°/s) or revolutions per second (RPS). In simple terms, angular velocity represents how fast an object rotates.

There are different types of gyroscopes depending on their operating principle, but the most common ones are those that use MEMS (micro-electromechanical systems); this technology is used in microscopic devices that incorporate electronic and moving parts.

The gyroscopic sensor inside the MEMS is tiny (between 1 and 100 micrometers, the size of a human hair), and they work under the Coriolis effect.

## Coriolis Effect

States that when a mass ($m$) moves in a specific direction with a velocity ($v$) and an external angular velocity ($\Omega$) (red arrow) is applied, the Coriolis Effect generates a force (yellow arrow) that causes the mass to move perpendicularly. The value of this displacement is directly related to the applied angular velocity.

<figure markdown="span">
    ![Coriolis Effect](../../../assets/Coriolis-Force-On-a-Mass.png)<figcaption>Coriolis Effect. Source: [Last Minute Engineers](https://lastminuteengineers.com/mpu6050-accel-gyro-arduino-tutorial/)</figcaption>
</figure>

Consider two masses oscillating in opposite directions at a constant frequency. When an angular velocity is applied, the Coriolis effect produced by each mass is in opposite directions, resulting in a proportional change in the capacitance between the masses. By measuring this change in capacitance, the angular velocity can be calculated. 

<figure markdown="span">
  ![Two oscillating masses under the Coriolis effect](../../../assets/Coriolis-Force-On-Two-Masses.png)<figcaption> Two oscillating masses under the Coriolis effect. Source: [Last Minute Engineers](https://lastminuteengineers.com/mpu6050-accel-gyro-arduino-tutorial/)</figcaption>
</figure>

The MEMS sensor consists of a proof mass (composed of four parts: M1, M2, M3, and M4) that is kept in continuous oscillatory motion to respond to the Coriolis effect. They move simultaneously inward and outward in the horizontal plane.

<figure markdown="span">
  ![Structure of the MEMS gyroscope](../../../assets/MPU6050-Accel-Gyro-Working-Drive-Mode-Output.gif)<figcaption> Structure of the MEMS gyroscope. Source: [Last Minute Engineers](https://lastminuteengineers.com/mpu6050-accel-gyro-arduino-tutorial/)</figcaption>
</figure>


When the structure begins to rotate, the Coriolis force acting on the moving proof mass causes the vibration to change from horizontal to vertical. There are three configurations depending on the axis along which the angular rotation is applied, which in turn depends on the axis on which the angular velocity acts:

- Roll: An angular velocity is applied along the X-axis; M1 and M3 will move up and down.

- Pitch: An angular velocity is applied along the Y-axis; M2 and M4 will move up and down.

- Yaw: The angular velocity is applied along the Z-axis; M2 and M4 will move horizontally in opposite directions.

<figure style="text-align: center; margin: 1.5em auto;">
  <div style="display: flex; gap: 10px; justify-content: center; align-items: center;">
    <img src="../../../../assets/MPU6050-Accel-Gyro-Working-Roll-Mode-Output.gif" style="width: 30%; max-width: 220px; height: auto;" alt="Roll">
    <img src="../../../../assets/MPU6050-Accel-Gyro-Working-Pitch-Mode-Output.gif" style="width: 30%; max-width: 220px; height: auto;" alt="Pitch">
    <img src="../../../../assets/MPU6050-Accel-Gyro-Working-Yaw-Mode-Output.gif" style="width: 30%; max-width: 220px; height: auto;" alt="Yaw">
  </div>
  
  <figcaption style="margin-top: 15px; font-size: 0.85em; color: #808080;">
    Roll, Pitch, and Yaw configurations of the gyroscope. Source: 
    <a href="https://lastminuteengineers.com/mpu6050-accel-gyro-arduino-tutorial/" target="_blank" style="color: #ff2a6d; text-decoration: underline;">Last Minute Engineers</a>
  </figcaption>
</figure>


---
*[MEMS]: Microelectromechanical Systems