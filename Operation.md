## Mailbox States

Remote (mailbox) module stays in deep sleep mode most of the time; it wakes up when the door opens and goes back to sleep as soon as the door is closed. Each door opening is considered as an "event"; on each event two messages are sent — one on door opening and one on door closure. Sending two messages allows tracking of for how long the door has been opened, and also improves reliability in the case one of the messages gets lost.

To avoid draining battery if the door stays open for a long time, the module goes to sleep 30 seconds after the door has been opened. 30 seconds is largely enough to put in or take out a parcel, so in practice this limit is rarely reached. In this case the user will be notified on timeout, and the door closure will not be separately reported.

Local module maintains a state machine for each mailbox. A mailbox in any given moment can be in one of the following states:

![Google Home Interface](https://github.com/denis-stepanov/esp8266-mailbox/blob/main/doc/images/state-chart.png)

Any state other than `No Event` is considered as an "alarm" and signaled to a user. In absence of specific off-normal events mailbox follows the path `No Event` → `Door Open` → `Door Flipped` → `No Event`. If the door has not been closed in reasonable time, mailbox will stay in `Door Left Open` state instead of `Door Flipped`.

As for the off-normal events, remote module reboot is marked with a dedicated `Booted` state. There is also a periodic (hourly) check of mailbox health condition, which can put it in `Low Battery` state in the case the battery level drops below 5%, or `Absent` state in the case the mailbox has not sent any message in the last three days. Three days interval is selected as a reasonable compromise for mailbox owner checking mailbox once a day, except weekends. Thresholds for these alarms can be changed by editing constants in the code. Note that periodic check does not involve communication with remote module, since the communication is unidirectional; instead, it just evaluates the latest mailbox information cached in the local module.

There is no automatic reset of an alarm; the user has to acknowledge the alarm in order to return to the `No Event` state ("rearm" the mailbox). Normally, the acknowledgement should coincide with some action taken (e.g., mailbox emptied). If the alarm was acknowledged with no action behind, it may be reinstated, e.g., by a periodic check.

Each state is assigned an alarm priority level, with `No Event` being the lowest and `Door Open` being the highest. In a regular situation these priorities do not matter, as mailbox can be in a single alarm state at a time. However, they are taken into account when a second event arrives while the previous one has not been processed by the user. E.g., if mailbox was in `Low Battery` state, opening it will move it to a higher priority state `Door Open`. On the contrary, if a mailbox is latched to `Door Flipped` alarm, it will not go into `Low Battery` state by itself. There is an exception to priorities though, concerning the `Absent` state. If mailbox has not reported back for three days, its standing alarms are considered stale, and it will be force moved from any state into `Absent` state. These transitions are not shown on the diagram.

Alarm priority also plays a role when calculating a synthetic alarm state across multiple mailboxes. An alarm with the highest rank is picked up as a group alarm.

## Notifications

![Notifications](https://github.com/denis-stepanov/esp8266-mailbox/blob/main/doc/images/cloud.png)

There are several levels of notifications about a mailbox event:

1. LED notification
2. Local web site updates
3. Telegram notification
4. Google Home notification

### LED Notification
LED notification on the local module side is the most reliable one, as it does not require any network to function. A built-in ESP-01 blue LED is used for a purpose: it is very bright and well visible, but requires a transparent module case, and that the module itself is placed in sight. This is not always possible due to receiver [antenna](Antennas) configuration.

Signalling is done according to alarm severity, as follows:

<table>
<tr>
<td>No Event</td>
<td>Light off</td>
</tr>
<tr>
<td>Booted</td>
<td rowspan="3">Steady dim light (lowest brightness)</td>
</tr>
<tr>
<td>Low Battery</td>
</tr>
<tr>
<td>Absent</td>
</tr>
<tr>
<td>Door Flipped</td>
<td>Steady bright light</td>
</tr>
<tr>
<td>Door Left Open</td>
<td>"Breathing" light</td>
</tr>
<tr>
<td>Door Open</td>
<td>Blinking</td>
</tr>
</table>

LED is also used for some service tasks. It is glowing when initial Wi-Fi connection is being established and is steadily lit when Wi-Fi manager is active.

Smooth blinking and breathing require that the main controller loop runs uninterrupted. When [Telegram polling](Telegram) happens (every 10 seconds), you can observe LED freezing for a moment. This is a minor issue difficult to avoid this because ESP8266 has no threading support.

## Web Interface
Under construction