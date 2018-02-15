Welcome to the RobotCar wiki!

The board used for motor control and sensor data acquisition is APM 2.5:

![APM 2.5](http://ardupilot.org/copter/_images/apm25.3.jpg)

### Speed control

On one of the wheels I added a quadrature encoder for speed control. It is attached to the car's structure with a 3D part (Encoder Sensor Holder), and inside the wheel there is another part that acts as an encoder (Encoder disk). 3D mode can be found [here](https://github.com/AngelJMC/RobotCar/tree/master/3D):

To download the **stl** files you can click on the following images

<a href="https://github.com/AngelJMC/RobotCar/blob/master/3D/encoder_disk.stl">
<img src="https://raw.githubusercontent.com/AngelJMC/RobotCar/master/doc/img/encoder_disk.png" height="200">
</a>
<a href="https://github.com/AngelJMC/RobotCar/blob/master/3D/encoder_sensor_holder.stl">
<img src="https://raw.githubusercontent.com/AngelJMC/RobotCar/master/doc/img/encoder_sensor_holder.png" height="200">
</a>

![Optical Encoder](https://cdn.sparkfun.com//assets/parts/2/6/6/5/09208-1.jpg)

The encoder is calibrated for operation from **4.5 V to 5.5 V**. The two outputs of the encoder are digital outputs that can be connected directly to digital input pins on most microcontrollers. Here, the two outputs are connected to digital inputs 2 and 3 (Arduino Mega), configured as external interrupts.





