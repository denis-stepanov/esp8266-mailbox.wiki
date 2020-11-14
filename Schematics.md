## Mailbox

Original desire was to include programming circuitry and a service port. This was done and tested on breadboard, but, in the end, I chose to mount all controllers on sockets and dropped extra circuits.

### Remote Module (Transmitter, Mailbox)

![Remote Module Schematic](https://github.com/denis-stepanov/esp8266-mailbox/blob/main/doc/images/schematic-remote.png)

[(click to enlarge)](https://raw.githubusercontent.com/denis-stepanov/esp8266-mailbox/main/doc/images/schematic-remote.png)

### Local Module (Receiver, House)

![Local Module Schematic](https://github.com/denis-stepanov/esp8266-mailbox/blob/main/doc/images/schematic-local.png)

[(click to enlarge)](https://raw.githubusercontent.com/denis-stepanov/esp8266-mailbox/main/doc/images/schematic-local.png)

## Programming

There are many ways of programming ESP-01 and HC-12 controllers, and, I am sure, this section will not teach you much. If you have got your own programming adapter for ESP01, it will surely do. I historically use Arduino Uno for such tasks, so the schematics are made for Arduino. Schematic for programming ESP-01 and ESP-01S is the same.

### ESP-01 / ESP-01S

![ESP-01 Programming Schematic](https://github.com/denis-stepanov/esp8266-mailbox/blob/main/doc/images/schematic-esp01-prog.png)

[(click to enlarge)](https://raw.githubusercontent.com/denis-stepanov/esp8266-mailbox/main/doc/images/schematic-esp01-prog.png)

### HC-12

HC-12 supports wide range of voltages, in mailbox schemas above it works with 3.3V; in programming schematic here it is connected to 5V, which is Arduino Uno's native voltage.

![HC-12 Programming Schematic](https://github.com/denis-stepanov/esp8266-mailbox/blob/main/doc/images/schematic-hc12-prog.png)

[(click to enlarge)](https://raw.githubusercontent.com/denis-stepanov/esp8266-mailbox/main/doc/images/schematic-hc12-prog.png)