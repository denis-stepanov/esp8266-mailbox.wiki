Originally, we just needed to transmit the door open / closed status; that is, one bit of information. But pretty quickly one realizes that there is a need to pass on some timing information, some means to track message integrity, undelivered messages, etc. So, it ends up with some sort of a mini-protocol, defined in [MailBoxMessage.h](https://github.com/denis-stepanov/esp8266-mailbox/blob/main/mailbox/MailBoxMessage.h) header.

### Addressing

Each communication node (transmitter or receiver) is assigned an address `Communication Channel`.`Receiver ID`.`Mailbox ID`:

* `Communication Channel` (1–127) corresponds to `AT+Cnnn` setting of HC-12 (see its user manual);
* `Receiver ID` (1–15) identifies receiver working on a given channel. `0` means message addressed to any receiver listening;
* `Mailbox ID` (1–15) identifies mailbox reporting to a given receiver. `0` is reserved for the receiver itself.

Examples:

* `07.01.02` — mailbox #2 reporting to receiver #1 on communication channel #7 (435.8 MHz);
* `15.03.00` — receiver #3 working on communication channel #15.

### Common Rules

All nodes who wish to communicate must use the same communication channel. Even though HC-12 allows for reconfiguration at run-time, it is not being used. All HC-12 are pre-programmed to a given channel (see [Getting Started](Getting-Started#3-program-two-hc-12-modules-with-rfconf-sketch)); the rest of the software makes no assumption on the channel being used.

Receiver must accept all messages carrying its ID, as well as messages with receiver ID `0`; other messages must be discarded (but may be logged). Mailbox (transmitter) must identify itself with a non-zero ID.

Each message carries a version of a protocol and a checksum; messages with mismatch in protocol or checksum must be discarded (but may be logged). Protocol version `0` is reserved for development purposes; applications may accept it at their own risk. Systems in production must use a non-zero version of the protocol. Protocol version must be incremented every time an incompatible change is made. The current version of the protocol is `2`.

### Message Format

Each message consists of eight bytes, as follows:

<table>
<tr>
<th>Byte.Bit</th>
<th>Content</th>
</tr>
<tr>
<td colspan="2">Header</td>
</tr>
<tr>
<td>0.0–3</td>
<td>Protocol version (0–15)</td>
</tr>
<tr>
<td>0.4–7</td>
<td>Receiver ID (0–15)</td>
</tr>
<tr>
<td colspan="2">Mailbox Status</td>
</tr>
<tr>
<td>1.0–3</td>
<td>Mailbox ID (1–15)</td>
</tr>
<tr>
<td>1.4</td>
<td>Boot Status (0–wake up from deep sleep, 1–boot for other reason)</td>
</tr>
<tr>
<td>1.5</td>
<td>Online Status (0–offline (going to sleep), 1–online (staying awake))</td>
</tr>
<tr>
<td>1.6</td>
<td>Door Status (0–closed, 1–open)</td>
</tr>
<tr>
<td>1.7</td>
<td>(reserved)</td>
</tr>
<tr>
<td colspan="2">Message Number</td>
</tr>
<tr>
<td>2–3</td>
<td>Through Message Number (1–65535)</td>
</tr>
<tr>
<td colspan="2">Timestamp</td>
</tr>
<tr>
<td>4–5</td>
<td>Local Time (ms from boot) (0–65535)</td>
</tr>
<tr>
<td colspan="2">Battery Status</td>
</tr>
<tr>
<td>6.0–6</td>
<td>Battery Level (0–100 %)</td>
</tr>
<tr>
<td>6.7</td>
<td>(reserved)</td>
</tr>
<tr>
<td colspan="2">Checksum</td>
</tr>
<tr>
<td>7</td>
<td>Checksum</td>
</tr>
</table>