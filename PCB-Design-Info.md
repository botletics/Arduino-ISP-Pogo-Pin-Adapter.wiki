This section provides details on how to design your PCB for use with this pogo pin adapter.

### PCB Test Points
In order to use this pogo pin adapter you need to design your PCB with six test points, arranged in a 2x3 array with 2.54mm (0.1") spacing as shown below:

[[https://github.com/botletics/Arduino-ICSP-Pogo-Pin-Adapter/blob/master/Media/ICSP%20Config%20Front.JPG]]

NOTE: If the test points are on the backside of the PCB, you need to make sure that the test points still have this physical arrangement **as viewed from the bottom of the PCB**. This is extremely important, because if you simply use the EAGLE mirror tool it will show you the bottom layer in blue as viewed from the front! Basically, you need to swap the two rows of 3 test points after you mirror them:

[[https://github.com/botletics/Arduino-ICSP-Pogo-Pin-Adapter/blob/master/Media/ICSP%20Config%20Bottom.JPG]]

UPDATE (10/26/17): The new EAGLE 8.4 version fixes this issue with the board flip feature!

If you are using EAGLE you can find pre-made test points libraries from the [Sparkfun EAGLE libraries](https://github.com/sparkfun/SparkFun-Eagle-Libraries) under "SparkFun-Connectors.lbr" named "TEST-POINT".

### Chip Connections
The physical SPI (MISO/MOSI/SCK) pins vary from chip to chip, but regardless of which chip you have you will need the following direct connections to the test points on your custom PCB:
- MOSI -> MOSI test point on the PCB
- MISO -> MISO test point
- SCK -> SCK test point
- RESET -> RESET test point and pulled up to VCC via 10k resistor.
- VCC and GND of course. Pogo pin adapter uses 5V from Arduino.

It should be noted that the RESET pin should be pulled up to VCC via a 10k resistor. This is because these chips have an active LOW logic (pulsing RESET to GND resets the chip), so the pull-up resistor keeps it in the HIGH logic state (normal operation, not resetting). For more info about pull-up resistors, see this [great explanation](https://learn.sparkfun.com/tutorials/pull-up-resistors) by Sparkfun.

Below are images of the chip pinouts based on package type, taken directly from Atmel's datasheets. The main thing to note here is which pins belong to SPI:

[ATtiny25/45/85 Pinout (PDIP)](https://github.com/botletics/Arduino-ICSP-Pogo-Pin-Adapter/blob/master/Media/ATtiny25-45-85_Pinout_PDIP.JPG)

[ATtiny25/45/85 Pinout (QFN)](https://github.com/botletics/Arduino-ICSP-Pogo-Pin-Adapter/blob/master/Media/ATtiny25-45-85_Pinout_QFN.JPG)

[ATtiny24/44/84 Pinout (PDIP)](https://github.com/botletics/Arduino-ICSP-Pogo-Pin-Adapter/blob/master/Media/ATtiny24-44-84_Pinout_PDIP.JPG)

[ATtiny24/44/84 Pinout (QFN)](https://github.com/botletics/Arduino-ICSP-Pogo-Pin-Adapter/blob/master/Media/ATtiny24-44-84_Pinout_QFN.JPG)

[ATtiny2313/4313 Pinout (PDIP)](https://github.com/botletics/Arduino-ICSP-Pogo-Pin-Adapter/blob/master/Media/ATtiny2313-4313_Pinout_PDIP.JPG)

[ATtiny2313/4313 Pinout (VQFN)](https://github.com/botletics/Arduino-ICSP-Pogo-Pin-Adapter/blob/master/Media/ATtiny2313-4313_Pinout_VQFN.JPG)

[ATmega44/88/168/328 Pinout (PDIP)](https://github.com/botletics/Arduino-ICSP-Pogo-Pin-Adapter/blob/master/Media/ATmega168-328_Pinout_PDIP.JPG)

[ATmega44/88/168/328 Pinout (32TQFP)](https://github.com/botletics/Arduino-ICSP-Pogo-Pin-Adapter/blob/master/Media/ATmega168-328_Pinout_32TQFP.JPG)

[ATmega44/88/168/328 Pinout (28/32MLF)](https://github.com/botletics/Arduino-ICSP-Pogo-Pin-Adapter/blob/master/Media/ATmega168-328_Pinout_28-32MLF.JPG)

[ATmega640/1280/2560 Pinout (TQFP)](https://github.com/botletics/Arduino-ICSP-Pogo-Pin-Adapter/blob/master/Media/ATmega640-1280-2560_Pinout_TQFP.JPG)

### Tips, Tricks, and Precautions!
Here are some things to watch out for:
- If the PCB has a battery connected to it, please **remove the battery** before attempting to program the board! You definitely don't want conflicting voltages between the battery and the programming voltage.
- The pogo pin adapter board uses 5V from the Arduino to program the target chip, but the normal VCC of the target chip can be a different voltage, like 3.3V, 2.8V, etc. However, this means that you should connect the **immediate** VCC of the target chip directly to the test point. What I mean by that is that the test point VCC should be electrically connected to the microcontroller's VCC pin, not first through a regulator, etc.
- Take the power consumption of the rest of the board into consideration. For example, is the same 5V to your microcontroller (MCU) chip connected to a power-hogging cellular module, many LED's, LCD display, DC motor, etc? This could potentially cause issues when you are trying to upload code to it, because that same programming power line might be trying to draw more current than the programmer can provide if, for example, the LCD display turns on or a motor starts spinning right when you power it. This is especially important if you had previously uploaded code to the MCU and now decide to upload code via the pogo pin adapter.
- Test point placement. I generally place the test points on the backside of PCB's since this is the side that usually is nice and open. However, if you do so, remember to orient the test points properly as described above! Choosing to place the test points on the top layer might be beneficial for easy accessibility. For example, the board could be laying flat on the table while you press the pogo pins down onto it, or it could be fixed in place via mounting holes while you program.
- Utilizing the SPI pins for things other than programming alone. Yes, you can use these pins for other things! The main consideration here is that you should make sure that the pin doesn't draw more current than it should. For example, if you put an LED on the SCK pin (actually the Arduino Uno does this exactly on pin 13), make sure that you put a current-limiting resistor in series with the LED. Another thing to look out for is that you don't interfere with the SPI data lines while they are in use. For example, during programming or during communication with another chip/module on the board if it's also connected via SPI. However, for most people this shouldn't be much of an issue.