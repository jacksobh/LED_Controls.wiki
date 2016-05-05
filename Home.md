<H1>INTERNET CONTROLLED LED LIGHTS</H1>

***


For my project for my ECE 387 class I created my own Arduino Weather Station that provides data to a web server made on the Arduino Uno itself. The first thing I did to create this was to build a web server so I can view the data anywhere in my house. To attach my arduino to my router- so I could access data wirelessly- I used an Ethernet shield for my arduino. The ethernet shield is then connected to the back of the router, which sends the data via LAN.

The next challenge was adding the sensors to make a weather station. Adding the sensors were relatively simple due to using the DHT22 sensor and an ordinary photoresistor. Adding the DHT22 sensor was easy, the sensor has four pins but it only uses three of them. The pins are VCC, Data, and GND. To use the photoresistor one has to use a voltage divider to receive an analog input for the arduino to use.








THis is my home site for my Internet connected LED lights. 

Features...
- LED
- Internet connected
- Change colors
- Dimmable lights
- Change lighting output with ambient light.

What is used...
-Arduino
- ethernet shield
- N-Channel MOSFETS
- Created Circuit Board
- LED Light Strip
- Light Sensor
- Resistors
- 12V power supply

![Circuit](https://cloud.githubusercontent.com/assets/17479385/14998950/5d026994-1154-11e6-845e-fca5b9719168.PNG)
![PCB](https://cloud.githubusercontent.com/assets/17479385/14998951/5d02b5a2-1154-11e6-83f7-ca01cbfde2d9.PNG)

Total Prices
Arduino - $35.00
Ethernet Shield - $30.00
LED Strip - $19.99
MOSFET - $9.99 x10
Circuit Board - $35.81 x3 from OSH Park
Items for one project = $34.94
Total = $130.79 

![Video](<iframe width="560" height="315" src="https://www.youtube.com/embed/Wz1mOuHQsPc" frameborder="0" allowfullscreen></iframe>## )
