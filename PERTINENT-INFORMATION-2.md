# LINE FOLLOWING ROBOT FOR DELIVERY
![](https://www.electronicshub.org/wp-content/uploads/2015/10/Line-Follower-Robot-using-Microcontroller-Image-1.jpg)

[Video ](https://m.youtube.com/watch?v=A2HGB-0eAzI&feature=youtu.be)
### REASON
The sensor based black line follower robots are one of the most basic robots used to follow black line on white background or vice versa. These robots may be used to in various industrial and domestic applications such as to carry goods, floor cleaning, delivery services and transportation.

### PRINCIPLE
The line fallowing robot is one of the self operating robots that detects and fallows a line drawn on the area. Here we are using two sensors for path detection purpose. That is proximity sensor and IR sensor used for obstacle detection. These sensors mounted at front end of the robot. The microcontroller is an intelligent device the whole circuit is controlled by the microcontroller.

### COMPONENTS
|SL.no|Name of the Component|Type|Picture|
|-----|-----------------|----|------|
|1.|8051Microcontroller| Electronic|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSc3KLwb8TPoP-ayHqPdcCplcRbVCEBHO1fgw&usqp=CAU)|
|2.|Developer Board|Electronic|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQTEeFsL_bYTlIDded1Ex1pytQ1qrJDtmoM4g&usqp=CAU)|
|3.|10k ohm resistor|Electronic|![](https://protosupplies.com/wp-content/uploads/2017/11/Resistor-10K-Ohm-5.jpg)|
|4.|10u capacitor|Electronic|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTV7_SFm8IMfKYmG0Udu8hYECqMrCIM1pBb9A&usqp=CAU)|
|5.|11.0592MHz Crystal|Electronic|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQRDgA36SwascFD22lINk_F2ivFgqiRGHo5OQ&usqp=CAU)|
|6.|33pF Capacitor ×2|Electronic|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSnFBH3oCOzTJlQSq0FF_7pkF_le0s7a-f6-w&usqp=CAU)|
|7.|Push button |Mechanical|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSv2xbYlFD2irvyKx_bZZ5LQdvJD9NutVOGGQ&usqp=CAU)|
|8.|Motor driver |Mechanical|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ8I3ifUHGbR-bWk9aS0GKQSEVi0Fgap1_yDw&usqp=CAU)|
|9.| Chassis and wheel|Mechanical|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR9q_Twl4PtByaNJIsOl7TwpwW4CwtYhraRLg&usqp=CAU)|
|10.| IR sensors ×2|electronic|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQlVrxo7gQqpaeyLfCEcPM_U8y-Vuqpfjb6Pw&usqp=CAU)|

![](https://www.electronicshub.org/wp-content/uploads/2015/10/Line-Follower-Robot-using-Microcontroller-Circuit-Diagram.jpg)
### DESIGNING
The circuit consists of 8051 microcontroller, IR Sensors, L298N Motor Driver Module, Robot Chassis with 4 wheels and 4 motors, battery holder. 8051 microcontroller is the main component of the project. The DC motors of the robot are connected to the controller using a motor driver IC. It can drive motors up to 36v and can provide a drive current of 3A.

### DESIGN OF SENSORS
The IR sensor circuit consists of mainly IR transmitter and IR receiver. To protect it, a 150Ω resistor is placed in series with its operating voltage around 1.4V. Since this is an analog output, we can convert it to a digital HIGH and LOW with the help of a simple IC like LM358 IC.
![](https://www.electronicshub.org/wp-content/uploads/2017/06/IR-Sensor-Module-Circuit-Diagram.jpg)

### WORKING OF IR SENSORS
The IR receiver has maximum resistance when no IR rays are received and voltage from VCC flows through the resistor. At the output pin, voltage is approximately 5V. As the intensity IR rays received by the receiver increases, resistance value decreases and reverse break down occurs. When IR transmitter is on the black surface these rays were absorbed by the surface and when it is on white surface they were reflected
![](https://www.electronicshub.org/wp-content/uploads/2015/10/Line-Follower-Robot-using-Microcontroller-Image-2.jpg)
### VEHICLE CIRCUIT WORKING
1. Initially draw the path on a light colored surface with black color tape
1. Place the robot on the floor
1. Now power on the circuit
1. Robot moves in the specified path
1. When it moves out of path, sensors check it and automatically adjust the robot.
![](https://www.electronicshub.org/wp-content/uploads/2015/10/Line-Follower-Robot-using-Microcontroller-Image-3.jpg)

### APPLICATIONS
1.This can be used in driver less car system with some added features like obstacle detection.
2.This can also be used in industrial and defense applications.

### LIMITATIONS
1.Line follower robot requires 2-3 inches broad line.
2.It may not move properly if the black line drawn is of low intensity.
3.The IR sensors may sometimes absorb IR rays from surroundings also. As a result, robots may move in improper way.

### REFERENCE
* ElectronicsHUB[Link of website](https://www.electronicshub.org/line-follower-robot-using-microcontroller/)