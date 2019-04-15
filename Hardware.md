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

## Component list
1. [TE Connectivity CRG0805 Series SMD Fixed Resistors 1kΩ](https://uk.rs-online.com/web/p/surface-mount-fixed-resistors/2230427/)
2. [2kΩ 0805 Thick Film Surface Mount Fixed Resistor](https://uk.rs-online.com/web/p/surface-mount-fixed-resistors/9013686/)
3. [Molex 2.54mm 2 Way 1 Row Vertical Through Hole Male Pin Connector](https://uk.rs-online.com/web/p/pcb-pin-socket-strips/8967620/)