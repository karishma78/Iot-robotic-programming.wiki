Welcome to the ICP-2 wiki!
This wiki is about the task of heartbeat monitoring with pulse sensor and arduino and we upload the results to the thingspeak and we will monitor these on thingspeak base,.

the components required for this task:
* Arduino
* Pulse sensor
* LCD
* Wifi module
* LEDs
* push buttons
* connecting wires
* bread board
* resistors

process:

first we will connect LCD with arduino and we will check the display of the LCD, later connect the pulse sensor to the arduino and write the appropriate code, now check whether the BPM is displayed on the LCD or not, these are the primary things that we have to check in this task.later, we have to connect the wifi module to the arduino,for this we have to install esp8266 and thingspeak libraries in the arduino IDE, the connection to the wifi module can be ckecked in the serial monitor, when we give "AT" command in the serial monitor,we should get "OK" as response, that is how we know that wifi is connected to the wifi module and we can connect the data that displayed on the LCD is sent to the thingspeak,
the next step is setting up thingspeak, we can create a account in Thingspeak and you can fill the required details over there and it will generate a key to you,we have to connect our code to thingspeak with this key,we can set the graph type and can view how the pulses change in the thingspeak,we can also a set up a app called thingview with thingspeak key, we can also view the data in this app through our mobile device, this is the main set up of the entire task.

now, for emergency purposes in real time situations, we can add leds at particular BPM,so in this task we gave the connections as,if BPM decreases below 100,it should light blue and if BPM raises above 170,red led should on,this is how its done and to ON and OFF and RESET the lCD we can add three push buttons to each of the function, this is the entire heartbeat monitoring task.

![](https://github.com/karishma78/ICP-2/blob/master/icp%202/documentation/WhatsApp%20Image%202020-02-05%20at%205.51.25%20PM.jpeg)
![](https://github.com/karishma78/ICP-2/blob/master/icp%202/documentation/WhatsApp%20Image%202020-02-05%20at%205.51.24%20PM.jpeg)
https://github.com/karishma78/ICP-2/blob/master/icp%202/documentation/WhatsApp%20Image%202020-02-04%20at%2010.37.57%20PM.jpeg

Team members: Github Links

* Karishma yallanki https://github.com/karishma78/Iot-robotic-programming
* Rajashekar Vemula https://github.com/vemula1802/IOT-Robotic-Programming
* Keesari Shravyala https://github.com/Shravyala/IOT-Robotic-Programming
* sarath krishna https://github.com/sm3mb/IOT-ICP-1

youtube link:https://youtu.be/siWOrpzQcX4