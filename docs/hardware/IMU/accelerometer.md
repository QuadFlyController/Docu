# Accelerometer

Accelerometer sensors are inertial sensors that measure the change in velocity (acceleration) of an object over time. Acceleration is measured in meters per second squared ($\text{m/s}^2$) or in G-forces ($g$).


<figure markdown="span">
    ![G Forces Infographic](../../../assets/G-Forces-Infographic.jpg)<figcaption>A single G-force for us here on planet Earth equals $9.8\text{m/s}^2$, but this varies slightly with altitude (and will be a different value on different planets due to variations in gravitational pull). Source: Brembo SpA</figcaption>
</figure>

These electromechanical devices detect static or dynamic acceleration forces. Static forces include gravity (accelerometers at rest generally measure $1g$ on the z-axis, as they are continuously subjected to Earth's gravity), while dynamic forces can include vibrations and movement.

There are several types of accelerometers, but the three most common are:

* **Piezoresistive**: These accelerometers are based on MEMS technology; they use a variable resistor in a semiconductor material that changes its value according to the mechanical deformation caused by acceleration.

<figure markdown="span">
    ![Piezoresistive Accelerometer](../../../assets/Working-principle-of-three-axis-piezoresistive-accelerometer.png)<figcaption>Operating diagram of a 3-axis piezoresistive accelerometer. Source: [NANOTECHNOLOGY SYNTHESIS STUDY: RESEARCH REPORT - Scientific Figure on ResearchGate.](https://www.researchgate.net/figure/Working-principle-of-three-axis-piezoresistive-accelerometer_fig52_242550218)</figcaption>
</figure>


* **Piezoelectric**: They use piezoelectric materials (such as quartz or ceramics) that generate an electrical charge proportional to the applied acceleration when subjected to mechanical stress. They are used in high-frequency and vibration applications.

<figure markdown="span">
    ![Piezoelectric Accelerometer](../../../assets/PiezoAccelTheory.gif)<figcaption>Example of a piezoelectric accelerometer. Source: [By Archiem in Wikipedia](https://en.wikipedia.org/wiki/File:PiezoAccelTheory.gif)</figcaption>
</figure>

* **Capacitive**: They contain capacitive plates internally. Some of them are fixed, while others are attached to tiny springs that move internally as acceleration forces act on the sensor. As these plates move relative to each other, the capacitance between them changes. From these changes in capacitance, the acceleration can be determined.

<figure markdown="span">
    ![Capacitive Accelerometer](../../../assets/MEMS-Accelerometer-Working.gif)<figcaption>Diagram of the operating principle of a capacitive accelerometer. Source: [Last Minute Engineers](https://lastminuteengineers.com/adxl335-accelerometer-arduino-tutorial/)</figcaption>
</figure>
