# Hardware
The project will use ultrasonic sensors HC-SR04. 
![](https://upload-images.jianshu.io/upload_images/137307-3a509504d5c90bc6.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/800/format/webp)  
Trig pin is used to receive control signals from the Raspberry Pi.  
Echo pin is used to send the ranging result to the Raspberry Pi.  
(Echo returns the 5v signal, and the Raspberry Pi's GPIO receives more than 3.3v and may be burned. So a voltage divider circuit is required.)
***
The following schematic is designed:  
![](https://github.com/GuangyaoLI/DJmixer/blob/master/hardware/schematic.png)  
J1, J2, J3 and J4 are four ultrasonic sensors HC-SR04. J5~J9 is used to connect the Raspberry Pi. Resistors are used to construct the voltage divider circuit.

![](https://github.com/GuangyaoLI/DJmixer/blob/master/hardware/gpio.png)

