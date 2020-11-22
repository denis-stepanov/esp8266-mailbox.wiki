# Google Home Interface

![Google Home Interface](https://github.com/denis-stepanov/esp8266-mailbox/blob/main/doc/images/cloud.png)

Google Home is not IOT-friendly. Nuff said. There are many tutorials in the Internet on how to command ESP from Google Home — all awkward hacks involving multiple clouds — but here we need an opposite direction: send mailbox event to Google Home. There is no way to do this directly from ESP, but we have a nice piece of code to help us: [Assistant Relay](https://greghesp.github.io/assistant-relay/). Basically, what it does is sending phrases to Google Home, as if they were pronounced ("broadcasted") by you. The side effect is that Home always prepends your name to the message, like "It's from Denis: mailbox one opened". Well, whatever...

Assistant Relays is a NodeJS package, meaning it has to run on some "real" computer in the same network where your Google Home sits. For unattended 24x7 use, Raspberry Pi looks like a good candidate. I had it installed on Raspberry Pi 4B with Raspbian 10. Follow the "Getting Started" manual on Assistant Relay website to set it up (this is quite a process by itself, I must say). Once you have it answering your "Sandbox" messages, you are all set to hook it up to Mailbox. Edit `GoogleAssistant.cpp` to point it to your installation of Assistant Relay:

```
const char *GoogleAssistant::url PROGMEM = "http://192.168.1.2:3000/assistant";
```

That's it!