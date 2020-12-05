This page discusses powering options for the remote (mailbox) module.

## Power Consumption

Remote module (see [Schematics](Schematics#remote-module-transmitter-mailbox)) power consumption has been measured and found to be as follows:

<table>
<tr>
<th>Parameter</th>
<th>Value</th>
</tr>
<tr>
<td>Cold start (rare)</td>
<td>85 mA</td>
</tr>
<tr>
<td>Warm start (main use)</td>
<td>33 mA</td>
</tr>
<tr>
<td>HC-12 extra when transmitting</td>
<td>35 mA</td>
</tr>
<tr>
<td>Sleep with door open (rare)</td>
<td>360 µA</td>
</tr>
<tr>
<td>Sleep with door closed (main use)</td>
<td>35 µA</td>
</tr>
</table> 

Assuming an average scenario of activating mailbox twice a day (one delivery from postman and one check from owner), and taking into account that:
- there are two transmissions per event,
- a single transmission in [slow FU4 mode](Getting-Started#3-program-two-hc-12-modules-with-rfconf-sketch) takes ~1 s,
- max "on" time is 30 s, and average could be generously taken as 10 s, of which 2 s will be transmission,

we can estimate that 1000 mAh will be exhausted after:

TBD

## Battery Selection

The remote module is powered with one Saft LS14250 battery:

![Remote Module Front with Components](https://github.com/denis-stepanov/esp8266-mailbox/blob/main/doc/images/module-remote-with-components.jpg)

... to be continued ...

