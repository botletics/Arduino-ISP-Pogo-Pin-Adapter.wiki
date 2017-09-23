The ATmega chips have hardware serial whic his useful for debugging purposes. Because they have hardware serial TX/RX pins, you will need to decide whether you want to flash a bootloader to the chip or not. The advantage of the bootloader is that you can reprogram the chip via TX/RX with a USB-to-Serial board instead of writing code to the chip directly via SPI. This is useful if you want to program, test, program, test... However, it should be noted that the ATmega3328 Optiboot bootlader has a 1s delay after pressing the RESET button, and this may not be acceptable for your custom PCB. Either way, you can always change your mind!

#### Without External Clock

If your chip doesn't have an external clock, follow the instructions [here](https://www.arduino.cc/en/Tutorial/ArduinoToBreadboard) under the section "Minimal Circuit (Eliminating the External Clock)" in order to get Arduino support.

#### With Bootloader

- If you are using a 16MHz crystal, in the Arduino IDE go to Tools > Boards and select "Arduino Duemilanove" or "Arduino Nano", then select "ATmega168" or "ATmega328" in the "Processor" menu.
- If you are using a standalone ATmega, select "ATmega328 on a breadboard (8 MHz internal clock)"
- Click "Tools/Burn Bootloader" while pressing the pogo pins against the test points on the target PCB.
- Now that the bootloader is loaded onto the chip, you can safely store your pogo pin adapter in your drawer and pull out a USB-to-serial adapter like [this CP2104 board](https://www.adafruit.com/product/3309) which is much cheaper than the standard FTDI boards, and this one includes a micro USB! If you use this board, make sure to install the [Si Labs drivers](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers).
- To program the chip all you need to do is connect the programmer's RX to the chip's TX, and vice versa, connect VCC and GND, then connect the programmer's RTS pin (or DTR if you're using a standard FTDI programmer) to the chip's RESET pin via a 0.1uF capacitor (if the cap is polarized, the "+" should be on the programmer side, and "-" should be on the target chip's RESET pin).
- Open Arduino IDE and hit "Upload" and watch the dots fly across the bottom of the screen! Serial monitor should work too!

#### Without Bootloader

- If you are using a 16MHz crystal, in the Arduino IDE go to Tools > Boards and select "Arduino Duemilanove" or "Arduino Nano", then select "ATmega168" or "ATmega328" in the "Processor" menu.
- If you are using a standalone ATmega, select "ATmega328 on a breadboard (8 MHz internal clock)"
- Without the bootloader you can simply open your sketch, press the pogo pins against the target board's test points, and click "Upload". If you don't want to sit there and press the pogo pins against the test points, you can wait for it to almost finish compiling, then press the pogo pins when it's close to uploading. Just a tip for lazy people  :)  ... or you could just make a custom jig to hold the board for you!
- Note that if you had burned the bootloader prior to using this method to upload code, the bootloader will be erased.
- If you need serial debugging you can always program it in the code and use a USB-to-serial programmer connected to TX/RX to use the serial monitor.