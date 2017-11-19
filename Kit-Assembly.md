If you bought the already-assembled adapter you can skip to the next section! If you bought the kit, keep reading!
- In the kit should be a PCB that is actually two separate PCB's. If not already separated, snap them apart and trim/file the connecting link
if needed.

[[https://github.com/botletics/Arduino-ISP-Pogo-Pin-Adapter/blob/master/Media/Pogo%20Pin%20Adapter%20Front.png]]

- Place both PCB's on a table with the text facing up.

[[https://github.com/botletics/Arduino-ISP-Pogo-Pin-Adapter/blob/master/Media/Adapter_PCBs_1.jpg]]
- Attach the two standoffs underneath the smaller PCB using two of the screws in the kit.

[[https://github.com/botletics/Arduino-ISP-Pogo-Pin-Adapter/blob/master/Media/Assembled%20Small%20Board.jpg]]

- Screw the larger board to the standoffs with the remaining two screws.

[[https://github.com/botletics/Arduino-ISP-Pogo-Pin-Adapter/blob/master/Media/Assembled%20Standoffs.jpg]]

- It's time to solder the pogo pins in place! First place a piece of tape on the bottom of the larger board. This is to keep the pogo pins at the same level.

[[https://github.com/botletics/Arduino-ISP-Pogo-Pin-Adapter/blob/master/Media/Tape%20on%20Bottom.jpg]]

- Now place the six pogo pins (facing up) through the holes on the small PCB and down through the holes on the bottom PCB until they rest on the tape.

[[https://github.com/botletics/Arduino-ISP-Pogo-Pin-Adapter/blob/master/Media/Pogo%20Pin%20Alignment%201.jpg]]

- Keep the assembly on a flat surface and first solder the pogo pins to the **upper** PCB so that the pins don't move in place. Note that the screws and the board can get pretty hot when soldering, so make sure you take all necessary precautions!

[[https://github.com/botletics/Arduino-ISP-Pogo-Pin-Adapter/blob/master/Media/Top%20Soldered.jpg]]

- Now remove the piece of tape from the bottom PCB and solder them to the large board.

[[https://github.com/botletics/Arduino-ISP-Pogo-Pin-Adapter/blob/master/Media/Both%20Sides%20Soldered.jpg]]

- To finish the assembly, solder the 2x3 female header block from the bottom of the larger board.

[[https://github.com/botletics/Arduino-ISP-Pogo-Pin-Adapter/blob/master/Media/Header%20Placement.jpg]]

[[https://github.com/botletics/Arduino-ISP-Pogo-Pin-Adapter/blob/master/Media/Complete%20Unit%201.jpg]]

This part plugs into the Arduino ISP header. Alternatively, you can solder a [2x3 header](https://www.sparkfun.com/products/10877) to the **bottom** of the larger PCB with the little notch in the connector facing in toward the board and use a [2x3 ribbon cable](https://www.amazon.com/Connector-Cable-SODIAL-2-54mm-12-inch/dp/B01GNVN48O/ref=sr_1_8?ie=UTF8&qid=1506182997&sr=8-8&keywords=2x3+idc+ribbon+cable) as an extension, making sure to plug the cable into the Arduino ISP header facing away from the Arduino. You can also simply use male-to-female [Dupont wires](https://www.amazon.com/Haitronic-Multicolored-Breadboard-Arduino-raspberry/dp/B01LZF1ZSZ/ref=sr_1_3?ie=UTF8&qid=1506189503&sr=8-3&keywords=dupont+wires+m+to+f) with the default configuration, making sure you connect the pins appropriately. 

- Plug the 2x3 header into an Arduino Uno's ICSP header

[[https://github.com/botletics/Arduino-ISP-Pogo-Pin-Adapter/blob/master/Media/Adapter%20on%20Arduino%20Uno.jpg]]

- Solder a male-to-male jumper wire to the pin labeled "RST/D10" or use a male-to-female jumper wire with a male header on the adapter board instead