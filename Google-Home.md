# Google Home Interface

![Google Home Interface](https://github.com/denis-stepanov/esp8266-mailbox/blob/main/doc/images/cloud.png)

Google Home is not IOT-friendly. Nuff said. There are many tutorials in the Internet on how to command ESP from Google Home — all awkward hacks involving multiple clouds — but here we need an opposite direction: send mailbox event to Google Home. There is no way to do this directly from ESP, but we have a nice piece of code to help us: [Assistant Relay](https://greghesp.github.io/assistant-relay/). Basically, what it does is sending phrases to Google Home, as if they were pronounced ("broadcasted") by you. The format (introduction) of broadcast is defined by Google and cannot be changed. 2021 example: "Incoming broadcast. It says: mailbox one opened".

Assistant Relay is a NodeJS package, meaning it has to run on some "real" computer in the same network where your Google Home sits. For unattended 24x7 use, Raspberry Pi looks like a good candidate. I had it installed on Raspberry Pi 4B with Raspbian 10.

![Local module and a Pi](https://github.com/denis-stepanov/esp8266-mailbox/blob/main/doc/images/module-local-installed.png)

(receiver module talks to Pi over Wi-Fi, so they are not required to be next to each other. Here, we take advantage of Pi presence to power the receiver module from it and spare one power supply)

Follow the [Getting Started](https://greghesp.github.io/assistant-relay/docs/getting-started/configuration) manual on Assistant Relay website to set it up (this is quite a process by itself, I must say). Once you have it answering your "Sandbox" messages, you are all set to hook it up to Mailbox. Edit [GoogleAssistant.cpp](https://github.com/denis-stepanov/esp8266-mailbox/blob/main/mailbox/GoogleAssistant.cpp) to point it to your installation of Assistant Relay:

```
const char *GoogleAssistant::url PROGMEM = "http://192.168.1.2:3000/assistant";
```

One thing I did not find in the Assistant Relay package is an autostart feature, which is absolutely crucial to for this kind of application. So I made my own startup file [assistant-relay.service](https://github.com/denis-stepanov/esp8266-mailbox/blob/main/assistant-relay/assistant-relay.service):

<pre><code>[Unit]
Description=Google Assistant Relay Server
After=network.target

[Service]
<b>WorkingDirectory=/usr/local/src/assistant-relay/latest</b>
ExecStart=npm run start
Restart=on-failure
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=assistant-relay
User=root
Group=root
Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target
</code></pre>

You need to edit the `WorkingDirectory` line to point it to the location of you installation. This file is equally available in [assistant-relay](https://github.com/denis-stepanov/esp8266-mailbox/tree/main/assistant-relay) folder of this project. Once the file is created, auto-start can be enabled as follows:

```
$ sudo cp assistant-relay.service /etc/systemd/system
$ sudo systemctl enable assistant-relay
```