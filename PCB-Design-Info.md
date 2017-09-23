This section provides details on how to design your PCB for use with this pogo pin adapter.

### PCB Test Points
In order to use this pogo pin adapter you need to design your PCB with six test points, arranged in a 2x3 array with 2.54mm (0.1") spacing as shown below:

[[https://github.com/botletics/Arduino-ICSP-Pogo-Pin-Adapter/blob/master/Media/ICSP%20Config%20Front.JPG]]

NOTE: If the test points are on the backside of the PCB, you need to make sure that the test points still have this physical arrangement **as viewed from the bottom of the PCB**. This is extremely important, because if you simply use the EAGLE mirror tool it will show you the bottom layer in blue as viewed from the front! Basically, you need to swap the two rows of 3 test points after you mirror them:

[[https://github.com/botletics/Arduino-ICSP-Pogo-Pin-Adapter/blob/master/Media/ICSP%20Config%20Bottom.JPG]]

If you are using EAGLE you can find pre-made test points libraries from the [Sparkfun EAGLE libraries](https://github.com/sparkfun/SparkFun-Eagle-Libraries) under "SparkFun-Connectors.lbr" named "TEST-POINT".

### Chip Connections
The SPI (MISO/MOSI/SCK) pins vary from chip to chip, but regardless of which chip have listed below, you will need the following connections to the test points on your custom PCB:
- MOSI -> MOSI test point on the PCB
- MISO -> MISO test point
- SCK -> SCK test point
- RESET -> RESET test point, connected to Arduino pin 10 (labeled "RST" on the adapter PCB)
- VCC and GND of course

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