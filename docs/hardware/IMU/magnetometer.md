# Magnetometer

A magnetometer is a sensor that measures magnetic fileds, in the context of IMU is used to measure Earth’s magnetic field (also known as the geomagnetic field) as a method for orientation.

<figure markdown="span">
    ![Earths-Magnetic-Field](../../../assets/Earths-Magnetic-Field.png)<figcaption>Earth's magnetic poles are different from geographic poles. To understand better this phenomenom visit [Space.com](https://www.space.com/earths-magnetic-field-explained) Image source: [Dalvey](https://www.dalvey.com/blog/how-does-a-compass-work)</figcaption>
</figure>

There are several types of magnetometers, but the three most common are:

### **Hall Effect**
This sensors consist of a thin piece of rectangular p-type semiconductor material such as gallium arsenide (GaAs), indium antimonide (InSb) or indium arsenide (InAs) passing a continuous current through itself. When a magnetic field is placed nearby, the magnetic flux lines exert a force on the semiconductor material which deflects the charge carriers, electrons and holes, to either side of the semiconductor slab. 

<figure markdown="span">
    ![Hall-Effect-Sensor](../../../assets/Hall-Effect-Sensor.gif)<figcaption>When a magnetic field is placed nearby, the magnetic flux lines exert a force on the semiconductor material which deflects the charge carriers, which create a potential difference. To understand better this phenomenom visit [electronics-tutorials.ws](https://www.electronics-tutorials.ws/electromagnetism/hall-effect.html)</figcaption>
</figure>

As these electrons and holes move side wards a potential difference is produced between the two sides of the semiconductor material by the build-up of these charge carriers. Then the movement of electrons through the semiconductor material is affected by the presence of an external magnetic field which is at right angles to it and this effect is greater in a flat rectangular shaped material.

### **Magneto-Resistive**
Magneto-resistive (MR) sensors are solid-state devices that detect magnetic fields by changing their electrical resistance. There are several types of these sensors, but the most common ones are:

#### **AMR**

AMR stands for Anisotropic Magnetoresistance, a phenomenon where a material’s resistance changes depending on the direction of the applied magnetic field. When the magnetic field is parallel to the current flowing through the material, resistance reaches its maximum. Conversely, when the field is perpendicular, resistance drops to its minimum.

<figure markdown="span">
    ![AMR-Sensor](../../../assets/AMR-Sensor.gif)<figcaption>It is important to keep in mind that AMR sensor sensitivity is parallel to the PCB, unlike Hall effect sensors that only detect magnetic fields normal to the sensor. To understand better this phenomenom visit [TI | Introduction to AMR Sensors](https://www.ti.com/video/6350199352112)</figcaption>
</figure>

#### **TMR**
Tunnel Magnetoresistance (TMR) sensors operate on a mix of thin-film magnetism and quantum mechanics. At their core, they detect magnetic fields by measuring changes in electrical resistance caused by quantum tunneling. At their microscopic structure, the Magnetic Tunnel Junction (MTJ), consists of two magnetic layers separated by an incredibly thin, non-magnetic insulating barrier (often made of magnesium oxide, MgO, or aluminum oxide).

<figure markdown="span">
    ![TMR-Sensor](../../../assets/TMR-Sensor.gif)<figcaption>TMR Sensor Layer Structure and Alignment States. Source [ALPSALPINE](https://tech.alpsalpine.com/e/products/faq/sensor-magnetic/magnetic-switching/)</figcaption>
</figure>

The Fixed Layer has its magnetic orientation permanently locked in one direction, while the free layer magnetic orientation is flexible; when an external magnetic field is nearby, the free layer rotates to align with that field. The barrier layer works as an insulating layer between the fixed and free layer, however, this layer is only a few atoms thick, so because it is so thin, electrons can physically "tunnel" through it due to quantum mechanics, eventhoug it acts as an insulator.

The sensor's resistance changes depending on how the magnetic direction of the Free layer aligns with the Fixed layer:

##### Parallel Alignment (Low Resistance)
When an external magnetic field forces the Free layer to point in the same direction as the Fixed layer, the electron spins in both layers match up. This makes it highly probable for electrons to quantum tunnel across the barrier.

Result: The sensor exhibits low electrical resistance, allowing a large current to flow.

##### Antiparallel Alignment (High Resistance)
When the external magnetic field flips the Free layer so it points in the opposite direction of the Fixed layer, the electron spins mismatch. It becomes significantly harder for electrons to tunnel through the insulating barrier.

Result: The sensor exhibits high electrical resistance, dropping the current flow to a minimum.