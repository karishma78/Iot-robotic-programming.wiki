In this lab we are going to do Weather station of Home using IOT.

**INTRODUCTION:**

Smart home is controlling and monitoring every thing in home automatically with IOT tools and recording Home weather conditions with it.
with this IOT system,we are able to measure all the weather conditions and also this system will alarm us when there are certain fatal situations.
in this lab we are going to record all the data into thingspeak and we will transfer that data into adafruit dashboard for better visualization.

**COMPONENTS REQUIRED:**

* Bread Board
* Arduino
* connecting wires
* LCD
* Bluetooth Module
* Temperature sensor
* Humidity Sensor
* Dust sensor
* Barometer sensor
* Wifi module
* LEDs
* Thingspeak Account
* Adafruit IO account

**IMLEMENTATION:**

First we have to write the sketch for every sensor operation and we should set the limits and when the results cross those limits we have given led blinking operation to notify the user.after writing this sketch, connect the sensor connections as shown in the following images and run the code.we should observe the reading from every sensor and should check if the leds are working when the sensor limits are crossed.
after making sure that the values are correct,include thingspeak access in the code,to send the values to thingspeak we need wifi connection.after making sure everything is good,give the api key of thingspeak in arduino sketch,now when the sensor readings are done, the data will be uploaded to 






