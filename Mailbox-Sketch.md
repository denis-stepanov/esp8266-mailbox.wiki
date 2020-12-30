## Dual Sketch

You would probably notice that the mailbox sketch has unusual design, where [mailbox.ino](https://github.com/denis-stepanov/esp8266-mailbox/blob/main/mailbox/mailbox.ino) contains just:

```
#include "local.ino.h"        // Local module
#include "remote.ino.h"       // Remote module
```

[local.ino.h](https://github.com/denis-stepanov/esp8266-mailbox/blob/main/mailbox/local.ino.h) and [remote.ino.h](https://github.com/denis-stepanov/esp8266-mailbox/blob/main/mailbox/remote.ino.h) are the actual sketches for the receiver and transmitter correspondingly. The selection of which one is active is made in [MySystem.h](https://github.com/denis-stepanov/esp8266-mailbox/blob/main/mailbox/MySystem.h) with the help of `DS_MAILBOX_REMOTE` define. The reason for this is that both sketches have significant piece of code to share:

1. ESP-DS-System library ([System.h](https://github.com/denis-stepanov/esp8266-mailbox/blob/main/mailbox/System.h) and [System.cpp](https://github.com/denis-stepanov/esp8266-mailbox/blob/main/mailbox/System.cpp));
2. communication protocol ([MailBoxMessage.h](https://github.com/denis-stepanov/esp8266-mailbox/blob/main/mailbox/MailBoxMessage.h) and [MailBoxMessage.cpp](https://github.com/denis-stepanov/esp8266-mailbox/blob/main/mailbox/MailBoxMessage.cpp));
3. common mailbox definition ([MailBox.h](https://github.com/denis-stepanov/esp8266-mailbox/blob/main/mailbox/MailBox.h) and [MailBox.cpp](https://github.com/denis-stepanov/esp8266-mailbox/blob/main/mailbox/MailBox.cpp));
4. some common definitions for transmitter and receiver ([Transceiver.h](https://github.com/denis-stepanov/esp8266-mailbox/blob/main/mailbox/Transceiver.h) and [Transceiver.cpp](https://github.com/denis-stepanov/esp8266-mailbox/blob/main/mailbox/Transceiver.cpp)).

Having these files as copies in two sketches would be impractical for updates and version control. A standard Arduino IDE answer to this is to make your own library and place it out of the sketch. Here, however, it would have little sense to make a library, because the code is application-specific. While developing on Linux, I put the shared code in a separate folder and used symbolic links to let the two sketches know where the code is. However, on Windows symlinks are not supported, so the design would have had to be adapted for publishing. Combining two sketches into one looked like the only viable option.

## File Inventory

![Class Diagram](https://github.com/denis-stepanov/esp8266-mailbox/blob/main/doc/images/class-diagram.png)

Most of the files are present in pairs `.h` / `.cpp`, where `.h` contains class declaration, and `.cpp` contains implementation. Sometimes there is only `.h` or only `.cpp`.

### Shared Files

* `System` — [ESP-DS-System](https://github.com/denis-stepanov/esp-ds-system) library (not sketch-specific);
* `MySystem` — sketch-specific settings; selection of local / remote module to build. See details in [Getting Started](Getting-Started#5-program-esp-01s-remote-module-with-mailbox-sketch);
* `MailBoxMessage` — [communication protocol](Communication-Protocol) definition;
* `Transceiver` — base class for `Transmitter` and `Receiver`;
* `MailBox` — base class for `PhysicalMailBox` and `VirtualMailBox`;
* `mailbox.ino` — sketch entry point.

### Remote Module (Transmitter, Mailbox)

* `Transmitter` — [[HC-12|HC-12]] transmission interface, in particular procedures for data sending and sleep mode handling;
* `PhysicalMailBox` — physical interface to mailbox door sensor. Also includes [[battery management|Battery]];
* `remote.ino` — main loop. Also takes care of deep sleep for [[ESP8266|ESP-01]] controller.

### Local Module (Receiver, House)

* `Receiver` — HC-12 receiver interface. Also includes [[transmission emulation mode|Emulation-Mode]];
* `VirtualMailBox` — virtual representation of the physical mailbox on receiver side;
* `MailBoxManager` — support for multiple mailboxes on receiver side;
* `web` — [[web site interface|Operation#web-interface]]. This is not a class per se, but a collection of functions to support web server;
* `Telegram` — [[Telegram interface|Telegram]];
* `GoogleAssistant` — [[Google Home interface||Google-Home]];
* `local.ino` — main loop.