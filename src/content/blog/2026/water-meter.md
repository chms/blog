---
title: 'Holidays 2026: Making Our Water Meter Smart'
pubDate: 'Dec 30 2026'
tags: ['Smart Home',  'DIY']
---

For years, I've done at least one smart home project every Christmas holiday season. Admittedly, the projects are getting smaller, as spending time with the kids takes higher priority every year. Still, there's always at least one. This year, it's making our water meter smart, so that we can track its reading on our Home Assistant dashboard.

Most of the smart home tech in our house is from the Homematic IP range. Given that our water meter has a spinning metallic target, the Homematic IP ESI sensor was a natural choice.

![Water Meter](./water-meter/IMG_0321.jpeg)

Installing the sensor on the water meter was easy. The next step was to add it to my [OpenCCU](https://openccu.de)-based Homematic hub. The teach-in worked as expected, but the water counter inside OpenCCU did not. The sensor reported a flow rate (in m³/h) when water was running, but the total consumption did not increase.

<!-- more -->

The sensor itself clearly worked: it reported the flow rate, and in test mode (press the main button for four seconds) its LED flashed once for every liter of water. Only the total consumption wasn't reported properly inside OpenCCU. As OpenCCU is open source, I took to GitHub immediately.

- [OpenCCU Issue 4982](https://github.com/OpenCCU/OpenCCU/issues/4982)
- [OpenCCU Issue 4989](https://github.com/OpenCCU/OpenCCU/issues/4989)

Thanks to the active community, we figured out that this really was a bug in the latest version of OpenCCU, and that it affects every sensor with a consumption counter (energy, water, gas, ...).

Once I knew how to fix it, I was good to go (and the next release of OpenCCU will fix it for everyone automatically). Only to find the next issue: consumption went up in steps of 10 liters. It turns out the sensor only reports changes of 10 liters or more, but I wanted to see every liter. The workaround is to configure the sensor to "10 liters per rotation". The reported consumption is now off by a factor of ten, but every single liter gets reported (albeit as 10 liters).

I used a helper in Home Assistant to correct for the factor of ten and for the reading our water meter already had before I installed the sensor. I'm happy to report that we can now track our water consumption digitally.

![Home Assistant](./water-meter/home-assistant.png)

A small step for us as a family, but one that led to a fix in an open source project that, according to the [OpenCCU website](https://openccu.de), is used in over 25,000 smart homes.