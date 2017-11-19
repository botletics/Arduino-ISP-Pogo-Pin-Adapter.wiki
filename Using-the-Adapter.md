These instructions assume that you are using the Arduino IDE and that you are already comfortable with the coding/upload process. If not, there are many tutorials available online!
- Install the latest version of the [Arduino IDE](http://arduino.cc/en/main/software)
- Go to File > Examples > ArduinoISP and load the example sketch "ArduinoISP". The purpose of this sketch is to make the Arduino function as a programmer.
- Make sure nothing is connected to your Arduino yet! You can have the cable attached to the ISP header but don't press the pogo pins onto anything.
- Upload the ArduinoISP sketch to your Arduino by choosing the appropriate board and COM port.
- Place the 10uF capacitor between the RESET and GND pins on the Arduino. The white stripe (negative side) should go to GND.
- Plug the pogo pin adapter into the Arduino ISP header (making sure you do it in the right direction!), or use the ribbon cable extension if you chose that route.

[[https://github.com/botletics/Arduino-ISP-Pogo-Pin-Adapter/blob/master/Media/Adapter%20on%20Arduino%20Uno.jpg]]

- Connect the standalone pin labeled "RST/D10" to digital pin 10 on the Arduino.

[[]]

- Now you are ready to program your custom PCB and Atmel chip! To program the target PCB you will need to align the test points on the target PCB with the pogo pins. You can do this by either placing the target PCB directly onto the pogo pins in the correct orientation, or lifting the Arduino with the pogo pin adapter and pressing it against the target PCB. If you do it this way it might be easier to use the jumper wires so you only have to lift the adapter part and not the entire Arduino.

[[https://github.com/botletics/Arduino-ISP-Pogo-Pin-Adapter/blob/master/Media/Using%20the%20Adapter%201.jpg]]

- Keep the pogo pins firmly pressed against the test points during programming, and follow the instructions in the next page for more details about programming!