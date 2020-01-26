Welcome to the Iot-robotic-programming wiki!

This wiki contains description of traffic light system using Arduino Uno.
components:
* Arduino Uno
* LED s
* Resistors
* Connecting wires
* Bread Board
* USB cable
* PC

connections:
we should give the connections as shown in the following circuit diagram,![](https://github.com/karishma78/Iot-robotic-programming/blob/master/icp1/Documentation/circuit%20diagram.JPG)


The three LED s represent traffic lights, the positive terminals of LED s are connected to the I/O pins of the arduino through resistors as LEDs can't bear the voltage of arduino, then negative terminals of the LED s are connected to ground.
arduino board should be connected to PC through a USB, to run the code we should wrote the appropriate code in the arduino IDE and in the IDE page we should set the port,so that the code from certain device can be uploaded to the arduino board.
  now,as shown in the following images,we should compile and upload the code to the arduino board,and we can see the result gradually.

as for the code,in the void setup we should assign input and output ports of the arduino to the LED s and in the void loop part we should write the functionality of the ports, in first case green LED is kept at high and remaining LEDs are kept at low so that green LED blinks after certain delay same case is repeted for the other two LED s and finally the loop continues as to replicate a traffic system.

 Team members:                              Github Links
* Karishma yallanki                          https://github.com/karishma78/Iot-robotic-programming  
* Rajashekar Vemula                          https://github.com/vemula1802/IOT-Robotic-Programming
* Keesari Shravyala                          https://github.com/Shravyala/IOT-Robotic-Programming
* sarath krishna                             https://github.com/sm3mb/IOT-ICP-1

youtube link: https://youtu.be/-hFunvpWWqg






