This section provides details on how to design your PCB for use with this pogo pin adapter.
- In order to use this pogo pin adapter you need to design your PCB with six test points, arranged in a 2x3 array with 2.54mm (0.1") spacing as shown below:

[[https://github.com/botletics/Arduino-ICSP-Pogo-Pin-Adapter/blob/master/Media/ICSP%20Config%20Front.JPG]]

- The SPI (MISO/MOSI/SCK/RESET) connections go to your Atmel MCU, depending on which chip you're using. Below is a list of the connections you need to make for the various chip types:



- NOTE: If the test points are on the backside of the PCB, you need to make sure that the test points still have this physical arrangement **as viewed from the bottom of the PCB**. This is extremely important, because if you simply use the EAGLE mirror tool it will show you the bottom layer in blue as viewed from the front! Basically, you need to swap the two rows of 3 test points after you mirror them:

[[https://github.com/botletics/Arduino-ICSP-Pogo-Pin-Adapter/blob/master/Media/ICSP%20Config%20Bottom.JPG]]

- If you are using EAGLE you can find pre-made test points libraries from the [Sparkfun EAGLE libraries](https://github.com/sparkfun/SparkFun-Eagle-Libraries) under "SparkFun-Connectors.lbr" named "TEST-POINT".