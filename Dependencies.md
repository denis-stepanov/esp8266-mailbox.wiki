# Getting Started

Follow this sequence:

1. Install the dependencies
2. Prepare setup to program ESP-01 and HC-12
3. Program two HC-12 modules with "rfconf" sketch
4. Program ESP-01S (remote module) with "no-wifi" sketch
5. Program ESP-01S (remote module) with "mailbox" sketch
6. Upload icon file to ESP-01 (local module)
7. Program ESP-01 (local module) with "mailbox" sketch
8. Power up and register the mailbox
9. Setup Google Assistant Relay

## 1. Install the Dependencies

The "mailbox" sketch is a pretty complicated program, so several dependencies are needed:

<table>
<tr>
<th>Library</th>
<th>Last Version Tested</th>
<th>Remark</th>
</tr>
<tr>
<td><a href="https://www.arduino.cc/en/software">Arduino IDE</a></td>
<td>1.8.13</td>
<td></td>
</tr>
<tr>
<td><a href="https://github.com/esp8266/Arduino">ESP8266 Core for Arduino</a></td>
<td>2.7.4</td>
<td>Install via Arduino Boards Manager</td>
</tr>
<tr>
<td><a href="https://github.com/earlephilhower/arduino-esp8266littlefs-plugin">ESP8266 LittleFS plugin</a></td>
<td>2.6.0</td>
<td>Only if you need a web site icon</td>
</tr>
<tr>
<td><a href="https://github.com/denis-stepanov/esp-ds-system">ESP-DS-System</a></td>
<td>1.0.0</td>
<td>Included with the sketch; no need to install separately</td>
</tr>
<tr>
<td><a href="https://github.com/tzapu/WiFiManager">WiFiManager</a></td>
<td>0.15.0</td>
<td>Install via Arduino Library Manager</td>
</tr>
<tr>
<td><a href="https://github.com/jandelgado/jled">JLED</a></td>
<td>4.5.2</td>
<td>Install via Arduino Library Manager</td>
</tr>
<tr>
<td><a href="https://github.com/bxparks/AceButton">AceButton</a></td>
<td>1.6.1</td>
<td>Install via Arduino Library Manager</td>
</tr>
<tr>
<td><a href="https://github.com/ivanseidel/LinkedList">LinkedList</a></td>
<td>1.2.3</td>
<td>Install via Arduino Library Manager</td>
</tr>
<tr>
<td><a href="https://github.com/YiannisBourkelis/Uptime-Library">Uptime-Library</a></td>
<td>1.0.0</td>
<td>Install via Arduino Library Manager</td>
</tr>
<tr>
<td><a href="https://github.com/bblanchon/ArduinoJson">ArduinoJson</a></td>
<td>5.13.5</td>
<td>v6 will not work. Only if you need Telegram interface. Install via Arduino Library Manager</td>
</tr>
<tr>
<td><a href="https://github.com/witnessmenow/Universal-Arduino-Telegram-Bot">UniversalTelegramBot</a></td>
<td>1.1.0</td>
<td>Only if you need Telegram interface. Install via Arduino Library Manager</td>
</tr>
</table>

For Google Assistant support no specific Arduino library is needed, but you will need to install a separate relay in your network.

2. Prepare Setup to Program ESP-01 and HC-12

See [Schematics](Schematics#programming) for sample connections using Arduino Uno.

