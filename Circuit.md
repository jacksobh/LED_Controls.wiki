<H2>How does it work</H2>

<H3>Circuit</H3>
To start this project I created my circuit first before adding features. In figure 1, one can see how I created my circuit. The Arduino Uno can only output around 450mA of current at 5V which isn't strong enough to power the LED strip which takes 12V and uses 2 amps of current. Therefore, I had to use an N-Channel MOSFET as a switch. I chose a MOSFET over a BJT due to a few reasons. A MOSFET is more efficient at passing current and the most important reason is the switching frequency is faster than that of a BJT. Switching frequency is important for Pulse Width Modulation. Even though the Arduino's PWM frequency is around 980 Hz which isn't that fast comparatively, but it could have important and I didn't want to chance it with a BJT. There is plenty of information on the internet on how to use a MOSFET so I will not discuss that aspect of my circuit. The 12V power is linked directly to the LED strip and then each color is connected the the MOSFET (switch) and then grounded, completing the circuit.

Next was to add a photoresistor to my circuit. This was done by using one photoresistor and one 1.5k Ohm resistor in parallel. To measure the ambient light I added a wire between the photoresistor and the resistor to make a voltage divider. When the light changes the photoresistor will either add resistance or decrease resistance, thus changing the voltage between both resistors. that voltage is then being sent to an analog input on the Arduino Uno for it to convert the voltage to usable values. 

As a side note, make sure both grounds are connected together. 


<H4>PCB</H4><br>
When I created the circuit on a breadboard, I had the problems of too many wires which made it hard to debug. My solution to this issue was to create a PCB with Eagle. In Figure 5 one can see my design. Unfortunately, my parts to solder on the PCB didn't arrive in time for me to use my PCB in the final video which you can see on this web page. 



![Circuit](https://cloud.githubusercontent.com/assets/17479385/14998950/5d026994-1154-11e6-845e-fca5b9719168.PNG)<br>
Figure 1 - Circuit Design

![MOSFET](https://cloud.githubusercontent.com/assets/17479385/15060111/c263d898-12f5-11e6-9561-0ae3519868ea.jpg)<br>
Figure 2 - N Channel MOSFET

![Photoresistor](https://cloud.githubusercontent.com/assets/17479385/15060107/c2630ab2-12f5-11e6-8a11-5ef8bb649b7f.jpg)<Br>
Figure 3 -Photoresistor

![LED STRIP](https://cloud.githubusercontent.com/assets/17479385/15060112/c26d5364-12f5-11e6-8ee4-cb9d201d7e3c.JPG)<br>
Figure 4 - LED Strip

![PCB](https://cloud.githubusercontent.com/assets/17479385/14998951/5d02b5a2-1154-11e6-83f7-ca01cbfde2d9.PNG)<br>
Figure 5 - PCB
THis is my home site for my Internet connected LED lights. 