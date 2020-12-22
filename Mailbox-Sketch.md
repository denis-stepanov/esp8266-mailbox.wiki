### Dual Sketch

You would probably notice that the mailbox sketch has unusual design, where `mailbox.ino` contains just:

```
#include "local.ino.h"        // Local module
#include "remote.ino.h"       // Remote module
```

`local.ino.h` and `remote.ino.h` are the actual sketches for the receiver and transmitter correspondingly. The selection of which one is active is made in `MySystem.h` with the help of `DS_MAILBOX_REMOTE` define. The reason for this is that both sketches have significant piece of code to share:

1. ESP-DS-System library (`System.h` and `System.cpp`);
2. communication protocol (`MailBoxMessage.h` and `MailBoxMessage.cpp`);
3. common mailbox definition (`MailBox.h` and `MailBox.cpp`).

Having these files as copies in two sketches would be impractical for updates and version control. A standard Arduino IDE answer to this is to make your own library and place it out of the sketch. Here, however, it would have little sense to make a library, because the code is application-specific. While developing on Linux, I put the shared code in a separate folder and used symbolic links to let the two sketches know where the code is. However, on Windows symlinks are not supported, so the design would have had to be adapted for publishing. Combining two sketches into one looked like the only viable options.

### File Inventory