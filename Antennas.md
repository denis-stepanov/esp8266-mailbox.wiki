## Problematic

![Surroundings](https://github.com/denis-stepanov/esp8266-mailbox/blob/main/doc/images/town.png)

The main difficulties with the antenna setup was:

1. quite considerable distance (150 m) with some light obstacles;
2. the mailbox is uphill; because of hill curb there is no direct light of sight for receiver antenna if placed on a ground floor;
3. I wanted a dissimulated mailbox antenna, which puts some limits on its size.

I spent a few months tinkering with antennas trying to get decent reception close to the ground (1-2 m). The best I have got was about 50% transmission loss. Elevating the antenna to the house roof level (5-6m) solved the issue. So, while some obstacles might not be as problematic, having some earth hump in the middle is a communication killer.

## Frequency and Transmission Power

HC-12 allows for quite wide range of frequencies, circa 433 — 484 MHz, with a step of 0.4 MHz. I wanted to step a bit away from the default (channel #1, 433.4 MHz), so I opted for the channel #7, 435.8 MHz.

HC-12 supports different transmission modes, dubbed FU1 to FU4. Refer to the datasheet for explanation of modes. Because I had a distance problem and small packet to transmit (8 bytes), I opted for FU4 "ultra long distance" mode.

One can also vary the transmission power, but the max power (20 dBm) is the default, and I did not change it for the same sake of getting the max communication distance. Note that in some countries transmitting at 20 dBm might be illegal.

For more information on HC-12 programming, see the corresponding [Getting Started](Getting-Started#3-program-two-hc-12-modules-with-rfconf-sketch) section.

## Antenna Types

## References