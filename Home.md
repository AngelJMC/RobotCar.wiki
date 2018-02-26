Welcome to the RobotCar wiki!

The board used for motor control and sensor data acquisition is APM 2.5:

![APM 2.5](http://ardupilot.org/copter/_images/apm25.3.jpg)

## Motor control

### Motor driver L298N

The motor is powered by the L298N driver. The driver can control up to two DC motors, in our case we will only use one, and it will allow us to control both the speed and direction of motor rotation.
<p align="center">
<img src="https://github.com/AngelJMC/RobotCar/blob/master/doc/img/driver_L298N.jpg" height="500" >
</p>

#### L298N board connections

 <table style="width:100%">
  <tr>
    <th>L298N Board</th><th> APM 2.6</th><th> Arduino Mega</th><th> Battery </th><th> Motor </th>
  </tr>
  <tr>
    <td> ENA </td> <td> 3 (OUTPUT) </td> <td> 8 </td><td> - </td><td> - </td>
  </tr>
  <tr>
    <td> IN1</td> <td> 4 (OUTPUT) </td> <td> 7 </td> <td> - </td> <td> - </td>
  </tr>
  <tr>
    <td> IN2 </td><td> 5 (OUTPUT) </td><td> 6</td><td> - </td><td> - </td>
  </tr>
  <tr>
    <td> VMS </td><td> - </td><td> - </td> <td> 12V </td><td> </td>
  </tr>
  <tr>
    <td> GND</td><td> - </td><td> - </td> <td> GND </td><td> </td>
  </tr>
  <tr>
    <td> MOTOR A </td><td> - </td><td> - </td> <td> - </td><td> M+ </td>
  </tr>
  <tr>
    <td> MOTOR A</td><td> - </td><td> - </td> <td> - </td><td> M- </td>
  </tr>
</table> 

### Encoder

On one of the wheels I added a quadrature encoder for speed control. The encoder sensor is attached to the car's structure with a 3D part, and inside the wheel there is another part that acts as the encoder disk. 3D mode can be found [here](https://github.com/AngelJMC/RobotCar/tree/master/3D):

To download the **stl** files you can click on the following images
<p align="center">
<a href="https://github.com/AngelJMC/RobotCar/blob/master/3D/encoder_disk.stl">
<img src="https://raw.githubusercontent.com/AngelJMC/RobotCar/master/doc/img/encoder_disk.png" height="200">
</a>
<a href="https://github.com/AngelJMC/RobotCar/blob/master/3D/encoder_sensor_holder.stl">
<img src="https://raw.githubusercontent.com/AngelJMC/RobotCar/master/doc/img/encoder_sensor_holder.png" height="200">
</a>
</p>

The encoder is calibrated for operation from **4.5 V to 5.5 V**. The two outputs of the encoder are digital outputs that can be connected directly to digital input pins on most microcontrollers. Here, the two outputs are connected to digital inputs 2 and 3 (Arduino Mega), configured as external interrupts.
<p align="center">
<img src="https://cdn.sparkfun.com//assets/parts/2/6/6/5/09208-1.jpg" height="400" >
</p>
The encoder is used as an element of the vehicle odometry (position and speed) and also for the closed loop motor control.

#### Encoder board connections

 <table style="width:100%">
  <tr>
    <th>Encoder Board</th><th> APM 2.6</th><th> Arduino Mega</th>
  </tr>
  <tr>
    <td> OUTA </td> <td> 6 (OUTPUT) </td> <td> 3 </td>
  </tr>
  <tr>
    <td> OUTB</td> <td> 7 (OUTPUT) </td> <td> 2 </td>
  </tr>
  <tr>
    <td> Vcc </td><td> +5V </td><td>  +5V </td>
  </tr>
  <tr>
    <td> GND </td><td> GND </td><td> GND </td> 
  </tr>
</table> 

## Servo 

The original servo has been replaced by a [MG90S](https://engineering.tamu.edu/media/4247823/ds-servo-mg90s.pdf) servo to control the vehicle direction. A 3D part has been printed to attach the new servo to the vehicle housing.

<p align="center">
<a href="https://github.com/AngelJMC/RobotCar/blob/master/3D/servo_holder.stl">
<img src="https://github.com/AngelJMC/RobotCar/blob/master/doc/img/servo_holder.png" height="200">
</a>
</p>

#### Servo connections

 <table style="width:100%">
  <tr>
    <th> Servo </th><th> APM 2.6</th><th> Arduino Mega</th>
  </tr>
  <tr>
    <td> Signal </td> <td> 2 (OUTPUT) </td> <td> 11 </td>
  </tr>
  <tr>
    <td> Vcc </td><td> +5V </td><td>  +5V </td>
  </tr>
  <tr>
    <td> GND </td><td> GND </td><td> GND </td> 
  </tr>
</table> 


